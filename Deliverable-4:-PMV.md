### Table of Contents

- 1.0 [Project Requirements](#project-requirements)
- 2.0 [Poster](#poster)
- 3.0 [System Design](#system-design)
    - 3.1 [Logic View](#logic-view)
    - 3.2 [Data Model](#data-model)
    - 3.3 [Implementation View](#implementation-view)
    - 3.4 [Deployment View](#deployment-view)
- 4.0 [Usability Analysis](#usability-analysis)
- 5.0 [Future Work](#future-work)
- 6.0 [Repository](#repository)
- 7.0 [Video](#video)
- 8.0 [Project Management](#project-management)
    - 8.2 [Weekly Meetings](#weekly-meetings)
    - 8.3 [Retrospective](#retrospective)


# **Project Requirements**
| Requisito identificador | Requisito | Desarrollado (Sí/No) |
| ------------ | ------------ | ------------ |
| FR01    |The system must provide the ability for non-registered users to create a new account.|     |
| FR02    |The system must allow users with existing accounts to log in.|     |
| FR03    |The system must provide logged-in users the capability to edit their personal information.|     |
| FR04    |The system must offer an interface where users can specify details such as needs, medical restrictions, and dietary restrictions.|     |
| FR05    |The system should maintain a booking history displaying past activities and the corresponding service durations.|     |
| FR06    |The system must analyze user login data and preferences to generate suitable caregiver recommendations.|     |
| FR07    |The system must send booking confirmations to users upon successful appointment scheduling.|     |
| FR08    |The system may provide caregiver recommendations based on user preferences and needs.|     |
| FR09    |The system may offer virtual companionship services.|     |
| FR10    |The system should enable users to rate and review caregivers after each session.|     |
| FR11    |The system must send notifications to users regarding upcoming appointments, session reminders, and changes to their bookings.|     |
| FR12    |The system must allow users to book sessions considering their individual needs and schedules.|     |
| FR13    |The system must facilitate easy communication between users and caregivers through in-app messaging or chat.|     |
| FR14    |The system should allow users to cancel or reschedule appointments within a specified timeframe.|     |
| FR15    |The system must have a feedback mechanism to gather user input on their experience and suggestions for improvements.|     |
| FR16    |The system must allow caregivers to update their availability and accept or decline session requests.|     |
| FR17    |The system should enable both administrator and users to securely log into their accounts with appropriate authentication.|     |
| FR18    |The system must ensure the privacy and security of user data, including personal and payment information.|     |
| FR19    |The system must allow users to search and filter caregivers based on criteria like availability, expertise, and user ratings.|     |
| FR20    |The system should allow caregivers to update their skills and certifications to keep their profiles accurate and up-to-date.|     |


# **Poster**
![Green and Blue Security and Technology Infographic](https://github.com/MateoRamirezRubio1/Senior_Companion_Service/assets/103535310/9db2df53-120a-4f4c-9da3-171ba93d350d)

# **System Design**
## **Logic View**
![image](https://github.com/MateoRamirezRubio1/Senior_Companion_Service/assets/103535310/7c5e6dd3-6dc1-4ca3-92fd-627d4b0f44b2)

## **Data Model**
![Imagen de WhatsApp 2023-09-09 a las 00 55 49](https://github.com/MateoRamirezRubio1/Senior_Companion_Service/assets/106849128/be708fc3-004b-4146-9617-ccace86118cb)
### Tabla: User
- `idUser` (INT) - Identificador único del usuario.
- `names` (VARCHAR(80)) - Nombres del usuario.
- `lastNames` (VARCHAR(80)) - Apellidos del usuario.
- `password` (CHAR(60)) - Contraseña del usuario.
- `phone` (VARCHAR(15)) - Número de teléfono del usuario (puede ser nulo).
- `address` (VARCHAR(60)) - Dirección del usuario (puede ser nula).
- `birthDate` (DATE) - Fecha de nacimiento del usuario (puede ser nula).
- `genre` (ENUM('male', 'female', 'other')) - Género del usuario (puede ser nulo).
- `email` (VARCHAR(60)) - Correo electrónico del usuario.
- `profilePhoto` (VARCHAR(200)) - Ruta de la foto de perfil del usuario (puede ser nula).
- `registrationDate` (TIMESTAMP) - Fecha de registro (se establece automáticamente en la fecha y hora actual).
- `location` (VARCHAR(100)) - Ubicación del usuario (puede ser nula).
- Restricciones: `idUser` es clave primaria, `email` es única.

### Tabla: ReportOrComplaint
- `idReportOrComplaint` (INT) - Identificador único del reporte o queja.
- `type` (VARCHAR(45)) - Tipo del reporte o queja.
- `content` (LONGTEXT) - Contenido del reporte o queja.
- `date` (TIMESTAMP) - Fecha del reporte o queja (se establece automáticamente en la fecha y hora actual).
- `idUser` (INT) - Identificador del usuario que realiza el reporte o queja.
- Restricciones: `idReportOrComplaint` es clave primaria, `idUser` es clave foránea que referencia a `User.idUser`.

### Tabla: MedicalInformation
- `idMedicalInformation` (INT) - Identificador único de la información médica.
- `allergies` (LONGTEXT) - Lista de alergias del usuario (puede ser nula).
- `medicalConditions` (LONGTEXT) - Lista de condiciones médicas del usuario (puede ser nula).
- `medicationIntake` (LONGTEXT) - Información sobre medicamentos que toma el usuario (puede ser nula).
- `medicationRestriction` (LONGTEXT) - Restricciones de medicación para el usuario (puede ser nula).
- `emergencyContact` (VARCHAR(15)) - Número de contacto de emergencia (puede ser nulo).
- Restricciones: `idMedicalInformation` es clave primaria.

### Tabla: Customer
- `idCustomer` (INT) - Identificador único del cliente.
- `accountState` (ENUM('activo', 'inactivo', 'bloqueado')) - Estado de la cuenta del cliente.
- `personalPresentation` (LONGTEXT) - Presentación personal del cliente (puede ser nula).
- `idMedicalInformation` (INT) - Identificador de la información médica asociada al cliente.
- `idUser` (INT) - Identificador del usuario asociado al cliente.
- Restricciones: `idCustomer` es clave primaria, `idMedicalInformation` y `idUser` son claves foráneas que referencian a `MedicalInformation.idMedicalInformation` y `User.idUser` respectivamente.

### Tabla: Review
- `idReview` (INT) - Identificador único de la reseña.
- `qualification` (INT) - Calificación de la reseña.
- `comment` (LONGTEXT) - Comentario de la reseña (puede ser nulo).
- `date` (TIMESTAMP) - Fecha de la reseña (se establece automáticamente en la fecha y hora actual).
- `idFrom` (INT) - Identificador del remitente de la reseña.
- `idFor` (INT) - Identificador del destinatario de la reseña.
- Restricciones: `idReview` es clave primaria, `idFrom` y `idFor` son claves foráneas que referencian a `User.idUser`.

### Tabla: Preference
- `idPreference` (INT) - Identificador único de la preferencia.
- `description` (VARCHAR(100)) - Descripción de la preferencia.
- `idCustomer` (INT) - Identificador del cliente asociado a la preferencia.
- Restricciones: `idPreference` es clave primaria, `idCustomer` es clave foránea que referencia a `Customer.idCustomer`.

### Tabla: Companion
- `idCompanion` (INT) - Identificador único del acompañante.
- `stateAvailability` (ENUM('disponible', 'no disponible', 'pausa', 'bloqueado')) - Estado de disponibilidad del acompañante.
- `hourlyRate` (DECIMAL(10,2)) - Tarifa por hora del acompañante (puede ser nula).
- `personalDescription` (LONGTEXT) - Descripción personal del acompañante (puede ser nula).
- `idUser` (INT) - Identificador del usuario asociado al acompañante.
- Restricciones: `idCompanion` es clave primaria, `idUser` es clave foránea que referencia a `User.idUser`.

### Tabla: Payment
- `idPayment` (INT) - Identificador único del pago.
- `amount` (DECIMAL(10,2)) - Monto del pago.
- `date` (TIMESTAMP) - Fecha del pago (se establece automáticamente en la fecha y hora actual).
- `time` (TIMESTAMP) - Hora del pago (se establece automáticamente en la hora actual).
- `state` (ENUM('pending', 'completed', 'rejected')) - Estado del pago.
- `idCustomer` (INT) - Identificador del cliente asociado al pago.
- `idCompanion` (INT) - Identificador del acompañante asociado al pago.
- Restricciones: `idPayment` es clave primaria, `idCustomer` y `idCompanion` son claves foráneas que referencian a `Customer.idCustomer` y `Companion.idCompanion` respectivamente.

### Tabla: Certification
- `idCertification` (INT) - Identificador único de la certificación.
- `description` (VARCHAR(45)) - Descripción de la certificación.
- `certificate` (VARCHAR(200)) - Ruta del certificado.
- `idCompanion` (INT) - Identificador del acompañante asociado a la certificación.
- Restricciones: `idCertification` es clave primaria, `idCompanion` es clave foránea que referencia a `Companion.idCompanion`.

### Tabla: Reference
- `idReference` (INT) - Identificador único de la referencia.
- `names` (VARCHAR(80)) - Nombres de la referencia.
- `lastNames` (VARCHAR(80)) - Apellidos de la referencia.
- `phone` (VARCHAR(15)) - Número de teléfono de la referencia.
- `address` (VARCHAR(60)) - Dirección de la referencia.
- `email` (VARCHAR(60)) - Correo electrónico de la referencia.
- `idCompanion` (INT) - Identificador del acompañante asociado a la referencia.
- Restricciones: `idReference` es clave primaria, `email` es única, `idCompanion` es clave foránea que referencia a `Companion.idCompanion`.

### Tabla: TimeAvailability
- `idTimeAvailability` (INT) - Identificador único de la disponibilidad de tiempo.
- `date` (DATE) - Fecha disponible.
- `startTime` (TIME) - Hora de inicio disponible.
- `endTime` (TIME) - Hora de fin disponible.
- `idCompanion` (INT) - Identificador del acompañante asociado a la disponibilidad de tiempo.
- Restricciones: `idTimeAvailability` es clave primaria, `idCompanion` es clave foránea que referencia a `Companion.idCompanion`.

### Tabla: Skill
- `idSkill` (INT) - Identificador único de la habilidad.
- `description` (VARCHAR(100)) - Descripción de la habilidad.
- `idCompanion` (INT) - Identificador del acompañante asociado a la habilidad.
- Restricciones: `idSkill` es clave primaria, `idCompanion` es clave foránea que referencia a `Companion.idCompanion`.

### Tabla: Language
- `idLanguage` (INT) - Identificador único del idioma.
- `name` (VARCHAR(45)) - Nombre del idioma.
- Restricciones: `idLanguage` es clave primaria, `name` es única.

### Tabla: LanguageUser
- `idLanguageUser` (INT) - Identificador único de la relación entre idioma y usuario.
- `idUser` (INT) - Identificador del usuario.
- `idLanguage` (INT) - Identificador del idioma.
- Restricciones: `idLanguageUser` es clave primaria, `idUser` y `idLanguage` son claves foráneas que referencian a `User.idUser` y `Language.idLanguage` respectivamente.

### Tabla: Chat
- `idChat` (INT) - Identificador único del chat.
- `message` (LONGTEXT) - Mensaje del chat (puede ser nulo).
- `date` (TIMESTAMP) - Fecha del mensaje (se establece automáticamente en la fecha y hora actual).
- `time` (TIMESTAMP) - Hora del mensaje (se establece automáticamente en la hora actual).
- `idSender` (INT) - Identificador del remitente del mensaje.
- `idReceiver` (INT) - Identificador del destinatario del mensaje.
- Restricciones: `idChat` es clave primaria, `idSender` y `idReceiver` son claves foráneas que referencian a `User.idUser`.

### Tabla: Reserve
- `idReserve` (INT) - Identificador único de la reserva.
- `startDate` (DATE) - Fecha de inicio de la reserva.
- `startTime` (TIME) - Hora de inicio de la reserva.
- `endDate` (DATE) - Fecha de fin de la reserva.
- `endTime` (TIME) - Hora de fin de la reserva.
- `stateReserve` (ENUM('pending', 'confirmed', 'completed', 'cancelled')) - Estado de la reserva.
- `creationDate` (TIMESTAMP) - Fecha de creación de la reserva (se establece automáticamente en la fecha y hora actual).
- `modality` (ENUM('on-site', 'online')) - Modalidad de la reserva.
- `additionalComment` (LONGTEXT) - Comentario adicional sobre la reserva (puede ser nulo).
- `idCompanion` (INT) - Identificador del acompañante asociado a la reserva.
- `idCustomer` (INT) - Identificador del cliente asociado a la reserva.
- Restricciones: `idReserve` es clave primaria, `idCompanion` y `idCustomer` son claves foráneas que referencian a `Companion.idCompanion` y `Customer.idCustomer` respectivamente.


## **Implementation View**
![Imagen de WhatsApp 2023-09-13 a las 11 10 17](https://github.com/MateoRamirezRubio1/Senior_Companion_Service/assets/106849128/0535d320-4664-4208-8842-a8b6376c7ac8)

## **Deployment View**
![deployment-diagram](https://github.com/MateoRamirezRubio1/Senior_Companion_Service/assets/106849128/34e7f067-d95b-47aa-a386-2ce3bdbeed47)

# **Usability Analysis**
| Comentario / Observación | Posible acción de mejora | Implementación de mejoras (Sí/No) |
| ------------------------ | ----------------------- | ------------------------ |
|                         |                         |                          |
|                         |                         |                          |
|                         |                         |                          |
|                         |                         |                          |
|                         |                         |                          |


# **Future Work**
Future work for the "Senior Company Service" software may include the following additional functionalities:

1. **Health Monitoring Integration**: Integrate health monitoring devices or wearables to track vital signs, medication schedules, and other health-related data. This would allow caregivers and companions to have real-time information about the senior's health status.

2. **Video Conferencing and Telehealth**: Implement a secure video conferencing feature for virtual appointments with healthcare professionals. This would enable seniors to receive remote medical consultations and advice.

3. **Medication Management**: Create a system for tracking and reminding seniors to take their medications, with notifications for caregivers if doses are missed.

4. **Emergency Response Integration**: Incorporate an emergency response system that allows seniors to call for help in case of a medical emergency or urgent situation.

5. **Activity Planning and Suggestions**: Provide personalized activity suggestions based on the senior's interests, mobility, and location. This could include local events, exercise routines, and hobby recommendations.

6. **Language and Cultural Preferences**: Allow users to specify language and cultural preferences to ensure a more comfortable and culturally sensitive match with caregivers and companions.

7. **Family Portal**: Create a portal for family members to monitor and coordinate care for their elderly loved ones, including access to appointment schedules, progress reports, and communication logs.

8. **Feedback and Improvement Loop**: Implement a feedback system where both seniors and caregivers can provide input on their experiences, allowing for continuous improvement of the service.

9. **Community Forums and Groups**: Establish a virtual community space where seniors, caregivers, and companions can connect, share experiences, and offer support to one another.

10. **Enhanced Security Features**: Continuously enhance security protocols to ensure the safety and privacy of user data and communications.

11. **Integration with Transportation Services**: Partner with transportation services or integrate a feature that helps seniors arrange transportation for appointments and activities.

12. **AI-Powered Personalization**: Utilize AI algorithms to learn user preferences and suggest tailored activities, caregiver matches, and content based on historical data.

13. **Expanded Geographic Coverage**: Expand the platform's reach to serve seniors in a broader range of locations, potentially including different regions or countries.


# **Repository**
https://github.com/MateoRamirezRubio1/Senior_Companion_Service/tree/development#readme

# **Video**
# **Project Management**
## **Weekly Meetings**
## **Retrospective**
### Best practices:

1. **Comunicación Efectiva:**
   - Mantener una comunicación abierta y regular entre los miembros del equipo para asegurar que todos estén al tanto de los avances y posibles obstáculos.

2. **Reuniones de Planificación Efectivas:**
   - Continuar realizando reuniones de planificación de sprint efectivas para definir y priorizar las tareas.

3. **Pruebas Continuas:**
   - Seguir practicando pruebas continuas para garantizar la calidad del código y reducir la posibilidad de errores.

4. **Iteraciones Constantes:**
   - Realizar iteraciones constantes y ajustes según los comentarios del equipo para mantener la flexibilidad en el desarrollo.

### Process improvements:

1. **Integración Continua:**
   - Implementar prácticas de integración continua para reducir los problemas de integración y mejorar la eficiencia del desarrollo.

2. **Refinamiento del Producto:**
   - Considerar introducir sesiones regulares de refinamiento del producto para revisar y ajustar los objetivos y requisitos del proyecto.

3. **Feedback del Usuario:**
   - Iniciar la recopilación regular de feedback de usuarios, incluso si la página aún no está completa, para ajustar el desarrollo según las necesidades reales.

4. **Mejora de Estimaciones:**
   - Trabajar en mejorar las estimaciones de tiempo para las tareas, basándonos en la experiencia acumulada en sprints anteriores.

### Process problems and bottlenecks:

1. **Procesos Obsoletos:**
   - Identificar y abandonar procesos obsoletos que puedan estar ralentizando el desarrollo sin agregar valor significativo.

2. **Falta de Retroalimentación:**
   - Dejar de depender exclusivamente de la retrospectiva del sprint para obtener feedback, buscar maneras de obtener retroalimentación continua del equipo y de los usuarios.

3. **Ignorar Señales de Problemas:**
   - Dejar de pasar por alto señales tempranas de problemas o bloqueos, abordarlos de inmediato para evitar que se conviertan en obstáculos mayores.

4. **Falta de Flexibilidad:**
   - Evitar ser demasiado rígido en la planificación y sé más flexible para adaptarte a cambios necesarios.




