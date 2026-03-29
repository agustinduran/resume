Empresa de adquirencia

Full Stack Developer

Agregar Reactjs (dashboard - merchant panel) Algunas cosas de onboarding?

- Descargar QR por sucursal
- Crear un dashboard (merchant panel) desde 0

Apuntes:

despliegues eks, tipo canary y directo. gitflow con tags y versionado,. repo_cd y pipelines.

construyendo APIs REST, sistemas de pagos e integraciones con adquirentes.

Actualmente en Geopagos (fintech), donde desarrollo y evoluciono servicios 
backend en Symfony sobre arquitectura de microservicios. Participé 
en features de alto impacto como bimonetarismo y módulo de propinas, con 
lógica financiera compleja, coordinación entre equipos y endpoints para 
partners. 
Trabajo con PHPUnit, CI/CD en GitLab y deploys en producción mediante Argo CD con estrategia Directa o Canary. 
El entorno también incorpora Redis y RabbitMQ, con los que tengo experiencia de uso en contexto productivo.

Stack principal: PHP · Laravel · Symfony · MySQL · PostgreSQL · 
PHPUnit · CI/CD · Argo CD · Git · Scrum · Elastic Stack · Kibana · Observabilidad
Vault 

Desarrollo de nuevas features en un sistema de procesamiento de pagos de alto volumen, sobre arquitectura monolítica y microservicios.

- Diseño e implementación de APIs REST para integración con adquirentes, 
  onboarding de socios y conciliación financiera.
- Features de alto impacto: bimonetarismo y módulo de propinas — con 
  cambios en modelo de datos, lógica financiera y endpoints para partners.
- Soporte técnico a partners tiers a través del sistema interno GS.
- Deploys en producción con Argo CD y estrategia Canary, coordinando 
  con el equipo de Incidents.
- Observabilidad con Elastic y Kibana (logs, dashboards y alertas en producción)
- Testing con PHPUnit en un entorno que incorpora Redis y RabbitMQ.
- Metodología Scrum con Jira y comunicación vía Slack.

Stack: PHP · Symfony · MySQL · PHPUnit · Argo CD · Elastic · GitLab CI · 
Docker · Git · Scrum

Guardias y actividad ante incidentes, 

-agregale la parte de docker y kubernetes también
-y lo de pipelines, ci/cd

servicios en python y .net

acompañamiento y mentoring a nuevos integrantes

--

Migré exitosamente proyectos de Docker Swarm a Kubernetes usando herramientas estandar de la industria, como Argo y Helm. Desarrollé nuevas integraciones de pagos en plataformas existentes.

Como desarrollador backend implementé requerimientos en sistemas usando Symfony sobre una arquitectura basada en múltiples contenedores Docker y una base amplia de librerías.
Aprendí a analizar problemas productivos usando Kibana.

--

Herramientas:

Stack tecnológico principal
Categoría	Tecnologías
Lenguaje	PHP 7.4
Framework	Symfony 4.x (MicroKernel)
API	API Platform 2.x, OpenAPI/Swagger 3, JSON:API
ORM / DB	Doctrine ORM, Doctrine Migrations, MySQL 8 (RDS AWS)
Mensajería	Symfony Messenger, RabbitMQ (AMQP), Amazon MQ
Real-time	Mercure (SSE - Server-Sent Events)
Caché	Redis Cluster 7.x (Predis)
Almacenamiento	AWS S3 (Flysystem), SFTP
Autenticación	JWT/JWKS (Lexik JWT Bundle), Keycloak/OAuth2, forward-auth
Email	AWS SES, Mailgun, Symfony Mailer
Contenedores	Docker, Docker Compose, Traefik
Orquestación	Kubernetes (EKS), ArgoCD, Istio
CI/CD	GitLab CI, Kaniko, SonarQube, Veracode
Testing	PHPUnit 8, Mockery, Prophecy, Factory Muffin, DAMA Doctrine Test Bundle
QA de código	EasyCodingStandard, GrumPHP
Frontend BO	Webpack Encore, Sass, jQuery, Twig, DataTables
Otros	Supervisor, Cron, Xdebug, GeoIP, mPDF, PHPSpreadsheet, Endroid QR Code, Guzzle
Jira, Confluence, Cursor

-----

Rol como Developer Backend Senior
Como desarrollador backend senior dentro del equipo (pod), participo activamente en el desarrollo de nuevas funcionalidades y en la resolución de errores, contribuyendo directamente a la evolución y estabilidad de nuestras soluciones.
Tengo a mi cargo la ejecución de despliegues tanto en preproducción como en
producción, así como su monitoreo posterior para asegurar un funcionamiento
correcto. Además, soy responsable de atender alertas en tiempo real, investigando sus causas (por ejemplo, una caída en la tasa de aprobación de transacciones) y tomando las medidas necesarias para su resolución. Parte clave de mi
trabajo también consiste en responder tickets técnicos provenientes de nuestros
partners (Ualá o BBVA), brindando soporte sobre el comportamiento de las soluciones, errores detectados o dudas funcionales, todo a través de una ticketera
en Jira. Colaboro de forma transversal con otros equipos cuando requieren asistencia, ya sea para resolver incidentes, restaurar ambientes caídos, o coordinar
Tabla 2: Roles y descripciones
Agustín Durán
PPS
Trabajo Práctico
pág. 14
acciones conjuntas. Finalmente, diseño y mantengo dashboards en Kibana que
permiten visualizar la salud de nuestras aplicaciones, así como las alertas automáticas que nos permiten anticiparnos a problemas y garantizar un monitoreo
proactivo del sistema.
3.3 GESTIÓN DEL PROYECTO
GeoPagos adopta un enfoque ágil híbrido, combinando Scrum y Kanban según
las necesidades del equipo y la naturaleza del proyecto.

-----

TRABAJO EN EQUIPO, GUARDIAS E INCIDENTES
Además del trabajo de sprint, participo en guardias pasivas. Contamos con un
equipo de IM que responde ante las alertas: determina si son críticas y convoca
la war room cuando corresponde. En incidentes con potencial impacto económico y/o contractual, se prioriza la respuesta inmediata del pod para mitigar riesgo
y cumplir compromisos.
3.6 INFRAESTRUCTURA TECNOLÓGICA Y STACK
GeoPagos utiliza una arquitectura moderna, escalable y segura, basada en microservicios y desplegada en la nube de Amazon Web Services (AWS).
3.6.1 Arquitectura y Componentes Principales
Microservicios: El backend se encuentra desacoplado en microservicios, lo que
permite que cada servicio pueda escalarse y desplegarse de manera independiente.
Frontend: Desarrollado principalmente en React. Algunas soluciones legacy aún
utilizan motor de plantillas Twig en Symfony y Webpack.
Backend: La base es PHP, aunque existen servicios críticos desarrollados en
.NET y Java.
APIs: Geopagos adopta un enfoque "API First" con diseño RESTful, multi-tenant y documentación bajo el estándar OpenAPI
Bases de datos: Se utilizan bases relacionales como MySQL y PostgreSQL,
además de bases NoSQL como MongoDB, dependiendo del caso de uso (reportes en python).
Infraestructura: Toda la infraestructura corre sobre AWS, con Kubernetes gestionado por EKS, almacenamiento en S3 y distribución por CloudFront. Se emplean herramientas como Terraform y CloudFormation para la gestión como código (IaC).
CI/CD: Los pipelines están automatizadas en GitLab CI/CD. El despliegue continuo se realiza con ArgoCD.
Observabilidad: Se utiliza la herramienta Kibana de Elastic Cloud para monitoreo, logging y trazabilidad.
Seguridad: La gestión de secretos se realiza mediante HashiCorp Vault, con
control de accesos basado en roles (RBAC) y escaneos de vulnerabilidades mediante Trivy y AWS Inspector.

Control de Versiones y Despliegues
Trabajamos con ramas por tipo de cambio, usando convenciones como feature/DEL-321 y bugfix/DEL-123 (referenciando el ticket de Jira). Para desplegar,
creamos tags con nomenclatura del estilo 1.0.1-DEL-321.1.
El versionado operativo se apoya en tags: el despliegue a EKS se orquesta colocando el tag correspondiente en un archivo de configuración versionado en GitLab/Kubernetes. En los MRs no hacemos squash (para preservar el historial de
commits) y eliminamos la rama tras el merge.
3.7 ESTRATEGIA DE PRUEBAS Y CALIDAD
Las pruebas se ejecutan a través de pipelines de GitLab: cuando un MR dispara
el pipeline, corren los tests unitarios y de integración (PHPUnit) si están definidos, y QA realiza pruebas manuales, smoke y regresión. El pipeline bloquea el
merge si falla algún job. La revisión de resultados y del código la hace el TL o
devs senior durante la etapa de review.
Estado actual vs. deseado: por la naturaleza del backlog y tiempos, los tests automatizados (unit/integración) rara vez se incorporan (~5% de los casos). Aun
así, el esquema preparado (pipeline, bloqueo de merge, prácticas de revisión)
permite elevar gradualmente la cobertura cuando el plan del sprint lo habilita.
3.8 ENTORNOS Y PROMOCIÓN DE CÓDIGO
trabajamos con los entornos de dev, qa, staging, staging-stable, producción,
aplicando smoke post-deploy y verificación funcional en cada promoción.
La entrega se realiza mediante Merge Request y creación de un tag. La promoción de entornos es flexible: siempre pasa por qa; staging (preprod) se usa solo

si requiere validación del partner/cliente; staging-stable es un sandbox para casos especiales y no es gate de release. Finalmente, se despliega a producción
con el tag correspondiente.
3.9 GESTIÓN DE SOPORTE AL CLIENTE
Además del sprint, atendemos un tablero especifico: Gestion GS (Geopagos Support). Por allí ingresan tickets como
incidencias de transacciones, BINs mal cargados o fallas en reportes y otros pedidos de soportes más complejos. El equipo
los va tomando según capacidad, procurando no afectar los compromisos del
sprint y manteniendo la visibilidad en Jira. Esto se trabaja en un panel apartado
de las tareas del sprint, en caso de que un soporte requiera un desarrollo se
agrega la correspondiente tarea en el sprint.


Geopagos opera en un modelo B2B2C de marca blanca: provee tecnología de
aceptación (hardware y software) para que partners como Ualá comercialicen la
solución bajo su marca. Los ingresos combinan venta/arrendamiento de dispositivos, licencias de plataforma e integraciones a medida. Con Ualá, Geopagos
diseña, integra y opera la plataforma de cobros (seguridad, compliance, conectividad con adquirentes) y Ualá la distribuye y atiende a comercios a través de
Ualá Bis, cubriendo QR, links de pago, checkout, mPOS, SmartPOS y Tap to
Phone

IDP: Keycloak
Sistema de gestión de identidades y accesos para la autenticación y autorización
seguras en todas las aplicaciones de Geopagos. Admite protocolos de seguridad
avanzados y personalización por parte de los socios. Ualá no contrató esta funcionalidad por el momento.

repo_cd / Kubernetes: inyectar las credenciales como Secrets y exponerlas al despliegue
vía variables de entorno (configmap/secret refs). 
Mantener separación estricta por namespace/ambiente.

MONITOREO Y EVIDENCIAS 

Tras cada publicación verificamos en ARGO el estado “Healthy” del tag y realizamos
monitoreo en Elastic sobre los módulos afectados, corroborando que no
hubiera errores en vistas, reportería ni colas. Confirmamos la continuidad de
 transacciones mediante las queries de "transacciones recientes" y revisamos
que no existieran migraciones pendientes con los filtros de logs habituales. 
Registramos capturas del dashboard y los resultados de verificación como evidencia 
de la correcta operación luego del despliegue.

Observabilidad – Cree Dashboards para controlar tráfico y funcionalidades principales
para los partners Ualá y Openpay (BBVA), mediante documentos de Elastic.
