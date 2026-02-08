<img width="884" height="891" alt="image" src="https://github.com/user-attachments/assets/0358451b-5011-45d5-bcb5-98570b40829b" />

## Glosario de terminos
User: Clase base que contiene la información de acceso y contacto. De ella heredan Adopter y Veterinarian.

Pet: El núcleo del sistema. Almacena características físicas, de temperamento y estado de disponibilidad.

Shelter: Entidad que administra las mascotas, los veterinarios asignados y genera reportes operativos.

AdoptionRequest: Documento inicial donde el adoptante manifiesta interés. Actúa como un "filtro" antes de pasar a fases más serias.

TrialCohabitation: Un periodo temporal donde la mascota vive con el adoptante para evaluar la compatibilidad antes de la adopción definitiva.

Adoption: El registro legal y final del proceso de transferencia de la mascota.

AdoptionFollowUp: Proceso de control posterior a la adopción para asegurar el bienestar de la mascota en su nuevo hogar.

MedicalHistory / MedicalEvent / VaccinationRecord: Bloque encargado de la salud. Registra desde antecedentes hasta eventos médicos específicos y el calendario de vacunas.

User: Almacena los datos básicos de identidad (ID, nombre, correo, teléfono) y las funciones de acceso (login/logout) que comparten tanto los adoptantes como los veterinarios.

Adopter: Representa a la persona interesada en adoptar. Incluye atributos específicos para evaluar su perfil, como el tipo de vivienda, si tiene hijos o si posee otras mascotas.

Event: Se utiliza para la planificación de actividades generales (como ferias de adopción o visitas). Permite programar fechas, descripciones y ubicaciones.

Report: Es la entidad encargada de consolidar información. Se genera a partir de la actividad del refugio o eventos específicos para la toma de decisiones.

Messages: Gestiona la comunicación interna del sistema. Registra el contenido, la fecha, quién lo envió y si el mensaje ya fue leído por el receptor.

Vaccine: Define los tipos de vacunas disponibles (nombre) y los campos críticos para la salud de la mascota, como la fecha de aplicación y la fecha de la próxima dosis necesaria.

### Relaciones
Herencia (Flechas con triángulo blanco): Indica que un Veterinario y un Adoptante son tipos de Usuarios, compartiendo sus atributos base (email, login).

Composición (Rombo negro): Indica una relación de propiedad fuerte. Por ejemplo, un Shelter "posee" sus Pets. Si el refugio desaparece en el sistema, la gestión de esas mascotas queda huérfana.

Agregación (Rombo blanco): Una relación de "tiene un", pero más flexible. Una MedicalHistory agrega MedicalEvents.

Asociación Directa (Líneas simples): Conexiones operativas. Por ejemplo, un Veterinarian realiza un AdoptionFollowUp o está asignado a un Shelter.

## Preguntas

Jerarquía de Usuarios: ¿Un Veterinario puede ser también un Adoptante? Actualmente, el modelo los separa. Si un veterinario quiere adoptar, ¿tendría que crear una cuenta diferente?

Gestión de Mensajes: La clase Messages está vinculada al userId. ¿Los mensajes son solo entre Usuarios y el Refugio, o pueden chatear el Adoptante y el Veterinario directamente?

Reglas de la Prueba de Convivencia: En TrialCohabitation, ¿qué sucede si el resultado es negativo? ¿El sistema dispara automáticamente un cambio de estado en la mascota a "Disponible" nuevamente?

Propiedad de los Reportes: La clase Report está conectada a Shelter y Event. ¿Quién tiene permiso para generar qué reportes? ¿El adoptante tiene acceso a reportes médicos detallados o solo a una versión simplificada?

Multi-refugio: El modelo sugiere que una Pet pertenece a un Shelter. ¿Existe la posibilidad de que una mascota sea trasladada entre refugios? (Esto afectaría la relación de composición).