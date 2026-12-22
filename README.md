### Alan Gómez

Lead Software Analyst en NextGen IA. Ingeniero en Sistemas Computacionales por ESCOM-IPN.

Diseño y llevo a producción sistemas internos para operación industrial, desde el modelo de datos hasta el despliegue, y coordino al equipo que los construye. Me interesa la parte donde el software toca la operación real: plantas, almacenes, hardware y redes.

---

**Lo que construyo**

- Sistemas de operación en producción: monitoreo de planta, RH y nómina, inventario y reparaciones. Node.js, PostgreSQL y Docker sobre Synology NAS y AWS EC2.
- Integración con hardware: checadores biométricos ZKTeco que envían asistencia vía ADMS a un servicio puente y de ahí a PostgreSQL.
- Despliegues en redes con CGNAT expuestos con Cloudflare Tunnel, con nginx y cabeceras de seguridad (Helmet/CSP).
- Diseño de arquitectura para sistemas nuevos: monolito modular con fronteras impuestas por lint, multi-tenant con RLS en PostgreSQL, outbox transaccional y soporte offline.

**En qué trabajo ahora**

`AutoRepo`: un servicio que genera el reporte semanal de actividades a partir de los commits y mantiene la documentación técnica de varios repositorios. Primero arma un mapa determinista del código, sin modelo, y después hace resúmenes por fragmento con caché por hash, con topes de gasto por corrida, por repo y globales. TypeScript, SQLite, vitest.

**Stack**

```
Backend         Node.js, TypeScript, Express, NestJS, Prisma, REST
Datos           PostgreSQL, SQLite, SQL, modelado relacional, migraciones
Infraestructura Docker, Docker Compose, Linux, Synology NAS, AWS EC2, Cloudflare Tunnel, nginx
Redes y sitio   Switches PoE, Wi-Fi administrado, CCTV IP, control de acceso
Proceso         Scrum, Kanban, historias de usuario, revisión de código, desarrollo asistido por IA
```

**Sobre los repos**

La mayor parte de mi trabajo es para clientes y vive en repositorios privados. Lo público aquí son proyectos propios y académicos. Si quieres saber de la arquitectura o de las decisiones detrás de algún sistema, escríbeme.

[LinkedIn](https://www.linkedin.com/in/gmzjrzalan) · alnmiguelgmzjrz@gmail.com · Ciudad de México
