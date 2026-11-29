# Steam Pirata

Proyecto final de la materia **Desarrollo de Aplicaciones y Servicios Web (DASW)**, ITESO.

Steam Pirata es una plataforma web académica de distribución simulada de videojuegos digitales. Permite explorar un catálogo, adquirir videojuegos mediante créditos virtuales y participar en una comunidad de jugadores y desarrolladores. Las compras de créditos se realizan con Stripe Checkout en modo de prueba, sin cargos reales.

## Funcionalidades

| Visitantes | Jugadores | Desarrolladores |
| --- | --- | --- |
| Explorar el catálogo | Administrar su perfil y fotografía | Administrar su perfil y fotografía |
| Buscar, filtrar y ordenar videojuegos | Adquirir videojuegos con créditos | Publicar, editar y retirar videojuegos |
| Consultar detalles, DLC y reseñas | Administrar biblioteca y favoritos | Crear, editar y eliminar DLC |
| Consultar perfiles públicos de desarrolladores | Publicar, editar y eliminar reseñas | Consultar y responder reseñas de sus juegos |
| Registrarse e iniciar sesión | Enviar y administrar solicitudes de amistad; seguir desarrolladores | Consultar su saldo virtual y contador de seguidores |
| | Comprar créditos y consultar su historial | |
| | Eliminar su propia cuenta de forma definitiva | Eliminar su propia cuenta de forma definitiva |

La aplicación utiliza peticiones AJAX con `fetch`, actualizaciones dinámicas del DOM, búsquedas, filtros, ordenamientos, paginación, indicadores de carga y animaciones de Lottie.

## Reglas de negocio

- Los jugadores reciben 100 créditos al registrarse; los desarrolladores comienzan con 0.
- Al adquirir un videojuego, su precio se descuenta del saldo del jugador y se transfiere íntegramente al desarrollador propietario.
- No se permite adquirir dos veces el mismo juego ni realizar adquisiciones sin saldo suficiente.
- Solo los jugadores que adquirieron un videojuego pueden reseñarlo. Su primera reseña válida por juego otorga 10 créditos, incluso si posteriormente elimina la reseña no puede recibir de nuevo esa recompensa.
- Cada jugador puede tener una reseña por videojuego; el desarrollador propietario puede responderla.
- Los videojuegos retirados dejan de aparecer en el catálogo normal y no pueden adquirirse nuevamente. Se conservan en las bibliotecas de quienes ya los adquirieron; su información histórica puede seguir consultándose.
- Los DLC son informativos y no se adquieren por separado.
- Ambos roles pueden eliminar su propia cuenta desde la configuración del perfil. La operación exige la contraseña actual y escribir `ELIMINAR` para confirmar; es irreversible.
- Las compras de créditos se simulan con Stripe. No hay retiros bancarios, conversiones a dinero real, descarga ni ejecución de videojuegos.