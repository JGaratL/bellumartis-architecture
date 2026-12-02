# Bellumartis — plataforma multimedia y e-commerce

Documentación de arquitectura y decisiones técnicas de **Bellumartis** ([bellumartis.com](https://bellumartis.com)), plataforma web desarrollada con **React, Node.js/Express y MySQL** que unifica un archivo histórico de +6.000 contenidos multimedia (artículos, vídeos y podcasts) con comunidad de usuarios, eventos, panel de administración y tienda de libros y merchandising.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/cfebc950-dd53-4283-b36f-010e9fbd2617" />
*Vista principal y catálogo multimedia (+6.000 contenidos)*

<br><br>

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/a2e1a319-ec12-4962-a39c-d4b1ff3593ed" />
*Tienda integrada con gestión de variantes y pasarela Redsys*

## 1. Resumen del proyecto

Bellumartis aborda la migración y organización de un catálogo multimedia de más de **6.000 contenidos** hacia una plataforma unificada. La experiencia integra artículos, vídeos, podcasts, eventos y publicaciones de comunidad, además de búsqueda global, perfiles y una tienda.

La plataforma proporciona una interfaz pública para explorar el catálogo y una zona autenticada para gestionar perfiles, cesta y participación. Los flujos administrativos permiten mantener contenidos, eventos, productos y pedidos. La tienda contempla productos con variantes, checkout de invitado y usuario registrado, pagos externos y operaciones de envío y facturación.


## 2. Stack tecnológico

| Tecnología | Uso y motivo |
| --- | --- |
| React 19 | Componentes y composición de las páginas y flujos interactivos. |
| Vite 8 | Servidor de desarrollo y compilación del frontend con un flujo ligero. |
| React Router 7 | Navegación entre páginas y rutas protegidas. |
| Context API y Zustand | Estado compartido de autenticación y tienda; Zustand está disponible para estado de cliente adicional. |
| Axios y Fetch | Comunicación HTTP con credenciales de sesión y cabeceras CSRF. |
| Node.js y Express 5 | API REST modular con middleware y routers por dominio. |
| MySQL y mysql2 | Persistencia relacional; pool de conexiones y consultas parametrizadas. |
| Redsys / BBVA | Redirección al TPV virtual. La firma de la solicitud y validación de notificaciones se realizan en backend. |
| Google Identity | Inicio de sesión federado; el servidor valida el ID token ante la audiencia configurada. |
| Brevo y servicios de correo | Envío de mensajes transaccionales y administrativos. |
| Packlink y Frihet | Integraciones de logística y facturación presentes en los flujos de tienda. |
| Sharp, Multer y DOMPurify | Procesamiento/carga de imágenes y saneamiento de HTML en servidor y cliente. |

Web en producción: [bellumartis.com](https://bellumartis.com)

## 3. Arquitectura

```mermaid
flowchart LR
    U[Visitante o usuario] --> R[React 19 · Vite]
    R -->|HTTPS · API REST · cookies y CSRF| A[Node.js · Express 5]
    A -->|mysql2 · consultas parametrizadas| DB[(MySQL)]
    R -.->|Google Identity SDK| G[Google Identity]
    R -->|Redirección de checkout| P[BBVA / Redsys]
    P -->|Notificación firmada al backend| A
    A -->|Verificación de token| G
    A --> E[Brevo / SMTP]
    A --> L[Packlink]
    A --> F[Frihet]
    A --> M[Almacenamiento de medios]
```

La aplicación cliente consume la API bajo `/api`. Las sesiones se mantienen mediante cookies; los métodos que modifican datos requieren protección CSRF. Para pagos, el navegador se redirige al proveedor: el retorno visual del usuario no se considera prueba de cobro. La API valida la notificación recibida antes de cambiar el estado del pedido.


## 4. Diseño de datos en MySQL

El modelo combina tablas editoriales heredadas de la migración inicial junto con migraciones SQL versionadas para tienda, correo, límites de autenticación y fiabilidad logística. Las tablas siguientes describen las entidades principales que la API consulta:

### Entidades principales

| Dominio | Tablas / relaciones |
| --- | --- |
| Catálogo multimedia | `content` almacena artículos, vídeos y podcasts; `periods` y `subperiods` organizan contenido; `playlists` y tablas de asociación relacionan contenido con listas e invitados. |
| Comunidad | `users` se relaciona con `posts`; publicaciones y respuestas tienen entidades asociadas de comentarios/reacciones. `events` representa eventos públicos. |
| Tienda | `shop_products` → `shop_product_variants`; `shop_orders` → `shop_order_items`; `shop_cart_items` asocia usuario, producto, variante y cantidad. Los pedidos pueden pertenecer a un usuario o tener acceso de invitado. |
| Operaciones | `shop_invoices`, `shop_invoice_operations`, `shop_packlink_attempts` y `shop_packlink_incidents` conservan estado de facturación y logística. `email_send_log` y `sent_email_archive` registran operaciones de correo. |
| Protección | `auth_request_rate_limits` agrega el contador por acción y hash de clave durante una ventana. |

### Relaciones e índices comprobados

- `shop_product_variants.product_id` referencia `shop_products.id`; la combinación de producto, color y talla es única.
- `shop_cart_items` usa clave primaria compuesta (`user_id`, `product_id`, `selected_color`, `selected_size`) para identificar una variante de cesta y tiene índice por `product_id`.
- Pedidos tienen índices por usuario y fecha de creación; las líneas de pedido, por `order_id`.
- El SKU del producto es único. Los reintentos de checkout se protegen con claves únicas; hay una clave global de checkout para admitir checkout de invitado.
- La tabla de rate limit usa (`action`, `key_hash`) como clave primaria e indexa el inicio de ventana. El log de correo usa unicidad proveedor/operación e índice por proveedor, resultado y fecha.

### Consultas y paginación

Las consultas limitan los resultados y ordenan con un criterio estable —por ejemplo, `published_at` más `id` en el catálogo, e `id` en publicaciones— antes de paginar con `LIMIT` y `OFFSET`. La API de búsqueda global aplica límites pequeños por tipo de resultado. Las asociaciones de cesta, variantes y pedidos consultan por claves indexadas y agrupan lecturas relacionadas cuando procede.

Para un catálogo de miles de elementos, los índices alineados con filtros y orden ayudan a evitar escaneos innecesarios. `OFFSET` es sencillo y apropiado para páginas iniciales, pero el coste crece al avanzar profundamente; como siguiente evolución para recorridos largos se plantea migrar a paginación por cursor (keyset pagination sobre `(published_at, id)`), añadir índices según los filtros reales y validar los planes con `EXPLAIN`.


## 5. Decisiones técnicas y retos

- **Autenticación y autorización:** registro con contraseña y Google; las contraseñas se procesan con bcrypt. JWT en cookies de sesión, verificación de rol en backend, cookies HttpOnly/SameSite y defensa CSRF para escrituras. El rate limit de autenticación se persiste en MySQL.
- **Pagos fiables:** Redsys se integra con redirección al TPV y notificación de servidor. Backend verifica la firma y los datos de operación antes de actualizar el pedido. Claves de checkout idempotentes reducen duplicados por reintentos.
- **Integridad de comercio:** variantes mantienen stock por combinación de color y talla; pedidos guardan instantáneas de artículo y precio. La cesta de invitado se conserva localmente y la de una cuenta se sincroniza con servidor.
- **Rendimiento:** pool MySQL, selección de columnas necesarias en varios endpoints, límites de resultados, índices de relación y consultas concurrentes en la búsqueda global. El procesamiento de imágenes usa Sharp y las cargas tienen límites en flujos concretos.
- **Seguridad de contenido:** consultas con parámetros, validación de roles, comprobaciones de archivos/imágenes y saneamiento de HTML con `sanitize-html`/DOMPurify. CORS y middleware de seguridad restringen orígenes y peticiones.
- **SEO:** `PageSeo` actualiza título y metadatos de páginas en cliente. Como SPA, la indexación de contenido dinámico debe verificarse por ruta; renderizado del lado servidor o prerenderizado puede ser una mejora si los requisitos de SEO lo exigen.
- **Estado de interfaz:** Context API centraliza autenticación y cesta. La cesta de invitado sobrevive recargas con `localStorage`; para cuentas, MySQL es la fuente persistente y el cliente sincroniza cambios.
- **Operaciones asíncronas:** tablas de operaciones, intentos e incidencias mantienen trazabilidad de tareas de correo, facturación y logística, y permiten procesar colas con bloqueo de filas.


