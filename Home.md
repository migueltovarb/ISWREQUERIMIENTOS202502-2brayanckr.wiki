
# **1.introducción**

**1.1 propósito**
en este documento se especifica los requisitos del sistema de gestión de turnos para laboratorios informáticos, cuyo propósito principal es permitir la reserva, administración y control de uso de los quipos y del espacio en los laboratorios informáticos en la institución educativa.
En este documento se describe los requisitos funcionales y no funcionales, los casos de uso principales, las restricciones y como el sistema interactúa con los diferentes roles
la Especificación de Requisitos de Software (SRS) sirve como base entre los desarrolladores, los administradores del laboratorio, y los usuarios finales (estudiantes y docentes), garantizando una comprensión mas general sobre las capacidades y limitaciones del sistema. Este documento cubre una versión inicial del sistema, solo incluye el componente de software encargado de la gestión de reservas, notificaciones y mantenimiento de equipos, la parte de infraestructura física o hardware se excluirán en este documento

**1.2 convenciones del documento**
Para asegurar consistencia, se aplican las siguientes convenciones en la redacción de los requisitos 
           
**identificación de requisitos:**

RF000 > Requisitos funcionales (por ejemplo RF001)

RNF000> Requisitos no funcionales (por ejemplo RNF001)

Importancia de requisitos:
                  Alta: indispensables para la correcta operación del sistema
	          Media: importantes, pero no indispensables
	          Baja: deseables o proyectados para una mejora futura





**1.3 Audiencia prevista y sugerencias de lectura**
El documento esta destinado a distintos grupos que participan en el desarrollo y uso del sistema, cada grupo puede concentrarse en secciones especificas de acuerdo con su función

-Actor:

- Institución educativa: validar el alcance y los objetivos del sistema 

- Usuarios finales(estudiantes y profesores: conocer el sistema y todas las funcionalidades disponibles

- Equipo de desarrollo: implementar los requisitos y mantener el sistema 

se recomienda leer en orden la introducción, luego la descripción general y finalmente la especificación de requisitos para obtener una comprensión completa del sistema que se va a desarrollar 

**1.4 Alcance del producto**
El sistema de gestión de turnos para laboratorios informáticos es una aplicación web destinada a automatizar el proceso de reserva y uso de los equipos de computo dentro de los laboratorios informáticos en la institución.
El objetivo principal del sistema es la optimización en el uso de los recursos tecnológicos en la institución, se garantiza la disponibilidad equitativa para los estudiantes y un control eficiente por parte del personal administrativo. 
 Los beneficios esperados son:	
- Reducción de conflictos o malentendidos por la disponibilidad de los equipos
- Mejora en la planificación del uso de recursos informáticos.
- Mayor eficiencia, trazabilidad de las reservas y mantenimientos para todos los equipos 

# **2 descripción general**

**2.1 perspectiva del producto** 

El sistema de gestión de turnos para laboratorios informáticos es una aplicación desarrollada para optimizar la administración del uso de los equipos y espacios disponibles en los laboratorios. Se concibe como un sistema independiente, pero integrara la infraestructura tecnológica existente en la institución. 
El sistema se implementara bajo una arquitectura cliente-servidor, accesible desde navegadores en computadores y celulares dentro y fuera de la institución, los usuarios interactuaran con una interfaz gráfica intuitiva, mientras el servidor gestionara todas las operaciones.
A continuación, se presenta el diagrama de contexto del sistema , que muestra las principales entidades externas que interactúan con el sistema y los flujos de información entre ellas
<img width="1160" height="847" alt="image" src="https://github.com/user-attachments/assets/f306bddc-9555-47fa-99ee-3788ea7f1e8f" />

**2.2 Funciones del producto**

El sistema de gestión de turnos para laboratorios informáticos se organiza en varios módulos funcionales, que trabajan de forma integrada para cumplir con las operaciones de todos los tipos de usuarios (estudiantes, docentes, administradores y el personal de soporte técnico)
A continuación se describen las principales funciones que el sistema cumplirá

**Módulo de gestión de usuarios**.
- Validar el acceso mediante las credenciales institucionales
- Administrar perfiles y permisos de usuarios (estudiantes, docentes, administradores y soporte técnico).
- Actualizar información básica del usuario (correo, contraseña, contacto).
- Controlar los privilegios según el tipo de usuario (por ejemplo, los docentes pueden crear reservas grupales).

**Módulo de gestión de reservas**
- Consultar disponibilidad de equipos o laboratorios según fecha y hora.
- Crear nuevas reservas individuales (estudiantes) o grupales (docentes).
- Modificar o cancelar reservas existentes.
- Validar automáticamente conflictos de horario y recursos ocupados.
- Generar confirmaciones y actualizaciones de estado (pendiente, confirmada, cancelada).

**Módulo de administración de laboratorios**
- Registrar y actualizar los laboratorios existentes (nombre, ubicación, capacidad).
- Añadir o eliminar equipos asociados a un laboratorio.
- Bloquear temporalmente equipos por mantenimiento o incidencias.
- Visualizar el estado en tiempo real de los equipos (disponible, reservado, en mantenimiento).
- Controlar el uso máximo o aforo del laboratorio.

**Módulo de mantenimiento y soporte técnico**
- Registrar mantenimientos realizados por el personal técnico.
- Reportar fallas o incidencias detectadas en equipos.
- Actualizar el estado del equipo tras la revisión (operativo, fuera de servicio).
- Generar reportes de mantenimiento y disponibilidad.
- Notificar al administrador sobre mantenimientos completados.

**Módulo de notificaciones**
- Enviar correos electrónicos o alertas internas sobre confirmaciones, cancelaciones o cambios de horario.
- Notificar al administrador sobre incidencias o bloqueos.
- Generar recordatorios de turnos próximos para los usuarios.
- Registrar el historial de notificaciones emitidas.

**Módulo de reportes**
- Generar reportes de ocupación de laboratorios y uso de equipos.
- Mostrar estadísticas de reservas por fecha, usuario o laboratorio.
- Emitir informes sobre mantenimientos realizados y fallas recurrentes.
- Exportar reportes en formato PDF o Excel para control administrativo.
- Permitir la trazabilidad de las acciones realizadas en el sistema.

A continuación se presenta el diagrama de clases que representa las principales entidades y sus relaciones, las cuales soportan las funciones descritas anteriormente
<img width="919" height="579" alt="image" src="https://github.com/user-attachments/assets/25524087-5c04-43fa-9578-4518bdf70668" />

**2.3 Características de los usuarios**

El sistema esta diseñado para ser utilizado por distintos tipos de usuarios dentro de la institución, cada tipo de usuario posee roles, permisos y responsabilidades especificas que determinan las funciones a las que puede acceder en el sistema.

**Perfiles de usuario**

**Estudiantes**

Son los principales usuarios del sistema. Utilizan el sistema para reservar equipos de cómputo o espacios de trabajo en los laboratorios durante las franjas horarias disponibles.
Responsabilidades y acciones principales:

- Iniciar sesión con sus credenciales institucionales.

- Consultar la disponibilidad de equipos y horarios.

- Realizar, modificar o cancelar reservas.

- Recibir notificaciones de confirmación, recordatorios o cambios de disponibilidad.

**Docentes**

Usuarios con privilegios extendidos que pueden realizar reservas grupales o por curso para el desarrollo de clases, talleres o prácticas.
Responsabilidades y acciones principales:

- Iniciar sesión mediante autenticación institucional.

- Reservar grupos de equipos o espacios completos para sus clases.

- Consultar y modificar reservas existentes.

- Recibir notificaciones sobre confirmaciones, cambios o cancelaciones.

**Administradores del laboratorio**

Personal encargado de gestionar los laboratorios informáticos, supervisar la ocupación y controlar el mantenimiento de los equipos.
Responsabilidades y acciones principales:

- Gestionar el inventario de laboratorios y equipos.

- Aprobar o cancelar reservas cuando sea necesario.

- Bloquear o desbloquear equipos por mantenimiento.

- Generar reportes de uso, disponibilidad y mantenimiento.

- Supervisar el correcto funcionamiento del sistema y de los equipos.

**Personal de soporte técnico**

Usuarios encargados de realizar mantenimientos sobre los equipos de los laboratorios, asegurando su disponibilidad y funcionamiento.
Responsabilidades y acciones principales:

- Registrar incidencias o fallas detectadas.

- Ejecutar y registrar mantenimientos realizados.

- Actualizar el estado de los equipos revisados.

- Notificar al administrador sobre mantenimientos completados

La relación con el diagrama de clases se basa en que cada perfil de usuarios descrito en esta seccion corresponde a una subclase de la clase “usuario” representada en el diagrama de clases del sistema. Esta realacion define los diferentes permisos y responsabilidades que cada tipo de usuario tiene desntro del sistema 

**2.4 Entorno operativo**

El Sistema se implementará en un entorno tecnológico institucional basado en arquitectura web cliente-servidor, accesible mediante navegadores modernos.
Este entorno deberá proporcionar la infraestructura necesaria para garantizar la disponibilidad, seguridad y rendimiento del sistema.

 **Entorno de hardware**

- Los equipos podrán ser computadores de escritorio o portátiles con acceso a la red institucional.

- El sistema será accesible desde dispositivos móviles con navegadores compatibles.

- Se requerirá una conexión estable a la red local o Internet para el acceso 

**Entorno de software**

- El sistema operará sobre un sistema operativo de servidor con servicios web activos 

- La base de datos se implementará en MySQL.

- El lado cliente utilizará navegadores web actualizados (Google Chrome, Mozilla Firefox, Microsoft Edge).

**Entorno de red**

- El sistema funcionará dentro de la red institucional.

- Se deberá contar con una red con capacidad suficiente para soportar múltiples conexiones simultáneas.

- Los servicios deberán estar disponibles 24/7, a excepción durante mantenimientos.

**Entorno de usuarios**

- Los usuarios finales (estudiantes, docentes, administradores y personal técnico) accederán al sistema mediante credenciales institucionales.

- No se requiere instalación local, el acceso será completamente basado en navegador.

- Se asume un nivel básico conocimiento informático por parte de los usuarios.


2.5 Restricciones

El desarrollo y funcionamiento del Sistema estará limitado por diversas restricciones técnicas, operativas y normativas, que deberán cumplirse durante todo el ciclo de vida del sistema.

**Restricciones técnicas**

El sistema operará bajo una arquitectura cliente-servidor, accesible mediante navegadores web (Chrome, Firefox, Edge).

- La interfaz será adaptable a dispositivos móviles y computadoras.

- Requiere conectividad a Internet para su uso.

- Deberá desarrollarse con tecnologías web  y una base de datos relacional 

- Utilizará la infraestructura tecnológica existente de la institución.

**Restricciones de integración**

- El acceso al sistema dependerá del servicio de autenticación institucional 

- Las notificaciones se enviarán mediante el servidor de correo institucional.

- El rendimiento estará condicionado por la disponibilidad de red y servidor institucional.

**Restricciones operativas**

- Solo usuarios con credenciales institucionales podrán acceder al sistema.

- Las reservas estarán limitadas a los horarios definidos por la institución.

- No se permitirán reservas simultáneas en la misma hora.

- Los bloqueos por mantenimiento se gestionarán fuera del horario académico regular.

**Restricciones de mantenimiento**

- El sistema deberá ser modular y escalable, permitiendo futuras ampliaciones.

**2.6 documentación del usuario**

El sistema incluirá documentación digital destinada a los distintos tipos de usuarios.
Se entregarán guías en formato PDF y la institución hará campañas para entender el uso de esta nueva herramienta

- Manual del Estudiante y Docente: explica el registro, inicio de sesión, consulta de disponibilidad y gestión de reservas.

- Manual del Administrador y Soporte Técnico: detalla la gestión de usuarios, equipos, mantenimientos y reportes.

- Guía en línea: ofrece ayuda contextual y enlaces a los manuales completos.

- Documentación técnica: dirigida al personal de mantenimiento, con la estructura de base de datos, módulos del sistema.

Toda la documentación estará disponible desde el portal web de la intitucion, con el objetivo de facilitar su uso y reducir la dependencia del soporte técnico.


**2.7 Suposiciones y dependencias**

El correcto funcionamiento del sistema depende de diversos factores externos y condiciones asumidas durante su desarrollo e implementación.
Estas suposiciones y dependencias deberán ser verificadas para garantizar el funcionamiento del sistema.

**Suposiciones**

- Se asume que todos los usuarios cuentan con credenciales institucionales y acceso a la red.

- Los laboratorios informáticos disponen de conexión estable a la red y equipos operativos.

- Los servicios institucionales estarán disponibles de forma continua.

- Los administradores y técnicos dispondrán de la capacitación necesaria para gestionar reservas, mantenimientos y reportes.

- La institución educativa asignará los recursos de infraestructura y soporte requeridos para la implementación del sistema.

**Dependencias**

- El sistema depende de la infraestructura tecnológica existente (servidores, red, base de datos institucional).

- El envío de notificaciones requiere la disponibilidad del servidor de correo electrónico institucional.

- Las futuras integraciones por ejemplo, con el sistemas de gestión estudiantil dependerán de las interfaces y servicios que provea la institución.






# 3 Requisitos de interfaz externa 

**3.1 Interfaz de usuario**

El sistema contará con una interfaz web accesible desde navegadores modernos y dispositivos móviles.

**Características:**

- Pantalla de inicio de sesión: formulario con campos de usuario, contraseña y autenticación en dos pasos 

- Panel del estudiante: visualización de equipos disponibles, creación, modificación y cancelación de reservas, historial de turnos y estado de los equipos.

- Panel del docente: reserva de laboratorios completos, gestión de horarios de clase y revisión de fallos o daños.

- Panel del administrador: gestión de usuarios, equipos, mantenimientos, reportes e incidencias.

- Panel del soporte técnico: registro de mantenimientos preventivos y correctivos y generación de reportes.

- Estilo visual: colores institucionales, tipografía legible y estructura basada en menús laterales y botones de acción.

**3.2 Interfaz de hardware**

El sistema no requiere hardware especializado.

**Interacción principal:**

- Acceso mediante equipos de cómputo o dispositivos móviles conectados a Internet.

- Los equipos de laboratorio serán registrados en la base de datos por su ID.

- Servidores alojados en la nube con capacidad suficiente para soportar el tráfico concurrente de usuarios

**3.3 Interfaz de software**

El sistema funcionará como una aplicación web desarrollada sobre una arquitectura cliente-servidor.

**Caracteristicas:**

- Servidor de correo: integración con un servicio SMTP seguro para el envío automático de notificaciones a los usuarios.

- Sistema operativo: compatible con entornos Windows.

- Navegadores soportados: Google Chrome, Mozilla Firefox y Microsoft Edge (últimas versiones).

- Frameworks sugeridos: entorno web moderno (ej. Node.js o Django) para backend y React o Vue.js para frontend.

- APIs internas: para intercambio de datos entre módulos (autenticación, reservas, notificaciones, reportes).

**3.4 Interfaz de comunicación**

- El sistema operará sobre protocolo HTTPS, garantizando comunicación segura entre cliente y servidor.

- El acceso será vía Internet, alojado en infraestructura en la nube.

- Se empleará SMTP para la comunicación por correo electrónico.

- En la primera version no se necesita integración con servicios de mensajería ni redes internas locales.

- Los mensajes enviados al usuario seguirán un formato estándar con identificador de reserva, estado, fecha y hora del evento.

# 4. Historias de usaurio



### <img width="527" height="433" alt="image" src="https://github.com/user-attachments/assets/55870063-c89a-4ecb-ae50-89cd852d36ec" />


### <img width="516" height="464" alt="image" src="https://github.com/user-attachments/assets/7cdb00c2-e146-4e83-a85b-2504f537e1a1" />


### <img width="483" height="431" alt="image" src="https://github.com/user-attachments/assets/eabe8b28-4e89-456f-8422-9272c6d0184d" />


### <img width="508" height="471" alt="image" src="https://github.com/user-attachments/assets/3b279cbb-1bf5-4d0a-8590-2ac7c0e2bc45" />


### <img width="486" height="421" alt="image" src="https://github.com/user-attachments/assets/a3397c1f-c564-4e77-8b98-7978d4d21b6c" />


### <img width="483" height="425" alt="image" src="https://github.com/user-attachments/assets/5e287fe6-bac1-43a7-a1d9-c49ba4cb3d2b" />


### <img width="480" height="496" alt="image" src="https://github.com/user-attachments/assets/e95bb0f8-b10b-4dd9-b211-796549e426e5" />


### <img width="484" height="409" alt="image" src="https://github.com/user-attachments/assets/f1a272e7-d63f-463c-ad07-c613040b4723" />


### <img width="483" height="394" alt="image" src="https://github.com/user-attachments/assets/de3efc5b-99cf-4c33-87e8-b76c75e1d836" />


### <img width="484" height="435" alt="image" src="https://github.com/user-attachments/assets/d9841932-6233-4f1d-9061-85602cdec0af" />





