# Manual de uso por actor de catalog

> specs/catalog v0.2.0. Generado con `keel describe catalog --manual`: no se edita, se cambia el diseño y se vuelve a generar.

## Actores

| Actor | Quién es | Operaciones |
|---|---|---|
| Anónimo | Llama sin identidad. | 4 |
| Rol catalog-admin | Gestiona el catálogo completo: productos, retiradas, marcas y categorías. | 26 |
| Rol catalog-editor | Mantiene las fichas de producto y sus imágenes, y las publica o despublica; no retira productos ni toca marcas ni categorías. | 17 |
| Cliente máquina orders | Servidor de pedidos: resuelve los productos de un pedido, también los ya retirados. | 6 |
| Cliente máquina cart | Servidor de carrito: resuelve los productos de un carrito para pintarlo y validarlo. | 6 |

## Anónimo

Llama sin identidad.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [searchPublishedProducts](#searchpublishedproducts) | `GET /api/v1/products` | Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio. | — | — |
| [getPublishedProduct](#getpublishedproduct) | `GET /api/v1/products/{id}` | Recupera la ficha pública de un producto publicado. | — | — |
| [listPublicBrands](#listpublicbrands) | `GET /api/v1/brands` | Lista las marcas activas, para ofrecerlas como filtro en la tienda. | — | — |
| [listPublicCategories](#listpubliccategories) | `GET /api/v1/categories` | Lista las categorías activas, para ofrecerlas como filtro en la tienda. | — | — |

## Rol catalog-admin

Gestiona el catálogo completo: productos, retiradas, marcas y categorías.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [createBrand](#createbrand) | `POST /api/v1/admin/brands` | Da de alta una marca, activa desde el primer momento. | — | — |
| [updateBrand](#updatebrand) | `PATCH /api/v1/admin/brands/{id}` | Modifica el nombre o la descripción de una marca. | — | — |
| [deactivateBrand](#deactivatebrand) | `POST /api/v1/admin/brands/{id}/deactivate` | Desactiva una marca: deja de admitir productos nuevos y de ofrecerse como filtro al público. | — | — |
| [reactivateBrand](#reactivatebrand) | `POST /api/v1/admin/brands/{id}/reactivate` | Vuelve a activar una marca desactivada. | — | — |
| [getBrand](#getbrand) | `GET /api/v1/admin/brands/{id}` | Recupera una marca por su id para la gestión, activa o no. | — | — |
| [listBrands](#listbrands) | `GET /api/v1/admin/brands` | Lista las marcas para la gestión, activas e inactivas. | — | — |
| [createCategory](#createcategory) | `POST /api/v1/admin/categories` | Da de alta una categoría, activa desde el primer momento. | — | — |
| [updateCategory](#updatecategory) | `PATCH /api/v1/admin/categories/{id}` | Modifica el nombre o la descripción de una categoría. | — | — |
| [deactivateCategory](#deactivatecategory) | `POST /api/v1/admin/categories/{id}/deactivate` | Desactiva una categoría: deja de admitir productos nuevos y de ofrecerse como filtro al público. | — | — |
| [reactivateCategory](#reactivatecategory) | `POST /api/v1/admin/categories/{id}/reactivate` | Vuelve a activar una categoría desactivada. | — | — |
| [getCategory](#getcategory) | `GET /api/v1/admin/categories/{id}` | Recupera una categoría por su id para la gestión, activa o no. | — | — |
| [listCategories](#listcategories) | `GET /api/v1/admin/categories` | Lista las categorías para la gestión, activas e inactivas. | — | — |
| [createProduct](#createproduct) | `POST /api/v1/admin/products` | Da de alta un producto en estado draft, sin imágenes todavía. | — | — |
| [updateProduct](#updateproduct) | `PATCH /api/v1/admin/products/{id}` | Modifica los datos comerciales de un producto: nombre, descripción, precio, marca, categoría y, si nunca se publicó, su sku. | — | — |
| [publishProduct](#publishproduct) | `POST /api/v1/admin/products/{id}/publish` | Publica un producto en borrador: pasa a active y aparece en la tienda. | Product: draft → active | — |
| [unpublishProduct](#unpublishproduct) | `POST /api/v1/admin/products/{id}/unpublish` | Saca un producto de la tienda devolviéndolo a borrador para corregirlo. | Product: active → draft | — |
| [retireProduct](#retireproduct) | `POST /api/v1/admin/products/{id}/retire` | Retira definitivamente un producto del catálogo. Es un estado terminal: no vuelve. | Product: draft, active → retired | — |
| [getProduct](#getproduct) | `GET /api/v1/admin/products/{id}` | Recupera un producto por su id para la gestión, en cualquier estado. | — | — |
| [searchProducts](#searchproducts) | `GET /api/v1/admin/products` | Lista los productos para la gestión, en cualquier estado, con los filtros de la tienda más el filtro por estado. | — | — |
| [addProductImage](#addproductimage) | `POST /api/v1/admin/products/{productId}/images` | Sube una imagen y la añade a la ficha de un producto. | — | — |
| [updateProductImage](#updateproductimage) | `PATCH /api/v1/admin/products/{productId}/images/{imageId}` | Cambia el texto alternativo, la posición o la condición de principal de una imagen. | — | — |
| [removeProductImage](#removeproductimage) | `DELETE /api/v1/admin/products/{productId}/images/{imageId}` | Quita una imagen de la ficha de un producto. | — | — |
| [searchPublishedProducts](#searchpublishedproducts) | `GET /api/v1/products` | Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio. | — | — |
| [getPublishedProduct](#getpublishedproduct) | `GET /api/v1/products/{id}` | Recupera la ficha pública de un producto publicado. | — | — |
| [listPublicBrands](#listpublicbrands) | `GET /api/v1/brands` | Lista las marcas activas, para ofrecerlas como filtro en la tienda. | — | — |
| [listPublicCategories](#listpubliccategories) | `GET /api/v1/categories` | Lista las categorías activas, para ofrecerlas como filtro en la tienda. | — | — |

## Rol catalog-editor

Mantiene las fichas de producto y sus imágenes, y las publica o despublica; no retira productos ni toca marcas ni categorías.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [getBrand](#getbrand) | `GET /api/v1/admin/brands/{id}` | Recupera una marca por su id para la gestión, activa o no. | — | — |
| [listBrands](#listbrands) | `GET /api/v1/admin/brands` | Lista las marcas para la gestión, activas e inactivas. | — | — |
| [getCategory](#getcategory) | `GET /api/v1/admin/categories/{id}` | Recupera una categoría por su id para la gestión, activa o no. | — | — |
| [listCategories](#listcategories) | `GET /api/v1/admin/categories` | Lista las categorías para la gestión, activas e inactivas. | — | — |
| [createProduct](#createproduct) | `POST /api/v1/admin/products` | Da de alta un producto en estado draft, sin imágenes todavía. | — | — |
| [updateProduct](#updateproduct) | `PATCH /api/v1/admin/products/{id}` | Modifica los datos comerciales de un producto: nombre, descripción, precio, marca, categoría y, si nunca se publicó, su sku. | — | — |
| [publishProduct](#publishproduct) | `POST /api/v1/admin/products/{id}/publish` | Publica un producto en borrador: pasa a active y aparece en la tienda. | Product: draft → active | — |
| [unpublishProduct](#unpublishproduct) | `POST /api/v1/admin/products/{id}/unpublish` | Saca un producto de la tienda devolviéndolo a borrador para corregirlo. | Product: active → draft | — |
| [getProduct](#getproduct) | `GET /api/v1/admin/products/{id}` | Recupera un producto por su id para la gestión, en cualquier estado. | — | — |
| [searchProducts](#searchproducts) | `GET /api/v1/admin/products` | Lista los productos para la gestión, en cualquier estado, con los filtros de la tienda más el filtro por estado. | — | — |
| [addProductImage](#addproductimage) | `POST /api/v1/admin/products/{productId}/images` | Sube una imagen y la añade a la ficha de un producto. | — | — |
| [updateProductImage](#updateproductimage) | `PATCH /api/v1/admin/products/{productId}/images/{imageId}` | Cambia el texto alternativo, la posición o la condición de principal de una imagen. | — | — |
| [removeProductImage](#removeproductimage) | `DELETE /api/v1/admin/products/{productId}/images/{imageId}` | Quita una imagen de la ficha de un producto. | — | — |
| [searchPublishedProducts](#searchpublishedproducts) | `GET /api/v1/products` | Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio. | — | — |
| [getPublishedProduct](#getpublishedproduct) | `GET /api/v1/products/{id}` | Recupera la ficha pública de un producto publicado. | — | — |
| [listPublicBrands](#listpublicbrands) | `GET /api/v1/brands` | Lista las marcas activas, para ofrecerlas como filtro en la tienda. | — | — |
| [listPublicCategories](#listpubliccategories) | `GET /api/v1/categories` | Lista las categorías activas, para ofrecerlas como filtro en la tienda. | — | — |

## Cliente máquina orders

Servidor de pedidos: resuelve los productos de un pedido, también los ya retirados.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [searchPublishedProducts](#searchpublishedproducts) | `GET /api/v1/products` | Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio. | — | — |
| [getPublishedProduct](#getpublishedproduct) | `GET /api/v1/products/{id}` | Recupera la ficha pública de un producto publicado. | — | — |
| [listPublicBrands](#listpublicbrands) | `GET /api/v1/brands` | Lista las marcas activas, para ofrecerlas como filtro en la tienda. | — | — |
| [listPublicCategories](#listpubliccategories) | `GET /api/v1/categories` | Lista las categorías activas, para ofrecerlas como filtro en la tienda. | — | — |
| [getProductForServices](#getproductforservices) | `GET /api/v1/internal/products/{id}` | Resuelve un producto por su id para otro servidor, en cualquier estado. | — | — |
| [getProductsBatch](#getproductsbatch) | `POST /api/v1/internal/products/batch` | Resuelve varios productos por sus ids en una sola llamada, para otro servidor. | — | — |

## Cliente máquina cart

Servidor de carrito: resuelve los productos de un carrito para pintarlo y validarlo.

| Operación | Ruta | Qué hace | Cambia de estado | Condición |
|---|---|---|---|---|
| [searchPublishedProducts](#searchpublishedproducts) | `GET /api/v1/products` | Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio. | — | — |
| [getPublishedProduct](#getpublishedproduct) | `GET /api/v1/products/{id}` | Recupera la ficha pública de un producto publicado. | — | — |
| [listPublicBrands](#listpublicbrands) | `GET /api/v1/brands` | Lista las marcas activas, para ofrecerlas como filtro en la tienda. | — | — |
| [listPublicCategories](#listpubliccategories) | `GET /api/v1/categories` | Lista las categorías activas, para ofrecerlas como filtro en la tienda. | — | — |
| [getProductForServices](#getproductforservices) | `GET /api/v1/internal/products/{id}` | Resuelve un producto por su id para otro servidor, en cualquier estado. | — | — |
| [getProductsBatch](#getproductsbatch) | `POST /api/v1/internal/products/batch` | Resuelve varios productos por sus ids en una sola llamada, para otro servidor. | — | — |

## Operaciones

### createBrand

Da de alta una marca, activa desde el primer momento.

- Tipo: command · `POST /api/v1/admin/brands`
- Regla: El name se recorta de espacios al principio y al final antes de validar y de comprobar su unicidad.
- Regla: La marca nace siempre activa.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key; sin ella el servicio no puede garantizar que un reintento no repita el efecto. |
| `BRAND_NAME_ALREADY_EXISTS` | 409 | Ya existe una marca con ese nombre, sin distinguir mayúsculas ni acentos. |

### updateBrand

Modifica el nombre o la descripción de una marca.

- Tipo: command · `PATCH /api/v1/admin/brands/{id}`
- Regla: Solo se modifican los campos presentes en la petición; un campo ausente conserva su valor.
- Regla: description enviada a null se vacía; name enviado a null es una petición mal formada.
- Regla: El name se recorta de espacios al principio y al final antes de validar y de comprobar su unicidad.
- Regla: La version enviada tiene que ser la lockVersion actual; si no lo es, no se aplica nada.
- Regla: Se puede modificar una marca inactiva.

| Error | HTTP | Cuándo |
|---|---|---|
| `BRAND_NOT_FOUND` | 404 | No existe una marca con ese id. |
| `CONCURRENT_MODIFICATION` | 409 | La version enviada no es la lockVersion actual: otro cambio se confirmó después de que el gestor leyera el recurso. |
| `BRAND_NAME_ALREADY_EXISTS` | 409 | Otra marca ya tiene ese nombre, sin distinguir mayúsculas ni acentos. |

### deactivateBrand

Desactiva una marca: deja de admitir productos nuevos y de ofrecerse como filtro al público.

- Tipo: command · `POST /api/v1/admin/brands/{id}/deactivate`
- Regla: Desactivar una marca ya inactiva no es un error; se responde con la marca sin cambios.
- Regla: Los productos que ya pertenecen a la marca no cambian; siguen visibles si están publicados.

| Error | HTTP | Cuándo |
|---|---|---|
| `BRAND_NOT_FOUND` | 404 | No existe una marca con ese id. |

### reactivateBrand

Vuelve a activar una marca desactivada.

- Tipo: command · `POST /api/v1/admin/brands/{id}/reactivate`
- Regla: Reactivar una marca ya activa no es un error; se responde con la marca sin cambios.

| Error | HTTP | Cuándo |
|---|---|---|
| `BRAND_NOT_FOUND` | 404 | No existe una marca con ese id. |

### getBrand

Recupera una marca por su id para la gestión, activa o no.

- Tipo: query · `GET /api/v1/admin/brands/{id}`

| Error | HTTP | Cuándo |
|---|---|---|
| `BRAND_NOT_FOUND` | 404 | No existe una marca con ese id. |

### listBrands

Lista las marcas para la gestión, activas e inactivas.

- Tipo: query · `GET /api/v1/admin/brands`
- Regla: Los filtros son acumulativos; los ausentes no restringen.

### createCategory

Da de alta una categoría, activa desde el primer momento.

- Tipo: command · `POST /api/v1/admin/categories`
- Regla: El name se recorta de espacios al principio y al final antes de validar y de comprobar su unicidad.
- Regla: La categoría nace siempre activa.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key; sin ella el servicio no puede garantizar que un reintento no repita el efecto. |
| `CATEGORY_NAME_ALREADY_EXISTS` | 409 | Ya existe una categoría con ese nombre, sin distinguir mayúsculas ni acentos. |

### updateCategory

Modifica el nombre o la descripción de una categoría.

- Tipo: command · `PATCH /api/v1/admin/categories/{id}`
- Regla: Solo se modifican los campos presentes en la petición; un campo ausente conserva su valor.
- Regla: description enviada a null se vacía; name enviado a null es una petición mal formada.
- Regla: El name se recorta de espacios al principio y al final antes de validar y de comprobar su unicidad.
- Regla: La version enviada tiene que ser la lockVersion actual; si no lo es, no se aplica nada.
- Regla: Se puede modificar una categoría inactiva.

| Error | HTTP | Cuándo |
|---|---|---|
| `CATEGORY_NOT_FOUND` | 404 | No existe una categoría con ese id. |
| `CONCURRENT_MODIFICATION` | 409 | La version enviada no es la lockVersion actual: otro cambio se confirmó después de que el gestor leyera el recurso. |
| `CATEGORY_NAME_ALREADY_EXISTS` | 409 | Otra categoría ya tiene ese nombre, sin distinguir mayúsculas ni acentos. |

### deactivateCategory

Desactiva una categoría: deja de admitir productos nuevos y de ofrecerse como filtro al público.

- Tipo: command · `POST /api/v1/admin/categories/{id}/deactivate`
- Regla: Desactivar una categoría ya inactiva no es un error; se responde con la categoría sin cambios.
- Regla: Los productos que ya pertenecen a la categoría no cambian; siguen visibles si están publicados.

| Error | HTTP | Cuándo |
|---|---|---|
| `CATEGORY_NOT_FOUND` | 404 | No existe una categoría con ese id. |

### reactivateCategory

Vuelve a activar una categoría desactivada.

- Tipo: command · `POST /api/v1/admin/categories/{id}/reactivate`
- Regla: Reactivar una categoría ya activa no es un error; se responde con la categoría sin cambios.

| Error | HTTP | Cuándo |
|---|---|---|
| `CATEGORY_NOT_FOUND` | 404 | No existe una categoría con ese id. |

### getCategory

Recupera una categoría por su id para la gestión, activa o no.

- Tipo: query · `GET /api/v1/admin/categories/{id}`

| Error | HTTP | Cuándo |
|---|---|---|
| `CATEGORY_NOT_FOUND` | 404 | No existe una categoría con ese id. |

### listCategories

Lista las categorías para la gestión, activas e inactivas.

- Tipo: query · `GET /api/v1/admin/categories`
- Regla: Los filtros son acumulativos; los ausentes no restringen.

### createProduct

Da de alta un producto en estado draft, sin imágenes todavía.

- Tipo: command · `POST /api/v1/admin/products`
- Regla: El sku se admite en mayúsculas o minúsculas y se normaliza a mayúsculas antes de comprobar su unicidad; se guarda y se devuelve siempre en mayúsculas.
- Regla: El name se recorta de espacios al principio y al final antes de validar.
- Regla: El producto nace siempre en estado draft, sin imágenes y con firstPublishedAt a null.
- Regla: Un price.amount igual a cero se admite en draft; solo impide publicar.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key; sin ella el servicio no puede garantizar que un reintento no repita el efecto. |
| `CURRENCY_NOT_SUPPORTED` | 422 | La currency del price no es la moneda del catálogo; el servicio opera en una sola moneda y no convierte. |
| `BRAND_REFERENCE_NOT_FOUND` | 422 | El brandId indicado no existe. Es distinto de BRAND_NOT_FOUND: aquí la marca es un dato de la petición, no el recurso pedido. |
| `BRAND_INACTIVE` | 422 | La marca indicada está inactiva y no admite productos nuevos. |
| `CATEGORY_REFERENCE_NOT_FOUND` | 422 | El categoryId indicado no existe. Es distinto de CATEGORY_NOT_FOUND: aquí la categoría es un dato de la petición, no el recurso pedido. |
| `CATEGORY_INACTIVE` | 422 | La categoría indicada está inactiva y no admite productos nuevos. |
| `PRODUCT_SKU_ALREADY_EXISTS` | 409 | Ya existe un producto con ese sku. |

### updateProduct

Modifica los datos comerciales de un producto: nombre, descripción, precio, marca, categoría y, si nunca se publicó, su sku.

- Tipo: command · `PATCH /api/v1/admin/products/{id}`
- Regla: Solo se modifican los campos presentes en la petición; un campo ausente conserva su valor.
- Regla: description enviada a null se vacía; sku, name, price, brandId o categoryId enviados a null son una petición mal formada.
- Regla: BRAND_INACTIVE y CATEGORY_INACTIVE solo se comprueban cuando la petición asigna una marca o una categoría distinta de la actual; reenviar la que ya tiene no falla aunque esté inactiva.
- Regla: Si ningún valor cambia, se responde con la ficha sin publicar ProductUpdated.
- Regla: La version enviada tiene que ser la lockVersion actual; si no lo es, no se aplica nada.
- Regla: El name se recorta de espacios al principio y al final antes de validar.
- Regla: El sku solo se puede cambiar mientras firstPublishedAt es null (el producto nunca se publicó); se normaliza a mayúsculas antes de comprobar su unicidad. Reenviar el sku que ya tiene no es un cambio y no falla aunque el producto se haya publicado.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `PRODUCT_RETIRED` | 409 | El producto está retirado y ya no admite cambios. |
| `CONCURRENT_MODIFICATION` | 409 | La version enviada no es la lockVersion actual: otro cambio se confirmó después de que el gestor leyera el recurso. |
| `PRODUCT_SKU_IMMUTABLE` | 409 | Se pide un sku distinto del actual y el producto ya se publicó alguna vez; desde entonces es la referencia estable con la que otros servidores lo conocen. |
| `PRODUCT_SKU_ALREADY_EXISTS` | 409 | Otro producto ya tiene el sku pedido. |
| `CURRENCY_NOT_SUPPORTED` | 422 | La currency del price no es la moneda del catálogo; el servicio opera en una sola moneda y no convierte. |
| `PRODUCT_PRICE_NOT_POSITIVE` | 409 | El producto está publicado y el nuevo price.amount no es mayor que cero. |
| `BRAND_REFERENCE_NOT_FOUND` | 422 | El brandId indicado no existe. |
| `BRAND_INACTIVE` | 422 | Se asigna una marca distinta de la actual y está inactiva. |
| `CATEGORY_REFERENCE_NOT_FOUND` | 422 | El categoryId indicado no existe. |
| `CATEGORY_INACTIVE` | 422 | Se asigna una categoría distinta de la actual y está inactiva. |

### publishProduct

Publica un producto en borrador: pasa a active y aparece en la tienda.

- Tipo: command · `POST /api/v1/admin/products/{id}/publish`
- Cambia de estado: Product: draft → active
- Precondición: El producto está en draft.
- Precondición: El producto tiene al menos una imagen.
- Precondición: El price.amount del producto es mayor que cero.
- Regla: La petición no lleva cuerpo.
- Regla: La primera publicación fija firstPublishedAt; las siguientes lo conservan.
- Regla: firstPublishedAt se fija, si es null, en la misma mutación que pasa el producto a active, antes de comprobar las invariantes de la entidad.
- Regla: Que la marca o la categoría del producto estén inactivas no impide publicarlo; la desactivación solo impide asignarlas a otro producto.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `INVALID_STATE_TRANSITION` | 409 | El producto no está en draft (ya está active, o está retired). |
| `PRODUCT_HAS_NO_IMAGES` | 409 | El producto no tiene ninguna imagen y no puede publicarse. |
| `PRODUCT_PRICE_NOT_POSITIVE` | 409 | El precio que ya tiene el producto no es mayor que cero, así que no puede publicarse. |

### unpublishProduct

Saca un producto de la tienda devolviéndolo a borrador para corregirlo.

- Tipo: command · `POST /api/v1/admin/products/{id}/unpublish`
- Cambia de estado: Product: active → draft
- Regla: La petición no lleva cuerpo.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `INVALID_STATE_TRANSITION` | 409 | El producto no está active (está en draft o retired). |

### retireProduct

Retira definitivamente un producto del catálogo. Es un estado terminal: no vuelve.

- Tipo: command · `POST /api/v1/admin/products/{id}/retire`
- Cambia de estado: Product: draft, active → retired
- Regla: El producto retirado conserva todos sus datos e imágenes; sigue siendo resoluble por los servidores que lo consumen.
- Regla: La petición no lleva cuerpo.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `INVALID_STATE_TRANSITION` | 409 | El producto ya está retired. |

### getProduct

Recupera un producto por su id para la gestión, en cualquier estado.

- Tipo: query · `GET /api/v1/admin/products/{id}`

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |

### searchProducts

Lista los productos para la gestión, en cualquier estado, con los filtros de la tienda más el filtro por estado.

- Tipo: query · `GET /api/v1/admin/products`
- Regla: Los filtros son acumulativos; los ausentes no restringen.
- Regla: Un categoryId o brandId que no existe no es un error; la página vuelve vacía.
- Regla: El rango de precio se aplica sobre price.amount, con ambos extremos incluidos.

| Error | HTTP | Cuándo |
|---|---|---|
| `INVALID_PRICE_RANGE` | 400 | minPrice es mayor que maxPrice. |

### addProductImage

Sube una imagen y la añade a la ficha de un producto.

- Tipo: command · `POST /api/v1/admin/products/{productId}/images`
- Regla: El tamaño y el formato del archivo se comprueban antes que el producto; un archivo rechazado nunca llega a mirar el estado del producto.
- Regla: La imagen se añade al final, en la position siguiente a la última ocupada; es la imagen nueva la que queda en la última position de la ficha devuelta.
- Regla: Añadir una imagen sube la lockVersion del producto; dos altas simultáneas sobre el mismo producto no pueden repetir position ni superar el tope de 10, y la que pierde responde CONCURRENT_MODIFICATION.
- Regla: La primera imagen de un producto queda siempre marcada como principal, se pida o no.
- Regla: Si se pide main, la imagen que fuera principal hasta entonces deja de serlo.
- Regla: El formato se comprueba por el contenido del binario (su firma), no solo por el tipo declarado en la petición.
- Regla: El binario se guarda antes de confirmar la imagen; si la confirmación falla, el binario queda sin referencia y nunca hay una imagen que apunte a un archivo inexistente.

| Error | HTTP | Cuándo |
|---|---|---|
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | La petición no trae la cabecera Idempotency-Key; sin ella el servicio no puede garantizar que un reintento no repita el efecto. |
| `FILE_TOO_LARGE` | 413 | La imagen supera el tamaño máximo admitido por el bucket. |
| `UNSUPPORTED_CONTENT_TYPE` | 415 | El formato de la imagen no está entre los admitidos, o el contenido del archivo no coincide con el tipo declarado. |
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `PRODUCT_RETIRED` | 409 | El producto está retirado y ya no admite cambios. |
| `IMAGE_LIMIT_REACHED` | 409 | El producto ya tiene 10 imágenes. |
| `CONCURRENT_MODIFICATION` | 409 | Otra escritura sobre el mismo producto se confirmó durante el alta (p. ej. otra imagen subida a la vez). |

### updateProductImage

Cambia el texto alternativo, la posición o la condición de principal de una imagen.

- Tipo: command · `PATCH /api/v1/admin/products/{productId}/images/{imageId}`
- Regla: Solo se modifican los campos presentes en la petición; altText enviado a null se vacía.
- Regla: La version enviada tiene que ser la lockVersion actual del producto; si no lo es, no se aplica nada.
- Regla: Si ningún valor cambia, se responde con la ficha sin publicar ProductUpdated.
- Regla: Al fijar una position, las demás imágenes se desplazan para que las posiciones queden consecutivas desde 0 y sin huecos; una position mayor que la última ocupada coloca la imagen al final.
- Regla: main a true convierte la imagen en principal y la que lo era deja de serlo.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `PRODUCT_RETIRED` | 409 | El producto está retirado y ya no admite cambios. |
| `IMAGE_NOT_FOUND` | 404 | El producto no tiene ninguna imagen con ese id. |
| `CONCURRENT_MODIFICATION` | 409 | La version enviada no es la lockVersion actual: otro cambio se confirmó después de que el gestor leyera el recurso. |
| `MAIN_IMAGE_REQUIRED` | 409 | Se pide main a false sobre la imagen principal; siempre tiene que haber una, así que se cambia marcando otra como principal. |

### removeProductImage

Quita una imagen de la ficha de un producto.

- Tipo: command · `DELETE /api/v1/admin/products/{productId}/images/{imageId}`
- Regla: Las imágenes restantes se renumeran para que las posiciones queden consecutivas desde 0.
- Regla: Si la imagen quitada era la principal, pasa a serlo la que queda en position 0.
- Regla: El binario se borra del bucket después de confirmar la baja; si ese borrado falla, queda un binario huérfano, nunca una imagen sin binario.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |
| `PRODUCT_RETIRED` | 409 | El producto está retirado y ya no admite cambios. |
| `IMAGE_NOT_FOUND` | 404 | El producto no tiene ninguna imagen con ese id. |
| `LAST_IMAGE_OF_PUBLISHED_PRODUCT` | 409 | El producto está publicado y es su única imagen; un producto publicado tiene al menos una. |

### searchPublishedProducts

Busca productos publicados en la tienda, filtrando por categoría, marca, nombre y rango de precio.

- Tipo: query · `GET /api/v1/products`
- Regla: Solo devuelve productos en estado active.
- Regla: Los filtros son acumulativos; los ausentes no restringen.
- Regla: Un categoryId o brandId que no existe, o que está inactivo, no es un error; se aplica igual.
- Regla: El rango de precio se aplica sobre price.amount, con ambos extremos incluidos; los importes están en la moneda del catálogo.

| Error | HTTP | Cuándo |
|---|---|---|
| `INVALID_PRICE_RANGE` | 400 | minPrice es mayor que maxPrice. |

### getPublishedProduct

Recupera la ficha pública de un producto publicado.

- Tipo: query · `GET /api/v1/products/{id}`
- Regla: Un producto en draft o retired responde igual que uno inexistente, para no revelar lo que no está publicado.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto publicado con ese id. |

### listPublicBrands

Lista las marcas activas, para ofrecerlas como filtro en la tienda.

- Tipo: query · `GET /api/v1/brands`
- Regla: Solo devuelve marcas activas.

### listPublicCategories

Lista las categorías activas, para ofrecerlas como filtro en la tienda.

- Tipo: query · `GET /api/v1/categories`
- Regla: Solo devuelve categorías activas.

### getProductForServices

Resuelve un producto por su id para otro servidor, en cualquier estado.

- Tipo: query · `GET /api/v1/internal/products/{id}`
- Regla: Devuelve el producto en cualquier estado; el status viaja en la respuesta y el consumidor decide qué hacer con él.

| Error | HTTP | Cuándo |
|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | No existe un producto con ese id. |

### getProductsBatch

Resuelve varios productos por sus ids en una sola llamada, para otro servidor.

- Tipo: query · `POST /api/v1/internal/products/batch`
- Regla: Devuelve los productos en cualquier estado.
- Regla: Los ids que no existen se omiten del resultado sin error; el consumidor casa cada producto por su id, no por su posición.
- Regla: Un id repetido en la petición aparece una sola vez en el resultado.
