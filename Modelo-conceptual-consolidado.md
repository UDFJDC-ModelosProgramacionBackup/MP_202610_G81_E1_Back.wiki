# Diagrama UML en Grupo

> [!IMPORTANT]
> El diagrama UML fue diseñado utilizando [Moqups](https://app.moqups.com/).
> La herramienta permitio modelar de forma colaborativa las relaciones estructurales y los modulos funcionales del sistema.

**Dar click a la imagen para dirigirse al diagrama**
<a href="https://app.moqups.com/SWdosgvuqONGumKYGBLk4fKADCa8lw0I/view/page/a8bfb0d3e" target="_blank">
  <img width="1025" height="573" alt="image" src="https://github.com/user-attachments/assets/24db4fda-079b-4594-924f-6c3a0f2b0cee" />
</a>
<a href="https://app.moqups.com/SWdosgvuqONGumKYGBLk4fKADCa8lw0I/view/page/a8bfb0d3e" target="_blank">
  <img width="1274" height="799" alt="image" src="https://github.com/user-attachments/assets/d7106e58-1e7e-43ca-a135-0a7dae6ef238" />
</a>
<a href="https://app.moqups.com/SWdosgvuqONGumKYGBLk4fKADCa8lw0I/view/page/a8bfb0d3e" target="_blank">
  <img width="1264" height="656" alt="image" src="https://github.com/user-attachments/assets/7c1f47af-42d7-4f7d-82a7-5fd1c925544e" />
</a>



# Glosario del Modelo de Datos
## Sistema de Adopcion de Mascotas

---

# 1. Modulo de Actores y Comunicacion

## `User` (Usuario) — <<abstract>>
Clase base abstracta que centraliza la identidad, autenticacion y operaciones comunes del sistema (`login`, `logout`, `updateProfile`).
Define la estructura comun para los distintos roles.

---

## `Adopter` (Adoptante)
Especializacion de `User`.
Representa al usuario interesado en adoptar una mascota.

Atributos clave de idoneidad del hogar:
- `housingType`
- `hasChildren`
- `hasOtherPets`

Permite:
- Solicitar adopciones
- Iniciar convivencias de prueba
- Recibir notificaciones
- Publicar resenas

---

## `Veterinarian` (Veterinario)
Profesional del refugio responsable del control sanitario.

Funciones principales:
- Registrar eventos medicos
- Aplicar vacunas
- Realizar seguimiento post-adopcion
- Actualizar historial clinico

---

## `Shelter` (Refugio)
Entidad administrativa que gestiona:

- Inventario de mascotas
- Equipo veterinario
- Solicitudes de adopcion
- Eventos publicos
- Reportes estadisticos

Representa el eje organizativo del sistema.

---

## `Message` (Mensaje)
Entidad de comunicacion asincrona entre `Adopter` y `Shelter`.

Incluye:
- `content`
- `timestamp`
- `isRead`

Permite coordinar visitas, resolver dudas y mantener comunicacion formal durante el proceso de adopcion.

---

## `Notification` (Notificacion)
Entidad generada automaticamente por el sistema.

Se utiliza para:
- Recordatorios de vacunacion
- Avisos de seguimiento
- Alertas de fin de convivencia de prueba
- Confirmaciones de eventos

Incluye:
- `type`
- `message`
- `date`
- `status`

Se asocia a `User`.

---

## `Review` (Resena)
Valoracion publica realizada por un adoptante sobre una mascota adoptada.

Incluye:
- `rating`
- `comment`
- `date`

Permite fortalecer la transparencia y generar confianza en futuros adoptantes.

# Clases Agregadas por Aplicacion del Patron Strategy

---

## `ReportStrategy` — <<interface>>
Interfaz que define el comportamiento variable para la generacion de reportes.

Metodo:
- `generate(report : Report)`

Permite desacoplar la logica de generacion del tipo de reporte concreto.

---

## `AdoptionStatisticsStrategy`
Implementacion concreta de `ReportStrategy`.

Genera reportes estadisticos relacionados con:
- Adopciones exitosas
- Tasa de retorno
- Tendencias por periodo

---

## `MedicalEventReportStrategy`
Implementacion concreta de `ReportStrategy`.

Genera reportes enfocados en:
- Eventos medicos registrados
- Frecuencia de enfermedades
- Historial clinico agregado

---

## `EventReportStrategy`
Implementacion concreta de `ReportStrategy`.

Genera reportes relacionados con:
- Eventos organizados por el refugio
- Participacion
- Impacto en adopciones

---

## `AdoptionRequestStrategy` — <<interface>>
Interfaz que define el algoritmo de evaluacion de una solicitud de adopcion.

Metodo:
- `evaluate(request : AdoptionRequest) : boolean`

Permite modificar los criterios de aprobacion sin alterar la clase principal.

---

## `StandardEvaluationStrategy`
Implementacion concreta de `AdoptionRequestStrategy`.

Evalua la solicitud segun criterios basicos:
- Tipo de vivienda
- Presencia de ninos
- Otras mascotas

---

## `StrictEvaluationStrategy`
Implementacion concreta de `AdoptionRequestStrategy`.

Aplica criterios mas exigentes para mascotas con necesidades especiales.

---

## `NotificationStrategy` — <<interface>>
Interfaz que define el mecanismo de envio de notificaciones.

Metodo:
- `send(notification : Notification)`

Permite cambiar el canal de comunicacion sin modificar la clase `Notification`.

---

## `EmailNotificationStrategy`
Implementacion concreta de `NotificationStrategy`.

Envio de notificaciones mediante correo electronico.

---

## `InAppNotificationStrategy`
Implementacion concreta de `NotificationStrategy`.

Envio de notificaciones internas dentro de la plataforma.

---

## `SmsNotificationStrategy`
Implementacion concreta de `NotificationStrategy`.

Envio de notificaciones mediante mensaje de texto.


---

# 2. Modulo de Identidad y Salud Animal

## `Pet` (Mascota)
Entidad central del sistema.

Contiene:
- Informacion basica (nombre, especie, raza, edad, sexo, tamano)
- `temperament`
- `specialNeeds`
- `activityLevel`
- `origin`
- `goodWithKids`
- `goodWithPets`
- `spaceRequired`

Representa el perfil completo disponible para adopcion.

---

## `MedicalHistory` (Historial Medico)
Componente compuesto de `Pet`.

Agrupa:
- Condicion de llegada
- Estado de esterilizacion
- Fecha del ultimo control
- Eventos medicos
- Registro de vacunacion

---

## `MedicalEvent` (Evento Medico)
Registro clinico significativo como:

- Cirugias
- Accidentes
- Enfermedades
- Diagnosticos relevantes

---

## `VaccinationRecord` (Registro de Vacunas)
Registro individual de aplicacion de vacunas dentro del historial medico.

---

## `Vaccine` (Vacuna)
Definicion tecnica del biologico aplicado:

- `name`
- `applicationDate`
- `nextDoseDate`

---

# 3. Modulo de Procesos de Adopcion

## `AdoptionRequest` (Solicitud de Adopcion)
Solicitud formal realizada por un adoptante.
Puede ser aprobada o rechazada por el refugio.

---

## `TrialCohabitation` (Convivencia de Prueba)
Periodo temporal evaluativo con:

- `startDate`
- `endDate`
- `result`

Permite decidir si la adopcion procede.

---

## `Adoption` (Adopcion)
Formalizacion del proceso.

Incluye:
- Estado
- Fecha
- Registro historico
- Gestion de retornos

Permite mantener trazabilidad completa del ciclo de vida de la mascota.

---

## `AdoptionFollowUp` (Seguimiento de Adopcion)
Modulo de monitoreo posterior a la adopcion.

Incluye:
- Frecuencia de control
- Observaciones
- Veterinario asignado

Garantiza el bienestar continuo del animal.

---

## `Event` (Evento)
Actividad organizada por el refugio:

- Ferias de adopcion
- Jornadas de vacunacion
- Talleres educativos

---

## `Report` (Reporte)
Herramienta de analisis y control.

Permite generar metricas sobre:
- Adopciones exitosas
- Retornos
- Eventos medicos
- Actividades del refugio

---

# Relaciones del Modelo de Datos

| Relacion | Tipo | Justificacion Tecnica |
|----------|------|-----------------------|
| User — Adopter / Veterinarian | Herencia | Ambos son especializaciones de usuario con autenticacion comun. |
| Shelter — Pet | Agregacion | El refugio administra mascotas, pero estas existen independientemente del refugio. |
| Shelter — Veterinarian | Agregacion | Representa el equipo medico del refugio. |
| Pet — MedicalHistory | Composicion | El historial clinico no existe sin la mascota. |
| MedicalHistory — MedicalEvent | Composicion | Los eventos pertenecen exclusivamente a un historial medico. |
| MedicalHistory — VaccinationRecord | Composicion | El carnet de vacunacion forma parte del expediente medico. |
| VaccinationRecord — Vaccine | Asociacion (1:1) | Vincula la aplicacion con la definicion tecnica de la vacuna. |
| Veterinarian — AdoptionFollowUp | Asociacion (1:*) | Un veterinario puede realizar multiples seguimientos. |
| Adopter — AdoptionRequest | Asociacion (1:*) | Un adoptante puede generar multiples solicitudes. |
| AdoptionRequest — Pet | Asociacion (*:1) | Cada solicitud corresponde a una mascota especifica. |
| Adopter — Adoption | Asociacion (1:*) | Un adoptante puede realizar multiples adopciones a lo largo del tiempo. |
| Pet — Adoption | Asociacion (1:*) | Una mascota puede tener multiples ciclos de adopcion. |
| Adopter — TrialCohabitation | Asociacion (1:*) | Permite multiples procesos de prueba por usuario. |
| Shelter — Event | Asociacion (1:*) | Un refugio puede organizar multiples eventos. |
| Shelter — Report | Asociacion (1:*) | El refugio puede generar multiples reportes. |
| User — Notification | Asociacion (1:*) | Un usuario puede recibir multiples notificaciones. |
| Adopter — Review | Asociacion (1:*) | Un adoptante puede publicar multiples resenas. |
| Pet — Review | Asociacion (1:*) | Una mascota puede tener multiples resenas. |
| Adopter — Message — Shelter | Asociacion | Comunicacion directa implementada mediante identificadores. |

---

# Preguntas del Modelo de Datos

## 1. Jerarquia de Usuarios
¿El modelo deberia permitir multiples roles por usuario?
Actualmente `Adopter` y `Veterinarian` son clases separadas.
Si un veterinario desea adoptar, ¿deberia poder asumir ambos roles?

---

## 2. Gestion de Mensajes
¿La comunicacion esta limitada a `Adopter` y `Shelter`?
Si en el futuro se requiere comunicacion directa entre adoptante y veterinario, el modelo deberia generalizar `Message` hacia `User`.

---

## 3. Permisos y Reportes
¿Los reportes son exclusivos del `Shelter`?
Se debe definir el nivel de acceso para adoptantes y veterinarios.

---

## 4. Multi-refugio
¿Puede una mascota cambiar de refugio?
Si la respuesta es afirmativa, la relacion `Shelter — Pet` no deberia modelarse como composicion fuerte.
