# Diagrama UML en grupo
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

### Formato
Relacion | Tipo | Justificacion Tecnica y de Negocio

---

**User con Adopter y Veterinarian**  
- **Tipo:** Herencia  
- **Justificacion:**  
  Define que ambos son tipos de usuarios con acceso al sistema, heredando atributos de seguridad y contacto.

**Shelter con Pet**  
- **Tipo:** Agregacion  
- **Justificacion:**  
  El refugio posee un inventario de mascotas. Se usa agregacion porque la mascota preexiste y sobrevive a su estancia en un refugio especifico.

**Shelter con Veterinarian**  
- **Tipo:** Agregacion  
- **Justificacion:**  
  Representa el equipo medico del refugio. Un veterinario puede trabajar en un refugio pero mantiene su identidad profesional independiente.

**Pet con MedicalHistory**  
- **Tipo:** Composicion  
- **Justificacion:**  
  Relacion existencial fuerte. El historial clinico es una parte intrinseca de la mascota; si la mascota se elimina, su historial no tiene proposito.

**MedicalHistory con MedicalEvent**  
- **Tipo:** Composicion  
- **Justificacion:**  
  Los eventos (cirugias, accidentes) son registros atomicos que pertenecen exclusivamente a un historial medico.

**MedicalHistory con VaccinationRecord**  
- **Tipo:** Composicion  
- **Justificacion:**  
  El carnet de vacunacion es parte del expediente; su vida util esta ligada a la permanencia del historial clinico.

**VaccinationRecord con Vaccine**  
- **Tipo:** Asociacion (1:1)  
- **Justificacion:**  
  Vincula una entrada del historial con la definicion tecnica de la vacuna aplicada.

**Veterinarian con AdoptionFollowUp**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  Cumple el requisito de asignar a un profesional como responsable del bienestar del animal tras la adopcion.

**Adopter con AdoptionRequest**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  Permite rastrear todas las intenciones de adopcion de un usuario, independientemente de si fueron aprobadas o no.

**AdoptionRequest con Pet**  
- **Tipo:** Asociacion (*:1)  
- **Justificacion:**  
  Vincula la solicitud con el animal especifico en el que el interesado puso su atencion.

**Adopter con Adoption**  
- **Tipo:** Asociacion (1:1)  
- **Justificacion:**  
  Representa el vinculo legal y la responsabilidad final del adoptante sobre la mascota tras formalizar el proceso.

**Pet con Adoption**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  Permite mantener el rastro de todas las adopciones (exitosas o fallidas) que ha tenido un animal a lo largo de su vida.

**Adopter con TrialCohabitation**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  Gestiona el proceso de prueba donde el adoptante convive temporalmente con el animal.

**Shelter con Event**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  El refugio actua como organizador de actividades externas (ferias, talleres) para la comunidad.

**Shelter con Report**  
- **Tipo:** Asociacion (1:*)  
- **Justificacion:**  
  Permite al administrador extraer metricas de rendimiento y salud de la operacion del refugio.

**User con Messages y Shelter**  
- **Tipo:** Asociacion (Atributo)  
- **Justificacion:**  
  Implementada mediante IDs para permitir la comunicacion directa sin crear dependencias circulares complejas en el codigo.


## Preguntas

Jerarquía de Usuarios: ¿Un Veterinario puede ser también un Adoptante? Actualmente, el modelo los separa. Si un veterinario quiere adoptar, ¿tendría que crear una cuenta diferente?

Gestión de Mensajes: La clase Messages está vinculada al userId. ¿Los mensajes son solo entre Usuarios y el Refugio, o pueden chatear el Adoptante y el Veterinario directamente?

Reglas de la Prueba de Convivencia: En TrialCohabitation, ¿qué sucede si el resultado es negativo? ¿El sistema dispara automáticamente un cambio de estado en la mascota a "Disponible" nuevamente?

Propiedad de los Reportes: La clase Report está conectada a Shelter y Event. ¿Quién tiene permiso para generar qué reportes? ¿El adoptante tiene acceso a reportes médicos detallados o solo a una versión simplificada?

Multi-refugio: El modelo sugiere que una Pet pertenece a un Shelter. ¿Existe la posibilidad de que una mascota sea trasladada entre refugios? (Esto afectaría la relación de composición).