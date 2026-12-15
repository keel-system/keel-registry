# room-bookings — Escenarios de validación

> Escenarios de aceptación ejecutables (Given/When/Then) derivados de
> specs/room-bookings v0.3.2. Contrato de validación para la fase de generación.

## Convenciones de determinación

- **Rutas**: todas bajo `/api/v1`.
- **Ausencia vs nulo** (declarado en el manifiesto, `conventions.nulls: include`): un campo sin valor viaja como
  `null` (`description: null`, `calendarEventId: null`). Una colección vacía viaja como `[]`.
- **Fechas**: todo instante viaja en ISO-8601 UTC con tres decimales y `Z` (`wire-contract.md`). `D` es el día
  siguiente al de la ejecución, en UTC; `D+1`, el siguiente. Los instantes que estampa el servidor (`heldAt`) se
  verifican por forma y por rango (entre el instante anterior y el posterior a la petición), nunca por valor exacto.
  Las franjas son intervalos semiabiertos `[startsAt, endsAt)`. «31 días» y `maxAdvanceDays` se cuentan en múltiplos
  de 24 h.
- **Esperas**: cuando un escenario necesita que pase un instante (una reserva que empieza en 3 s), el arnés espera a
  que el reloj del servidor lo supere, leyendo la hora de una respuesta; nunca adelanta el reloj del servidor.
- **Parámetros** (manifiesto, valores de prueba): `holdMinutes` = 15, `maxBookingHours` = 12, `maxAdvanceDays` = 180.
- **Plazo de confirmación**: para alcanzar una reserva `pending` vencida, el `Given` la envejece con
  `ageForDeadline(Booking, <id>)` del arnés, que retrasa su `heldAt` y su temporizador más allá de `holdMinutes`. No
  se baja el parámetro ni se espera el plazo real.
- **Identificadores generados**: forma uuid, verificados por reutilización simbólica (`r1`, `b1`…), nunca por valor
  literal.
- **Mayúsculas y acentos** (declarado en el YAML): `Room.name` es único con `compare: ignore-case-accents` («Sala
  Ágora», «sala agora» y «SALA AGORA» son el mismo nombre). La búsqueda `q` casa por contenido ignorando mayúsculas y
  acentos. El orden de texto es por punto de código: `Z` antes que `a`, y `Á` detrás de `Z`.
- **Proyecciones** (derivadas del YAML; toda enumeración de este documento las respeta). La auditoría es `all`:
  `createdAt`, `updatedAt`, `createdBy` y `updatedBy` **no** viajan en ninguna respuesta.
  - `Room` (en toda salida, sin `bookings`): `{ id, name, description, location, capacity, kind, hasProjector,
    hasWhiteboard, hasVideoConference, hasDisplay, hasPhone, accessible, status }`.
  - `Booking`: `{ id, roomId, title, organizerId, attendees, startsAt, endsAt, status, heldAt, calendarEventId,
    calendarRevision, calendarSync }`. En `listRoomBookings`, la misma **sin** `organizerId`.
- **Usuarios de prueba**: `ana` y `luis` (empleados sin rol) y `gestor` (rol `facility-manager`). `organizerId` vale
  el `sub` del token de quien crea la reserva (`"ana"` en los escenarios, por convención del arnés).
- **Calendario de prueba**: el proveedor `calendar` lo sirve el proveedor de prueba de las integraciones salientes.
  Cada flujo programa su respuesta: «responde `201` con `eventId: "ev-1"`», «responde `503`», «no responde» (supera
  el timeout), «responde `422`», «responde `404`», y «crea sin responder»: registra el evento pero responde después
  del timeout, de modo que la llamada fracasa para el servicio aunque el evento exista. Una `createEvent` que repite
  una `Idempotency-Key` ya vista recibe el mismo `eventId` que la primera. Una `DELETE` sin programar responde `204`.
  **Circuitos limpios**: todo flujo que confirma alguna reserva —y por tanto habla con el calendario: FL-ROOM-020,
  FL-BKG-001, FL-BKG-031, FL-BKG-040, FL-CON-002 y todos los FL-CAL-*— corre sobre una instancia del servicio recién arrancada
  (dos en FL-CAL-010), así que los circuitos de `createEvent` y `cancelEvent` empiezan cerrados y sin fallos
  previos en su ventana. El circuito no evalúa su tasa de fallos hasta haber observado las 20 llamadas de su
  ventana (`slidingWindowSize`), y ningún flujo hace tantas: dentro de un flujo el circuito no se abre. Las afirmaciones sobre el calendario cuentan las peticiones
  **recibidas** por él (método, ruta, cuerpo y cabecera `Idempotency-Key`). Sin programar, responde `201` con un
  `eventId` distinto por petición (`ev-<n>`).
- **Cuerpo de error**: forma fija del generador —`{timestamp, status, error, code, message, details}` más
  `correlationId`—. Los escenarios fijan solo `code` y status; `message` no es contrato.
- **Errores del mecanismo** (canónicos de `framework-errors.md`): entrada fuera de cotas o con un `null` no admitido →
  `400 VALIDATION_ERROR`; sin credencial → `401 UNAUTHENTICATED`; sin rol o permiso → `403 ACCESS_DENIED`; `If-Match`
  que no coincide → `412 PRECONDITION_FAILED`; sin `If-Match` → `428 PRECONDITION_REQUIRED`. Los 409 de idempotencia y
  de concurrencia están declarados en el diseño (`IDEMPOTENCY_KEY_IN_PROGRESS`, `IDEMPOTENCY_KEY_REUSED`,
  `CONCURRENT_MODIFICATION`).
- **Idempotencia**: `createBooking` e `importRooms` exigen la cabecera `Idempotency-Key`, acotada por llamante, 24 h.
- **ETag**: versión de la sala, opaca y entre comillas. Lo dan `getRoom`, `updateRoom` y `changeBooking`; los
  escenarios lo tratan como valor opaco (se devuelve y cambia, o no cambia).
- **Paginación** (sobre canónico): `{ items, page, size, totalElements, totalPages }`, `page` base 0, `size` 20 por
  defecto, tope 100 (un `size` mayor se recorta a 100). Página vacía o fuera de rango: `items: []`,
  `totalElements: 0` y `totalPages: 0`, con el `page` y el `size` pedidos, aunque haya elementos en otras páginas.
- **Orden**: todo listado desempata por `id` ascendente tras su orden declarado. `searchRooms` por `name` ascendente;
  `listRoomBookings` y `listMyBookings` por `startsAt` ascendente.
- **Lote**: la respuesta de `importRooms` es siempre `207` con `{ summary: { total, succeeded, failed, notAttempted },
  items: [{ index, status, result, error, message }] }`, cada elemento con sus cinco claves.

## Matriz de cobertura

| Operación | Flujos |
|-----------|--------|
| importRooms | FL-ROOM-001, FL-ROOM-002, FL-SEC-001 |
| updateRoom | FL-ROOM-010, FL-SEC-001 |
| retireRoom | FL-ROOM-020, FL-SEC-001 |
| getRoom | FL-ROOM-001, FL-ROOM-010, FL-ROOM-020 |
| searchRooms | FL-ROOM-030, FL-ROOM-002, FL-ROOM-020 |
| createBooking | FL-BKG-001, FL-BKG-002, FL-BKG-010, FL-CON-001 |
| confirmBooking | FL-BKG-001, FL-BKG-020, FL-BKG-040, FL-CAL-001, FL-CON-002 |
| changeBooking | FL-BKG-030, FL-BKG-031, FL-CAL-005, FL-CAL-008, FL-CAL-009 |
| cancelBooking | FL-BKG-040, FL-BKG-020, FL-CAL-003, FL-CAL-007 |
| expireBooking | FL-BKG-020 |
| getBooking | FL-BKG-001, FL-BKG-050 |
| listRoomBookings | FL-BKG-060, FL-BKG-050, FL-ROOM-020 |
| listMyBookings | FL-BKG-070, FL-BKG-050 |
| syncCalendarEvents | FL-CAL-001, FL-CAL-002, FL-CAL-003, FL-CAL-004, FL-CAL-006, FL-CAL-007, FL-CAL-008, FL-CAL-009, FL-CAL-010, FL-SEC-001 |
| **clúster (2 réplicas)** | FL-CAL-010 |

## Salas

### FL-ROOM-001: alta de salas en lote con fallo parcial

**Given**: no existe ninguna sala. `gestor` tiene el rol `facility-manager`.

**When**: `importRooms` — `POST /api/v1/rooms/batch` como `gestor`, con `Idempotency-Key: k-import-1`
```json
{ "rooms": [
  { "name": "Sala Ágora", "location": "Planta 2", "capacity": 8, "kind": "meeting", "hasDisplay": true },
  { "name": "Zeta", "description": "Junto a recepción", "location": "Planta 1", "capacity": 4, "kind": "huddle" },
  { "name": "SALA AGORA", "location": "Planta 3", "capacity": 6, "kind": "meeting" },
  { "name": "Aula 1", "location": "Planta 0", "capacity": 0, "kind": "training" },
  { "name": "Consejo", "location": "Planta 5", "capacity": 14, "kind": "boardroom", "hasProjector": true, "hasVideoConference": true, "accessible": true }
] }
```

**Then**:
1. Status `207` (el lote es `per-item`: siempre 207).
2. `summary` es `{ total: 5, succeeded: 3, failed: 2, notAttempted: 0 }`.
3. `items[0]`: `{ index: 0, status: "succeeded", result: { roomId: r1 }, error: null, message: null }`; igual
   `items[1]` con `r2` e `items[4]` con `r3`.
4. `items[2]`: `status: "failed"`, `result: null`, `error: "ROOM_NAME_TAKEN"` (`409` de su elemento): «SALA AGORA»
   es el mismo nombre que el elemento 0, ignorando mayúsculas y acentos.
5. `items[3]`: `status: "failed"`, `error: "VALIDATION_ERROR"` (`capacity: 0` incumple `min: 1`): falla solo su
   elemento y el lote sigue.
6. `getRoom` — `GET /api/v1/rooms/r1` como `ana` responde `200` con exactamente `{ id: r1, name: "Sala Ágora",
   description: null, location: "Planta 2", capacity: 8, kind: "meeting", hasProjector: false, hasWhiteboard: false,
   hasVideoConference: false, hasDisplay: true, hasPhone: false, accessible: false, status: "active" }` y una
   cabecera `ETag`. El cuerpo no trae `bookings` ni campos de auditoría.
7. `getRoom` sobre `r3` devuelve `hasProjector: true`, `hasVideoConference: true`, `accessible: true`, y `false` en
   los demás flags.

**Casos borde**:
- Un segundo lote con `{ "name": "sala ágora", … }` (otra clave) → su elemento sale `failed` con
  `ROOM_NAME_TAKEN`: la colisión es también contra salas existentes.
- `rooms: []` → `400` del lote entero (`minItems: 1`), sin procesar nada. 201 elementos → `400` (`maxItems: 200`).
- `getRoom` sobre un id inexistente → `404 ROOM_NOT_FOUND`.

**Notas de determinación**: el orden de `items` es el de índice. Los flags ausentes en la petición valen `false`.

### FL-ROOM-002: el lote se repite sin duplicar

**Given**: no existe ninguna sala.

**When**: `importRooms` como `gestor` con `Idempotency-Key: k-imp` y el cuerpo `{ "rooms": [ { "name": "Norte",
"location": "P1", "capacity": 6, "kind": "meeting" }, { "name": "Sur", "location": "P1", "capacity": 6, "kind":
"meeting" } ] }`.

**Then**:
1. `207` con `summary: { total: 2, succeeded: 2, failed: 0, notAttempted: 0 }` y `roomId` `rn` y `rs`.

**When**: el mismo `gestor` repite la petición idéntica con la misma `Idempotency-Key: k-imp`.

**Then**:
2. `207` con el **mismo** cuerpo (mismos `roomId` `rn` y `rs`, ambos `succeeded`): no `ROOM_NAME_TAKEN`.
3. `searchRooms` devuelve exactamente dos salas, `Norte` y `Sur`.

**When**: el mismo `gestor` manda otro cuerpo (solo `Norte`) con la misma `Idempotency-Key: k-imp`.

**Then**:
4. `409 IDEMPOTENCY_KEY_REUSED`, y siguen existiendo exactamente dos salas.

**When**: `importRooms` sin cabecera `Idempotency-Key`.

**Then**:
5. `400 IDEMPOTENCY_KEY_REQUIRED`, y no se crea nada.

**When**: dos peticiones idénticas con `{ "rooms": [ { "name": "Este", "location": "P2", "capacity": 4, "kind":
"huddle" } ] }` y la misma `Idempotency-Key: k-race`, lanzadas **a la vez**.

**Then**:
6. O las dos responden `207` con el mismo `roomId`, o una responde `207` y la otra `409
   IDEMPOTENCY_KEY_IN_PROGRESS`.
7. `searchRooms` con `q: "Este"` devuelve **exactamente una** sala, sea quien sea el ganador.

### FL-ROOM-010: edición de una sala con If-Match

**Given**: `gestor` da de alta con `importRooms` las salas `r1` (`name: "Norte"`, `capacity: 8`) y `r2`
(`name: "Sur"`). `gestor` lee `r1` con `getRoom` y recibe el `ETag` `e0`, que guarda.

**When**: `updateRoom` — `PATCH /api/v1/rooms/r1` como `gestor`, `If-Match: e0`, cuerpo `{ "capacity": 10,
"hasWhiteboard": true }`.

**Then**:
1. `200` con la sala completa (proyección `Room`): `capacity: 10`, `hasWhiteboard: true`, el resto como estaba.
2. Cabecera `ETag` `e1`, distinta de `e0`.

**When**: `updateRoom` encadenada con `If-Match: e1` y `{ "description": "Con vistas" }`.

**Then**:
3. `200` con `description: "Con vistas"` y `capacity: 10`; `ETag` `e2` distinto de `e1`.

**When**: `gestor` vuelve a llamar a `updateRoom` con su `ETag` ya viejo (`e0`) y `{ "capacity": 4 }`.

**Then**:
4. `412 PRECONDITION_FAILED`.
5. `getRoom` sobre `r1` devuelve `capacity: 10` y `description: "Con vistas"`: la escritura vieja no se aplicó.

**When**: `updateRoom` sobre `r1` sin cabecera `If-Match`.

**Then**:
6. `428 PRECONDITION_REQUIRED`, sin cambios.

**When**: `updateRoom` con `If-Match: e2` y `{}`.

**Then**:
7. `200` con la sala tal cual, y la cabecera `ETag` es `e2`: una petición sin campos no escribe ni cambia la versión.

**Orden de evaluación** (tras `401` → `403` → `428` → `400` del mecanismo):
1. La sala existe → `ROOM_NOT_FOUND` (`404`).
2. `If-Match` coincide → `412 PRECONDITION_FAILED`.
3. La sala está activa → `ROOM_RETIRED` (`409`) (lo provoca FL-ROOM-020).
4. El nombre no lo tiene otra sala → `ROOM_NAME_TAKEN` (`409`).
5. La escritura no choca con otra concurrente → `CONCURRENT_MODIFICATION` (`409`).

**Casos borde**:
- `{ "name": "sur" }` con el `ETag` vigente → `409 ROOM_NAME_TAKEN` («Sur» ignorando mayúsculas), sin cambios.
- `{ "name": null }` → `400 VALIDATION_ERROR`. `{ "description": null }` → `200` con `description: null`.
- `updateRoom` sobre un id inexistente con `If-Match: "1"` → `404 ROOM_NOT_FOUND` (el 404 precede al 412).
- Dos `updateRoom` sobre `r1` lanzadas **a la vez** con el mismo `ETag` vigente y capacidades `11` y `12` → una
  responde `200` y la otra `412 PRECONDITION_FAILED` o `409 CONCURRENT_MODIFICATION`; `getRoom` devuelve la
  capacidad de la que respondió `200`.

### FL-ROOM-020: retirada de una sala

**Given**: `gestor` da de alta `r1` (`name: "Norte"`, `capacity: 8`). `ana` crea en `r1` la reserva `b1` (`D`
10:00–11:00) y la confirma (calendario `201` con `eventId: "ev-1"`).

**When**: `retireRoom` — `POST /api/v1/rooms/r1/retire` como `gestor`.

**Then**:
1. `409 ROOM_HAS_UPCOMING_BOOKINGS`; `getRoom` sigue devolviendo `status: "active"`.

**When**: `ana` anula `b1` con `cancelBooking` y `gestor` repite `retireRoom`.

**Then**:
2. `200` con la sala completa y `status: "retired"`.
3. `searchRooms` sin filtros como `ana` no devuelve `r1`.
4. `getRoom` sobre `r1` devuelve `200` con `status: "retired"`.
5. `listRoomBookings` sobre `r1` con `from: D 00:00`, `to: D+1 00:00` devuelve `b1` (`status: "cancelled"`): las
   reservas de una sala retirada siguen consultables.

**When**: `gestor` repite `retireRoom` sobre `r1`.

**Then**:
6. `200` con la sala tal cual (`status: "retired"`): idempotente por estado.

**When**: `ana` llama a `createBooking` en `r1` (`D+1` 10:00–11:00, `attendees: 2`).

**Then**:
7. `409 ROOM_RETIRED`.

**When**: `gestor` llama a `updateRoom` sobre `r1` con su `ETag` vigente y `{ "capacity": 9 }`.

**Then**:
8. `409 ROOM_RETIRED`, sin cambios.

**Orden de evaluación**:
1. La sala existe → `ROOM_NOT_FOUND` (`404`).
2. Si ya está retirada → `200` tal cual.
3. Ninguna reserva la ocupa sin haber terminado → `ROOM_HAS_UPCOMING_BOOKINGS` (`409`).
4. Sin escritura concurrente → `CONCURRENT_MODIFICATION` (`409`).

**Casos borde**:
- `retireRoom` sobre un id inexistente → `404 ROOM_NOT_FOUND`.
- Una sala cuya única reserva es `pending` con el plazo vencido (`ageForDeadline`) se retira con `200`: la reserva
  vencida no ocupa la sala.

### FL-ROOM-030: búsqueda de salas

**Given**: `gestor` da de alta, en este orden: `Zeta` (`huddle`, 4, `Planta 1`, sin flags), `Sala Ágora`
(`meeting`, 8, `Planta 2`, `hasDisplay`), `Consejo` (`boardroom`, 14, `Planta 5`, `hasProjector`,
`hasVideoConference`), `Aula` (`training`, 30, `Planta 0`, `description: "Aula grande con proyector"`,
`hasProjector`) y `Vieja` (`meeting`, 8, `Planta 2`), que después retira.

**When**: `searchRooms` — `GET /api/v1/rooms` como `ana`, sin filtros.

**Then**:
1. `200` con `totalElements: 4`, `totalPages: 1`, `page: 0`, `size: 20`.
2. `items` por `name` ascendente en punto de código: exactamente `["Aula", "Consejo", "Sala Ágora", "Zeta"]` (la
   `S` precede a la `Z`; `Vieja` no sale porque está retirada).
3. Cada elemento con la proyección `Room` completa.

**When**: `searchRooms` con `q=PROYECTOR`.

**Then**:
4. Exactamente `["Aula"]`: casa con `description` ignorando mayúsculas.

**When**: `searchRooms` con `q=agora`.

**Then**:
5. Exactamente `["Sala Ágora"]`: ignora acentos.

**When**: `searchRooms` con `kinds=meeting&kinds=boardroom`.

**Then**:
6. Exactamente `["Consejo", "Sala Ágora"]`.

**When**: `searchRooms` con `minCapacity=8&hasProjector=true`.

**Then**:
7. Exactamente `["Aula", "Consejo"]`.

**When**: `searchRooms` con `hasProjector=false&minCapacity=5`.

**Then**:
8. Exactamente `["Sala Ágora"]`.

**When**: `searchRooms` con `?sort=capacity`, y después con `?sort=location,desc`.

**Then**:
9. Con `?sort=capacity`: exactamente `["Zeta", "Sala Ágora", "Consejo", "Aula"]` (4, 8, 14, 30) — el orden inverso
   al de `name` del paso 2.
9b. Con `?sort=location,desc`: exactamente `["Consejo", "Sala Ágora", "Zeta", "Aula"]` (`Planta 5`, `Planta 2`,
   `Planta 1`, `Planta 0`).

**When**: `searchRooms` con `size=2`, y después con `size=2&page=1`, y con `size=2&page=5`.

**Then**:
10. Página 0: `["Aula", "Consejo"]`, `totalElements: 4`, `totalPages: 2`.
11. Página 1: `["Sala Ágora", "Zeta"]`.
12. Página 5: `items: []`, `totalElements: 0`, `totalPages: 0`, `page: 5`, `size: 2`.

**Casos borde**:
- `size=1000` → `size: 100` en el sobre.
- `?sort=organizer,asc` o `?sort=name,up` → `400 VALIDATION_ERROR`.
- `kinds=` vacío → `400` (una lista vacía no filtra «ninguno»).
- Sin token → `401 UNAUTHENTICATED`.

**Notas de determinación**: ninguna sala empata en `name`; con `sort=capacity` el empate (`Sala Ágora` y `Vieja`,
8) no aparece porque `Vieja` está retirada.

## Reservas

### FL-BKG-001: reservar, confirmar y leer

**Given**: `gestor` da de alta `r1` (`name: "Norte"`, `capacity: 8`, `kind: "meeting"`). El calendario de prueba
responde a `createEvent` con `201` y `eventId: "ev-1"`.

**When**: `createBooking` — `POST /api/v1/rooms/r1/bookings` como `ana`, `Idempotency-Key: kb-1`
```json
{ "title": "Revisión trimestral", "attendees": 6, "startsAt": "D 10:00:00.000Z", "endsAt": "D 11:30:00.000Z" }
```

**Then**:
1. `201`, sin cabecera `Location` (la lectura de la reserva lleva dos parámetros; aceptado en el diseño).
2. El cuerpo es exactamente `{ id: b1, roomId: r1, title: "Revisión trimestral", organizerId: "ana", attendees: 6,
   startsAt: "D 10:00:00.000Z", endsAt: "D 11:30:00.000Z", status: "pending", heldAt: <instante de la petición>,
   calendarEventId: null, calendarRevision: 0, calendarSync: "synced" }`.
3. El calendario no ha recibido ninguna petición.

**When**: `confirmBooking` — `POST /api/v1/rooms/r1/bookings/b1/confirm` como `ana`, sin cuerpo.

**Then**:
4. `200` con la reserva: `status: "confirmed"`, `calendarEventId: "ev-1"`, `calendarRevision: 1`,
   `calendarSync: "synced"`, `heldAt` igual al de la creación; el resto como en 2.
5. El calendario ha recibido **al menos una** petición `POST /events` para `b1`, todas con el cuerpo `{
   externalReference: b1, revision: 1, resourceId: r1, resourceName: "Norte", title: "Revisión trimestral",
   startsAt: "D 10:00:00.000Z", endsAt: "D 11:30:00.000Z" }` y la misma cabecera `Idempotency-Key` (el barrido por
   reloj puede repetirla mientras la reserva está `outdated`).
6. `getBooking` — `GET /api/v1/rooms/r1/bookings/b1` como `ana` devuelve `200` con el mismo cuerpo que 4.

**When**: `ana` repite `confirmBooking` sobre `b1`.

**Then**:
7. `200` con el mismo cuerpo que 4.
8. El calendario no ha recibido ninguna petición nueva desde 6.

**Orden de evaluación de `confirmBooking`**:
1. La sala existe → `ROOM_NOT_FOUND` (`404`).
2. La reserva existe en esa sala → `BOOKING_NOT_FOUND` (`404`).
3. El llamante es su organizador o `facility-manager` → `NOT_BOOKING_ORGANIZER` (`403`).
4. Si ya está `confirmed` → `200` tal cual, sin llamar al calendario.
5. No está `cancelled` → `BOOKING_NOT_CONFIRMABLE` (`409`).
6. No está `expired` ni con el plazo vencido → `BOOKING_EXPIRED` (`409`).
7. Su `startsAt` es futuro → `BOOKING_ALREADY_STARTED` (`409`).
8. Sin escritura concurrente → `CONCURRENT_MODIFICATION` (`409`).

**Casos borde**:
- `confirmBooking` sobre `r1/bookings/<uuid inexistente>` → `404 BOOKING_NOT_FOUND`; sobre una sala inexistente →
  `404 ROOM_NOT_FOUND`.
- `getBooking` sobre una reserva inexistente → `404 BOOKING_NOT_FOUND`; sobre una sala inexistente → `404
  ROOM_NOT_FOUND`.

### FL-BKG-002: reservar se repite sin duplicar

**Given**: `gestor` da de alta `r1` (`capacity: 8`).

**When**: `createBooking` en `r1` como `ana`, `Idempotency-Key: kb-dup`, `{ "title": "Daily", "attendees": 3,
"startsAt": "D 09:00:00.000Z", "endsAt": "D 09:30:00.000Z" }`.

**Then**:
1. `201` con la reserva `b1` (`status: "pending"`).

**When**: `ana` repite la petición idéntica con la misma `Idempotency-Key: kb-dup`.

**Then**:
2. `201` con el **mismo** cuerpo (mismo `id` `b1`, mismo `heldAt`), sin cabecera `Location`, igual que la original.
3. `listMyBookings` como `ana` devuelve exactamente una reserva.

**When**: `ana` repite el mismo cuerpo con otra `Idempotency-Key: kb-dup-2`.

**Then**:
4. `409 SLOT_UNAVAILABLE`: es otra intención, y su franja solapa con `b1`.

**When**: `ana` manda `{ … "title": "Otra cosa" … }` con la misma `Idempotency-Key: kb-dup`.

**Then**:
5. `409 IDEMPOTENCY_KEY_REUSED`.

**When**: `createBooking` sin cabecera `Idempotency-Key`.

**Then**:
6. `400 IDEMPOTENCY_KEY_REQUIRED`, sin crear nada.

**When**: `luis` lanza **a la vez** dos `createBooking` idénticas en `r1` (`D` 12:00–13:00) con la misma
`Idempotency-Key: kb-race`.

**Then**:
7. O las dos responden `201` con el mismo `id`, o una responde `201` y la otra `409 IDEMPOTENCY_KEY_IN_PROGRESS`.
8. `listMyBookings` como `luis` devuelve **exactamente una** reserva.

**Casos borde**:
- `luis` usa la clave `kb-dup` (la de `ana`) con `{ "title": "Sync", "attendees": 2, "startsAt":
  "D 14:00:00.000Z", "endsAt": "D 15:00:00.000Z" }` → `201` con una reserva nueva: la clave se acota por llamante.

### FL-BKG-010: guardas al reservar

**Given**: `gestor` da de alta `r1` (`capacity: 8`). `ana` crea en `r1` la reserva `b1` (`D` 10:00–11:00).

**When / Then** (cada una como `luis`, con una `Idempotency-Key` nueva; solo 1 y la segunda parte de 6 crean reserva):
1. `{ "startsAt": "D 11:00:00.000Z", "endsAt": "D 12:00:00.000Z", "attendees": 8, … }` → `201`: empieza justo
   cuando `b1` acaba (intervalos semiabiertos) y `attendees` igual a la capacidad cabe.
2. `{ "startsAt": "D 10:30:00.000Z", "endsAt": "D 10:45:00.000Z", … }` → `409 SLOT_UNAVAILABLE`.
3. `attendees: 9` en una franja libre → `422 CAPACITY_EXCEEDED`.
4. `startsAt: "D 14:00"`, `endsAt: "D 14:00"` → `422 INVALID_TIME_SLOT`.
5. `startsAt` una hora antes de la ejecución, `endsAt` una hora después → `422 BOOKING_IN_PAST`.
6. `startsAt: "D+1 08:00"`, `endsAt: "D+1 20:00:00.001Z"` (12 h y 1 ms) → `422 BOOKING_TOO_LONG`; `D+1 08:00`–
   `D+1 20:00` (exactamente 12 h, franja libre) → `201`.
7. `startsAt` a 181 × 24 h de la ejecución (franja de 1 h) → `422 BOOKING_TOO_FAR_AHEAD`.
8. En una sala inexistente → `404 ROOM_NOT_FOUND`.
9. `listRoomBookings` sobre `r1` (`from: D 00:00`, `to: D+2 00:00`) devuelve exactamente `b1`, la reserva de 1 y la
   de 6, en ese orden: ningún rechazo dejó nada.

**Orden de evaluación** (tras `401` y `400 VALIDATION_ERROR` de forma):
1. Hay `Idempotency-Key` → `IDEMPOTENCY_KEY_REQUIRED` (`400`).
2. La sala existe → `ROOM_NOT_FOUND` (`404`).
3. La sala está activa → `ROOM_RETIRED` (`409`) (FL-ROOM-020).
4. `endsAt` > `startsAt` → `INVALID_TIME_SLOT` (`422`).
5. `startsAt` futuro → `BOOKING_IN_PAST` (`422`).
6. Duración ≤ `maxBookingHours` → `BOOKING_TOO_LONG` (`422`).
7. Antelación ≤ `maxAdvanceDays` → `BOOKING_TOO_FAR_AHEAD` (`422`).
8. `attendees` ≤ `capacity` → `CAPACITY_EXCEEDED` (`422`).
9. Sin solape con reservas que ocupan la sala → `SLOT_UNAVAILABLE` (`409`).
10. Sin escritura concurrente → `CONCURRENT_MODIFICATION` (`409`) (FL-CON-001).

**Casos borde** (precedencia):
- Sala inexistente **y** `endsAt` < `startsAt` → `404 ROOM_NOT_FOUND`.
- `endsAt` < `startsAt` **y** `startsAt` en el pasado → `422 INVALID_TIME_SLOT`.
- `attendees: 9` **y** franja que solapa con `b1` → `422 CAPACITY_EXCEEDED`.
- `attendees: 0` → `400 VALIDATION_ERROR`; `title` de 121 caracteres → `400`.

### FL-BKG-020: la reserva no confirmada caduca

**Given**: `gestor` da de alta `r1` (`capacity: 8`). `ana` crea `b1` en `r1` (`D` 10:00–11:00) y `b2` (`D`
15:00–16:00). El `Given` envejece el plazo de `b1` con `ageForDeadline(Booking, b1)`.

**When**: `ana` llama a `confirmBooking` sobre `b1` inmediatamente.

**Then**:
1. `409 BOOKING_EXPIRED` (el plazo venció: lo rechaza la guarda de plazo vencido o el estado `expired`, según haya
   pasado ya el cronómetro; el `code` es el mismo).

**When**: `luis` crea en `r1` una reserva en la misma franja que `b1` (`D` 10:00–11:00).

**Then**:
2. `201`: la reserva vencida ya no ocupa la sala aunque la caducidad no haya pasado.

**When**: el arnés espera a que la caducidad se ejecute —requisito de este contrato: una reserva `pending` vencida
pasa a `expired` en ≤ 60 s desde su vencimiento; la espera es de hasta 70 s— y `ana` lee `b1` con `getBooking`.

**Then**:
3. `200` con `status: "expired"`, `calendarEventId: null`, `calendarRevision: 0`, `calendarSync: "synced"`; `heldAt`
   anterior al devuelto al crearla (lo retrasó `ageForDeadline`) y el resto de campos como al crearla.
4. `cancelBooking` sobre `b1` → `409 BOOKING_EXPIRED`. `changeBooking` sobre `b1` con el `ETag` vigente de `r1` y
   `{ "attendees": 2 }` → `409 BOOKING_EXPIRED`. `confirmBooking` → `409 BOOKING_EXPIRED`.
5. El calendario no ha recibido ninguna petición en este flujo.
6. `b2` sigue `pending`: la caducidad es de cada reserva.

**Notas de determinación**: `expireBooking` no tiene puerta HTTP; se observa por su efecto (`status: "expired"`). Su
repetición no tiene efecto: el estado `expired` es terminal.

### FL-BKG-030: cambio de una reserva con If-Match

**Given**: `gestor` da de alta `r1` (`name: "Norte"`, `capacity: 8`). `ana` crea `b1` en `r1` (`D` 10:00–11:00,
`attendees: 4`, `title: "Plan"`). `ana` y `luis` leen `r1` con `getRoom` y reciben el `ETag` `e0`.

**When**: `changeBooking` — `PATCH /api/v1/rooms/r1/bookings/b1` como `ana`, `If-Match: e0`, `{ "attendees": 6 }`.

**Then**:
1. `200` con la **sala** `r1` en la proyección `Room` (no la reserva) y cabecera `ETag` `e1` distinta de `e0`.
2. `getBooking` sobre `b1` devuelve `attendees: 6`, `status: "pending"`, el mismo `heldAt`, `calendarRevision: 0`,
   `calendarSync: "synced"`.
3. El calendario no ha recibido ninguna petición (una `pending` no tiene evento).

**When**: `changeBooking` encadenada con `If-Match: e1` y `{ "startsAt": "D 12:00:00.000Z", "endsAt":
"D 13:00:00.000Z" }`.

**Then**:
4. `200` con `ETag` `e2` distinto de `e1`; `getBooking` devuelve la franja nueva.

**When**: `luis` crea en `r1` una reserva (`D` 10:00–11:00).

**Then**:
5. `201`: la franja que dejó `b1` está libre.

**When**: `ana` llama a `changeBooking` sobre `b1` con `If-Match: e0` (su lectura vieja) y `{ "title": "Viejo" }`.

**Then**:
6. `412 PRECONDITION_FAILED`.
7. `getBooking` sobre `b1` conserva `title: "Plan"`.

**When**: `changeBooking` sin `If-Match`.

**Then**:
8. `428 PRECONDITION_REQUIRED`.

**When**: `ana` lee `r1` (`ETag` `e3`) y llama a `changeBooking` con `If-Match: e3` y `{ "startsAt":
"D 10:30:00.000Z", "endsAt": "D 11:30:00.000Z" }` (solapa con la de `luis`).

**Then**:
9. `409 SLOT_UNAVAILABLE`; `getBooking` sigue en `D` 12:00–13:00.

**Orden de evaluación** (tras `401` → `403` → `428` → `400` del mecanismo):
1. La sala existe → `ROOM_NOT_FOUND` (`404`); la reserva existe → `BOOKING_NOT_FOUND` (`404`).
2. El llamante es su organizador o `facility-manager` → `NOT_BOOKING_ORGANIZER` (`403`): quien no puede actuar sobre
   el recurso recibe su 403 antes que el 412.
3. `If-Match` coincide → `412 PRECONDITION_FAILED`.
4. La sala está activa → `ROOM_RETIRED` (`409`).
5. No está `expired` ni vencida → `BOOKING_EXPIRED` (`409`) (FL-BKG-020).
6. No está `cancelled` → `BOOKING_NOT_CHANGEABLE` (`409`).
7. Su `startsAt` actual es futuro → `BOOKING_ALREADY_STARTED` (`409`).
8. Franja resultante: `INVALID_TIME_SLOT`, `BOOKING_IN_PAST`, `BOOKING_TOO_LONG`, `BOOKING_TOO_FAR_AHEAD`,
   `CAPACITY_EXCEEDED` (`422`), `SLOT_UNAVAILABLE` (`409`), en ese orden.
9. Sin escritura concurrente → `CONCURRENT_MODIFICATION` (`409`).

**Ramas condicionales**:
- Solo cambian los campos presentes; los ausentes se conservan y la franja se revalida entera con los valores
  resultantes.
- `{}` con el `ETag` vigente → `200` con la sala y el **mismo** `ETag`: no escribe.

**Casos borde** (con el `ETag` vigente de `r1` en cada uno):
- `{ "title": null }` → `400 VALIDATION_ERROR`.
- `{ "attendees": 9 }` → `422 CAPACITY_EXCEEDED`.
- `{ "endsAt": "D 11:00:00.000Z" }` sobre `b1` en `D` 12:00 → `422 INVALID_TIME_SLOT`.
- `{ "endsAt": "D+1 01:00:00.000Z" }` (13 h) → `422 BOOKING_TOO_LONG`.
- `{ "startsAt": <181 × 24 h>, "endsAt": <+1 h> }` → `422 BOOKING_TOO_FAR_AHEAD`.
- `{ "startsAt": <hace 1 h> }` → `422 BOOKING_IN_PAST`.
- `luis` cambia `b1` → `403 NOT_BOOKING_ORGANIZER`, también con un `If-Match` viejo (el 403 precede al 412). `gestor` cambia `b1` con `{ "attendees": 5 }` → `200`
  (exento).
- `ana` anula `b1` y después la cambia → `409 BOOKING_NOT_CHANGEABLE`.
- Reserva inexistente en `r1` → `404 BOOKING_NOT_FOUND`; sala inexistente → `404 ROOM_NOT_FOUND`.

### FL-BKG-031: cambiar una reserva ya empezada o de una sala retirada

**Given**: `gestor` da de alta `r1`. `ana` crea en `r1` la reserva `b1` con `startsAt` 3 s después de la ejecución y
`endsAt` 5 s después, y la confirma (calendario `201`, `ev-1`). El arnés espera a que el reloj del servidor supere
el `startsAt` de `b1`.

**When**: `ana` llama a `changeBooking` sobre `b1` con el `ETag` vigente de `r1` y `{ "attendees": 2 }`.

**Then**:
1. `409 BOOKING_ALREADY_STARTED`.
2. `cancelBooking` sobre `b1` → `409 BOOKING_ALREADY_STARTED`; `getBooking` sigue `confirmed`.

**When**: el arnés espera a que pase el `endsAt` de `b1`; `gestor` retira `r1` (`200`) y `ana` llama a
`changeBooking` sobre `b1` con el `ETag` vigente.

**Then**:
3. `409 ROOM_RETIRED`: la sala retirada precede a la reserva ya empezada.

### FL-BKG-040: anular una reserva

**Given**: `gestor` da de alta `r1` (`name: "Norte"`). `ana` crea `b1` (`D` 10:00–11:00) y la confirma (calendario
`201`, `ev-1`); crea `b2` (`D` 12:00–13:00) y la deja `pending`.

**When**: `cancelBooking` — `POST /api/v1/rooms/r1/bookings/b1/cancel` como `ana`.

**Then**:
1. `200` con la reserva: `status: "cancelled"`, `calendarEventId: null`, `calendarRevision: 2`,
   `calendarSync: "synced"`.
2. El calendario ha recibido al menos una petición `DELETE /events/ev-1`, todas con la misma `Idempotency-Key`.
3. `listRoomBookings` sobre `r1` con `statuses=pending&statuses=confirmed` (`D`) ya no devuelve `b1`.

**When**: `ana` repite `cancelBooking` sobre `b1`.

**Then**:
4. `200` con el mismo cuerpo que 1, y el calendario no ha recibido ninguna petición nueva desde 2.

**When**: `ana` anula `b2` (`pending`).

**Then**:
5. `200` con `status: "cancelled"`, `calendarEventId: null`, `calendarRevision: 0`, `calendarSync: "synced"`, y el
   calendario no recibe ninguna petición nueva.
6. `confirmBooking` sobre `b2` → `409 BOOKING_NOT_CONFIRMABLE`.

**Orden de evaluación**:
1. La sala existe → `ROOM_NOT_FOUND` (`404`); la reserva existe → `BOOKING_NOT_FOUND` (`404`).
2. El llamante es su organizador o `facility-manager` → `NOT_BOOKING_ORGANIZER` (`403`).
3. Si ya está `cancelled` → `200` tal cual.
4. No está `expired` ni vencida → `BOOKING_EXPIRED` (`409`) (FL-BKG-020).
5. Si está `confirmed`, su `startsAt` es futuro → `BOOKING_ALREADY_STARTED` (`409`) (FL-BKG-031).
6. Sin escritura concurrente → `CONCURRENT_MODIFICATION` (`409`).

**Casos borde**:
- `luis` anula una reserva de `ana` → `403 NOT_BOOKING_ORGANIZER`; `gestor` la anula → `200`.
- `luis` anula una reserva de `ana` **ya anulada** → `403 NOT_BOOKING_ORGANIZER`: la propiedad precede a la
  repetición por estado.
- Reserva inexistente → `404 BOOKING_NOT_FOUND`; sala inexistente → `404 ROOM_NOT_FOUND`.

### FL-BKG-050: propiedad y lecturas de reservas ajenas

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` en `r1` (`D` 10:00–11:00, `title: "Entrevista"`). `luis` crea
`b2` en `r1` (`D` 12:00–13:00).

**When**: `luis` llama a `getBooking` sobre `b1`.

**Then**:
1. `403 NOT_BOOKING_ORGANIZER`: la reserva ajena no se lee (su existencia no es secreta: la agenda la muestra).

**When**: `gestor` llama a `getBooking` sobre `b1`.

**Then**:
2. `200` con la reserva completa, incluido `organizerId: "ana"`.

**When**: `luis` llama a `listRoomBookings` sobre `r1` (`from: D 00:00`, `to: D+1 00:00`).

**Then**:
3. `200` con `b1` y `b2`, en ese orden, y **ningún** elemento trae la clave `organizerId`; `b1` trae
   `title: "Entrevista"`.

**When**: `gestor` llama a `listRoomBookings` igual.

**Then**:
4. Tampoco trae `organizerId`.

**When**: `luis` y `gestor` llaman a `listMyBookings`.

**Then**:
5. `luis` recibe exactamente `[b2]`; `gestor`, `items: []` y `totalElements: 0`: «mis reservas» no es un listado de
   gestión.

**When**: `luis` confirma `b1`.

**Then**:
6. `403 NOT_BOOKING_ORGANIZER`, y `b1` sigue `pending`.

### FL-BKG-060: agenda de una sala

**Given**: `gestor` da de alta `r1` y `r2`. `ana` crea en `r1`: `b1` (`D` 09:00–10:00), `b2` (`D` 10:00–11:00), `b3`
(`D+1` 09:00–10:00); anula `b2`. `luis` crea en `r2` `b4` (`D` 09:00–10:00).

**When**: `listRoomBookings` — `GET /api/v1/rooms/r1/bookings?from=D 00:00&to=D+1 00:00` como `luis`.

**Then**:
1. `200` con `items` exactamente `[b1, b2]` en ese orden (`startsAt` ascendente), `b2` con `status: "cancelled"`:
   sin `statuses` salen todos los estados. `totalElements: 2`. `b3` (otro día) y `b4` (otra sala) no salen.

**When**: igual con `statuses=pending&statuses=confirmed`.

**Then**:
2. Exactamente `[b1]`.

**When**: con `from=D 09:30`, `to=D 10:00`.

**Then**:
3. Exactamente `[b1]`: `b1` corta el rango; `b2` empieza justo en `to` y no lo corta.

**When**: con `size=1`, y con `size=1&page=1`, y con `size=1&page=9`.

**Then**:
4. Página 0: `[b1]`, `totalElements: 2`, `totalPages: 2`.
5. Página 1: `[b2]`.
6. Página 9: `items: []`, `totalElements: 0`, `totalPages: 0`, `page: 9`, `size: 1`.

**Casos borde**:
- `to` igual a `from` → `422 INVALID_TIME_RANGE`; `to` = `from` + 31 × 24 h + 1 ms → `422 INVALID_TIME_RANGE`;
  exactamente 31 × 24 h → `200`.
- Sala inexistente → `404 ROOM_NOT_FOUND`. Sin `from` → `400`.
- `sort=startsAt,desc` → `400`: la agenda no ofrece `?sort=`.
- `size=500` → `size: 100`.

### FL-BKG-070: mis reservas

**Given**: `gestor` da de alta `r1` y `r2`. `ana` crea `b1` en `r2` (`D+1` 09:00–10:00, `title: "Zoom"`), `b2` en
`r1` (`D` 09:00–10:00, `title: "Arranque"`) y `b3` en `r1` (`D` 15:00–16:00, `title: "Cierre"`); anula `b3`. `luis`
crea `b4` en `r1` (`D` 11:00–12:00).

**When**: `listMyBookings` — `GET /api/v1/me/bookings` como `ana`.

**Then**:
1. `200` con `items` exactamente `[b2, b3, b1]` (`startsAt` ascendente, de todas las salas), cada uno con la
   proyección `Booking` completa (incluido `organizerId: "ana"`). `b4` no sale.

**When**: con `?sort=title,desc`.

**Then**:
2. `[b1, b3, b2]` (`Zoom`, `Cierre`, `Arranque`) — distinto del orden por `startsAt` del paso 1.

**When**: con `statuses=pending`.

**Then**:
3. `[b2, b1]`.

**When**: con `from=D 12:00`.

**Then**:
4. `[b3, b1]`.

**When**: con `size=2` y con `page=3`.

**Then**:
5. Con `size=2`: `[b2, b3]` con `totalPages: 2`.
6. Con `page=3`: `items: []`, `totalElements: 0`, `totalPages: 0`.

**Casos borde**:
- `?sort=organizerId,asc` → `400 VALIDATION_ERROR` (no es ordenable). Sin token → `401 UNAUTHENTICATED`.

## Espejo del calendario

### FL-CAL-001: el calendario no responde al confirmar

**Given**: `gestor` da de alta `r1` (`name: "Norte"`). `ana` crea `b1` (`D` 10:00–11:00). El calendario de prueba
responde `503` a `createEvent`.

**When**: `ana` confirma `b1`.

**Then**:
1. `200` con `status: "confirmed"`, `calendarEventId: null`, `calendarRevision: 1`, `calendarSync: "outdated"`: la
   confirmación no falla por el calendario.
2. Toda petición `createEvent` para `b1` que reciba el calendario (el intento, su reintento y las del barrido por
   reloj) lleva el mismo cuerpo (`revision: 1`) y la misma `Idempotency-Key`.
3. `listRoomBookings` muestra `b1` `confirmed`: la sala está ocupada.

**When**: el calendario pasa a responder `201` con `eventId: "ev-9"` y `gestor` dispara el barrido —
`syncCalendarEvents` por `POST /api/v1/calendar-sync`.

**Then**:
4. `204`.
5. En ≤ 70 s (cubre un ciclo del barrido por reloj, por si el disparo manual coincidió con uno en curso),
   `getBooking` sobre `b1` devuelve `calendarEventId: "ev-9"`, `calendarSync: "synced"`,
   `calendarRevision: 1`.
6. El calendario ha respondido `201` a exactamente una petición `createEvent` para `b1`, con `revision: 1` y la misma
   `Idempotency-Key` que las anteriores (los intentos respondidos con `503` no cuentan).
7. Un segundo disparo del barrido no envía ninguna petición más al calendario.

### FL-CAL-002: el calendario rechaza el evento

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` (`D` 10:00–11:00). El calendario responde `422` a `createEvent`.

**When**: `ana` confirma `b1`.

**Then**:
1. `200` con `status: "confirmed"`, `calendarEventId: null`, `calendarRevision: 1`, `calendarSync: "rejected"`.
2. Toda petición `createEvent` para `b1` que haya recibido el calendario lleva `revision: 1` y la misma
   `Idempotency-Key`, y recibió `422`: el 4xx no se reintenta (como mucho, una más del barrido por reloj si coincidió
   con la confirmación).

**When**: `gestor` dispara el barrido.

**Then**:
3. `204`, y tras 10 s el calendario no ha recibido ninguna petición más; `b1` sigue `rejected`.

**When**: el calendario pasa a responder `201` con `eventId: "ev-2"`, y `ana` cambia el `title` de `b1` con
`changeBooking` (`If-Match` vigente de `r1`).

**Then**:
4. `200`; `getBooking` devuelve `calendarRevision: 2`, `calendarEventId: "ev-2"`, `calendarSync: "synced"`.
5. El calendario ha recibido al menos una petición `createEvent` con `revision: 2`, todas con la misma
   `Idempotency-Key`, y ninguna `DELETE` (no había evento).

### FL-CAL-003: anular con el calendario caído

**Given**: `gestor` da de alta `r1`. `ana` crea y confirma `b1` (`D` 10:00–11:00; calendario `201`, `ev-1`). El
calendario pasa a no responder (supera el timeout) a `cancelEvent`.

**When**: `ana` anula `b1`.

**Then**:
1. `200` con `status: "cancelled"`, `calendarEventId: "ev-1"`, `calendarRevision: 2`, `calendarSync: "outdated"`.
2. `luis` crea en `r1` una reserva en `D` 10:00–11:00 → `201`: la sala ya está libre.

**When**: el calendario pasa a responder `404` a `DELETE /events/ev-1` y `gestor` dispara el barrido.

**Then**:
3. En ≤ 70 s `b1` queda `calendarSync: "synced"`, `calendarEventId: null`: el 404 cuenta como anulado.
4. Ninguna petición `createEvent` para `b1` desde la anulación.

### FL-CAL-004: un cambio pendiente que ya no sirve se abandona

**Given**: `gestor` da de alta `r1`. El calendario responde `503` a todo. `ana` crea en `r1` `b1` con `startsAt` 3 s
después de la ejecución y `endsAt` 4 s después, y la confirma (`calendarSync: "outdated"`). El arnés espera a que el
reloj del servidor supere el `endsAt` de `b1` en 5 s —ningún intento en vuelo del barrido por reloj sobrevive a
ese margen (2 intentos de 2 s con 300 ms entre ellos)— y vacía el registro de peticiones del calendario.

**When**: `gestor` dispara el barrido.

**Then**:
1. `204`, y en ≤ 10 s `getBooking` sobre `b1` devuelve `calendarSync: "abandoned"`, `status: "confirmed"`,
   `calendarEventId: null`.
2. El calendario no ha recibido ninguna petición.

### FL-CAL-005: la clave del evento cambia con cada revisión

**Given**: `gestor` da de alta `r1`. El calendario responde a `createEvent` con `201` y `eventId: "ev-<revision>"`,
tomando la `revision` del cuerpo (una petición repetida recibe el mismo id), y `204` a todo `DELETE`. `ana` crea `b1`
(`D` 10:00–11:00, `title: "A"`) y la confirma: `200` con `calendarEventId: "ev-1"` y `calendarSync: "synced"`.

**When**: `ana` cambia `title` a `"B"` (`If-Match` vigente) y después otra vez a `"A"`.

**Then**:
1. Las dos respuestas son `200`.
2. El calendario ha recibido al menos un `DELETE /events/ev-1`, al menos una `createEvent` con `title: "B"` y
   `revision: 2`, al menos un `DELETE /events/ev-2` y al menos una `createEvent` con `title: "A"` y `revision: 3`
   (el barrido por reloj puede repetir alguna); aparte de la `createEvent` de la confirmación (`revision: 1`), no
   aparece ninguna otra revisión.
3. Todas las `createEvent` de una misma revisión llevan la misma `Idempotency-Key`, y las de las revisiones 1, 2 y 3
   son distintas entre sí: volver a `"A"` no reutiliza la del evento ya anulado.
4. `getBooking` devuelve `calendarEventId: "ev-3"`, `calendarRevision: 3`, `calendarSync: "synced"`.

**When**: `ana` cambia solo `attendees`.

**Then**:
5. `200`; `getBooking` devuelve `calendarRevision: 3`, `calendarEventId: "ev-3"` y `calendarSync: "synced"`, y el
   calendario no recibe ninguna petición con `revision` mayor que 3.

### FL-CAL-006: la reserva cambia mientras su evento está en vuelo

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` (`D` 10:00–11:00). El calendario responde a `createEvent` con
`201` y `eventId: "ev-1"` **tras 1,5 s**.

**When**: `ana` confirma `b1` y, mientras esa petición espera al calendario, `ana` anula `b1`.

**Then**:
1. La anulación responde `200` con `status: "cancelled"`.
2. La confirmación responde `200` con la reserva tal como quedó tras su última escritura: `status: "cancelled"`,
   `calendarEventId: "ev-1"`, `calendarRevision: 2`, `calendarSync: "outdated"`.
3. Tras disparar el barrido, en ≤ 70 s (cubre un ciclo del barrido por reloj en curso) `getBooking` devuelve `status: "cancelled"`, `calendarEventId: null`,
   `calendarSync: "synced"`.
4. El calendario ha recibido exactamente una petición `DELETE /events/ev-1`: el evento creado en vuelo no queda
   huérfano.

### FL-CAL-007: el evento en duda se recupera al anular

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` (`D` 10:00–11:00). El calendario **crea sin responder** a
`createEvent` (asigna `eventId: "ev-1"` a la clave de `b1` con `revision: 1`) y no responde a `DELETE`. `ana` confirma
`b1`: `200` con `calendarEventId: null`, `calendarRevision: 1`, `calendarSync: "outdated"`. El arnés anota la
`Idempotency-Key` de la `createEvent` de la confirmación y después vacía el registro de peticiones del calendario.

**When**: `ana` anula `b1`.

**Then**:
1. `200` con `status: "cancelled"`, `calendarEventId: null`, `calendarRevision: 2`, `calendarSync: "outdated"`: el
   evento pudo crearse, así que la reserva no se da por reflejada.
2. El calendario no ha recibido ninguna `DELETE` para `b1`: no había id que anular.
3. `luis` crea en `r1` una reserva en `D` 10:00–11:00 → `201`: la sala está libre.

**When**: el calendario pasa a responder en plazo (`201` a `createEvent`, con el mismo `eventId` para una clave ya
vista, y `204` a `DELETE`) y `gestor` dispara el barrido.

**Then**:
4. En ≤ 70 s `getBooking` sobre `b1` devuelve `status: "cancelled"`, `calendarEventId: null`, `calendarRevision: 2`,
   `calendarSync: "synced"`.
5. El calendario ha recibido al menos una `createEvent` para `b1` con `revision: 1` y la **misma** `Idempotency-Key`
   que la anotada de la confirmación, ninguna con `revision: 2`, y exactamente una `DELETE /events/ev-1` respondida con
   `204`: el evento en duda no queda huérfano.

**Casos borde**:
- Mismo `Given`, pero al disparar el barrido el calendario responde `422` a la `createEvent` de recuperación: `b1`
  queda `calendarSync: "synced"`, `calendarEventId: null`, y el calendario no recibe ninguna `DELETE` (un 4xx dice
  que no se creó ningún evento).
- Una reserva `confirmed` `rejected` (sin evento) que se anula queda `synced` sin ninguna petición al calendario.

### FL-CAL-008: el evento en duda se recupera al cambiar

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` (`D` 10:00–11:00, `title: "A"`). El calendario **crea sin
responder** a `createEvent`, con `eventId: "ev-<revision>"`. `ana` confirma `b1`: `200` con `calendarEventId: null`,
`calendarRevision: 1`, `calendarSync: "outdated"`. Después el calendario pasa a responder en plazo (`201` con
`eventId: "ev-<revision>"`, el mismo para una clave ya vista; `204` a `DELETE`).

**When**: `ana` cambia `title` a `"B"` (`If-Match` vigente de `r1`).

**Then**:
1. `200` con la sala y un `ETag` nuevo.
2. En ≤ 70 s `getBooking` devuelve `title: "B"`, `calendarRevision: 2`, `calendarEventId: "ev-2"`,
   `calendarSync: "synced"`.
3. El calendario ha recibido al menos una `DELETE /events/ev-1` y al menos una `createEvent` con `title: "B"` y
   `revision: 2`; toda `createEvent` con `revision: 1` lleva `title: "A"` y la misma `Idempotency-Key` que la de la
   confirmación. Se acepta que la recuperación la haga el cambio o un barrido por reloj que llegue antes: el
   resultado observable es el mismo.

**Casos borde**:
- La recuperación no escribe por sí misma: un `If-Match` viejo sigue respondiendo `412 PRECONDITION_FAILED`, y en ese
  caso el calendario no recibe ninguna `DELETE`.

### FL-CAL-009: el cambio no crea el evento nuevo mientras el viejo siga vivo

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` (`D` 10:00–11:00, `title: "A"`) y la confirma (calendario `201`,
`ev-1`; `synced`). El calendario pasa a no responder a `DELETE` y sigue respondiendo `201` a `createEvent`. Se vacía
el registro de peticiones.

**When**: `ana` cambia `title` a `"B"` (`If-Match` vigente).

**Then**:
1. `200`; `getBooking` devuelve `calendarRevision: 2`, `calendarEventId: "ev-1"`, `calendarSync: "outdated"`.
2. El calendario ha recibido `DELETE /events/ev-1` y **ninguna** `createEvent`, tampoco del barrido por reloj
   mientras la anulación siga fallando.

**When**: el calendario pasa a responder `204` a `DELETE` y `201` con `eventId: "ev-2"` a `createEvent`; `gestor`
dispara el barrido.

**Then**:
3. En ≤ 70 s `getBooking` devuelve `calendarEventId: "ev-2"`, `calendarRevision: 2`, `calendarSync: "synced"`.
4. Respondidas con éxito: exactamente una `DELETE /events/ev-1` y una `createEvent` con `title: "B"` y `revision: 2`.

**Casos borde**:
- Si la `DELETE` recibe `422`, `b1` queda `calendarSync: "rejected"` con `calendarEventId: "ev-1"` y sin ninguna
  `createEvent`.

### FL-CAL-010: dos réplicas barren a la vez

**Given**: dos instancias del servicio vivas. `gestor` da de alta `r1`. El calendario responde `503` a todo; `ana`
crea y confirma `b1`, `b2` y `b3` (`D` 09:00–10:00, 11:00–12:00 y 13:00–14:00; las tres `outdated`) y crea `b4` (`D` 15:00–16:00) sin
confirmarla: `pending` y `synced` (control). Se vacía el registro del calendario y, **después**, el calendario pasa a
responder `201`.

**When**: `syncCalendarEvents` se dispara **a la vez** en las dos réplicas (`POST /api/v1/calendar-sync` a cada una).

**Then**:
1. Las dos responden `204`.
2. En ≤ 75 s (cubre un ciclo del barrido por reloj), `b1`, `b2` y `b3` están `synced` con un `calendarEventId` cada
   una.
3. El calendario ha respondido `201` a **exactamente una** petición `createEvent` **recibida** por cada una de `b1`,
   `b2` y `b3` (`externalReference` distinto), y no ha recibido **ninguna** para `b4`, la ejecute una réplica, la otra
   o el barrido por reloj (las respondidas con `503` antes del cambio no cuentan).

## Concurrencia

### FL-CON-001: dos reservas compiten por la misma franja

**Given**: `gestor` da de alta `r1` (`capacity: 8`).

**When**: `ana` y `luis` lanzan **a la vez** `createBooking` en `r1` para `D` 10:00–11:00 (claves distintas).

**Then**:
1. Una responde `201`; la otra `409 SLOT_UNAVAILABLE` o `409 CONCURRENT_MODIFICATION`.
2. `listRoomBookings` sobre `r1` (`D`) devuelve **exactamente una** reserva, la del `201`.

### FL-CON-002: dos confirmaciones simultáneas

**Given**: `gestor` da de alta `r1`. `ana` crea `b1`.

**When**: `ana` lanza **a la vez** dos `confirmBooking` sobre `b1`.

**Then**:
1. Una responde `200` con `status: "confirmed"`; la otra responde `200` con `status: "confirmed"` y
   `calendarRevision: 1` —su `calendarEventId` y su `calendarSync` pueden ser los de antes de guardar el resultado
   del calendario (`null`, `"outdated"`)— o `409 CONCURRENT_MODIFICATION`.
2. Si fue `409`, su reintento responde `200` con la reserva `confirmed`.
3. El calendario ha recibido peticiones `createEvent` para `b1` solo con `revision: 1` y una sola `Idempotency-Key`,
   y `getBooking` devuelve `calendarRevision: 1`.

## Seguridad

### FL-SEC-001: acceso por operación y navegador

**Given**: `gestor` da de alta `r1`. `ana` crea `b1` en `r1`.

**When / Then** (sin credencial):
1. Cada operación con endpoint —`importRooms`, `updateRoom`, `retireRoom`, `getRoom`, `searchRooms`,
   `createBooking`, `confirmBooking`, `changeBooking`, `cancelBooking`, `getBooking`, `listRoomBookings`,
   `listMyBookings`, `syncCalendarEvents`— responde `401 UNAUTHENTICATED`.

**When / Then** (como `ana`, sin el rol `facility-manager`):
2. `importRooms`, `updateRoom` (con `If-Match` vigente), `retireRoom` y `syncCalendarEvents` responden `403
   ACCESS_DENIED`, sin efecto (`getRoom` sobre `r1` sigue igual y `active`).

**When**: un preflight `OPTIONS /api/v1/rooms/r1/bookings/b1` sin credencial, desde un origen web admitido, pidiendo
el método `PATCH` y las cabeceras `Authorization, Content-Type, If-Match`.

**Then**:
3. Se acepta el método y las tres cabeceras, con un tiempo de cacheo del preflight de 3600 s, y sin credenciales
   (`allowCredentials: false`).

**When**: `getRoom` sobre `r1` como `ana`, cross-origin desde ese origen.

**Then**:
4. `200`, y la respuesta expone al navegador la cabecera `ETag` (`exposedHeaders`), legible por el cliente web.
5. Un preflight que pide `Idempotency-Key` para `POST /api/v1/rooms/r1/bookings` también se acepta.

## Lo que no tiene escenario

- **El circuit breaker abierto** (`circuitBreaker` de `calendar`): alcanzarlo exige 20 llamadas con ≥ 50 % de fallos y
  observar que la siguiente degrada **sin** llamar; el umbral es política de la llamada y se verifica de forma
  estática en el cliente generado. Lo observable —que la operación degrada a `outdated`— ya lo cubren FL-CAL-001 y
  FL-CAL-003.
- **El barrido por reloj**: `syncCalendarEvents` corre cada minuto; los escenarios usan su disparador manual, que
  ejecuta el mismo barrido.
