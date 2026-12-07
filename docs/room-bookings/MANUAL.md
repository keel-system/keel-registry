# Manual de uso por actor de room-bookings

> specs/room-bookings v0.3.1. Generado con `keel describe room-bookings --manual`: no se edita, se cambia el diseño y se vuelve a generar.

## Actores

| Actor | Quién es | Operaciones |
|---|---|---|
| Usuario autenticado sin rol | Tiene identidad pero ningún rol del servicio. | 9 |
| Rol facility-manager | Gestiona las salas de la oficina y puede actuar sobre cualquier reserva. | 13 |

## Usuario autenticado sin rol

Tiene identidad pero ningún rol del servicio.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [getRoom](#getroom) | `GET /api/v1/rooms/{roomId}` | Recupera una sala por su id, también si está retirada. | — | — |
| [searchRooms](#searchrooms) | `GET /api/v1/rooms` | Busca salas activas por texto, tipo, aforo mínimo y equipamiento. | — | — |
| [createBooking](#createbooking) | `POST /api/v1/rooms/{roomId}/bookings` | Retiene una franja de una sala para una reunión; la reserva nace pending y caduca si no se confirma a tiempo. | — | — |
| [confirmBooking](#confirmbooking) | `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/confirm` | El organizador confirma su reserva retenida; se crea su evento en el calendario externo. | Booking: pending → confirmed | solo los Booking cuyo organizerId es su identidad; el ajeno es 403 NOT_BOOKING_ORGANIZER |
| [changeBooking](#changebooking) | `PATCH /api/v1/rooms/{roomId}/bookings/{bookingId}` | El organizador cambia el asunto, los asistentes o la franja de una reserva viva. | — | solo los Booking cuyo organizerId es su identidad; el ajeno es 403 NOT_BOOKING_ORGANIZER |
| [cancelBooking](#cancelbooking) | `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/cancel` | El organizador anula una reserva viva; si tenía evento en el calendario, se anula también. | Booking: pending, confirmed → cancelled | solo los Booking cuyo organizerId es su identidad; el ajeno es 403 NOT_BOOKING_ORGANIZER |
| [getBooking](#getbooking) | `GET /api/v1/rooms/{roomId}/bookings/{bookingId}` | Recupera una reserva de una sala; solo la ve su organizador o un facility-manager. | — | solo los Booking cuyo organizerId es su identidad; el ajeno es 403 NOT_BOOKING_ORGANIZER |
| [listRoomBookings](#listroombookings) | `GET /api/v1/rooms/{roomId}/bookings` | Agenda de una sala: sus reservas que tocan un rango de tiempo, para ver los huecos libres. | — | — |
| [listMyBookings](#listmybookings) | `GET /api/v1/me/bookings` | Las reservas del organizador que llama, en todas las salas. | — | — |

## Rol facility-manager

Gestiona las salas de la oficina y puede actuar sobre cualquier reserva.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [importRooms](#importrooms) | `POST /api/v1/rooms/batch` | Da de alta varias salas de una vez y responde qué pasó con cada una. | — | — |
| [updateRoom](#updateroom) | `PATCH /api/v1/rooms/{roomId}` | Corrige los datos de una sala activa: nombre, descripción, ubicación, aforo, tipo o equipamiento. | — | — |
| [retireRoom](#retireroom) | `POST /api/v1/rooms/{roomId}/retire` | Retira una sala: deja de admitir reservas y de salir en la búsqueda. | Room: active → retired | — |
| [getRoom](#getroom) | `GET /api/v1/rooms/{roomId}` | Recupera una sala por su id, también si está retirada. | — | — |
| [searchRooms](#searchrooms) | `GET /api/v1/rooms` | Busca salas activas por texto, tipo, aforo mínimo y equipamiento. | — | — |
| [createBooking](#createbooking) | `POST /api/v1/rooms/{roomId}/bookings` | Retiene una franja de una sala para una reunión; la reserva nace pending y caduca si no se confirma a tiempo. | — | — |
| [confirmBooking](#confirmbooking) | `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/confirm` | El organizador confirma su reserva retenida; se crea su evento en el calendario externo. | Booking: pending → confirmed | — |
| [changeBooking](#changebooking) | `PATCH /api/v1/rooms/{roomId}/bookings/{bookingId}` | El organizador cambia el asunto, los asistentes o la franja de una reserva viva. | — | — |
| [cancelBooking](#cancelbooking) | `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/cancel` | El organizador anula una reserva viva; si tenía evento en el calendario, se anula también. | Booking: pending, confirmed → cancelled | — |
| [getBooking](#getbooking) | `GET /api/v1/rooms/{roomId}/bookings/{bookingId}` | Recupera una reserva de una sala; solo la ve su organizador o un facility-manager. | — | — |
| [listRoomBookings](#listroombookings) | `GET /api/v1/rooms/{roomId}/bookings` | Agenda de una sala: sus reservas que tocan un rango de tiempo, para ver los huecos libres. | — | — |
| [listMyBookings](#listmybookings) | `GET /api/v1/me/bookings` | Las reservas del organizador que llama, en todas las salas. | — | — |
| [syncCalendarEvents](#synccalendarevents) | `POST /api/v1/calendar-sync` | Pone al día en el calendario externo las reservas que quedaron con calendarSync = outdated porque el proveedor no respondió. | — | — |

## Lo que hace el servicio sin que nadie lo pida

| Operación | La dispara | Cambia de estado |
|---|---|---|
| [expireBooking](#expirebooking) | el plazo de Booking en pending | Booking: pending → expired |

## Operaciones

### importRooms

Da de alta varias salas de una vez y responde qué pasó con cada una.

- Tipo: command · `POST /api/v1/rooms/batch`
- Regla: Cada sala nace en estado active; los flags de equipamiento ausentes valen false.
- Regla: El nombre se compara ignorando mayúsculas y acentos, contra las salas existentes (también las retiradas) y contra las anteriores del mismo lote.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NAME_TAKEN` | 409 | Ya existe una sala con ese nombre (ignorando mayúsculas y acentos), o la repite un elemento anterior del lote. |
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key. |
| `IDEMPOTENCY_KEY_IN_PROGRESS` | 409 | Otra petición del mismo llamante con la misma Idempotency-Key se está ejecutando. |
| `IDEMPOTENCY_KEY_REUSED` | 409 | La Idempotency-Key ya se usó con un cuerpo distinto. |

### updateRoom

Corrige los datos de una sala activa: nombre, descripción, ubicación, aforo, tipo o equipamiento.

- Tipo: command · `PATCH /api/v1/rooms/{roomId}`
- Regla: Solo cambian los campos presentes en la petición; un campo ausente conserva su valor. description admite null para vaciarla; null en cualquier otro campo es 400 VALIDATION_ERROR.
- Regla: Una petición sin ningún campo editable responde 200 con la sala tal cual, sin escribir ni cambiar su versión.
- Regla: Bajar la capacity no toca las reservas existentes: la guarda de aforo se aplica al crear o cambiar una reserva, no retroactivamente.
- Regla: Renombrar la sala no actualiza los eventos ya creados en el calendario: conservan el nombre con el que se crearon; los siguientes llevan el nuevo.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `ROOM_RETIRED` | 409 | La sala está retirada. |
| `ROOM_NAME_TAKEN` | 409 | Otra sala ya tiene ese nombre (ignorando mayúsculas y acentos). |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de esta. |

### retireRoom

Retira una sala: deja de admitir reservas y de salir en la búsqueda.

- Tipo: command · `POST /api/v1/rooms/{roomId}/retire`
- Cambia de estado: Room: active → retired
- Precondición: Ninguna reserva de la sala la ocupa (invariante de Room) con un endsAt posterior al instante de la petición.
- Regla: Idempotente por estado: si la sala ya está retirada, devuelve 200 con la sala tal cual.
- Regla: Una sala retirada no vuelve a active, y su nombre sigue ocupado para ROOM_NAME_TAKEN.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `ROOM_HAS_UPCOMING_BOOKINGS` | 409 | Alguna reserva ocupa la sala y aún no ha terminado; hay que anularla antes. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de esta. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en active. (lo pone el generador) |

### getRoom

Recupera una sala por su id, también si está retirada.

- Tipo: query · `GET /api/v1/rooms/{roomId}`

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |

### searchRooms

Busca salas activas por texto, tipo, aforo mínimo y equipamiento.

- Tipo: query · `GET /api/v1/rooms`
- Regla: Todos los filtros presentes se combinan con Y; uno ausente no restringe. Un flag de equipamiento a true exige el equipo; a false, que no lo tenga.
- Regla: El texto se ordena por punto de código (como manda el DSL): «Ágora» sale detrás de «Zeta».

### createBooking

Retiene una franja de una sala para una reunión; la reserva nace pending y caduca si no se confirma a tiempo.

- Tipo: command · `POST /api/v1/rooms/{roomId}/bookings`
- Regla: organizerId = callerSubject, status = pending, heldAt = instante de la petición, calendarEventId = null, calendarRevision = 0, calendarSync = synced.
- Regla: El solape se comprueba contra las reservas que ocupan la sala (invariante de Room): una pending vencida o ya empezada no cuenta.
- Regla: No llama al calendario: el evento se crea al confirmar.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key. |
| `IDEMPOTENCY_KEY_IN_PROGRESS` | 409 | Otra petición del mismo llamante con la misma Idempotency-Key se está ejecutando. |
| `IDEMPOTENCY_KEY_REUSED` | 409 | La Idempotency-Key ya se usó con un cuerpo distinto. |
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `ROOM_RETIRED` | 409 | La sala está retirada. |
| `INVALID_TIME_SLOT` | 422 | endsAt no es posterior a startsAt. |
| `BOOKING_IN_PAST` | 422 | startsAt no es posterior al instante de la petición. |
| `BOOKING_TOO_LONG` | 422 | endsAt − startsAt supera maxBookingHours horas. |
| `BOOKING_TOO_FAR_AHEAD` | 422 | startsAt está más allá de maxAdvanceDays × 24 h desde el instante de la petición. |
| `CAPACITY_EXCEEDED` | 422 | attendees supera la capacity de la sala. |
| `SLOT_UNAVAILABLE` | 409 | La franja solapa con otra reserva que ocupa la sala. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de esta. |

### confirmBooking

El organizador confirma su reserva retenida; se crea su evento en el calendario externo.

- Tipo: command · `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/confirm`
- Cambia de estado: Booking: pending → confirmed
- Regla: Orden: sala y reserva existen (404) → el llamante es su organizador o facility-manager (403) → si ya está confirmed, devuelve 200 con la reserva tal cual sin volver a llamar al calendario → resto de guardas.
- Regla: Con la reserva pending, en plazo y sin empezar: la pasa a confirmed con calendarRevision + 1 y calendarSync = outdated, y después aplica el espejo del calendario con createEvent. La confirmación nunca falla por el calendario: sin respuesta queda outdated, con un 4xx rejected.
- Regla: Responde con la reserva tal como quedó tras su última escritura; si la escritura del resultado del calendario agotó sus reintentos, con la que dejó la confirmación (outdated).
- Regla: Dos confirmaciones simultáneas de la misma reserva: la que pierde recibe 409 CONCURRENT_MODIFICATION, y su reintento obtiene el 200 de la ya confirmada.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `BOOKING_NOT_FOUND` | 404 | La sala no tiene una reserva con ese bookingId. |
| `NOT_BOOKING_ORGANIZER` | 403 | La reserva existe y el llamante no es su organizador ni tiene el rol facility-manager. |
| `BOOKING_NOT_CONFIRMABLE` | 409 | La reserva está cancelled. |
| `BOOKING_EXPIRED` | 409 | La reserva está expired, o sigue pending pero su plazo de confirmación ya venció. |
| `BOOKING_ALREADY_STARTED` | 409 | La reserva está pending en plazo y su startsAt no es posterior al instante de la petición. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de la confirmación. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en pending. (lo pone el generador) |

### changeBooking

El organizador cambia el asunto, los asistentes o la franja de una reserva viva.

- Tipo: command · `PATCH /api/v1/rooms/{roomId}/bookings/{bookingId}`
- Regla: Responde con la sala (sin sus reservas) y el ETag de su versión tras la última escritura de la operación: la escritura condicional compara If-Match con la versión del agregado Room. La reserva cambiada, con su calendarSync, se lee con getBooking.
- Regla: Solo cambian los campos presentes; un campo ausente conserva su valor; null en cualquiera es 400 VALIDATION_ERROR. Una petición sin ningún campo editable responde 200 sin escribir ni cambiar la versión.
- Regla: La franja resultante (con los valores nuevos o los conservados) se revalida entera: orden, futuro, duración, antelación, aforo y solape con las demás reservas que ocupan la sala, excluida ella misma.
- Regla: El estado y heldAt no cambian: una pending sigue contando su plazo desde que se retuvo.
- Regla: Si la reserva está confirmed y cambian title, startsAt o endsAt: confirma el cambio con calendarRevision + 1 y calendarSync = outdated, y después aplica el espejo del calendario anulando el evento vigente (cancelEvent, si calendarEventId no es null) y, solo si esa anulación tuvo éxito (o el proveedor respondió 404) o no había evento que anular, creando el nuevo (createEvent). Como en syncCalendarEvents, la anulación se guarda antes de crear: en cuanto cancelEvent sale bien, se relee la reserva y se guarda calendarEventId = null (sigue outdated), y solo después, y solo si al releer calendarRevision sigue siendo la que escribió el cambio, se llama a createEvent con los datos de ese cambio; si la revisión se movió (otra operación la anuló o la cambió), no se crea el evento y la reserva queda outdated para el barrido o la siguiente operación; así, si la creación queda sin respuesta o su resultado no llega a guardarse, la reserva queda outdated sin id —el evento en duda— y lo recupera quien la toque después. Si guardar la anulación agota sus reintentos, no se crea el nuevo. Al guardar el resultado de la creación, calendarEventId pasa al nuevo. Si la anulación no salió, no se crea el nuevo y la reserva queda outdated (rejected con un 4xx) con el id del viejo, para que syncCalendarEvents termine el trabajo. Queda synced solo si las dos llamadas tuvieron éxito y la revisión no cambió. Un cambio solo de attendees no toca el calendario.
- Regla: Evento en duda: si la reserva es confirmed outdated sin calendarEventId y el cambio toca title, startsAt o endsAt, su último createEvent pudo crear el evento sin que llegara la respuesta. Pasadas todas las guardas y antes de escribir, la operación repite ese createEvent con los datos y la revisión actuales —la clave por contenido devuelve el evento si se creó, o lo crea— y el cambio guarda en calendarEventId el id que devuelva, así que el espejo lo anula como evento vigente. Esa llamada no escribe nada por sí misma (la escritura condicional sigue comparando If-Match con la versión que leyó el llamante); si no responde o da un 4xx, el cambio sigue igual sin id que anular.
- Regla: Una reserva rejected que cambia title, startsAt o endsAt vuelve a intentarse: el cambio la lleva a outdated como a cualquier otra.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `BOOKING_NOT_FOUND` | 404 | La sala no tiene una reserva con ese bookingId. |
| `NOT_BOOKING_ORGANIZER` | 403 | La reserva existe y el llamante no es su organizador ni tiene el rol facility-manager. |
| `ROOM_RETIRED` | 409 | La sala está retirada. |
| `BOOKING_EXPIRED` | 409 | La reserva está expired, o sigue pending pero su plazo de confirmación ya venció. |
| `BOOKING_NOT_CHANGEABLE` | 409 | La reserva está cancelled. |
| `BOOKING_ALREADY_STARTED` | 409 | El startsAt actual de la reserva no es posterior al instante de la petición. |
| `INVALID_TIME_SLOT` | 422 | La franja resultante tiene endsAt no posterior a startsAt. |
| `BOOKING_IN_PAST` | 422 | El startsAt resultante no es posterior al instante de la petición. |
| `BOOKING_TOO_LONG` | 422 | La franja resultante dura más de maxBookingHours horas. |
| `BOOKING_TOO_FAR_AHEAD` | 422 | El startsAt resultante está más allá de maxAdvanceDays × 24 h desde el instante de la petición. |
| `CAPACITY_EXCEEDED` | 422 | attendees resultante supera la capacity actual de la sala. |
| `SLOT_UNAVAILABLE` | 409 | La franja resultante solapa con otra reserva que ocupa la sala. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura del cambio. |

### cancelBooking

El organizador anula una reserva viva; si tenía evento en el calendario, se anula también.

- Tipo: command · `POST /api/v1/rooms/{roomId}/bookings/{bookingId}/cancel`
- Cambia de estado: Booking: pending, confirmed → cancelled
- Regla: Orden: sala y reserva existen (404) → el llamante es su organizador o facility-manager (403) → si ya está cancelled, devuelve 200 con la reserva tal cual sin volver a llamar al calendario → resto de guardas.
- Regla: Pasa la reserva a cancelled; si estaba confirmed, con calendarRevision + 1. Si calendarEventId no es null, queda outdated y después aplica el espejo del calendario con cancelEvent: con éxito (o 404 del proveedor), calendarEventId = null y synced. Si es null y la reserva no estaba outdated (una pending, o una confirmed rejected o abandoned), no hay nada que anular: queda synced y no llama al calendario. Si es null y estaba outdated, su último createEvent pudo crear el evento sin que llegara la respuesta: queda outdated sin llamar al calendario, y syncCalendarEvents lo recupera y lo anula.
- Regla: La anulación nunca falla por el calendario: la sala queda libre aunque el evento siga en el calendario hasta que syncCalendarEvents lo anule.
- Regla: Responde con la reserva tal como quedó tras su última escritura; si la escritura del resultado del calendario agotó sus reintentos, con la que dejó la anulación (outdated).

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `BOOKING_NOT_FOUND` | 404 | La sala no tiene una reserva con ese bookingId. |
| `NOT_BOOKING_ORGANIZER` | 403 | La reserva existe y el llamante no es su organizador ni tiene el rol facility-manager. |
| `BOOKING_EXPIRED` | 409 | La reserva está expired, o sigue pending pero su plazo de confirmación ya venció. |
| `BOOKING_ALREADY_STARTED` | 409 | La reserva está confirmed y su startsAt no es posterior al instante de la petición. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de la anulación. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en pending, confirmed. (lo pone el generador) |

### expireBooking

Caduca una reserva pending cuyo plazo de confirmación venció. La despacha el cronómetro del servicio, una vez por reserva.

- Tipo: command · no se llama por HTTP
- Cambia de estado: Booking: pending → expired
- Regla: Idempotente por estado: si la reserva ya no está pending (se confirmó o anuló antes de que llegara el cronómetro), no hace nada.
- Regla: Si choca con otra escritura de la sala (CONCURRENT_MODIFICATION), el cronómetro la vuelve a despachar en su siguiente pasada. Mientras, la reserva vencida no ocupa la sala ni se puede confirmar (lateAction).
- Regla: No llama al calendario: una pending nunca tiene evento.

| Error | HTTP | Cuándo |
|---|---|---|
| `BOOKING_NOT_FOUND` | 404 | La sala no tiene una reserva con ese bookingId. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó entre la lectura y la escritura de esta. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en pending. (lo pone el generador) |

### getBooking

Recupera una reserva de una sala; solo la ve su organizador o un facility-manager.

- Tipo: query · `GET /api/v1/rooms/{roomId}/bookings/{bookingId}`

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `BOOKING_NOT_FOUND` | 404 | La sala no tiene una reserva con ese bookingId. |
| `NOT_BOOKING_ORGANIZER` | 403 | La reserva existe y el llamante no es su organizador ni tiene el rol facility-manager. |

### listRoomBookings

Agenda de una sala: sus reservas que tocan un rango de tiempo, para ver los huecos libres.

- Tipo: query · `GET /api/v1/rooms/{roomId}/bookings`
- Regla: La ve cualquier empleado autenticado, también un facility-manager, y muestra reservas de todos los organizadores sin organizerId (dato personal). El title sí se muestra: es el asunto de la reunión, como en cualquier calendario de oficina.
- Regla: Devuelve las reservas de la sala cuya franja [startsAt, endsAt) corta el rango [from, to). Sin statuses devuelve todos los estados; para ver los huecos se pide statuses=pending,confirmed.
- Regla: Funciona igual para una sala retirada: sus reservas siguen consultables.

| Error | HTTP | Cuándo |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | No existe una sala con ese roomId. |
| `INVALID_TIME_RANGE` | 422 | to no es posterior a from, o to − from supera 31 × 24 h. |

### listMyBookings

Las reservas del organizador que llama, en todas las salas.

- Tipo: query · `GET /api/v1/me/bookings`
- Regla: Solo devuelve reservas cuyo organizerId es callerSubject, también para un facility-manager: es «mis reservas», no un listado de gestión. Sin statuses devuelve todos los estados.

### syncCalendarEvents

Pone al día en el calendario externo las reservas que quedaron con calendarSync = outdated porque el proveedor no respondió.

- Tipo: command · `POST /api/v1/calendar-sync`
- Regla: Corre cada minuto por reloj y, además, cuando un facility-manager lo dispara a mano (POST /calendar-sync). El disparo manual responde 204 en cuanto la ejecución arranca, sin esperar a que termine; si ya hay una en curso, responde 204 sin arrancar otra. Nunca responde 409.
- Regla: Una ejecución no se solapa con otra, tampoco entre réplicas. Toma hasta 100 reservas con calendarSync = outdated, por startsAt ascendente (desempate por id), y procesa cada una por su sala, en su propia transacción: antes de llamar al calendario la relee y la salta si ya no está outdated (otra operación la puso al día entre la toma del lote y su turno).
- Regla: Si el endsAt de la reserva no es posterior al instante del barrido, la marca abandoned sin llamar al calendario: el evento de una reunión pasada ya no sirve.
- Regla: confirmed: decide con lo que leyó antes de llamar al calendario. Si tiene calendarEventId, lo anula (cancelEvent) y guarda calendarEventId = null; después, solo si al guardar ese null la reserva sigue confirmed y en la misma calendarRevision, crea el evento. Si no tenía evento, lo crea directamente, sin guardar nada antes. En los dos casos lo crea con los datos y la revisión leídos (createEvent) y guarda su id, synced si la revisión no cambió. Si la reserva se anuló o cambió de revisión entretanto, no crea el evento y la deja para el siguiente ciclo.
- Regla: cancelled con calendarEventId: lo anula (cancelEvent; un 404 cuenta como anulado) y guarda calendarEventId = null y synced.
- Regla: cancelled sin calendarEventId (se anuló una confirmed outdated cuyo evento pudo crearse sin respuesta): primero recupera el evento repitiendo createEvent con los datos de la reserva y la revisión anterior a la anulación (calendarRevision − 1), que es la misma petición que quedó en duda —la clave por contenido devuelve el evento si se creó, o lo crea—, guarda su id y después lo anula como arriba. Si el proveedor responde 4xx a esa recuperación, no se creó ningún evento: guarda synced.
- Regla: Cada resultado se guarda releyendo la reserva, como en el espejo de las operaciones. Un 4xx del proveedor la deja rejected y el barrido ya no la toca. Sin respuesta, sigue outdated con lo ya aplicado guardado y se reintenta en el siguiente ciclo. Si la escritura choca con otra de la sala, la reserva se deja para el siguiente ciclo. Tras una parada del servicio recupera todo lo pendiente: el criterio es el estado, no un registro de ciclos.

| Error | HTTP | Cuándo |
|---|---|---|
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre la misma sala confirmó a la vez; esa reserva se deja para el siguiente ciclo. No llega nunca al llamante del disparo manual. |
