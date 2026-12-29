# 🏠 InmobiX — Portal Inmobiliario del Perú

![InmobiX — Portal Inmobiliario del Perú](./capturas/banner-inmobix.png)

> Plataforma web para la publicación, búsqueda, comparación y gestión de inmuebles en el mercado peruano.

**Institución:** Universidad Tecnológica del Perú (UTP)

**Curso:** Desarrollo de Aplicaciones Web

**Ciclo:** 2026-I

---

## 📌 Resumen

InmobiX organiza la oferta inmobiliaria peruana mediante el código geográfico **UBIGEO (INEI)**. Permite consultar precios en **PEN y USD** e identificar inmuebles asociados a **MiVivienda** y **Bono Verde**.

El proyecto contempla el tipo de cambio de la SBS y la verificación de partidas registrales en SUNARP. La aplicación usa la tabla `tipo_cambio` y recoge el número de partida en el formulario de publicación. La revisión del código no confirmó consultas automáticas a estas entidades.

## ✅ Requerimientos clave

| Código | Descripción | Prioridad |
| :--- | :--- | :---: |
| RF-01 | Registro de usuarios con roles | Alta |
| RF-03 | Publicación de propiedades por agentes | Alta |
| RF-04 | Catálogo con buscador y filtros | Alta |
| RF-06 | Comparador (hasta 3 propiedades) | Media |
| RF-09 | Panel admin (usuarios, propiedades, ubicaciones, auditoría) | Alta |
| RF-12 | Conversión bimonetaria PEN/USD | Alta |

## 👥 Roles y permisos

La matriz indica qué acciones permite cada rol. ✔ indica acceso y — indica que el rol carece de ese permiso.

| Funcionalidad | Visitante | Comprador | Agente | Constructora | Admin |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Buscar propiedades | ✔ | ✔ | ✔ | ✔ | ✔ |
| Comparar inmuebles | ✔ | ✔ | ✔ | ✔ | — |
| Guardar favoritos | — | ✔ | ✔ | ✔ | — |
| Enviar consultas | ✔ | ✔ | — | — | — |
| Publicar propiedades | — | — | ✔ | ✔ | ✔ |
| Ver estadísticas | — | — | ✔ | ✔ | — |
| Gestionar usuarios | — | — | — | — | ✔ |
| Moderar propiedades | — | — | — | — | ✔ |

## 🖼️ Capturas de pantalla

| Vista | Descripción |
| :--- | :--- |
| ![Inicio](./capturas/Pagina_Inicial.png) | Página de inicio con buscador inteligente |
| ![Catálogo](./capturas/catalogo_filtros.png) | Catálogo con filtros avanzados |
| ![Detalle 1](./capturas/detalle_inmueble_1.png) | Detalle del inmueble — galería y ficha técnica |
| ![Detalle 2](./capturas/detalle_inmueble_2.png) | Detalle del inmueble — mapa Leaflet.js |
| ![Comparador](./capturas/comparador.png) | Comparador de inmuebles |
| ![Panel Agente](./capturas/panel_agente.png) | Dashboard del agente (Chart.js) |
| ![Panel Admin](./capturas/panel_admin.png) | Panel de administración |

Para que GitHub y GitLab muestren las imágenes, conserva la carpeta `capturas/` junto a este README.

## 🚀 Instalación y despliegue local en Windows

Necesitas JDK 17 o posterior y MySQL 8.x en `localhost:3306`. El proyecto incluye Maven Wrapper y el plugin Cargo, que descarga Tomcat. Ejecuta los comandos desde la raíz del repositorio.

1. Revisa las credenciales de MySQL en [ConexionDB.java](src/main/java/org/example/proyectoweb/util/ConexionDB.java). Crea una base de datos vacía con el usuario `root` o con el usuario que tengas configurado.

   ```powershell
   mysql -u root -p -e "CREATE DATABASE inmobix_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
   ```

2. Importa el esquema y los datos de prueba. El script elimina tablas y vistas existentes, así que usa la base recién creada.

   ```powershell
   mysql -u root -p -D inmobix_db -e "source inmobix_db.sql"
   ```

3. Compila, empaqueta y despliega la aplicación con Cargo. Ambos comandos omiten las pruebas.

   ```powershell
   .\mvnw.cmd clean package -DskipTests
   .\mvnw.cmd cargo:run -DskipTests
   ```

4. Abre [http://localhost:8080/](http://localhost:8080/) cuando Tomcat termine de iniciar.

## 🔑 Credenciales de prueba

| Rol | Correo | Contraseña |
| :--- | :--- | :--- |
| Administrador | admin@inmobix.pe | 123456 |
| Agente | agente@inmobix.com | 123456 |
| Comprador | comprador@inmobix.pe | 123456 |

## 🧰 Tecnologías

| Componente | Tecnología |
| :--- | :--- |
| Lenguaje | Java 17 (LTS) |
| Especificación | Jakarta EE 10 |
| Vistas | JSF 4.0 (Mojarra) + Facelets |
| CDI | Weld Servlet Core 6.0.3 |
| API REST | Jersey 4.0.0-M2 + Jackson |
| Servidor | Apache Tomcat 10.1.x (Cargo usa 10.1.55) |
| Base de datos | MySQL 8.x |
| Seguridad | jBCrypt 0.4 |
| Compilación | Apache Maven (Maven Wrapper) |
| Estilos | Tailwind CSS |
| Mapas | Leaflet.js + OpenStreetMap |
| Gráficos | Chart.js |

La documentación inicial indicaba Jersey 4.0.0. El [pom.xml](pom.xml) fija la versión preliminar 4.0.0-M2.

## 🏗️ Arquitectura por capas

```mermaid
graph TB
    subgraph "Presentación"
        V1["index.xhtml"]
        V2["propiedades.xhtml"]
        V3["agente/panel.xhtml"]
        V4["admin/dashboard.xhtml"]
    end
    subgraph "Controladores"
        B1["Beans CDI"]
        S1["Servlets REST"]
    end
    subgraph "Negocio"
        F1["Facades"]
    end
    subgraph "Persistencia"
        D1["DAOs (JDBC)"]
        DB[("MySQL 8.x")]
    end
    V1 & V2 & V3 & V4 --> B1
    B1 & S1 --> F1
    F1 --> D1 --> DB
```

## 🗂️ Modelo de datos

El [script SQL](inmobix_db.sql) define 19 tablas relacionadas. El resumen inicial indicaba 17. El esquema cubre geografía (departamento → provincia → distrito, UBIGEO), usuarios y roles, propiedades, galería, consultas, contactos WhatsApp, planes/suscripciones, pagos, estadísticas y auditoría. La vista `v_propiedades_bimonetarias` calcula automáticamente los precios en PEN y USD.

El diagrama muestra las relaciones principales.

```mermaid
erDiagram
    departamento ||--o{ provincia : contiene
    provincia ||--o{ distrito : contiene
    usuario ||--o{ propiedad : publica
    tipo_inmueble ||--o{ propiedad : clasifica
    distrito ||--o{ propiedad : ubica
    propiedad ||--o{ propiedad_fotos : exhibe
    propiedad ||--o{ consultas : recibe
    usuario ||--o{ suscripcion : contrata
    plan ||--o{ suscripcion : ofrece
```

## 📅 Cronograma de 5 sprints

```mermaid
gantt
    title Cronograma InmobiX
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Sprint 1
    Fundamentos y Persistencia :s1, 2026-05-05, 22d
    section Sprint 2
    Catálogo Público :s2, after s1, 20d
    section Sprint 3
    Portal del Agente :s3, after s2, 19d
    section Sprint 4
    Panel Admin :s4, after s3, 16d
    section Sprint 5
    Ajustes Finales :s5, after s4, 11d
```

## 📝 Conclusiones

- La arquitectura MVC por capas facilita el mantenimiento y reduce el acoplamiento.
- Las validaciones en las clases Facade ayudan a preservar la integridad de los datos.
- BCrypt protege las contraseñas, `PreparedStatement` permite parametrizar consultas y los roles delimitan el acceso.
- La integración de Leaflet.js y Chart.js con JSF 4.0 resultó viable y productiva.
- El trabajo por sprints permitió gestionar la complejidad de forma progresiva.

## 🔮 Recomendaciones futuras

- Filtro de servlet para proteger rutas `/agente/*` y `/admin/*`.
- Almacenamiento de imágenes en la nube (S3/GCS).
- Pool de conexiones (HikariCP) en vez de `DriverManager`.
- Pruebas automatizadas (JUnit 5, Selenium/Arquillian).
- Pasarelas de pago peruanas (Culqi, Niubiz, Izipay).
- Notificaciones en tiempo real vía WebSocket.

## 📚 Referencias

- Jakarta EE 10 / JSF 4.0 — jakarta.ee
- Apache Tomcat 10.1 — tomcat.apache.org
- MySQL 8.0 Reference Manual — dev.mysql.com
- Leaflet.js — leafletjs.com
- Chart.js — chartjs.org
- Tailwind CSS — tailwindcss.com
- OWASP Top Ten — owasp.org
- INEI (UBIGEO) — inei.gob.pe
- SBS (Tipo de cambio) — sbs.gob.pe
