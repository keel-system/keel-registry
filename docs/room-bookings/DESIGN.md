# room-bookings — Documento de diseño

> specs/room-bookings v0.3.1. Diseño cerrado; el porqué de las decisiones se entrevistó al cerrarlo.

## 1. Propósito y alcance

Gestiona las salas de reuniones de una oficina y sus reservas, sin solapes ni exceso de aforo, y refleja cada reserva
confirmada como evento en un calendario corporativo externo. Lo usan personas desde una aplicación web: cualquier
empleado autenticado busca salas, consulta la agenda de una sala y reserva; los gestores de la oficina
(`facility-manager`) dan de alta, corrigen y retiran salas y pueden actuar sobre cualquier reserva.

Queda fuera: varias sedes o inquilinos, reservas recurrentes, lista de espera, aprobación de reservas, avisos por
correo, publicación de eventos a otros servicios y superficie servidor-a-servidor.

## 2. Modelo de dominio

### Diagrama de dominio

```mermaid
classDiagram
  direction LR
  namespace RoomAggregate {
    class Room {
      <<raíz>>
      id: uuid · id, generado
      name: string · clave natural, único, requerido
      description: text
      location: string · requerido
      capacity: int · requerido
      kind: RoomKind · requerido
      hasProjector: boolean · requerido, default false
      hasWhiteboard: boolean · requerido, default false
      hasVideoConference: boolean · requerido, default false
      hasDisplay: boolean · requerido, default false
      hasPhone: boolean · requerido, default false
      accessible: boolean · requerido, default false
      status: RoomStatus · requerido, default active
    }
    class Booking {
      id: uuid · id, generado
      title: string · requerido
      organizerId: string · requerido, personal
      attendees: int · requerido
      startsAt: timestamp · requerido
      endsAt: timestamp · requerido
      status: BookingStatus · requerido, default pending
      heldAt: timestamp · requerido
      calendarEventId: string
      calendarRevision: int · requerido, default 0
      calendarSync: CalendarSync · requerido, default synced
    }
  }
  class RoomKind {
    <<enumeration>>
    huddle
    meeting
    boardroom
    training
  }
  class RoomStatus {
    <<enumeration>>
    active
    retired
  }
  class CalendarSync {
    <<enumeration>>
    synced
    outdated
    rejected
    abandoned
  }
  class BookingStatus {
    <<enumeration>>
    pending
    confirmed
    expired
    cancelled
  }
  Room "1" *-- "*" Booking : bookings
  note for Booking "checks: field endsAt · op gt · than startsAt | forbids calendarEventId · when field=status in=pending,expired"
```

### Ciclo de vida de Room (status)

```mermaid
stateDiagram-v2
  [*] --> active
  active --> retired : retireRoom
  retired --> [*]
```

### Ciclo de vida de Booking (status)

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> confirmed : confirmBooking
  pending --> expired : expireBooking, plazo holdMinutes minutes desde heldAt
  pending --> cancelled : cancelBooking
  confirmed --> cancelled : cancelBooking
  expired --> [*]
  cancelled --> [*]
```

- **Room** (raíz del agregado): `name` único sin distinguir mayúsculas ni acentos, `description` (texto libre, entra
  en la búsqueda), `location`, `capacity` (1–500), `kind` (`RoomKind`: huddle, meeting, boardroom, training), seis
  flags de equipamiento (`hasProjector`, `hasWhiteboard`, `hasVideoConference`, `hasDisplay`, `hasPhone`,
  `accessible`) y `status` (`active` → `retired`, terminal).
- **Booking** (hija de Room): `title`, `organizerId` (**personal**: el `sub` de quien la creó; nunca sale en logs ni en
  la agenda), `attendees`, la franja `[startsAt, endsAt)`, `status`, `heldAt` (lo estampa el alta; desde él cuenta el
  plazo) y el espejo del calendario: `calendarEventId`, `calendarRevision` (contador que escribe el servidor) y
  `calendarSync` (`synced`, `outdated`, `rejected`, `abandoned`).
- **RoomDraft**: value object de cada elemento del alta en lote (todo lo de Room salvo id y estado).
- **Agregado Room**: la sala y sus reservas cambian juntas porque el no-solape y el aforo solo se garantizan mirando
  todas las reservas vivas de la sala en la misma transacción. Booking tiene su propia máquina de estados, pero toda
  transición entra por la sala (`roomId` + `bookingId`) y la dirige la raíz.
- **Plazo**: una `pending` caduca sola a los `holdMinutes` (parámetro de despliegue) desde `heldAt`, por
  `expireBooking`. Confirmar, cambiar o anular con el plazo vencido responde `BOOKING_EXPIRED` en el instante exacto,
  aunque el cronómetro aún no haya pasado.
- Parámetros de despliegue: `holdMinutes`, `maxBookingHours`, `maxAdvanceDays`.

## 3. Invariantes y reglas clave

- Una reserva **ocupa** su sala si está `confirmed`, o `pending` dentro de plazo y con `startsAt` futuro. Una pending
  vencida o ya empezada no ocupa la sala aunque `expireBooking` no haya pasado.
- Dos reservas que ocupan la misma sala nunca solapan sus franjas (intervalos semiabiertos: una que empieza justo
  cuando otra acaba no solapa) → `SLOT_UNAVAILABLE`.
- `attendees` ≤ `capacity` de la sala al crear o cambiar la reserva → `CAPACITY_EXCEEDED`. Bajar el aforo no toca las
  reservas existentes.
- `endsAt` > `startsAt` (check de la entidad, `INVALID_TIME_SLOT`); `startsAt` futuro (`BOOKING_IN_PAST`); duración ≤
  `maxBookingHours` (`BOOKING_TOO_LONG`); antelación ≤ `maxAdvanceDays` (`BOOKING_TOO_FAR_AHEAD`).
- Una `pending` o `expired` nunca tiene `calendarEventId` (check de la entidad).
- Una sala retirada no admite reservas ni cambios (`ROOM_RETIRED`), no vuelve a `active` y su nombre sigue ocupado;
  solo se retira si ninguna reserva la ocupa sin haber terminado (`ROOM_HAS_UPCOMING_BOOKINGS`).
- Una reserva `confirmed` ya empezada no se cambia ni se anula, y una `pending` ya empezada no se confirma
  (`BOOKING_ALREADY_STARTED`).
- Solo el organizador (o un `facility-manager`) confirma, cambia, anula o lee una reserva: `NOT_BOOKING_ORGANIZER`
  (`403`).

## 4. Qué hace

Todas las operaciones son para usuarios (`audience: users`); no hay superficie servidor-a-servidor.

| Operación | Disparador | Qué hace | Políticas |
|---|---|---|---|
| `importRooms` | `POST /rooms/batch` (facility-manager) | Alta de hasta 200 salas, `207` con resultado por elemento; un nombre repetido falla solo su elemento | Lote `per-item` síncrono; `Idempotency-Key` obligatoria, 24 h, por llamante |
| `updateRoom` | `PATCH /rooms/{roomId}` (facility-manager) | Corrige datos de una sala activa | `If-Match` obligatorio (ETag de la sala) |
| `retireRoom` | `POST /rooms/{roomId}/retire` (facility-manager) | Retira la sala | Idempotente por estado |
| `getRoom` | `GET /rooms/{roomId}` | Lee una sala, también retirada; da el `ETag` | Sin caché |
| `searchRooms` | `GET /rooms` | Busca salas activas por texto (`q` sobre nombre, descripción y ubicación), `kinds` (in), aforo mínimo y flags | Paginada 20/100; `?sort=` por name, capacity, location, kind |
| `createBooking` | `POST /rooms/{roomId}/bookings` | Retiene una franja: nace `pending` | `Idempotency-Key` obligatoria, 24 h, por llamante |
| `confirmBooking` | `POST …/bookings/{bookingId}/confirm` | Confirma y crea el evento en el calendario | Idempotente por estado |
| `changeBooking` | `PATCH …/bookings/{bookingId}` | Cambia asunto, asistentes o franja; en una `confirmed`, anula el evento viejo y crea el nuevo; responde la sala con su ETag nuevo | `If-Match` obligatorio (ETag de la sala) |
| `cancelBooking` | `POST …/bookings/{bookingId}/cancel` | Anula y anula su evento; responde la reserva tras su última escritura | Idempotente por estado |
| `expireBooking` | `internal`, plazo de Booking | Caduca una pending vencida | Idempotente por estado |
| `getBooking` | `GET …/bookings/{bookingId}` | Lee una reserva (organizador o facility-manager) | Acotada por propietario, ajena → `403` |
| `listRoomBookings` | `GET /rooms/{roomId}/bookings` | Agenda de la sala en un rango ≤ 31 días, sin `organizerId` | Paginada, por `startsAt` |
| `listMyBookings` | `GET /me/bookings` | Las reservas del que llama, en todas las salas | Paginada; `?sort=` por startsAt, title |
| `syncCalendarEvents` | cada minuto + `POST /calendar-sync` (facility-manager) | Pone al día en el calendario lo `outdated`, recuperando los eventos en duda | 100 por ciclo, sin solaparse; relee cada reserva y salta la que ya no está `outdated`; idempotente por estado |

## 5. Fronteras e integraciones

- **Dependencias** (capa `dependencies`, desde 0.2.0): un solo proveedor, el **calendario corporativo externo**, sin
  `INTEGRATION.md` publicado y por tanto sin versión de contrato fijada. No se le lee ningún dato para decidir (no hay
  `needs`): se le **encarga trabajo**, con dos activaciones síncronas (`awaits: outcome`).
  - `createCalendarEvent` — la disparan `confirmBooking`, `changeBooking` y `syncCalendarEvents`, por
    `calendar.createEvent`. Si falla, **degrada**: la reserva se confirma o cambia igual y queda `outdated`, o
    `rejected` con un 4xx.
  - `cancelCalendarEvent` — la disparan `changeBooking`, `cancelBooking` y `syncCalendarEvents`, por
    `calendar.cancelEvent`. Si falla, degrada igual: la sala queda libre aunque el evento siga vivo hasta que el
    barrido lo anule.
  - Sin `compensations` ni `reconciledBy`: deshacer un evento es la otra activación, y el estado de espera
    (`outdated`) ya lo recoge el barrido cada minuto.
- **Calendario externo** (`http-clients.calendar`, OAuth2 client credentials): `createEvent` (`POST /events`) y
  `cancelEvent` (`DELETE /events/{eventId}`). Timeout 2 s, 2 intentos con 300 ms fijos en timeout/5xx/conexión,
  circuit breaker 50 % sobre 20 llamadas y 30 s abierto, `Idempotency-Key` por firma del contenido. El cuerpo lleva
  `calendarRevision`, así que la clave es única por revisión y estable en los reintentos.
  Un `404` de `cancelEvent` cuenta como anulado (`appliedOn: [404]`, desde 0.3.1): anular un evento que ya no existe
  es haberlo anulado, y la reserva sale del barrido en vez de quedar `rejected`.
  - **Protocolo del espejo**: la operación confirma su cambio (revisión + 1, `outdated`), llama al calendario fuera de
    la transacción y relee la reserva para guardar el resultado. El id del evento se guarda siempre, y `synced` solo
    si la revisión no cambió entretanto. Un 4xx deja la reserva `rejected` (sin reintento hasta que cambie); sin
    respuesta queda `outdated` y la recoge el barrido; una franja ya terminada se marca `abandoned`.
  - **Evento en duda** (desde 0.2.0): `createEvent` puede crear el evento sin que llegue la respuesta, y la reserva
    queda `outdated` sin `calendarEventId`. Se recupera repitiendo exactamente la misma petición, porque la clave por
    contenido devuelve el evento si existe. `changeBooking` la repite antes de escribir; `cancelBooking` deja la
    reserva `outdated`; el barrido la repite con `calendarRevision − 1` y anula lo que devuelve. `changeBooking` y el
    barrido guardan la anulación del evento viejo antes de crear el nuevo, y lo crean solo si la revisión no se movió
    entretanto. Se supone que el proveedor recuerda cada clave al menos 24 h.
- **Persistencia**: relacional; una transacción nunca abarca más de una sala (`per-aggregate`); bloqueo optimista en
  Room (toda escritura de una reserva sube la versión de la sala); auditoría de fechas y autor fuera del contrato; sin
  borrados; reservas conservadas sin plazo.
- **Seguridad**: OIDC; identidad del llamante = claim `sub`. Rol único `facility-manager` con `room:write`; el resto
  exige token válido. Propiedad de Booking por `organizerId`, con `facility-manager` exento. CORS para la aplicación
  web (`Authorization`, `Content-Type`, `Idempotency-Key`, `If-Match`; expone `ETag`).

## 6. Decisiones de diseño (qué / por qué)

- **Booking dentro del agregado Room.** Elegido: hija con su propio lifecycle dirigido por la raíz. Descartado: Booking
  como raíz propia. Porque el no-solape tiene que ser una garantía transaccional; el aviso del validador sobre la hija
  con lifecycle está declarado falso positivo.
- **Equipamiento como flags y `in` sobre `kind`.** Descartado: una lista de equipamiento. El DSL no filtra por campos
  lista ni admite listas dentro del elemento de un lote, y «tiene cualquiera de» no es lo que busca quien reserva:
  «tiene proyector **y** pantalla» sí.
- **Plazo de confirmación** (`holdMinutes`, parámetro) con `lateAction: BOOKING_EXPIRED`. Descartado: admitir la
  confirmación tardía. La sala se libera en el instante exacto del vencimiento, tarde lo que tarde el cronómetro.
- **Evento al confirmar, no al retener.** Las retenciones que caducan nunca tocan el calendario.
- **Idempotencia** (§3.2). `createBooking` e `importRooms`: `client-key` 24 h, por llamante y obligatoria (sin ella,
  el reintento tras un timeout choca con lo que él mismo creó). En `createBooking` el ámbito por llamante se declara
  (`partitionBy`); en el lote `importRooms` lo pone el propio mecanismo, que acota la clave por quien lanza el lote
  (desde 0.1.1). Descartado en el lote: `payload-hash`, que quitaría la cabecera obligatoria y fundiría dos lotes
  idénticos lanzados a propósito. `confirmBooking`, `cancelBooking`, `retireRoom`,
  `expireBooking` y `syncCalendarEvents`: idempotentes por estado. `updateRoom` y `changeBooking`: sin clave, los
  protege `If-Match`.
- **Sin caché** (§3.3). No hay eventos con los que invalidarla y una agenda rancia enseña libre un hueco ocupado.
- **Sin superficie M2M** (§3.4). Solo personas consumen el servicio; un consumidor futuro tendrá operación propia.
- **Calendario degradado, no fallido** (§3.6). Descartado: fallar con 503, o fallar solo al confirmar. La reserva es
  la verdad y el calendario un espejo: fallar dejaría reservas caducando por culpa de un tercero. `calendarRevision`
  y la relectura antes de guardar evitan eventos huérfanos y que un cambio A→B→A reciba el evento ya anulado; un
  rechazo 4xx no se reintenta para no bloquear el barrido. Riesgo residual aceptado: si también falla la escritura
  final tras 3 reintentos, puede quedar un evento huérfano.
- **Frontera `per-aggregate`** (§3.7). El barrido no bloquea 100 salas mientras habla con el calendario, y una reserva
  que falla no deshace las anteriores.
- **Paginación 20/100** (§3.8). Los tres listados se pintan en pantalla; la agenda va además acotada a 31 días.
- **Bloqueo optimista en Room** (§3.9). Descartado: último gana. Dos reservas simultáneas leerían «libre» a la vez y
  confirmarían dos reuniones en la misma sala.
- **Auditoría `all`/`all`** (§3.9b). Soporte responde quién anuló una reserva (organizador o gestor) sin exponerlo en
  la API.
- **If-Match con la versión de la sala** (§3.12). Descartado: Booking como raíz (ETag por reserva) o sin If-Match.
  Cualquier escritura en la misma sala invalida el ETag y da 412: aceptado porque hay pocas escrituras por sala y hora.
  `changeBooking` responde la sala; la reserva se lee con `getBooking`.
- **Retirar una sala con reservas futuras se rechaza**, en vez de anularlas en cascada con N llamadas al calendario.
- **403 en toda reserva ajena**, también en la lectura: la agenda ya enseña a cualquier empleado su existencia e id.
- **La agenda muestra `title` y oculta `organizerId`** a todos, también al gestor. El asunto se trata como dato no
  personal, como en cualquier calendario de oficina.
- **Disparador manual del barrido**: hace verificable el barrido en el pipeline y sirve para forzar la puesta al día
  tras una caída larga del proveedor.
- **201 sin `Location` en `createBooking`**: su lectura lleva dos parámetros; el cuerpo trae `roomId` e `id`.
- **El calendario como dependencia declarada** (capa `dependencies`, 0.2.0). El vínculo con el calendario vivía solo
  en la prosa de las reglas, y lo que dice la prosa no llega al código generado. Se declara como dos activaciones (se le
  pide trabajo, no se le lee nada) con `onFailure: degrade`, coherente con §3.6. Los nombres de los campos de
  `createEvent` (`externalReference`, `resourceName`, `revision`) los fija el proveedor: su origen está aceptado por
  escrito en vez de renombrarlos.
- **Sin compensación ni barrido de reconciliación** (§3.11). Descartado: `reconciledBy` con un campo
  `calendarOutdatedSince` y un umbral propio; y aceptar el evento huérfano como residual. Los encargos son síncronos,
  así que el único silencio posible es el **evento en duda**, que se recupera repitiendo la misma petición. Por eso
  `changeBooking` recupera antes de cambiar los datos, la recuperación de una anulación usa `calendarRevision − 1`
  (anular no cambia ni el asunto ni la franja) y la anulación del evento viejo se guarda antes de crear el nuevo. El
  estado de espera ya existe (`outdated`) y el barrido lo recoge cada minuto sin umbral.
- **El evento nuevo solo se crea si el viejo se anuló.** Descartado: crear igualmente y pisar el id. Si se pisara, el
  evento viejo quedaría vivo y nadie podría anularlo. Mientras la anulación falle, la reserva queda `outdated` con el
  id viejo y el barrido termina el trabajo.
- **Un 4xx al anular el evento de una cancelled se limpia a mano.** Descartado: un filtro por `calendarSync` en la
  API para localizar las `rejected`. Ese 4xx es un fallo de configuración del proveedor (recurso o credencial), y se ve
  en la monitorización de las llamadas salientes.

## 7. Ficha de reutilización

### Contrato estable vs adaptable

- **Estable**: rutas de `api`, la forma de `Room` y `Booking`, los valores de `RoomKind`, `BookingStatus` y
  `CalendarSync`, los códigos de error (`ROOM_NAME_TAKEN`, `SLOT_UNAVAILABLE`, `CAPACITY_EXCEEDED`, `BOOKING_EXPIRED`,
  `BOOKING_ALREADY_STARTED`, `NOT_BOOKING_ORGANIZER`…), el rol `facility-manager` y el permiso `room:write`, y el
  contrato del ETag (versión de la sala).
- **Adaptable sin romper a nadie**: los parámetros (`holdMinutes`, `maxBookingHours`, `maxAdvanceDays`), la
  resiliencia del calendario (timeouts, reintentos, circuit breaker), la cadencia y el tamaño del barrido, el tope
  del lote y los tamaños de página.
- Versionado según `docs/methodology.md`: un error, estado o campo nuevo en una respuesta es minor; renombrar o quitar
  cualquiera de los anteriores es major.

### Puntos de extensión típicos

- Publicar `BookingConfirmed` / `BookingCancelled` con outbox (capa `messaging`) si otro servicio necesita reaccionar.
- Reactivar una sala (`retired → active`) o liberar su nombre al retirarla.
- Retención por reserva (anonimizar `organizerId` a N meses) cuando el DSL la permita en entidades internas.
- Reservas recurrentes o lista de espera como operaciones nuevas sobre el mismo agregado.
- El patrón del espejo externo (`calendarRevision` + `calendarSync` + barrido con disparador manual) es reutilizable en
  cualquier servicio que refleje su estado en un tercero sin depender de él.

### Supuestos y limitaciones

- Una sola oficina y un solo inquilino: no hay sedes ni separación por organización.
- Todo instante va en UTC; el servicio no conoce la zona horaria de la oficina y la aplicación la convierte.
- Volumen: decenas o pocos cientos de salas y pocas escrituras por sala y hora. Por eso son aceptables el ETag por
  sala y un agregado sin tope de reservas históricas.
- El calendario es un espejo, no la fuente de verdad. El recurso de cada sala se da de alta en el proveedor fuera del
  servicio. El proveedor honra `Idempotency-Key` y recuerda cada clave al menos 24 h (supuesto del contrato, desde
  0.2.0).
- Riesgos residuales aceptados, todos con limpieza manual en el calendario:
  - un evento huérfano si falla la escritura final tras 3 reintentos;
  - si `changeBooking` no consigue recuperar un evento en duda (dos fallos seguidos del proveedor en un mismo ciclo
    del barrido), o si se renombra la sala dentro de esa ventana, el evento original queda huérfano;
  - una caída del proveedor de más de 24 h puede duplicar un evento en duda;
  - un 4xx distinto de 404 al anular el evento de una reserva anulada deja ese evento vivo.
- Fuera de alcance a propósito: reservas recurrentes, lista de espera, aprobación por un gestor, avisos por correo,
  publicación de eventos y purga de reservas antiguas (conservación sin plazo aceptada).

### Cómo reutilizarlo

`keel describe room-bookings` da el resumen mecánico previo. Si el diseño sirve **tal cual** (una oficina, calendario
externo como espejo), se **adopta** con `keel registry get room-bookings`: llega con sus derivados al día y se va
directo a `keel-<tech> build`. Si hay que cambiar algo del contrato estable (varias sedes, otro modelo de aprobación,
publicar eventos), se **deriva** con `keel new <nuevo> --from registry:room-bookings` y `/keel-design` entrevista solo
sobre lo que cambia. Lo esperado para la mayoría de oficinas es **adoptarlo** y ajustar los parámetros de despliegue.

## Cobertura de comportamiento

`specs/room-bookings/validation-scenarios.md` cubre las 14 operaciones y todos sus códigos de error con 28 flujos:
salas (`FL-ROOM-*`), reservas (`FL-BKG-*`), espejo del calendario (`FL-CAL-*`, con clúster de dos réplicas),
concurrencia (`FL-CON-*`) y seguridad con CORS (`FL-SEC-001`). FL-CAL-007, 008 y 009 cubren la recuperación del
evento en duda y que no se cree el evento nuevo mientras el viejo siga vivo. Los flujos están careados contra el diseño
(`flow-review.yaml`). Sin escenario, por declaración: el circuit breaker abierto (se verifica en el código generado).

El manual por actor está en [MANUAL.md](MANUAL.md).
