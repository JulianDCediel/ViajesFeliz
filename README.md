# ViajesFeliz, reservas de alojamientos

Aplicación web en Java (JSP y Servlets) para reservar alojamientos turísticos, hecha como proyecto de la universidad. Tiene una parte para los usuarios que buscan dónde quedarse y otra para los empleados que administran los alojamientos.

## Qué hace

Los usuarios se registran, inician sesión, ven los alojamientos disponibles con sus fotos y detalles, hacen reservas, registran el pago y después dejan una calificación de 1 a 5 con su opinión. Desde su cuenta ven sus reservas.

Los empleados entran a un menú propio donde agregan, editan y eliminan alojamientos (subiendo las fotos), y manejan los empleados y los usuarios registrados.

## Tecnologías

| Parte | Herramientas |
|---|---|
| Backend | Java, Servlets y JSP (Jakarta EE 10) |
| Servidor | Apache Tomcat |
| Base de datos | MySQL, con el conector JDBC incluido en `driver-connector/` |
| Librerías | JSTL y Apache Commons FileUpload e IO (para subir las fotos), incluidas en el repositorio |
| Arquitectura | MVC, con un controlador y clases DAO |

## Estructura

```
src/java/config/Conexion.java   conexión a MySQL
src/java/controlador/           controlador principal y validación del inicio de sesión
src/java/modelo/                entidades y DAO (alojamientos, reservas, pagos, usuarios, empleados)
web/                            páginas JSP, estilos e imágenes de los alojamientos
baseproyecto.sql                script de la base de datos
```

## Cómo ejecutarlo

1. Crea la base de datos en MySQL ejecutando `baseproyecto.sql`, que crea el esquema `baseproyecto`.
2. Abre `src/java/config/Conexion.java` y pon el usuario y la contraseña de tu MySQL local.
3. Abre el proyecto en NetBeans con un servidor Tomcat configurado, revisa que estén agregadas las librerías .jar del repositorio y ejecútalo. La aplicación abre en la página de inicio de sesión.

## Autor

Julián Cediel, Tecnólogo en Sistematización de Datos de la Universidad Distrital Francisco José de Caldas. [LinkedIn](https://www.linkedin.com/in/julianced/)
