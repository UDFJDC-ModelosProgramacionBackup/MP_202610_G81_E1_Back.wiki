<img width="884" height="891" alt="image" src="https://github.com/user-attachments/assets/0358451b-5011-45d5-bcb5-98570b40829b" />

## Glosario de terminos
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

### Relaciones
Herencia: Indica que un Veterinario y un Adoptante son tipos de Usuarios, compartiendo sus atributos base (email, login).

Composición: Indica una relación de propiedad fuerte. Por ejemplo, un Shelter "posee" sus Pets. Si el refugio desaparece en el sistema, la gestión de esas mascotas queda huérfana.

Agregación: Una relación de "tiene un", pero más flexible. Una MedicalHistory agrega MedicalEvents.

Asociación Directa: Conexiones operativas. Por ejemplo, un Veterinarian realiza un AdoptionFollowUp o está asignado a un Shelter.

## Preguntas

Jerarquía de Usuarios: ¿Un Veterinario puede ser también un Adoptante? Actualmente, el modelo los separa. Si un veterinario quiere adoptar, ¿tendría que crear una cuenta diferente?

Gestión de Mensajes: La clase Messages está vinculada al userId. ¿Los mensajes son solo entre Usuarios y el Refugio, o pueden chatear el Adoptante y el Veterinario directamente?

Reglas de la Prueba de Convivencia: En TrialCohabitation, ¿qué sucede si el resultado es negativo? ¿El sistema dispara automáticamente un cambio de estado en la mascota a "Disponible" nuevamente?

Propiedad de los Reportes: La clase Report está conectada a Shelter y Event. ¿Quién tiene permiso para generar qué reportes? ¿El adoptante tiene acceso a reportes médicos detallados o solo a una versión simplificada?

Multi-refugio: El modelo sugiere que una Pet pertenece a un Shelter. ¿Existe la posibilidad de que una mascota sea trasladada entre refugios? (Esto afectaría la relación de composición).