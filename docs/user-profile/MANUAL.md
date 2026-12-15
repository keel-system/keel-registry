# Manual de uso por actor de user-profile

> specs/user-profile v0.2.0. Generado con `keel describe user-profile --manual`: no se edita, se cambia el diseño y se vuelve a generar.

## Actores

| Actor | Quién es | Operaciones |
|---|---|---|
| Usuario autenticado sin rol | Tiene identidad pero ningún rol del servicio. | 7 |
| Rol profile-support | Soporte: consulta perfiles y los desactiva o reactiva. Nada irreversible. | 11 |
| Rol profile-admin | Administración: lo de soporte más el borrado definitivo y el levantamiento de lápidas. | 13 |
| Cliente máquina order-service | Resuelve a quién y dónde entregar un pedido. | 2 |
| Cliente máquina notification-service | Resuelve cómo contactar a una persona. Sin acceso a direcciones, ni pidiéndolas. | 2 |

## Usuario autenticado sin rol

Tiene identidad pero ningún rol del servicio.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [getMyProfile](#getmyprofile) | `GET /api/v1/me/profile` | Devuelve el perfil del titular del token con sus direcciones. Un usuario nuevo recibe su perfil recién aprovisionado en draft, nunca un 404. | — | — |
| [updateMyContactDetails](#updatemycontactdetails) | `PUT /api/v1/me/profile/contact-details` | Reemplaza el bloque de contacto del titular: givenName, familyName, displayName y contactPhone. El email queda fuera: es del servidor de identidad. | UserProfile: draft, complete → complete; UserProfile: draft, complete → draft | — |
| [addMyAddress](#addmyaddress) | `POST /api/v1/me/profile/addresses` | Añade una dirección al perfil del titular; si se pide isDefault, pasa a ser la predeterminada de su tipo. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [updateMyAddress](#updatemyaddress) | `PUT /api/v1/me/profile/addresses/{addressId}` | Reemplaza label, tipo y dirección postal de una dirección del titular. No toca isDefault, salvo al cambiar de tipo. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [removeMyAddress](#removemyaddress) | `DELETE /api/v1/me/profile/addresses/{addressId}` | Quita una dirección del perfil del titular. Si era la predeterminada, no se promociona otra. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [setMyDefaultAddress](#setmydefaultaddress) | `PUT /api/v1/me/profile/addresses/{addressId}/default` | Marca una dirección del titular como la predeterminada de su tipo y desmarca la anterior. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [deleteMyProfile](#deletemyprofile) | `DELETE /api/v1/me/profile` | Borra el perfil del titular con sus direcciones y deja una lápida self-service. Repetirlo devuelve el mismo éxito. | — | — |

## Rol profile-support

Soporte: consulta perfiles y los desactiva o reactiva. Nada irreversible.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [getMyProfile](#getmyprofile) | `GET /api/v1/me/profile` | Devuelve el perfil del titular del token con sus direcciones. Un usuario nuevo recibe su perfil recién aprovisionado en draft, nunca un 404. | — | — |
| [updateMyContactDetails](#updatemycontactdetails) | `PUT /api/v1/me/profile/contact-details` | Reemplaza el bloque de contacto del titular: givenName, familyName, displayName y contactPhone. El email queda fuera: es del servidor de identidad. | UserProfile: draft, complete → complete; UserProfile: draft, complete → draft | — |
| [addMyAddress](#addmyaddress) | `POST /api/v1/me/profile/addresses` | Añade una dirección al perfil del titular; si se pide isDefault, pasa a ser la predeterminada de su tipo. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [updateMyAddress](#updatemyaddress) | `PUT /api/v1/me/profile/addresses/{addressId}` | Reemplaza label, tipo y dirección postal de una dirección del titular. No toca isDefault, salvo al cambiar de tipo. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [removeMyAddress](#removemyaddress) | `DELETE /api/v1/me/profile/addresses/{addressId}` | Quita una dirección del perfil del titular. Si era la predeterminada, no se promociona otra. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [setMyDefaultAddress](#setmydefaultaddress) | `PUT /api/v1/me/profile/addresses/{addressId}/default` | Marca una dirección del titular como la predeterminada de su tipo y desmarca la anterior. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [deleteMyProfile](#deletemyprofile) | `DELETE /api/v1/me/profile` | Borra el perfil del titular con sus direcciones y deja una lápida self-service. Repetirlo devuelve el mismo éxito. | — | — |
| [listProfiles](#listprofiles) | `GET /api/v1/management/profiles` | Lista perfiles, sin direcciones, filtrables por estado y por prefijo de email o nombre visible. | — | — |
| [getProfile](#getprofile) | `GET /api/v1/management/profiles/{subject}` | Devuelve el perfil de un subject con sus direcciones. | — | — |
| [deactivateProfile](#deactivateprofile) | `POST /api/v1/management/profiles/{subject}/deactivate` | Desactiva un perfil: conserva todos sus datos y deja de admitir mutaciones por la API. | UserProfile: draft, complete → deactivated | — |
| [reactivateProfile](#reactivateprofile) | `POST /api/v1/management/profiles/{subject}/reactivate` | Reactiva un perfil desactivado; el status vuelve a draft o complete según sus datos. | UserProfile: deactivated → draft; UserProfile: deactivated → complete | — |

## Rol profile-admin

Administración: lo de soporte más el borrado definitivo y el levantamiento de lápidas.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [getMyProfile](#getmyprofile) | `GET /api/v1/me/profile` | Devuelve el perfil del titular del token con sus direcciones. Un usuario nuevo recibe su perfil recién aprovisionado en draft, nunca un 404. | — | — |
| [updateMyContactDetails](#updatemycontactdetails) | `PUT /api/v1/me/profile/contact-details` | Reemplaza el bloque de contacto del titular: givenName, familyName, displayName y contactPhone. El email queda fuera: es del servidor de identidad. | UserProfile: draft, complete → complete; UserProfile: draft, complete → draft | — |
| [addMyAddress](#addmyaddress) | `POST /api/v1/me/profile/addresses` | Añade una dirección al perfil del titular; si se pide isDefault, pasa a ser la predeterminada de su tipo. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [updateMyAddress](#updatemyaddress) | `PUT /api/v1/me/profile/addresses/{addressId}` | Reemplaza label, tipo y dirección postal de una dirección del titular. No toca isDefault, salvo al cambiar de tipo. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [removeMyAddress](#removemyaddress) | `DELETE /api/v1/me/profile/addresses/{addressId}` | Quita una dirección del perfil del titular. Si era la predeterminada, no se promociona otra. | UserProfile: draft, complete → draft; UserProfile: complete → complete | — |
| [setMyDefaultAddress](#setmydefaultaddress) | `PUT /api/v1/me/profile/addresses/{addressId}/default` | Marca una dirección del titular como la predeterminada de su tipo y desmarca la anterior. | UserProfile: draft, complete → complete; UserProfile: draft → draft | — |
| [deleteMyProfile](#deletemyprofile) | `DELETE /api/v1/me/profile` | Borra el perfil del titular con sus direcciones y deja una lápida self-service. Repetirlo devuelve el mismo éxito. | — | — |
| [listProfiles](#listprofiles) | `GET /api/v1/management/profiles` | Lista perfiles, sin direcciones, filtrables por estado y por prefijo de email o nombre visible. | — | — |
| [getProfile](#getprofile) | `GET /api/v1/management/profiles/{subject}` | Devuelve el perfil de un subject con sus direcciones. | — | — |
| [deactivateProfile](#deactivateprofile) | `POST /api/v1/management/profiles/{subject}/deactivate` | Desactiva un perfil: conserva todos sus datos y deja de admitir mutaciones por la API. | UserProfile: draft, complete → deactivated | — |
| [reactivateProfile](#reactivateprofile) | `POST /api/v1/management/profiles/{subject}/reactivate` | Reactiva un perfil desactivado; el status vuelve a draft o complete según sus datos. | UserProfile: deactivated → draft; UserProfile: deactivated → complete | — |
| [deleteProfile](#deleteprofile) | `DELETE /api/v1/management/profiles/{subject}` | Borra el perfil de un subject con sus direcciones y deja una lápida back-office. Devuelve la lápida; un reintento devuelve la original. | — | — |
| [reinstateSubject](#reinstatesubject) | `POST /api/v1/management/deleted-subjects/{subject}/reinstate` | Levanta la lápida de un subject para que pueda volver a aprovisionarse. No restaura nada ni publica evento. | — | — |

## Cliente máquina order-service

Resuelve a quién y dónde entregar un pedido.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [resolveDeliveryProfileForServices](#resolvedeliveryprofileforservices) | `GET /api/v1/services/profiles/{subject}/delivery` | Devuelve la proyección de entrega de un subject (contacto más dirección shipping predeterminada) para otros servidores. | — | — |
| [resolveDeliveryProfilesBatchForServices](#resolvedeliveryprofilesbatchforservices) | `POST /api/v1/services/profiles/delivery/batch` | Resuelve la proyección de entrega de hasta 100 subjects en una llamada. Sirve también para arrancar o reconciliar una réplica. | — | — |

## Cliente máquina notification-service

Resuelve cómo contactar a una persona. Sin acceso a direcciones, ni pidiéndolas.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [resolveContactForServices](#resolvecontactforservices) | `GET /api/v1/services/profiles/{subject}/contact` | Devuelve la proyección de contacto de un subject, sin dirección, para otros servidores. | — | — |
| [resolveContactsBatchForServices](#resolvecontactsbatchforservices) | `POST /api/v1/services/profiles/contact/batch` | Resuelve la proyección de contacto de hasta 100 subjects en una llamada. Sirve también para arrancar o reconciliar una réplica. | — | — |

## Lo que hace el servicio sin que nadie lo pida

| Operación | La dispara | Cambia de estado |
|---|---|---|
| [provisionProfileFromIdentity](#provisionprofilefromidentity) | la despacha getMyProfile; la despacha updateMyContactDetails; la despacha addMyAddress; la despacha updateMyAddress; la despacha removeMyAddress; la despacha setMyDefaultAddress | UserProfile: draft, complete → complete; UserProfile: draft → draft; UserProfile: deactivated → deactivated |

## Operaciones

### provisionProfileFromIdentity

Garantiza que el titular del token tiene perfil: lo crea en draft la primera vez y, después, solo refresca contactEmail cuando el claim email cambia. Lo ejecutan las operaciones de /me antes de su propia lógica.

- Tipo: command · no se llama por HTTP
- Cambia de estado: UserProfile: draft, complete → complete; UserProfile: draft → draft; UserProfile: deactivated → deactivated
- Regla: Se ejecuta en su propia transacción, antes de la operación que lo dispara, y confirma aunque esa operación falle después.
- Regla: Si actorIsPerson es false, falla con SUBJECT_NOT_PROVISIONABLE sin leer ni escribir nada.
- Regla: actorIsPerson es false cuando el token lo emitió el flujo client-credentials (el mismo tipo de credencial que serviceAuth): no hay usuario final detrás. Cómo lo marca el proveedor de identidad lo resuelve el generador.
- Regla: La creación del perfil y la escritura de una lápida del mismo subject se serializan: si confirma antes la lápida, el aprovisionamiento no crea el perfil y falla con PROFILE_DELETED. Perfil y lápida del mismo subject no coexisten nunca.
- Regla: Si existe una lápida (DeletedSubject) para callerSubject, falla con PROFILE_DELETED sin crear perfil.
- Regla: Si no existe perfil para callerSubject, crea uno en draft con lockVersion 0, subject = callerSubject y contactEmail, givenName, familyName y displayName tomados de los claims que traiga el token (los ausentes quedan a null), y publica ProfileProvisioned.
- Regla: Un claim que no cumple el tipo de su campo (email sin forma de correo, nombre de más de 100 caracteres) se trata como ausente; nunca hace fallar la petición.
- Regla: Si dos peticiones del mismo subject crean el perfil a la vez, la que choca con la unicidad de subject relee el perfil y devuelve el ganador; el cliente nunca ve la colisión y solo se publica un ProfileProvisioned.
- Regla: Si el perfil existe, el token trae email y es distinto del contactEmail guardado (comparación exacta), refresca contactEmail, recalcula el status y publica ProfileContactEmailRefreshed. Ocurre en cualquier estado, también en deactivated, donde el status no cambia.
- Regla: Si el token no trae email, contactEmail no se toca. Ningún otro claim refresca nada después de la creación.
- Regla: Si el refresco choca con otra escritura concurrente sobre el perfil, relee y vuelve a evaluar; si entretanto el perfil se borró, falla con PROFILE_DELETED.

| Error | HTTP | Cuándo |
|---|---|---|
| `SUBJECT_NOT_PROVISIONABLE` | 403 | El token es de un cliente máquina: no hay una persona a la que crearle perfil. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida: su perfil se borró y no se vuelve a crear. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete, deactivated. (lo pone el generador) |

### getMyProfile

Devuelve el perfil del titular del token con sus direcciones. Un usuario nuevo recibe su perfil recién aprovisionado en draft, nunca un 404.

- Tipo: query · `GET /api/v1/me/profile`
- Regla: Antes de leer ejecuta provisionProfileFromIdentity con los claims del token (por eso esta query puede escribir); sus errores se propagan tal cual: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina y 410 PROFILE_DELETED con lápida.
- Regla: Un perfil deactivated se devuelve igual, con su status.
- Regla: addresses viaja en orden de alta, de la más antigua a la más reciente.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |

### updateMyContactDetails

Reemplaza el bloque de contacto del titular: givenName, familyName, displayName y contactPhone. El email queda fuera: es del servidor de identidad.

- Tipo: command · `PUT /api/v1/me/profile/contact-details`
- Cambia de estado: UserProfile: draft, complete → complete; UserProfile: draft, complete → draft
- Regla: Antes de nada ejecuta provisionProfileFromIdentity; sus errores se propagan tal cual: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina y 410 PROFILE_DELETED con lápida.
- Regla: Es un reemplazo completo del bloque: un campo ausente o null se borra. Una petición sin cuerpo los borra todos.
- Regla: No recibe la versión leída por el cliente: entre dos dispositivos del mismo titular gana la última escritura confirmada (aceptado por el diseñador); solo dos escrituras estrictamente simultáneas chocan con CONCURRENT_MODIFICATION.
- Regla: contactEmail no se puede cambiar por aquí; si el cuerpo lo trae, se ignora.
- Regla: Si el perfil está deactivated, falla con PROFILE_DEACTIVATED.
- Regla: Si el bloque resultante es igual al guardado, no hay mutación ni evento.
- Regla: Si hay mutación, recalcula el status y publica ProfileContactDetailsChanged.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |
| `PROFILE_DEACTIVATED` | 409 | El perfil está deactivated: no admite mutaciones por la API. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### addMyAddress

Añade una dirección al perfil del titular; si se pide isDefault, pasa a ser la predeterminada de su tipo.

- Tipo: command · `POST /api/v1/me/profile/addresses`
- Cambia de estado: UserProfile: draft, complete → complete; UserProfile: draft → draft
- Precondición: Si postal.adminAreaCode tiene valor, postal.adminAreaName también.
- Precondición: Si postal.adminAreaCode tiene valor, su prefijo es igual a postal.countryCode.
- Regla: Los errores se evalúan en el orden en que están declarados: el primero que aplique es el que se responde.
- Regla: La Idempotency-Key es opcional; sin ella la operación se ejecuta sin deduplicar.
- Regla: Después de las comprobaciones de idempotencia ejecuta provisionProfileFromIdentity; sus errores se propagan tal cual y en ese punto de la precedencia: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina antes que PROFILE_DELETED.
- Regla: El límite de 20 direcciones cuenta las de ambos tipos.
- Regla: Solo se valida la forma de los códigos territoriales, nunca su existencia.
- Regla: isDefault vale false si se omite; la primera dirección de un tipo no se marca predeterminada sola.
- Regla: Si isDefault es true, desmarca la predeterminada anterior de ese tipo en la misma transacción y publica solo AddressAdded (nunca también DefaultAddressChanged: serían dos eventos con la misma versión).
- Regla: Recalcula el status y publica AddressAdded.
- Regla: La dirección añadida es siempre la última de addresses en la respuesta (orden de alta); así identifica el cliente su addressId.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_IN_PROGRESS` | 409 | Otra petición con la misma Idempotency-Key del mismo titular se está ejecutando. |
| `IDEMPOTENCY_KEY_REUSED` | 409 | La Idempotency-Key ya se usó con un cuerpo distinto. |
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |
| `PROFILE_DEACTIVATED` | 409 | El perfil está deactivated. |
| `ADDRESS_LIMIT_REACHED` | 409 | El perfil ya tiene 20 direcciones. |
| `SUBDIVISION_CODE_COUNTRY_MISMATCH` | 422 | El prefijo de postal.adminAreaCode no coincide con postal.countryCode. |
| `TERRITORY_NAME_MISSING` | 422 | postal.adminAreaCode viene sin postal.adminAreaName. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### updateMyAddress

Reemplaza label, tipo y dirección postal de una dirección del titular. No toca isDefault, salvo al cambiar de tipo.

- Tipo: command · `PUT /api/v1/me/profile/addresses/{addressId}`
- Cambia de estado: UserProfile: draft, complete → draft; UserProfile: complete → complete
- Precondición: Si postal.adminAreaCode tiene valor, postal.adminAreaName también.
- Precondición: Si postal.adminAreaCode tiene valor, su prefijo es igual a postal.countryCode.
- Regla: Antes de nada ejecuta provisionProfileFromIdentity; sus errores se propagan tal cual: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina y 410 PROFILE_DELETED con lápida.
- Regla: Los errores se evalúan en el orden en que están declarados: el primero que aplique es el que se responde.
- Regla: Es un reemplazo completo: label ausente queda a null.
- Regla: Si type cambia, la dirección pierde isDefault: era la predeterminada del tipo anterior y no pasa a serlo del nuevo sin pedirlo. Por eso cambiar una shipping predeterminada a billing puede devolver el perfil a draft.
- Regla: Si type no cambia, isDefault se conserva.
- Regla: Si el resultado es igual a lo guardado, no hay mutación ni evento.
- Regla: Si hay mutación, recalcula el status y publica AddressChanged.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |
| `PROFILE_DEACTIVATED` | 409 | El perfil está deactivated. |
| `ADDRESS_NOT_FOUND` | 404 | El perfil del titular no tiene una dirección con ese addressId. |
| `SUBDIVISION_CODE_COUNTRY_MISMATCH` | 422 | El prefijo de postal.adminAreaCode no coincide con postal.countryCode. |
| `TERRITORY_NAME_MISSING` | 422 | postal.adminAreaCode viene sin postal.adminAreaName. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### removeMyAddress

Quita una dirección del perfil del titular. Si era la predeterminada, no se promociona otra.

- Tipo: command · `DELETE /api/v1/me/profile/addresses/{addressId}`
- Cambia de estado: UserProfile: draft, complete → draft; UserProfile: complete → complete
- Regla: Antes de nada ejecuta provisionProfileFromIdentity; sus errores se propagan tal cual: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina y 410 PROFILE_DELETED con lápida.
- Regla: Si la dirección era la predeterminada de su tipo, ese tipo se queda sin predeterminada; quitar la shipping predeterminada devuelve el perfil a draft.
- Regla: Recalcula el status y publica AddressRemoved con wasDefault.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |
| `PROFILE_DEACTIVATED` | 409 | El perfil está deactivated. |
| `ADDRESS_NOT_FOUND` | 404 | El perfil del titular no tiene una dirección con ese addressId. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### setMyDefaultAddress

Marca una dirección del titular como la predeterminada de su tipo y desmarca la anterior.

- Tipo: command · `PUT /api/v1/me/profile/addresses/{addressId}/default`
- Cambia de estado: UserProfile: draft, complete → complete; UserProfile: draft → draft
- Regla: Antes de nada ejecuta provisionProfileFromIdentity; sus errores se propagan tal cual: 403 SUBJECT_NOT_PROVISIONABLE con un token de máquina y 410 PROFILE_DELETED con lápida.
- Regla: Si la dirección ya es la predeterminada de su tipo, no hay mutación ni evento.
- Regla: Si no, desmarca la predeterminada anterior de ese tipo (si la había) en la misma transacción, recalcula el status y publica DefaultAddressChanged con previousAddressId (null si no había).

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_DELETED` | 410 | El titular tiene lápida. |
| `PROFILE_DEACTIVATED` | 409 | El perfil está deactivated. |
| `ADDRESS_NOT_FOUND` | 404 | El perfil del titular no tiene una dirección con ese addressId. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### deleteMyProfile

Borra el perfil del titular con sus direcciones y deja una lápida self-service. Repetirlo devuelve el mismo éxito.

- Tipo: command · `DELETE /api/v1/me/profile`
- Regla: No ejecuta provisionProfileFromIdentity. Un token de máquina no tiene nunca perfil ni lápida, así que recibe PROFILE_NOT_FOUND.
- Regla: Si existe perfil (en cualquier estado, también deactivated): en una sola transacción borra el perfil con sus direcciones, escribe la lápida con reason self-service, deletedBy = callerSubject y deletedAt = ahora, y publica ProfileDeleted.
- Regla: Si no hay perfil pero existe lápida, responde el mismo éxito sin reescribir la lápida y sin publicar evento.
- Regla: Si dos borrados del mismo perfil chocan, el que pierde relee y responde como una repetición.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para el titular. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura que no es un borrado confirmó antes sobre el mismo perfil. |

### listProfiles

Lista perfiles, sin direcciones, filtrables por estado y por prefijo de email o nombre visible.

- Tipo: query · `GET /api/v1/management/profiles`
- Regla: Con search, un perfil casa si contactEmail O displayName empieza por search (prefijo, no subcadena), sin distinguir mayúsculas ni acentos.
- Regla: Con status y search a la vez, un perfil tiene que cumplir los dos (AND).
- Regla: Sin filtros se listan todos los perfiles; los borrados no están porque solo queda su lápida.

### getProfile

Devuelve el perfil de un subject con sus direcciones.

- Tipo: query · `GET /api/v1/management/profiles/{subject}`
- Regla: addresses viaja en orden de alta, de la más antigua a la más reciente.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida. |

### deactivateProfile

Desactiva un perfil: conserva todos sus datos y deja de admitir mutaciones por la API.

- Tipo: command · `POST /api/v1/management/profiles/{subject}/deactivate`
- Cambia de estado: UserProfile: draft, complete → deactivated
- Regla: Escribe deactivatedBy = callerSubject (el operador) y deactivatedAt = ahora, y publica ProfileDeactivated con los dos.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida. |
| `PROFILE_ALREADY_DEACTIVATED` | 409 | El perfil ya está deactivated. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en draft, complete. (lo pone el generador) |

### reactivateProfile

Reactiva un perfil desactivado; el status vuelve a draft o complete según sus datos.

- Tipo: command · `POST /api/v1/management/profiles/{subject}/reactivate`
- Cambia de estado: UserProfile: deactivated → draft; UserProfile: deactivated → complete
- Regla: El status se recalcula con la regla de completitud, deactivatedBy y deactivatedAt vuelven a null, y publica ProfileReactivated.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida. |
| `PROFILE_NOT_DEACTIVATED` | 409 | El perfil no está deactivated. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura confirmó antes sobre el mismo perfil. |
| `INVALID_STATE_TRANSITION` | 409 | La entidad no está en deactivated. (lo pone el generador) |

### deleteProfile

Borra el perfil de un subject con sus direcciones y deja una lápida back-office. Devuelve la lápida; un reintento devuelve la original.

- Tipo: command · `DELETE /api/v1/management/profiles/{subject}`
- Regla: Si existe perfil (en cualquier estado): en una sola transacción borra el perfil con sus direcciones, escribe la lápida con reason back-office, deletedBy = callerSubject (el operador) y deletedAt = ahora, publica ProfileDeleted y devuelve la lápida.
- Regla: Si no hay perfil pero existe lápida, devuelve esa lápida original tal cual (aunque fuera self-service), sin reescribirla y sin publicar evento.
- Regla: Si dos borrados del mismo perfil chocan, el que pierde relee y devuelve la lápida del ganador.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura que no es un borrado confirmó antes sobre el mismo perfil. |

### reinstateSubject

Levanta la lápida de un subject para que pueda volver a aprovisionarse. No restaura nada ni publica evento.

- Tipo: command · `POST /api/v1/management/deleted-subjects/{subject}/reinstate`
- Regla: Borra la lápida. La siguiente petición del titular a /me aprovisiona un perfil nuevo en draft, sin ningún dato del anterior.

| Error | HTTP | Cuándo |
|---|---|---|
| `SUBJECT_NOT_DELETED` | 404 | No existe lápida para ese subject. |

### resolveContactForServices

Devuelve la proyección de contacto de un subject, sin dirección, para otros servidores.

- Tipo: query · `GET /api/v1/services/profiles/{subject}/contact`
- Regla: Resuelve cualquier subject con perfil, en cualquier estado; el status viaja en la respuesta y el consumidor decide.
- Regla: No aprovisiona.
- Regla: La caché se invalida por los diez eventos porque el status viaja en la respuesta; el TTL es el respaldo, no el mecanismo de frescura.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida. |

### resolveDeliveryProfileForServices

Devuelve la proyección de entrega de un subject (contacto más dirección shipping predeterminada) para otros servidores.

- Tipo: query · `GET /api/v1/services/profiles/{subject}/delivery`
- Regla: La entregabilidad se evalúa sobre los datos, no sobre el status: un perfil es entregable si tiene contactEmail, contactPhone, displayName y una dirección shipping predeterminada. Un perfil deactivated con esos datos se resuelve, con status deactivated.
- Regla: Si no es entregable, falla con PROFILE_INCOMPLETE y el campo details del cuerpo de error enumera lo que falta con estos nombres estables y en este orden: contactEmail, contactPhone, displayName, defaultShippingAddress.
- Regla: No aprovisiona.
- Regla: La caché se invalida por los diez eventos; el TTL es el respaldo.

| Error | HTTP | Cuándo |
|---|---|---|
| `PROFILE_NOT_FOUND` | 404 | No existe perfil ni lápida para ese subject. |
| `PROFILE_DELETED` | 410 | El subject tiene lápida. |
| `PROFILE_INCOMPLETE` | 409 | El perfil no tiene contactEmail, contactPhone, displayName o dirección shipping predeterminada. |

### resolveContactsBatchForServices

Resuelve la proyección de contacto de hasta 100 subjects en una llamada. Sirve también para arrancar o reconciliar una réplica.

- Tipo: query · `POST /api/v1/services/profiles/contact/batch`
- Precondición: subjects tiene como mucho 100 elementos, contados tal como llegan (antes de deduplicar).
- Regla: Un subject con forma inválida (vacío o de más de 255 caracteres) es un error de contrato del llamante y rechaza el lote entero con 400, igual que un lote vacío.
- Regla: Los subjects repetidos se deduplican; cada subject sale una sola vez, en profiles o en unresolved.
- Regla: profiles y unresolved conservan el orden de la primera aparición de cada subject en la petición.
- Regla: Nunca falla entero por un subject: los que no tienen perfil ni lápida van a unresolved con reason not-found, y los que tienen lápida con reason deleted.
- Regla: No usa caché y no aprovisiona.

| Error | HTTP | Cuándo |
|---|---|---|
| `TOO_MANY_SUBJECTS` | 422 | La petición trae más de 100 subjects. |

### resolveDeliveryProfilesBatchForServices

Resuelve la proyección de entrega de hasta 100 subjects en una llamada. Sirve también para arrancar o reconciliar una réplica.

- Tipo: query · `POST /api/v1/services/profiles/delivery/batch`
- Precondición: subjects tiene como mucho 100 elementos, contados tal como llegan (antes de deduplicar).
- Regla: Un subject con forma inválida (vacío o de más de 255 caracteres) es un error de contrato del llamante y rechaza el lote entero con 400, igual que un lote vacío.
- Regla: Los subjects repetidos se deduplican; cada subject sale una sola vez, en profiles o en unresolved.
- Regla: profiles y unresolved conservan el orden de la primera aparición de cada subject en la petición.
- Regla: Nunca falla entero por un subject: sin perfil ni lápida → reason not-found; con lápida → deleted; con perfil no entregable (misma regla que resolveDeliveryProfileForServices) → incomplete.
- Regla: Un perfil deactivated entregable se resuelve, con status deactivated.
- Regla: No usa caché y no aprovisiona.

| Error | HTTP | Cuándo |
|---|---|---|
| `TOO_MANY_SUBJECTS` | 422 | La petición trae más de 100 subjects. |
