## Nombre del grupo: ByteMeow

---

## Integrantes del grupo

| Nombre completo | Codigo | Correo institucional |
|-----------------|--------|----------------------|
| Yeremy Vega Pineda | 20242020233 | yevegap@udistrital.edu.co |
| Stefany Daniela Morales Marquez (Lider) | 20242020238 | sdmoralesm@udistrital.edu.co |
| Juan Pablo Rincon Romero | 20231020101| jprinconr@udistrital.edu.co |
| Edgar Andrés Ángel Pulido | 20232020133| eaangelp@udistrital.edu.co |
| Raul Andrés Diaz Losada  | 20232020058| radiazl@udistrital.edu.co |

---

## Reglas de funcionamiento del equipo

1. Todos los integrantes del equipo deben participar activamente en las actividades y entregables asignados.

2. Cada integrante es responsable de cumplir con las tareas que le sean asignadas dentro de los plazos establecidos.

3. El equipo mantendra una comunicacion respetuosa y clara para coordinar el trabajo y resolver dudas.

4. Las reuniones acordadas deberan atenderse con puntualidad o avisar con anticipacion en caso de no poder asistir.

5. El trabajo entregado debe cumplir con los criterios de calidad definidos por el equipo y la asignatura.

6. Cualquier inconveniente que afecte el desarrollo del proyecto debe comunicarse oportunamente al equipo o al lider.

## Entidades e Implementación

|Entidad | Responsable de la implementación|
|--------|---------------------------------|
|User | Yeremy Vega Pineda|
|Shelter | Yeremy Vega Pineda|
|Pet | Yeremy Vega Pineda|
|Veteninarian | Yeremy Vega Pineda|
|MedicalHistory | Stefany Daniela Morales Marquez|
|MedicalEvent | Stefany Daniela Morales Marquez|
|VaccinationRecord | Stefany Daniela Morales Marquez|
|Vaccine | Stefany Daniela Morales Marquez|
|Adopter | Juan Pablo Rincon Romero|
|Adoption | Juan Pablo Rincon Romero|
|TrialCohabitation | Juan Pablo Rincon Romero|
|Report | Edgar Andrés Ángel Pulido|
|AdoptionRequest | Edgar Andrés Ángel Pulido|
|AdoptionFollowUp | Edgar Andrés Ángel Pulido|
|Notification | Raul Andrés Diaz Losada|
|Message | Raul Andrés Diaz Losada|
|Review | Raul Andrés Diaz Losada|
|SherlterEvent | Raul Andrés Diaz Losada|

##Reglas de Negocio
|Endidad/Asociación|Método|Regla|Responsable|
|------------------|------|-----|-----------|
|UserEntity | Create | No pueden existir dos personas registradas con el mismo correo electrónico. | Yeremy Vega|
|EJEMPLO: |   | Si "pepe@correo.com" ya existe, el sistema rechaza un nuevo registro con ese mismo email. |   |
|UserEntity | Create/Update | El nombre, correo, teléfono y contraseña son obligatorios. No pueden quedar en blanco. | Yeremy Vega|
|EJEMPLO: |   | Si se intenta registrar un adoptante sin poner su teléfono, el sistema mostrará un error de campo obligatorio. |  |
|UserEntity | Create/Update | El correo debe tener un @ válido y el teléfono solo debe llevar números (10 digitos). | Yeremy Vega|
|EJEMPLO: |   | Si el usuario escribe "Teléfono: ABC123", el sistema no le permite guardar el perfil hasta que sean solo números. |  |
|UserEntity | Create/Update | La password debe tener minimo 8 caracteres | Yeremy Vega|
|EJEMPLO |   | Si el usuario tiene “123” como contraseña no se le va a aceptar |  |
|UserEntity | Delete | No se puede eliminar un usuario si tiene un proceso activo en el momento | Yeremy Vega|
|EJEMPLO: |   | SI un User Veterinario tiene un proceso de asignacion de vacunacion a una mascota no se puede eliminar |  |
|ShelterEntity | Create | El name y el email no pueden ser nulos y deben ser unicos | Yeremy Vega|
|EJEMPLO: |   | Si "Patitas" ya está registrado con "contacto@sanroque.com", el sistema rechaza una nueva cuenta con esos mismos datos. |  |
|ShelterEntity | Create/Update | Es obligatorio poner en qué ciudad está el refugio. | Yeremy Vega|
|EJEMPLO: |   | Si se intenta guardar el perfil del refugio sin seleccionar "Bogotá" o "Medellín", el sistema no te permite continuar. |  |
|ShelterEntity | Create/Update | El refugio debe subir al menos una foto o video de sus instalaciones. | Yeremy Vega|
|EJEMPLO: |   | Si al registrar el refugio, si el campo de fotos está vacío, el sistema mostrará un aviso indicando que es necesario subir una imagen |  |
|ShelterEntity | Delete | No se puede eliminar un Shelter si hay mascotas que pertenecen al mismo, para eso se deben mover las mascotas a otro Shelter | Yeremy Vega|
|EJEMPLO: |   | Si el refugio “Patitas” tiene un gato “Michi”, no se permite eliminar “Patitas” |  |
|ShelterEntity | Delete | No se puede eliminar un Shelter si hay eventos NO FINALIZADOS que pertenecen al mismo | Yeremy Vega|
|EJEMPLO: |   | “Si el refugio “Patitas” tiene un evento “donaciones” en proceso y no ha terminado entonces no se puede eliminar |  |
|PetEntity | Create | No puede existir una mascota sin nombre, especie o raza. | Yeremy Vega|
|EJEMPLO: |   | Si se intenta registrar un animal sin especificar que es un "Perro" de raza "Labrador", el sistema bloquea el registro. |  |
|PetEntity | Create/Update | Los campos de descripción física (sexo, edad y tamaño) son obligatorios para completar el perfil. | Yeremy Vega|
|EJEMPLO: |   | Al editar la mascota, si dejas el campo "Sexo" vacío, el sistema no permite actualizar el perfil hasta que se defina. |  |
|PetEntity | Create | Es obligatorio escribir cómo llegó al refugio (si fue rescatada o nació ahí). | Yeremy Vega|
|EJEMPLO: |   | Si al crear el perfil, el sistema exige llenar el campo de "Historia de llegada" para dar transparencia al adoptante. |  |
|PetEntity | Create/Update | Se debe marcar si se lleva bien con niños, otros perros y cuánto espacio necesita. | Yeremy Vega|
|EJEMPLO: |   | Si el perfil no aclara si el perro es "Apto para niños", no aparecerá en los resultados de búsqueda de familias. |  |
|PetEntity | Update | El status solo puede cambiar siguiendo la lógica del proceso (ej. de Disponible a Adoptado). | Yeremy Vega|
|EJEMPLO: |   | Si intentas pasar a una mascota de "Disponible" a "Adoptado", el sistema verifica internamente que el cambio de estado sea válido. |  |
|VeterinarianEntity | Create | Es obligatorio poner qué especialidad tiene el veterinario. | Yeremy Vega|
|EJEMPLO: |   | Al registrar al Dr. Pérez, el sistema obliga a escribir si es "Cirujano" o "Médico General" para completar el perfil. |  |
|VeterinarianEntity | Delete | No permite borrar al veterinario si tiene registros en el historial médico o de vacunas. | Yeremy Vega|
|EJEMPLO |   | Si veterinario “1” tiene un encargado el historial medico de “Michi” no se le puede eliminar |  |
|VeterinarianEntity | Create/Update | No puede existir un veterinario sin sus horarios de atención definidos. | Yeremy Vega|
|EJEMPLO: |   | Si intentas guardar el perfil sin marcar los días disponibles, el sistema no permite finalizar el registro. |  |
|AdopterEntity | Create | El campo tiene otras mascotas debe ser un valor booleano (true/false), no puede quedar indefinido. | Juan Rincon|
|Ejemplo: |   | Si al registrar un adoptante el campo hasOtherPets queda sin marcar, el sistema muestra un error solicitando que indique si tiene otras mascotas. |  |
|AdopterEntity | Create | El campo tiene niños debe ser un valor booleano (true/false), no puede quedar indefinido. | Juan Rincon|
|Ejemplo: |   | Si el adoptante no especifica si tiene hijos en casa, el sistema impide completar el registro. |  |
|AdopterEntity | Delete | No se puede eliminar un adoptante si tiene solicitudes de adopción pendientes o en proceso. | Juan Rincon|
|Ejemplo: |   | Si el adoptante "Juan Pérez" tiene una solicitud pendiente para adoptar a "Firulais", el sistema no permite eliminar su cuenta hasta que se resuelva la solicitud. |  |
|AdopterEntity | Create/Update | El campo tipo de vivienda no puede estar vacio o nulo. | Juan Rincon|
|Ejemplo: |   | Si se intenta guardar el perfil sin seleccionar un tipo de vivienda, el sistema muestra un error de campo obligatorio. |  |
|AdoptionEntity | Create | La fecha de adopcion es obligatoria y no puede estar vacia. | Juan Rincon|
|Ejemplo: |   | Si se intenta crear una adopcion sin especificar la fecha, el sistema muestra un error de campo obligatorio. |  |
|AdoptionEntity | Delete | No se puede eliminar una adopción si tiene seguimientos asociados. | Juan Rincon|
|Ejemplo: |   | Si la adopción de "Luna" tiene 3 visitas de seguimiento registradas, el sistema impide eliminar el registro de adopción para mantener la trazabilidad. |  |
|AdoptionEntity | Create/Update | El campo notes puede ser opcional, pero si se ingresa no puede exceder los 500 caracteres. | Juan Rincon|
|Ejemplo: |   | Si el usuario escribe una nota con 600 caracteres, el sistema trunca o muestra un error de límite excedido. |  |
|AdoptionEntity | Update | Una vez registrada la adopción, la fecha de adopción no puede ser modificada. | Juan Rincon|
|Ejemplo: |   | Si se intenta cambiar la fecha de una adopción ya registrada de "10 de marzo" a "5 de marzo", el sistema bloquea la edición de ese campo. |  |
|TrialCohabitationEntity | Create | La fecha de inicio es obligatoria y no puede estar vacia. | Juan Rincon|
|Ejemplo: |   | Si se intenta crear una convivencia sin especificar cuando inicia, el sistema muestra un error de campo obligatorio. |  |
|TrialCohabitationEntity | Create | La fecha de fin es obligatoria y no puede estar vacia. | Juan Rincon|
|Ejemplo: |   | Si se intenta registrar una convivencia sin definir cuando termina el periodo de prueba, el sistema no permite guardar. |  |
|TrialCohabitationEntity | Delete | No se puede eliminar una convivencia de prueba si está actualmente en curso. | Juan Rincon|
|Ejemplo: |   | Si la convivencia de "María" con "Firulais" aún no ha llegado a su fecha de fin, el sistema impide eliminar el registro. |  |
|TrialCohabitationEntity | Create/Update | El campo resultado solo acepta valores del catálogo. | Juan Rincon|
|Ejemplo: |   | Si se intenta guardar el resultado como "Mas o menos", el sistema rechaza el valor por no estar en la lista permitida. |  |
|TrialCohabitationEntity | Update | El campo resultado solo puede cambiar de "En Proceso" a "Exitosa", "Fallida" o "Cancelada", no al reves. | Juan Rincon|
|Ejemplo: |   | Si una convivencia ya fue marcada como "Exitosa", no se puede volver a cambiar a "En Proceso". |  |
|MedicalHistoryEntity | Create | No se puede crear una historia médica si la mascota ya tiene una asignada. | Stefany Morales|
|Ejemplo: |   | Si se intenta crear una historia para una mascota qué ya tienen ID  asignado, el sistema arroja un error. |  |
|MedicalHistoryEntity | Delete | Al eliminar un historial médico, se eliminan los eventos y vacunas asociados. | Stefany Morales|
|Ejemplo: |   | Al borrar el historial de la mascota “Luna”, el sistema limpia en cascada sus vacunas y cirugías revisas. |  |
|MedicalEventEntity | Create | Un evento médico debe estar asociado a una historia médica existente. | Stefany Morales|
|Ejemplo: |   | Si se intenta registrar una consulta o cirugía previa sin haber seleccionado previamente la historia clínica de la mascota, el sistema impedirá guardar el registro para evitar datos huérfanos. |  |
|MedicalEventEntity | Create | No se puede modificar la fecha de un evento posterior a su creación. | Stefany Morales|
|Ejemplo: |   | Si una cirugía fue registrada con fecha de hoy, el sistema no permitirá que el usuario edite este campo. |  |
|VaccinationRecordEntity | Create/ | La fecha de la próxima dosis debe ser posterior a la fecha de aplicación | Stefany Morales|
|Ejemplo: |   | Si al registrar una vacuna se coloca que se aplicó hoy y se venció ayer, el sistema muestra un aviso de error en fechas. |  |
|VaccinationRecordEntity | Create/update | Todo registro de vacunas debe estar asociado a una vacuna existente en el catálogo. | Stefany Morales|
|Ejemplo: |   | Si no seleccionas una vacuna del listado (ej: Parvovirus), no se permite guardar el registro en la historia médica. |  |
|VaccineEntity | Create | El nombre de la vacuna no puede ser nulo o vacío. | Stefany Morales|
|Ejemplo: |   | Si se intenta guardar una vacuna sin nombre (ej: Rabia) o con validez 0, el sistema bloquea el registro. |  |
|VaccineEntity | Create | La validez en meses debe ser un número mayor a cero. | Stefany Morales|
|Ejemplo: |   | Si se intenta registrar una vacuna con un tiempo de validez de 0 o -1 meses (ej: una vacuna que "no dura" o "vence antes de ponerse"), el sistema impedirá el registro y mostrará una alerta de validación. |  |
|NotificationEntity | Create | No se puede crear una notificación sin un usuario destinatario. | Raul Andres|
|Ejemplo: |   | Si se intenta enviar una notificación sin un destinatario existente, el sistema impide la acción y muestra un error. |  |
|MessageEntity | Create | Todo mensaje debe tener un remitente, destinatario y contenido | Raul Andres|
|Ejemplo: |   | Si el usuario intenta enviar un mensaje sin texto, el sistema muestra un error de campo obligatorio. |  |
|MessageEntity | Delete | Solo el remitente puede eliminar el mensaje | Raul Andres|
|Ejemplo: |   | Si el destinatario intenta borrar el mensaje recibido, el sistema le denegará el permiso, ya que solo el autor puede hacerlo. |  |
|ReviewEntity | Create | La reseña solo se puede crear si el usuario ha completado un proceso de adopción o interactuado formalmente con el refugio. | Raul Andres|
|Ejemplo: |   | Un usuario que adoptó una mascota en el refugio "Patitas" califica su experiencia con 5 estrellas. |  |
|ReviewEntity | Update | Solo el autor de la reseña puede modificar su comentario o calificación | Raul Andres|
|Ejemplo: |   | Si un administrador intenta cambiar el texto de una queja escrita por un usuario, el sistema muestra un error en la edición por falta de autoría. |  |
|ShelterEventEntity | Update | Solo los administradores o el personal del refugio responsable del evento pueden modificar sus detalles. | Raul Andres|
|Ejemplo: |   | Si se intenta cambiar la fecha de una "Feria de Adopción", el sistema verifica que quien edita pertenezca al refugio organizador. |  |
|ReportEntity | Create | Todo reporte debe indicar el usuario reportado y el motivo | Edgar Angel|
|ReportEntity | Create | El motivo del reporte no puede estar vacío | Edgar Angel|
|Ejemplo: |   | Si un usuario intenta reportar a otro pero deja el cuadro de texto de "Motivo" en blanco, el sistema no permite enviar la denuncia. |  |
|ReportEntity | Update | Solo los administradores pueden cambiar el estado del reporte (pendiente, revisado y resuelto) | Edgar Angel|
|Ejemplo: |   | Si un usuario común intenta marcar su propio reporte como "Resuelto", el sistema deniega el acceso por falta de permisos administrativos. |  |
|AdoptionRequestEntity | Create | Solo se puede crear una solicitud si la mascota está en estado disponible | Edgar Angel|
|Ejemplo: |   | Si intentas solicitar a "Michi", pero "Michi" ya aparece como "Adoptado", el botón de solicitud desaparecerá o mostrará un error. |  |
|AdoptionRequestEntity | Create | Un adoptante no puede enviar múltiples solicitudes activas para la misma mascota | Edgar Angel|
|Ejemplo: |   | Si ya enviaste una solicitud por el perro "Firulais" y está pendiente, el sistema te impedirá enviar una segunda solicitud por el mismo perro. |  |
|AdoptionRequestEntity | Update | El estado de la solicitud solo se puede cambiar a aprobada o rechazada por el refugio | Edgar Angel|
|Ejemplo: |   | Un adoptante no puede "auto-aprobar" su solicitud; solo el refugio dueño de la mascota tiene el permiso para cambiar ese estado. |  |
|AdoptionFollowUp | Create | Solo se puede crear un seguimiento si la adopción ya fue completada | Edgar Angel|
|Ejemplo: |   | No se puede registrar una visita de seguimiento para una mascota que todavía está en el refugio esperando ser adoptada. |  |
|AdoptionFollowUp | Create | Debe registrarse la fecha del seguimiento y comentarios del refugio | Edgar Angel|
|Ejemplo: |   | Si el encargado olvida poner la fecha de la visita o no escribe observaciones sobre el estado de la mascota, el registro no se guarda. | |
|AdoptionFollowUp | Update | Solo el refugio o administrador puede modificar el seguimiento | Edgar Angel|
|Ejemplo: |   | El adoptante puede ver el seguimiento, pero si intenta editar los comentarios hechos por el refugio, el sistema bloqueará la edición. |  |