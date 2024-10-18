##  1.1.Proposito

***
El objetivo de este documento es dar a conocer nuestro sistema llamado JobScope la manera en la que va a trabajar el sistema, los requisitos del sistema tanto funcionales como no funcionales, el flujo de datos etc.. 

***
### JoeScope
La plataforma JoeScope se podria conciderar como una herramienta digital avanzadas diseñadas para mejorar la interacción y el crecimiento profesional de sus usuarios.
* Conexiones Profesionales: Estas plataformas actúan como un punto de encuentro donde los profesionales pueden conectarse con otros en su industria. No solo permiten crear conexiones directas, sino que también ayudan a expandir la red de contactos al conectar con amigos de amigos, lo que amplía las oportunidades laborales y de colaboración.

* Aprendizaje Continuo: Ofrecen acceso a una variedad de recursos educativos, como cursos en línea, seminarios web y artículos especializados. Esto permite a los usuarios mantenerse actualizados con las últimas tendencias y habilidades necesarias en su campo, apoyando su crecimiento y desarrollo profesional a lo largo del tiempo.

* Construcción de Imagen Profesional: Ayudan a los usuarios a crear y mantener un perfil profesional que destaque sus habilidades, logros y experiencias. Este perfil actúa como una tarjeta de presentación digital, esencial para destacarse en un entorno laboral competitivo.

* Búsqueda de Empleo: Funcionan como un puente entre quienes buscan empleo y las empresas que buscan talento. Utilizan algoritmos para emparejar de manera efectiva las habilidades de los candidatos con las necesidades de los empleadores, haciendo que el proceso de encontrar trabajo sea más eficiente.

* Colaboración y Conocimiento Compartido: Fomentan la colaboración entre profesionales de diferentes áreas y lugares, permitiendo participar en proyectos conjuntos, discusiones y grupos de interés que enriquecen el intercambio de ideas y promueven la innovación.

***
##  1.2.Convenciones del Documento

***
Aqui

***

## 1.3.Audiencia Destinada y Sugerencias de Lectura
***

Aqui

***
## 1.4.Requrimientos del Sistema

***
## Requerimientos Funcionales

### Registro y Autenticación de Usuario:
* RQMF1: Los usuarios deben poder registrarse utilizando su dirección de correo electrónico y número de teléfono 
* RQMF2: Los usuarios deben poder registrarse utilizando sus cuentas de redes sociales (opcional). 
* RQMF3: El usuario podra iniciar sesion 
* RQMF4: Implementar sistema de recuperación de contraseñas.
### Perfil de Usuario:  
* RQMF5: Los usuarios deben poder crear un perfil profesional que incluya información personal, experiencia laboral, educación, habilidades, * * certificaciones o títulos. 
* RQMF6: Los usuarios deben poder editar la información personal de un perfil profesional.  
* RQMF7: Los usuarios deben poder eliminar la información personal de un perfil profesional. 
* RQMF8: Los usuarios deben poder editar la experiencia laboral de un perfil profesional.  
* RQMF9: Los usuarios deben poder eliminar la experiencia laboral de un perfil profesional. 
* RQMF10: Los usuarios deben poder editar la educación de un perfil profesional. 
* RQMF11: Los usuarios deben poder editar las habilidades de un perfil profesional. 
* RQMF12: Los usuarios deben poder eliminar las habilidades de un perfil profesional. 
* RQMF13: Los usuarios deben poder editar las certificaciones o títulos de un perfil profesional. 
* RQMF14: Los usuarios deben poder eliminar las certificaciones o títulos de un perfil profesional. 
* RQMF15: Permitir la carga de una foto de perfil. 
* RQMF16: Permitir eliminar foto de perfil. 
* RQMF17: Permitir la carga de un banner personalizado. 
* RQMF18: Permitir eliminar banner personalizado. 
* RQMF19: Los usuarios deben poder crear una breve descripción acerca del perfil. 
* RQMF20: Los usuarios deben tener la opción de poder eliminar el perfil. 
### Conexiones y Red de Contactos: 
* RQMF21: Implementar un sistema de conexiones que permita a los usuarios enviar solicitudes de conexión. 
* RQMF22: Implementar un sistema de conexiones que permita a los usuarios recibir solicitudes de conexión. 
* RQMF23: Implementar un sistema de conexiones que permita a los usuarios aceptar solicitudes de conexión 
* RQMF24: Implementar un sistema de conexiones que permita a los usuarios denegar solicitudes de conexión 
* RQMF25: Implementar un sistema de conexiones que permita a los usuarios eliminar solicitudes de conexión 
* RQMF26: Los usuarios deben poder gestionar sus conexiones de sus contactos en un feed (Feed: Un feed es una fuente de información que se actualiza constantemente y se muestra en orden cronológico inverso) de noticias. 
* RQMF27: Los usuarios deben poder ver las actualizaciones de sus contactos en un feed de noticias. 
### Publicaciones y Contenido: 
* RQMF28: Permitir a los usuarios crear actualizaciones de estado. 
* RQMF29: Permitir a los usuarios crear artículos. 
* RQMF30: Permitir a los usuarios editar sus artículos. 
* RQMF31: Permitir a los usuarios eliminar sus artículos.  
* RQMF32: Permitir a los usuarios compartir contenido multimedia (imágenes). 
* RQMF33: Permitir a los usuarios compartir contenido multimedia (videos). 
* RQMF34: Permitir a los usuarios compartir contenido multimedia (documentos). 
* RQMF35: Permitir al usuario eliminar contenido multimedia que hayan compartido (imágenes, videos, documentos) 
* RQMF36: Permitir a los usuarios publicar actualizaciones de estado. 
* RQMF37: Permitir a los usuarios publicar artículos. 
* RQMF38: Permitir a los usuarios editar artículos 
* RQMF39: Permitir a los usuarios eliminar artículos 
* RQMF40: Implementar una funcionalidad de “me gusta”. 
* RQMF41: Implementar una funcionalidad de “no me gusta”. 
* RQMF42: Implementar una funcionalidad de comentar en publicaciones. 
### Búsqueda y Exploración de Perfiles: 
* RQMF43: Implementar un motor de búsqueda para que los usuarios puedan buscar perfiles. 
* RQMF44: Implementar un motor de búsqueda para que los usuarios puedan buscar empresas. 
* RQMF45: Implementar un motor de búsqueda para que los usuarios puedan buscar ofertas de empleo. 
* RQMF46: Los resultados de búsqueda deben ser filtrables por ubicación. 
* RQMF47: Los resultados de búsqueda deben ser filtrables por industria. 
* RQMF48: Los resultados de búsqueda deben ser filtrables por nivel de experiencia.
### Ofertas de Empleo: 
* RQMF49: Permitir a las empresas publicar ofertas de empleo. 
* RQMF50: Permitir a las empresas editar ofertas de empleo. 
* RQMF51: Permitir a las empresas eliminar ofertas de empleo.  
* RQMF52: Permitir a los usuarios postularse a estas ofertas. 
* RQMF53: Implementar una sección para que los usuarios puedan ver sus postulaciones. 
* RQMF54: Implementar una sección para que los usuarios puedan gestionar sus postulaciones.  
### Mensajería y Notificaciones: 
* RQMF55: Implementar un sistema de mensajería para que los usuarios puedan comunicarse directamente con sus conexiones. 
* RQMF56: Notificaciones en tiempo real sobre nuevas solicitudes de conexión. 
* RQMF57: Notificaciones en tiempo real sobre nuevas solicitudes de mensajes. 
* RQMF58: Notificaciones en tiempo real sobre nuevas actualizaciones relevantes. 
### Privacidad y Configuración de la Cuenta: 
* RQMF59: Permitir a los usuarios ajustar la privacidad de su perfil.  
* RQMF60: Decidir quién puede ver la información del usuario.  
* RQMF61: Los usuarios deben poder gestionar sus configuraciones de cuenta. 
* RQMF62: Los usuarios deben poder gestionar sus configuraciones de notificaciones.  
### Integración con Otras Plataformas: 
* RQMF63: Integrar la plataforma con servicios de terceros para importación de datos de portafolios de trabajo.  
* RQMF64: Integrar la plataforma con servicios de terceros para importación de certificaciones profesionales. 
* RQMF65: Implementar opciones para compartir perfiles. 
* RQMF66: Implementar opciones para compartir contenido de otras redes sociales. 

***


 ## Requerimientos no Funcionales
* RQMNF01: El sistema debe ser escalable para manejar un número creciente de usuarios. 
* RQMNF02:El sistema debe ser escalable para manejar un número creciente datos. 
* RQMNF03:Debe incluir mecanismos para la protección de datos. 
* RQMNF04:Debe incluir mecanismos para la seguridad de la información personal.  
* RQMNF05:Diseñar una interfaz de usuario amigable. 
* RQMNF06:Diseñar una interfaz de usuario adaptable a dispositivos móviles.  
* RQMNF06:Diseñar una interfaz de usuario adaptable a dispositivos de escritorio. 
* RQMNF08:El sistema debe ser capaz de usar filtros de acuerdo con las necesidades del usuario.
* RQMNF07:El sistema debe tener un soporte tecnico.
* RQMNF08:El sistema se actualizara de manera constante
* RQMNF09:Validar si las cuentas de redes enlazadas existen 
* RQMNF10:Validar si el numero registrado por el usuario ya esta registrado en la plataforma
* RQMNF11:Validar si el correo enlazado pertenece al usuario atraves de un correo electronico
* RQMNf12:Validar si el numero enlazado pertenece al usuario

***



 

 