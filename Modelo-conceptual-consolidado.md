# Diagrama UML en grupo
> **ℹ️ Créditos:**  
> El diagrama UML fue diseñado utilizando [Moqups](https://app.moqups.com/).  
> Se agradece la herramienta por facilitar la creación visual y colaborativa del modelo de datos.
<img width="884" height="891" alt="image" src="https://github.com/user-attachments/assets/0358451b-5011-45d5-bcb5-98570b40829b" />

# Glosario del Modelo de Datos
## Sistema de Adopcion

---

## 1. Modulo de Actores y Comunicacion

**`User` (Usuario)**  
Clase base que centraliza la identidad y seguridad del sistema (`login`, `logout`, `profile`).  
Actua como superclase para especializar los roles del sistema.

**`Adopter` (Adoptante)**  
Usuario especializado que busca adoptar.  
Contiene atributos de idoneidad del hogar como:
- `housingType`
- `hasChildren`
- `hasOtherPets`

**`Veterinarian` (Veterinario)**  
Profesional clinico del refugio.  
Gestiona registros medicos, aplica vacunas y es responsable del seguimiento post-adopcion.

**`Shelter` (Refugio)**  
Entidad administrativa principal que gestiona:
- Inventario de mascotas
- Equipo veterinario
- Generacion de reportes de gestion

**`Messages` (Mensajes)**  
Entidad de comunicacion asincrona.  
Utiliza atributos como `senderId` para vincular usuarios con el refugio sin saturar el diagrama de relaciones.

---

## 2. Modulo de Identidad y Salud Animal

**`Pet` (Mascota)**  
Entidad central que contiene el perfil detallado de la mascota:
- `temperament`
- `specialNeeds`
- `activityLevel`
- `origin`

**`MedicalHistory` (Historial Medico)**  
Nodo central de salud que agrupa:
- Condicion de llegada
- Estado de esterilizacion
- Registros clinicos

**`MedicalEvent` (Evento Medico)**  
Registro de hitos clinicos significativos como:
- Cirugias
- Accidentes
- Enfermedades detectadas

**`VaccinationRecord` (Registro de Vacunas)**  
Historial de inmunizaciones que vincula a la mascota con las vacunas aplicadas.

**`Vaccine` (Vacuna)**  
Definicion tecnica del biologico:
- `name`
- `nextDoseDate`

---

## 3. Modulo de Procesos de Adopcion

**`AdoptionRequest` (Solicitud de Adopcion)**  
Registro del interes formal de un adoptante por una mascota, sujeto a aprobacion.

**`TrialCohabitation` (Convivencia de Prueba)**  
Periodo evaluativo con fechas definidas para medir la adaptacion mutua.

**`Adoption` (Adopcion)**  
Vinculo legal finalizado.  
Incluye metodos para:
- Gestionar retornos
- Actualizar el historial de la mascota

**`AdoptionFollowUp` (Seguimiento de Adopcion)**  
Tareas de monitoreo post-adopcion lideradas por un veterinario asignado.

**`Event` (Evento)**  
Actividades publicas como:
- Ferias
- Talleres  
Organizadas por el refugio para promover adopciones.

**`Report` (Reporte)**  
Instrumento estadistico para medir:
- Exito de adopciones
- Retornos
- Eventos medicos

## Relaciones del Modelo de Datos

| Relación | Tipo | Justificación Técnica y de Negocio |
|----------|------|-----------------------------------|
| User — Adopter / Veterinarian | Herencia | Define que ambos son tipos de usuarios con acceso al sistema, heredando atributos de seguridad y contacto. |
| Shelter — Pet | Agregación | El refugio posee un inventario de mascotas. Se usa agregación porque la mascota preexiste y sobrevive a su estancia en un refugio específico. |
| Shelter — Veterinarian | Agregación | Representa el equipo médico del refugio. Un veterinario puede trabajar en un refugio pero mantiene su identidad profesional independiente. |
| Pet — MedicalHistory | Composición | Relación existencial fuerte. El historial clínico es una parte intrínseca de la mascota; si la mascota se elimina, su historial no tiene propósito. |
| MedicalHistory — MedicalEvent | Composición | Los eventos (cirugías, accidentes) son registros atómicos que pertenecen exclusivamente a un historial médico. |
| MedicalHistory — VaccinationRecord | Composición | El carnet de vacunación es parte del expediente; su vida útil está ligada a la permanencia del historial clínico. |
| VaccinationRecord — Vaccine | Asociación (1:1) | Vincula una entrada del historial con la definición técnica de la vacuna aplicada. |
| Veterinarian — AdoptionFollowUp | Asociación (1:*) | Cumple el requisito de asignar a un profesional como responsable del bienestar del animal tras la adopción. |
| Adopter — AdoptionRequest | Asociación (1:*) | Permite rastrear todas las intenciones de adopción de un usuario, independientemente de si fueron aprobadas o no. |
| AdoptionRequest — Pet | Asociación (*:1) | Vincula la solicitud con el animal específico en el que el interesado puso su atención. |
| Adopter — Adoption | Asociación (1:1) | Representa el vínculo legal y la responsabilidad final del adoptante sobre la mascota tras formalizar el proceso. |
| Pet — Adoption | Asociación (1:*) | Permite mantener el rastro de todas las adopciones (exitosas o fallidas) que ha tenido un animal a lo largo de su vida. |
| Adopter — TrialCohabitation | Asociación (1:*) | Gestiona el proceso de prueba donde el adoptante convive temporalmente con el animal. |
| Shelter — Event | Asociación (1:*) | El refugio actúa como organizador de actividades externas (ferias, talleres) para la comunidad. |
| Shelter — Report | Asociación (1:*) | Permite al administrador extraer métricas de rendimiento y salud de la operación del refugio. |
| User — Messages — Shelter | Asociación (Atributo) | Implementada mediante IDs para permitir la comunicación directa sin crear dependencias circulares complejas en el código. |



# Preguntas del Modelo de Datos

---

## 1. Jerarquía de Usuarios
**Pregunta:**  
¿Un `Veterinarian` puede ser también un `Adopter`?  

**Contexto / Comentario:**  
Actualmente, el modelo los separa. Si un veterinario quiere adoptar, ¿tendría que crear una cuenta diferente?

---

## 2. Gestión de Mensajes
**Pregunta:**  
La clase `Messages` está vinculada al `userId`.  

**Contexto / Comentario:**  
¿Los mensajes son solo entre Usuarios y el Refugio, o pueden chatear el `Adopter` y el `Veterinarian` directamente?

---

## 3. Reglas de la Prueba de Convivencia
**Pregunta:**  
En `TrialCohabitation`, ¿qué sucede si el resultado es negativo?  

**Contexto / Comentario:**  
¿El sistema dispara automáticamente un cambio de estado en la mascota a `"Disponible"` nuevamente?

---

## 4. Propiedad de los Reportes
**Pregunta:**  
La clase `Report` está conectada a `Shelter` y `Event`.  

**Contexto / Comentario:**  
¿Quién tiene permiso para generar qué reportes?  
¿El adoptante tiene acceso a reportes médicos detallados o solo a una versión simplificada?

---

## 5. Multi-refugio
**Pregunta:**  
El modelo sugiere que una `Pet` pertenece a un `Shelter`.  

**Contexto / Comentario:**  
¿Existe la posibilidad de que una mascota sea trasladada entre refugios?  
(Esto afectaría la relación de composición).
