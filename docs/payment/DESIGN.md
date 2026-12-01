# payment — Documento de diseño

> specs/payment v0.3.1. Diseño cerrado; el porqué de las decisiones se entrevistó al cerrarlo.

## 1. Propósito y alcance

`payment` cobra con tarjeta, a través de una pasarela intercambiable, los importes que le piden los
servidores de **una** aplicación: autoriza el cobro y después lo captura o lo anula, admite la
autenticación del cliente (3DS) y devuelve lo cobrado en una o varias veces. Guarda además medios de
pago por titular para cobrarle sin que esté presente.

Es infraestructura: no sabe qué es un pedido ni quién es un usuario. El consumidor le da una clave de
negocio por cobro (`chargeRequestId`) y una referencia opaca del titular (`customerRef`). El
navegador del comprador nunca le llama: produce el token con el componente de la pasarela y se lo
entrega a su propio backend, que es quien pide el cobro.

La pasarela no se nombra en el diseño: se elige al generar, como el broker. Quedan fuera a propósito
los métodos de pago asíncronos, las disputas, los cobros recurrentes programados, los payouts y la
captura parcial (ver § 7).

## 2. Modelo de dominio

### Dominio

```mermaid
classDiagram
  direction LR
  namespace PaymentAggregate {
    class Payment {
      <<raíz>>
      id: uuid · id, generado
      chargeRequestId: RequestReference · clave natural, único, requerido
      customerRef: CustomerRef · requerido, personal
      amount: Amount · requerido
      currency: CurrencyCode · requerido
      status: PaymentStatus · default pending
      gatewayPaymentId: string
      awaitingSince: timestamp
      failureReason: FailureReason
      customerAction: json
      actionRequiredSince: timestamp
      cancelOrigin: enum
      paymentMethodId: uuid
      refundedAmount: decimal · calculado
      createdAt: timestamp · generado
      updatedAt: timestamp · generado
    }
    class Refund {
      id: uuid · id, generado
      refundRequestId: RequestReference · clave natural, único, requerido
      amount: Amount · requerido
      requestedAmount: Amount · requerido
      reason: string · personal
      status: RefundStatus · default pending
      createdAt: timestamp · generado
      updatedAt: timestamp · generado
    }
  }
  namespace WalletAggregate {
    class Wallet {
      <<raíz>>
      id: uuid · id, generado
      customerRef: CustomerRef · clave natural, único, requerido, personal
    }
    class PaymentMethod {
      id: uuid · id, generado
      gatewayMethodRef: string · requerido, personal, sensible
      card: CardDetails · requerido, personal
      isDefault: boolean · default false
      status: PaymentMethodStatus · default active
      expired: boolean · calculado
    }
  }
  class PaymentStatus {
    <<enumeration>>
    pending
    actionRequired
    authorized
    capturing
    canceling
    captured
    refunding
    refunded
    canceled
    failed
  }
  class FailureReason {
    <<enumeration>>
    declined
    insufficientFunds
    expiredCard
    authenticationFailed
    fraudSuspected
    invalidPaymentMethod
    notReceived
    processingError
  }
  class RefundStatus {
    <<enumeration>>
    pending
    succeeded
    failed
  }
  class PaymentMethodStatus {
    <<enumeration>>
    active
    removed
  }
  class CardDetails {
    <<value object>>
    brand: string · requerido
    last4: string · requerido
    expMonth: int · requerido
    expYear: int · requerido
  }
  Payment "1" *-- "*" Refund : refunds
  Refund "*" --> "1" Payment : payment
  Wallet "1" *-- "*" PaymentMethod : paymentMethods
  PaymentMethod "*" --> "1" Wallet : wallet
  note for Payment "checks: requires awaitingSince · when field=status in=pending,actionRequired,capturing,canceling,refunding | forbids awaitingSince · unless field=status in=pending,actionRequired,capturing,canceling,refunding | requires cancelOrigin · when field=status in=canceling | forbids cancelOrigin · unless field=status in=canceling | requires failureReason · when field=status in=failed | forbids failureReason · unless field=status in=failed | requires customerAction · when field=status in=actionRequired | requires customerAction · when field=cancelOrigin in=actionRequired | forbids customerAction · unless field=status in=actionRequired,canceling | forbids customerAction · when field=cancelOrigin in=authorized | requires actionRequiredSince · when field=status in=actionRequired | requires actionRequiredSince · when field=cancelOrigin in=actionRequired | forbids actionRequiredSince · unless field=status in=actionRequired,canceling | forbids actionRequiredSince · when field=cancelOrigin in=authorized | field refundedAmount · op lte · than amount | field refundedAmount · op eq · than amount · when field=status in=refunded | field refundedAmount · op ne · than amount · unless field=status in=refunded"
  note for Refund "checks: field amount · op eq · than requestedAmount · unless field=status in=succeeded"
  note for PaymentMethod "checks: field isDefault · op eq · value false · when field=status in=removed"
```

### Ciclo de vida de Payment (status)

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> authorized : markAuthorized
  pending --> actionRequired : markActionRequired
  pending --> failed : markFailed
  pending --> canceled : markCanceled
  actionRequired --> authorized : markAuthorized
  actionRequired --> failed : markFailed
  actionRequired --> canceling : cancelPayment, sweepPendingPayments
  actionRequired --> canceled : markCanceled
  authorized --> capturing : capturePayment
  authorized --> canceling : cancelPayment
  authorized --> canceled : markCanceled
  authorized --> captured : markCaptured
  capturing --> captured : markCaptured
  capturing --> authorized : capturePayment, sweepPendingPayments
  capturing --> canceled : markCanceled
  canceling --> canceled : markCanceled
  canceling --> authorized : cancelPayment, sweepPendingPayments
  canceling --> actionRequired : cancelPayment, sweepPendingPayments
  canceling --> failed : markFailed
  canceling --> captured : markCaptured
  captured --> refunding : refundPayment
  refunding --> captured : refundPayment, markRefunded, sweepPendingPayments
  refunding --> refunded : markRefunded
  refunded --> [*]
  canceled --> [*]
  failed --> [*]
```

**Value types**

| Tipo | Significado |
|---|---|
| `RequestReference` | Clave de negocio de una petición (cobro o devolución); `^[A-Za-z0-9._:-]+$`, 1–100. Es la guarda contra la doble ejecución. |
| `CustomerRef` | Referencia opaca del titular que asigna el consumidor (1–200). Solo se compara. |
| `Amount` | Importe en unidades mayores, positivo, hasta 3 decimales con `scalePolicy: reject`; cuántos admite de verdad lo fija la moneda (ISO 4217). |
| `CurrencyCode` | ISO 4217 en mayúsculas. |
| `FailureReason` | El vocabulario neutro de Keel para el fallo de un cobro: `declined`, `insufficientFunds`, `expiredCard`, `authenticationFailed`, `fraudSuspected`, `invalidPaymentMethod`, `notReceived`, `processingError`. |
| `CardDetails` | Resumen visible de una tarjeta: `brand`, `last4`, `expMonth`, `expYear`. Nunca el número. |

**Agregados**

- **`Payment`** (raíz) **+ `Refund`** (hija): el cobro y sus devoluciones cambian juntos, porque lo
  devuelto se valida contra lo cobrado en la misma transacción.
- **`Wallet`** (raíz, uno por `customerRef`) **+ `PaymentMethod`** (hija): el medio por defecto y el
  tope de 10 medios son invariantes **por titular**, y solo se sostienen si todos sus medios cambian
  en una transacción. Un cobro guarda el `paymentMethodId` como valor, no como relación a una
  entidad interna de otro agregado.

**`Payment`** — `chargeRequestId` (único), `customerRef` (**personal**), `amount`, `currency`, `status`,
`gatewayPaymentId`, `awaitingSince`, `failureReason`, `customerAction` (json opaco),
`actionRequiredSince` (el reloj del 3DS: lo estampa la entrada desde `pending` y no lo renuevan ni el
barrido ni la vuelta desde `canceling`), `cancelOrigin`, `paymentMethodId`, `refundedAmount`
(**computed**: suma de las devoluciones `succeeded`, con la escala de `Amount` —3 decimales— y mínimo
0, porque vale cero sin devoluciones; v0.3.0), `createdAt`/`updatedAt` (**generated**, en el
contrato).

Ciclo de vida:

| Desde | Hacia |
|---|---|
| `pending` | `authorized`, `actionRequired`, `failed`, `canceled` |
| `actionRequired` | `authorized`, `failed`, `canceling`, `canceled` |
| `authorized` | `capturing`, `canceling`, `canceled`, `captured` (captura conocida solo por el aviso) |
| `capturing` | `captured`, `authorized` (rechazo), `canceled` (autorización caducada) |
| `canceling` | `canceled`, `authorized` / `actionRequired` (rechazo, según `cancelOrigin`), `failed`, `captured` (la anulación llegó tarde) |
| `captured` | `refunding` |
| `refunding` | `captured` (devolución parcial o rechazada), `refunded` (todo devuelto) |
| `refunded`, `canceled`, `failed` | terminales |

`pending`, `capturing`, `canceling` y `refunding` son **estados en vuelo**: la operación deja el
cobro en ellos *antes* de llamar a la pasarela. Así una respuesta perdida no se repite a ciegas, dos
acciones incompatibles no llegan las dos a la pasarela, y quien consulta ve que hay algo en curso.

**`Refund`** — `refundRequestId` (único), `amount`, `requestedAmount`, `reason` (**personal**), `status`
(`pending`, `succeeded`, `failed`), `createdAt`/`updatedAt`. Su estado lo gobierna la raíz: cambia en el
mismo paso en que el cobro entra o sale de `refunding`. `requestedAmount` es lo que resolvió la
petición (el importe explícito o lo que quedaba) y no cambia; `amount` nace igual y, al completarse,
toma el importe que informa la pasarela. Es `amount` lo que suma en `refundedAmount` (v0.2.0).

**`Wallet`** — `customerRef` (único, **personal**).

**`PaymentMethod`** — `gatewayMethodRef` (**sensitive** y **personal**: nunca sale del servicio ni
llega a un log), `card` (**personal**; resumen `CardDetails` que informa la pasarela al guardar —
`payments.savePaymentMethod.cardDetails`—, porque el input solo trae el token; si llega incompleto,
el medio no se guarda (v0.2.0); `brand` es texto informativo de la pasarela),
`isDefault`, `status` (`active` → `removed`, terminal), `expired` (**computed**: caducidad anterior
al mes en curso, UTC).

Los campos **personal** no aparecen en ningún log ni traza del servidor; la marca viaja también en los
`customerRef` y `reason` de las peticiones y de los eventos.

## 3. Invariantes y reglas clave

Las que caben en el vocabulario del DSL son **`checks`**: la entidad las comprueba al final de cada
mutación, y una rota responde `422 INVARIANT_VIOLATED` (ninguna operación declarada llega a romperlas).
El resto siguen en prosa.

- *(checks)* `awaitingSince` solo tiene valor mientras el cobro espera un desenlace; `customerAction` y
  `actionRequiredSince`, solo en `actionRequired` (y durante la anulación de un cobro que venía de
  ahí); `failureReason`, solo en `failed`; `cancelOrigin`, solo en `canceling`.
- Un cobro con medio guardado solo usa un medio del Wallet de su mismo titular.
- *(checks)* `refundedAmount` nunca supera el importe, y un cobro está `refunded` si y solo si se
  devolvió entero. Lo devuelto más lo que está en curso tampoco lo supera, y hay como mucho una
  devolución en curso por cobro. Si la pasarela informa una devolución por más de lo que quedaba, se
  registra lo que quedaba. El importe informado es el de **esa** devolución; si la pasarela solo da
  el total devuelto sobre el cobro, se le resta lo ya devuelto.
- Los decimales de cualquier importe no superan los de su moneda (JPY 0, EUR 2, KWD 3). Nunca se
  redondea.
- Un Wallet tiene como mucho 10 medios `active` y uno solo por defecto; *(check)* un medio retirado
  no puede ser el preferente.
- **La clave se comprueba antes que cualquier otra guarda**: repetir un cobro o una devolución con
  el mismo contenido devuelve lo ya hecho sin volver a la pasarela; con otro contenido,
  `CHARGE_REQUEST_CONFLICT` / `REFUND_REQUEST_CONFLICT`. En la devolución, el importe se compara con
  `requestedAmount`, no con lo que informó la pasarela. Dos peticiones idénticas a la vez convergen en
  un solo cobro o una sola devolución, también si la que pierde choca con la versión del cobro.
- *(check)* El `amount` de una devolución es igual a su `requestedAmount` salvo en `succeeded`, y
  `requestedAmount` no cambia después de crearla.
- Un medio se guarda solo con el resumen de tarjeta completo (`brand`, `last4`, `expMonth`,
  `expYear`). Si la pasarela lo acepta sin él, responde `PAYMENT_METHOD_REJECTED` y no se guarda nada.
- Un rechazo de la pasarela no es un error de `requestCharge`: el cobro se devuelve en `failed` con su
  motivo. En captura, anulación y devolución el rechazo sí responde error (`CAPTURE_REJECTED`,
  `CANCEL_REJECTED`, `REFUND_REJECTED`; `onRejected: { error }` en la capa `payments`) y el cobro vuelve
  al estado de origen, pero el cambio de estado y el evento se confirman igual.
- Si el aviso de la pasarela aplica el desenlace antes que la respuesta síncrona, la operación relee
  y responde el cobro como esté: el consumidor no ve un `409` por una acción que sí se hizo.
- Ni el token ni la referencia de la pasarela de un medio se guardan o se exponen.

## 4. Qué hace

Toda la superficie es **servidor-a-servidor** (`defaultAudience: services`), bajo `/api/v1`.

**Cobros**

| Operación | Endpoint | Qué hace |
|---|---|---|
| `requestCharge` | `POST /payments` → `201` | Autoriza un cobro con un token (cliente presente) o con un medio guardado (cliente ausente). Responde el cobro en `authorized`, `actionRequired`, `failed` o `pending`. Idempotente por `chargeRequestId`. |
| `capturePayment` | `POST /payments/{id}/capture` | Captura el importe entero. Idempotente por estado. Si la pasarela no contesta, `200` con el cobro en `capturing`. |
| `cancelPayment` | `POST /payments/{id}/cancel` | Anula un cobro autorizado o que espera el 3DS. Idempotente por estado (`canceling`, `canceled`). Si la pasarela no contesta, `200` con el cobro en `canceling`; si ya lo había capturado, `200` con el cobro en `captured` y `PaymentCaptured`. |
| `refundPayment` | `POST /payments/{id}/refunds` | Devuelve una parte o todo lo que queda. Idempotente por `refundRequestId`, comparando contra el importe pedido; cada devolución llega a la pasarela con su propia clave. Si la pasarela no contesta, `200` con el cobro en `refunding`. |
| `getPayment` | `GET /payments/{id}` | El cobro con sus devoluciones. |
| `getPaymentByChargeRequest` | `GET /payments/by-charge-request/{chargeRequestId}` | Lo mismo, por la clave del consumidor. |
| `listPaymentsByCustomer` | `GET /payments?customerRef=` | Paginado 20/100, del más reciente al más antiguo. |

**Medios guardados**

| Operación | Endpoint | Qué hace |
|---|---|---|
| `savePaymentMethod` | `POST /payment-methods` → `201` | Guarda el medio de un token, solo si la pasarela da el resumen completo de la tarjeta; el primero queda por defecto. Exige `Idempotency-Key` (24 h); un error no la consume, y la repetición responde el medio como esté, aunque se haya retirado. |
| `listPaymentMethods` | `GET /payment-methods?customerRef=` | Los medios `active`, el preferente primero. Sin paginar (≤ 10). |
| `setDefaultPaymentMethod` | `POST /payment-methods/{id}/default` | Marca el preferente. |
| `removePaymentMethod` | `DELETE /payment-methods/{id}?customerRef=` → `204` | Lo retira; no se vuelve a cobrar. |

Toda operación sobre un medio recibe el `customerRef` y responde `PAYMENT_METHOD_NOT_FOUND` si el
medio no existe, está retirado o es de otro titular, sin distinguir cuál.

**Desenlaces** (`internal`, los aplica el servicio al conocerlos por la respuesta, el aviso o el
barrido): `markAuthorized`, `markActionRequired`, `markCaptured`, `markFailed`, `markCanceled`,
`markRefunded`. Si un desenlace llega repetido o tarde, no hace nada. Todos guardan el
`gatewayPaymentId` que informa la pasarela solo si el cobro no tenía uno, y conservan el guardado si
llega otro (v0.3.0). `markCaptured` cierra también un cobro en `canceling` (la anulación llegó tarde)
o en `authorized` (una captura que aquí no estaba en vuelo). `markRefunded` registra el
importe que la pasarela informa para esa devolución, no el total devuelto sobre el cobro, y nunca más
de lo que quedaba por devolver.

**Reconciliación** — `sweepPendingPayments`, cada 5 minutos: consulta a la pasarela, hasta 100 por
pasada y los más antiguos primero, los cobros que llevan más de 15 minutos esperando sin respuesta.
Aplica lo que diga la pasarela, y manda el estado final que da al cobro (`captured`, `canceled` o
`failed`) sobre lo que diga de la acción en vuelo (v0.3.0). Un cobro en `capturing` nunca termina en
`failed`: una captura que la pasarela da por fallida es una captura rechazada (v0.3.1). Un cobro en `pending` que la pasarela no conoce pasa a `failed` con
`notReceived`; en cualquier otro estado, no conocerlo es una anomalía y el cobro no cambia hasta la
siguiente pasada. Una acción que nunca recibió vuelve al estado de origen. Anula los cobros que llevan
más de `actionRequiredTimeoutHours` (24 h) esperando el 3DS. Si la pasarela no contesta, sigue
preguntando sin techo, y cada cobro se procesa aislado.

## 5. Fronteras e integraciones

- **Pasarela de pago** (capa `payments`): `authorize-capture`, capacidades `partial-refund`,
  `customer-action` y `off-session`. Cuantas menos capacidades, más pasarelas sirven el diseño: por
  eso no se pide `partial-capture`. Cada devolución declara su referencia (`refund.reference:
  refundRequestId`), y la clave de idempotencia que viaja a la pasarela es
  `<chargeRequestId>:refund:<refundRequestId>`. Así un reintento de la misma devolución repite la clave
  y otra devolución del mismo cobro usa la suya. El contrato concreto, la firma de los avisos y la
  traducción de códigos los pone el generador.
- **Eventos** (`messaging`, canal `paymentEvents`, **outbox**): `PaymentAuthorized`,
  `PaymentActionRequired` (con `customerAction`), `PaymentCaptured`, `PaymentFailed`,
  `PaymentCanceled` (con `requested`), `PaymentRefunded` y `PaymentActionRejected`. Cada uno lleva el
  estado del hecho para que el consumidor decida sin volver a llamar. No se suscribe a nada.
- **Almacenamiento** (`persistence`): relacional; claves naturales `chargeRequestId`,
  `refundRequestId` y `customerRef` (Wallet); índice `[status, awaitingSince]` para el barrido.
  Frontera `per-operation`: cada acción escribe dos veces, el estado en vuelo antes de llamar y el
  desenlace después. Bloqueo optimista en `Payment` y `Wallet`. Auditoría: fechas en el contrato del
  cobro, autoría de cada fila fuera del contrato e **historial** (`audit.history`) de `Payment` y
  `Wallet`, que no lee ninguna query: lo consulta un auditor en la base. Borrado **físico** declarado
  en `Wallet`, aunque ninguna operación lo borra: retirar un medio es la transición `active →
  removed`. Sin retención: los dos agregados se conservan.
- **Seguridad**: OIDC con `client-credentials` y audiencia validada. Hay dos clientes máquina de
  ejemplo: `checkout` (cobra, captura, anula, gestiona medios y consulta) y `backoffice` (consulta y
  devuelve). Devolver dinero tiene scope propio.

## 6. Decisiones de diseño (qué / por qué)

Fuente: `specs/payment/decisions.yaml` (estructurales y aceptadas) y `specs/payment/gaps.yaml`.

**Encaje**

- **Solo servidores** frente a una superficie para la SPA del titular. El servicio es infraestructura
  de la aplicación; un público humano obligaría a operaciones de usuario, CORS y autorización por
  titular desde el token.
- **Autorizar y capturar** frente a cobrar en el acto. Sirve a más negocios (capturar al enviar y
  anular si no se sirve), a cambio de dos estados más y de una autorización que caduca sola.
- **Medios guardados en un registro propio** frente a pasar la referencia de la pasarela. Permite
  atar el medio a su titular sin que la referencia salga del servicio, y habilita cobrar sin cliente.
- **Una sola aplicación** frente a multi-aplicación: más simple. La clave de negocio es única global.
- **Devolución con scope propio** (`payment:refund`): el checkout puede cobrar sin poder devolver.

**Repetición (§3.2)**

- `requestCharge`: la **clave natural `chargeRequestId`** es la guarda, permanente, frente a una
  cabecera con TTL. Una carrera de dos peticiones idénticas relee y responde la repetición, en vez
  del `409 IDEMPOTENCY_KEY_IN_PROGRESS` canónico: el consumidor nunca ve un conflicto por su propio
  reintento.
- `capturePayment` / `cancelPayment`: **idempotentes por estado** frente a una cabecera o a un `409`
  en el reintento. La transición irrepetible impide la doble llamada y nada caduca.
- `refundPayment`: una entidad `Refund` con **`refundRequestId` único** frente a un importe
  acumulado, que devolvería dos veces al reintentar. Desde v0.2.0 la repetición se compara con
  **`requestedAmount`**, lo pedido, y no con el importe que informó la pasarela. El motivo: tras un
  ajuste del importe, el consumidor que reintentaba legítimamente su petición original recibía un
  `409`. *Descartado*: dejar escrito que el conflicto es lo esperado. Las devoluciones anteriores a
  la 0.2.0 toman `requestedAmount = amount`. Si dos peticiones con la misma clave chocan por la
  versión del cobro, la que pierde también relee y responde como repetición: el bloqueo optimista
  (§3.9) no puede convertir el propio reintento del consumidor en un `CONCURRENT_MODIFICATION`
  (hallazgo de la generación .NET, v0.1.5).
  Desde v0.2.3 la misma clave de negocio identifica la devolución **ante la pasarela**
  (`refund.reference`): la clave que viaja es `<chargeRequestId>:refund:<refundRequestId>`. Con
  devoluciones parciales, un cobro tiene varias. Si llevaran la clave del cobro, la segunda chocaría
  con la de la primera, y la pasarela la rechazaría o devolvería la respuesta guardada **sin devolver
  nada**. *Descartado*: dejar que cada generador derive la clave, que es la obligación
  `OBL-PAYMENTS-REFUND-REFERENCE` del DSL 2.33 y no se puede aceptar.
- `savePaymentMethod`: **`Idempotency-Key` obligatoria, 24 h**, porque el token es de un solo uso.
  Solo un guardado con éxito queda bajo la clave (v0.1.1): tras un rechazo, un 3DS pendiente o una
  pasarela que no contestó, reintentar con la misma clave vuelve a ejecutar, que es lo que prometen
  `GATEWAY_UNAVAILABLE` y `PAYMENT_METHOD_AUTHENTICATION_REQUIRED`. *Descartado*: reproducir el error
  durante 24 h, que congela un 503 transitorio sin proteger nada, porque nada se guardó.
  Desde v0.2.2, repetir un guardado cuyo medio se retiró después responde `201` con el medio **como
  está ahora** (`removed`, no preferente), sin guardar otro ni llamar a la pasarela. La repetición se
  reconstruye desde el id guardado, y el medio sigue existiendo, porque retirar es una transición y
  no un borrado. *Descartado*: un `409 IDEMPOTENT_RESOURCE_GONE`, que añadía un código al contrato
  público para un caso que el consumidor no tiene que tratar aparte, y olvidar la clave para guardar
  de nuevo, que rompía la garantía de que un reintento no crea un segundo medio. Fue un hallazgo de la
  generación .NET, que respondía `500`.
- `markRefunded`: desde v0.2.2, su `amount` es **el importe de esa devolución**, no el total devuelto
  sobre el cobro. Si la pasarela solo informa el total, el adaptador le resta lo ya devuelto. Es la
  lectura con la que ya estaban escritos los escenarios, y deja al spec libre de cómo informe cada
  pasarela. *Descartado*: el total de la pasarela, que obligaba a reescribir el escenario y el código
  ya generado. También fue un hallazgo de la generación .NET. En v0.2.3 la regla de la operación pasó a
  decir lo mismo (hallazgo de la generación Go): la conversión es de quien traduce la respuesta de la
  pasarela, porque el desenlace `refunded` solo recibe un importe y la operación no tiene forma de
  saber si es acumulado. *Descartado*: que la conversión la haga el caso de uso, que exigiría un campo
  en el desenlace que el DSL no admite.

**Lo que puede llegar rancio (§3.3)** — **sin caché** en ninguna lectura. El estado del cobro cambia
por vías asíncronas y se consulta precisamente para saber si se resolvió.

**Paginación (§3.8)** — cobros del titular 20/100; medios sin paginar porque tienen tope.

**Fiabilidad (§3.1)** — **outbox** frente a best-effort. Son desenlaces de dinero: un despliegue del
broker en mal momento dejaría un pedido esperando pago con el cobro ya capturado, sin traza.

**Transacción y concurrencia (§3.7, §3.9)** — **por operación**, para que una operación futura que
toque dos agregados siga siendo atómica. **Bloqueo optimista**: un aviso y el barrido pueden traer
desenlaces distintos a la vez, y sin versión el último pisaría al primero.

**Auditoría (§3.9b)** — fechas del cobro **en el contrato** (ordenan el historial); autoría **fuera
del contrato**. La autoría solo guarda la última escritura y un desenlace o el barrido la pisan, así
que desde v0.1.3 `Payment` y `Wallet` guardan además **historial**: ante una disputa responde quién
pidió cada captura, anulación o devolución, y quién guardó, eligió o retiró cada medio. *Descartado*:
exponerlo por la API (sería minor); lo consulta un auditor en la base.

**Qué significa borrar (§3.13)** — **`physical`, escrito** frente a `logical`. Ninguna operación borra
el Wallet: retirar un medio es la transición `active → removed`, terminal, y el medio se conserva para
que los cobros sigan apuntando a su `paymentMethodId`. Lo que daría `logical` ya lo da ese estado.

**Datos personales** (v0.1.3) — `customerRef`, `card`, `Refund.reason` y `gatewayMethodRef` son
**personal**, también en peticiones y eventos, para que ninguno llegue a un log. **Retención aceptada
por escrito**: un cobro es registro contable con obligación de conservar, y el Wallet se conserva con
él porque los cobros apuntan a sus medios. *Descartado por ahora*: una operación de borrado o
anonimización de los datos de un titular (evolución minor).

**Invariantes como `checks`** (v0.1.3) — las que caben en el vocabulario del DSL se hacen cumplir en
la entidad en vez de dejarlas a la interpretación del generador. La devolución informada por más de
lo que quedaba se topa, en vez de romper el check en una operación interna y dejar el cobro en
`refunding` para siempre.

**Plazos y silencios**

- **El 3DS abandonado se anula a las 24 h** (parámetro), contado con su propio reloj
  (`actionRequiredSince`). No se cuenta con `awaitingSince`, que el barrido renueva en cada consulta.
- **Un cobro al que la pasarela no contesta nunca no se da por fallido**: el estado real lo tiene
  ella, y negarlo a ciegas podría negar un cobro que sí se hizo.
- **Una acción sin respuesta responde `200` con el cobro en vuelo** (`capturing`, `canceling`,
  `refunding`, con `awaitingSince` estampado), y el desenlace lo resuelve el barrido. Desde v0.2.4 lo
  dice la regla de cada operación y no solo los escenarios: era lo que ya asumían los escenarios y las
  cuatro generaciones (hallazgo de la generación Spring sobre la devolución). *Descartado*: `202
  Accepted`, que contradecía los escenarios y el código ya generado, y cambiaba el contrato HTTP.
- **Un cobro que la pasarela no conoce solo se da por fallido si está en `pending`** (v0.2.4). En
  `actionRequired`, `capturing`, `canceling` o `refunding` la pasarela ya le dio un `gatewayPaymentId`,
  así que no conocerlo es una anomalía y no un desenlace. El cobro no cambia y se vuelve a consultar,
  como si la pasarela no hubiera contestado. Es distinto de que la pasarela conozca el cobro y diga que
  nunca recibió la acción, que lo devuelve a su origen. *Descartado*: fallarlo en cualquier estado, que
  es lo que hacía el scaffolding .NET (hallazgo de esa generación): habría dado por fallido un cobro
  autorizado o en 3DS que sí existe, y exigía transiciones a `failed` desde `capturing` y `refunding`.
- **Lo que no es una confirmación ni un rechazo de negocio cuenta como «no contesta»** (v0.2.4,
  barrido de huecos): un fallo de transporte, un `5xx`, un límite de peticiones o nuestras credenciales
  rechazadas dejan el cobro en vuelo con `200`, y lo resuelve el barrido. Ante la duda no se revierte
  un estado de dinero, porque la pasarela pudo haber hecho la acción. *Descartado*: dejar a cada
  generador clasificar los errores técnicos, que hacía divergir a los servidores justo donde la regla
  quería igualarlos.
- **Una acción que la pasarela da por en curso se vuelve a consultar** (v0.2.4): nunca cuenta como
  «no la recibió», que devolvería el cobro a su origen mientras la pasarela aún puede completarla.
- **`PaymentActionRejected` no distingue «rechazada» de «no recibida»** (v0.2.4, aceptado): el
  consumidor hace lo mismo en los dos casos (el cobro vuelve a su origen y puede repetir la acción; en
  una devolución, con otro `refundRequestId`). *Descartado*: un campo `cause`, un cambio minor en el
  evento que no cambia lo que hace nadie.
- **La caducidad de una autorización se conoce por el aviso.** Si se pierde, se descubre al intentar
  capturar (`AUTHORIZATION_EXPIRED`). Vigilar `authorized` exigiría un reloj que la capa no tiene.
- **La anulación que llega tarde se cierra como capturada** (v0.3.0, hallazgo de las generaciones
  .NET y Spring). Si la pasarela responde a la anulación, o la da en el barrido, con el cobro ya
  capturado, el cobro pasa de `canceling` a `captured` con `markCaptured` y se publica
  `PaymentCaptured`: el dinero se cobró. `cancelPayment` responde `200` con el cobro en `captured`.
  *Descartado*: tratarlo como un rechazo de la anulación y volver a `cancelOrigin` con
  `PaymentActionRejected`, que dejaría el cobro autorizado aquí y capturado en la pasarela. Antes de
  la 0.3.0 no había transición, y el cobro se quedaba en `canceling` consultado para siempre.
- **Una captura conocida solo por el aviso cierra un cobro `authorized`** (v0.3.0, barrido de
  huecos). Una captura que el barrido dio por no recibida y que la pasarela acabó haciendo llega como
  aviso sobre un cobro autorizado: pasa a `captured` con `PaymentCaptured`. *Descartado*:
  `actionRequired → captured`, porque con `authorize-capture` la pasarela no captura sin que se le
  pida.
- **Manda el estado final del cobro en la pasarela** (v0.3.0, barrido de huecos). Si la pasarela da
  a la vez el estado del cobro (`captured`, `canceled`, `failed`) y una respuesta sobre la acción en
  vuelo («no recibida», «rechazada»), gana el estado del cobro. La acción solo se revierte si allí el
  cobro sigue en el estado de origen. Vale en el barrido, en `cancelPayment` y en `capturePayment`.
  *Descartado*: dejar la precedencia al traductor de cada pasarela, que podía devolver a `authorized`
  un cobro con el dinero ya cobrado.
- **Una captura fallida es una captura rechazada** (v0.3.1, hallazgo de la generación .NET). Un cobro
  autorizado no termina en `failed`: si la pasarela da por fallida (`failed`) una captura, al
  contestarla o al consultarla el barrido, el cobro vuelve a `authorized` con `PaymentActionRejected`
  y `capturePayment` responde `CAPTURE_REJECTED`; si la autorización ya no existe, la pasarela lo da
  por cancelado (`AUTHORIZATION_EXPIRED`). Por eso, desde `capturing`, el estado final que manda es
  `captured` o `canceled`. *Descartado*: la arista `capturing → failed`, que habría hecho llegar un
  `PaymentFailed` después de un `PaymentAuthorized` a consumidores que no lo esperan (y ya se había
  descartado en v0.2.4); y dejar el cobro en `capturing`, que el barrido no habría resuelto nunca.
- **El reintento de una anulación que acabó en `captured` o `failed` responde `409`**
  (`PAYMENT_NOT_CANCELABLE`, v0.3.0). La repetición por estado solo cubre `canceling` y `canceled`.
  *Descartado*: devolver `200` con el cobro, que respondería igual a quien nunca pidió anular un cobro
  capturado; distinguirlos exigiría guardar quién pidió la anulación. El consumidor ya lo supo por la
  primera respuesta o por el evento, y lo lee con `getPayment`.
- **`gatewayPaymentId` se guarda una vez** (v0.3.0, hallazgo de la generación Spring sobre
  `markCanceled`). Todos los desenlaces lo guardan solo si el cobro no tenía uno, como una anulación
  que llega antes que la respuesta síncrona del cobro, y conservan el guardado si llega otro.
  *Descartado*: que cada desenlace decidiera si pisarlo, que es lo que dejaba a cada generador
  elegir.

**Contrato observable**

- Un **rechazo del cobro es `201` con el cobro `failed`**, no un `402`: es un hecho registrado, y el
  reintento devuelve lo mismo.
- **`customerAction` se expone** en la lectura y en el evento, aunque suele llevar un secreto del
  intento: el checkout lo necesita para recuperar un 3DS, y solo sirve para completar ese cobro con
  el cliente delante.
- **Importes como número JSON**, comparados por valor; claves que distinguen mayúsculas; nulos que
  viajan.
- **El acumulado devuelto tiene la escala de lo que suma** (v0.3.0, de las corridas Spring y .NET).
  `refundedAmount` era un `decimal` sin escala y los generadores lo guardaban con 2 decimales, así
  que en KWD redondeaba. Ahora tiene escala 3 y mínimo 0 en el cobro, y en `PaymentRefunded` es un
  `Amount`, porque ahí siempre es mayor que cero. No es `Amount` en el cobro porque vale cero sin
  devoluciones.
- **Moneda por petición** con escala ISO 4217, frente a una moneda fija por despliegue: un diseño de
  registry no debe fijar el mercado.
- **Un resumen de tarjeta incompleto es un rechazo** (v0.2.0), no un medio con campos vacíos. Un medio
  sin `last4` ni caducidad no se puede mostrar al titular, y no se sabe si caducó. *Descartado*:
  volver opcionales esos campos, que rompía a quien ya los leía. Comparte el código
  `PAYMENT_METHOD_REJECTED` a propósito, porque el consumidor hace lo mismo en los dos casos: pedir
  otra tarjeta. Cada intento puede dejar un medio huérfano en la pasarela, que nunca se cobra.
  (Hallazgo de la generación .NET, v0.1.5.)
- **`brand` sin vocabulario cerrado**: es texto informativo de la pasarela y puede escribirse
  distinto según la que se elija. *Descartado*: un enum `CardBrand`, que cambiaba el tipo de un
  campo de salida (major) para ganar poco.
- **Tarjetas caducadas visibles** (`expired: true`) en vez de ocultas, para no tener un titular que
  ve 8 tarjetas y no puede guardar la novena.

## 7. Ficha de reutilización

### Contrato estable vs adaptable

**Estable** (cambiarlo rompe a un consumidor): los códigos de error, los siete eventos y su payload,
las rutas y status de la API, los scopes `payment:*` y `payment-method:*`, el vocabulario de
`FailureReason` (lo fija Keel) y el sobre de paginación.

**Adaptable sin romper a nadie**: el tope de medios por titular, el plazo del 3DS (parámetro), el
lote y la frecuencia del barrido, los tamaños de página, los clientes máquina de ejemplo (`checkout`,
`backoffice`, que el adoptante renombra), y las capacidades exigidas a la pasarela (quitar una
estrecha el diseño; añadir una es minor).

El spec versiona según `docs/methodology.md`: patch para prosa, minor para añadidos compatibles y
major para cualquier cambio de lo estable.

### Puntos de extensión típicos

- **Captura parcial**: añadir `partial-capture` y `capture.amount`.
- **Multi-aplicación**: `callerIdentity` desde el cliente máquina y la clave de negocio acotada por
  aplicación.
- **Cobro por evento** (off-session): la capa ya lo admite. Basta con una suscripción a
  `requestCharge`, con `payload-field` como idempotencia.
- **Patrones reutilizables** en otros servicios: los estados en vuelo con barrido que reclama, la
  clave natural como guarda permanente y el `cancelOrigin` para volver al estado de origen.

### Supuestos y limitaciones

- **Una sola aplicación.** Sin inquilinos: `checkout` y `backoffice` son credenciales de la misma
  aplicación y ven todos los cobros.
- **Consumidor de confianza.** El importe y el titular los pone el backend consumidor; el servicio no
  los contrasta con un pedido ni con un usuario, y no pone tope al importe.
- **Solo tarjeta, sin disputas.** Fuera: métodos asíncronos (PIX, boleto, transferencia),
  contracargos, cobros recurrentes programados, payouts y captura parcial. Las devoluciones hechas
  desde la consola de la pasarela no se reflejan.
- **Volumen moderado.** 100 cobros en duda por pasada cada 5 minutos y ≤ 10 medios por titular; para
  más volumen se ajusta el lote.
- **Límites heredados de la capa `payments` del DSL.** Retirar un medio no lo desvincula en la
  pasarela, y guardar un medio no admite 3DS (`PAYMENT_METHOD_AUTHENTICATION_REQUIRED`: el frontend
  autentica al tokenizar). Un timeout al guardar puede dejar el medio en la pasarela sin registro
  aquí; nunca se cobra. Lo mismo pasa cuando la pasarela acepta el medio sin un resumen de tarjeta
  completo.
- **Sin retención.** Un cobro es un registro contable y vive indefinidamente, y el Wallet con él. No
  hay operación para borrar o anonimizar los datos de un titular (v0.1.3: aceptado, evolución minor).
- **`PaymentCaptured` no dice si se había pedido anular** (v0.3.0: aceptado). Una captura pedida y
  una anulación que llegó tarde publican el mismo evento. El consumidor que pidió anular lo sabe por
  su propio estado, por la respuesta `200` en `captured` o por `getPayment`.
- **La pasarela que olvida un cobro se resuelve a mano** (v0.2.4: aceptado). Un cobro en
  `actionRequired`, `capturing`, `canceling` o `refunding` que la pasarela deja de conocer no cambia
  de estado ni publica nada: el barrido lo vuelve a consultar sin techo, y en `actionRequired` tampoco
  le llega el plazo del 3DS. La señal es operativa (el log o la métrica del servidor generado), no del
  contrato.

### Cómo reutilizarlo

`keel describe payment` da el resumen mecánico. Si sirve **tal cual**, se adopta con
`keel registry get payment`: llega con sus derivados al día y se va directo a `keel-<tech> build`. Si
hay que **cambiarlo**, se deriva con `keel new <nuevo> --from registry:payment`, y `/keel-design`
entrevista solo lo que cambia.

Lo esperable es **adoptarlo** cuando el caso es una aplicación con su checkout, y **derivarlo**
cuando hace falta multi-aplicación, cobro por evento o captura parcial.

## Cobertura de comportamiento

`specs/payment/validation-scenarios.md`: 33 flujos que cubren las 18 operaciones, todos los códigos
de error y todos los estados. Incluyen las carreras de idempotencia, el outbox con el canal caído y
con el relay rendido, el rescate del barrido (que no vuelve a consultar un cobro cuya marca acaba de
renovar), el reintento de un guardado fallido con la misma clave, la repetición de un guardado cuyo
medio ya se retiró, el resumen de tarjeta incompleto, la
devolución informada por más de lo que quedaba, la repetición de una devolución cuyo importe ajustó la
pasarela, la misma devolución a la vez, la anulación que llega tarde (también por el barrido), la escala del acumulado devuelto en KWD, el clúster de dos réplicas y la autorización por scope. Sin escenario, con su motivo:
los `checks` como `422`, los campos `personal` fuera de los logs y el historial (verificación
estática).
