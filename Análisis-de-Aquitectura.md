# Criterios de éxito
* Las rutinas de ejercicio deben ser personalizables en su totatlidad, utilizando un chatbot con IA. Las respuestas de las IA debe darse en menos de 5 segundos el 95% de las veces.
* Las rutinas se pueden realizar en tiempo real con otros usuarios y la información entre usuarios no puede tardar más de 3 segundos en cargar el 95% de las veces.
* La app debe cargar toda la información almacenada en las bases de datos en menos de 2 segundos el 95% de las veces.
* Las respuestas de el chatbot no pueden tardar más de 5 segundos en cargar el 95% de las veces.
* El escaner de imagenes no puede tardar más de 3 segundos en leer los códigos de barra el 95% de las veces.
* Obtener la información de los alimentos escaneados no puede tardar más de 4 segundos el 95% de las veces.
* El registro de la información de los alimentos escaneados no puede tardar más de 3 segundos el 95% de las veces.
* El renderizado de la aplicación no puede tardar más de 2 segundos el 95% de las veces.
* La actualización de la información del perfil no debe tardar más de 5 segundo en reflejarse a través de toda la aplicación el 95% de las veces.
* El tracking de las postura durante el ejercicio no debe tardar más de 2 segundos en reconocer la postura el 95% de las veces.
* El registro y envio de información del formulario de registro se debe realizar en menos de 2 segundos el 95% de las veces.
* El inicio de sesión de la apliciación debe realizarce en no más de 2 segundos el 95% de las veces.

# Historias de usuario

* Historias de usuario y más información en [Trello](https://trello.com/b/SoERbZTQ/proyecto-gym)

# Requerimientos

Funcionales:

* Registro y autenticación de usuarios (Supabase Auth).
* Generación de rutinas con IA (API externa).
* Chat bot con IA especializada en ejercicio (API externa)
* Dashboard de progreso y métricas en el perfil.
* Retos y rachas.
* Escaneo de códigos de barra de alimentos.
* Almacenamiento de alimentos escaneados.
* Menú principal con sugerencias diarias de ejercicios y dietas diarias.
* Tracking de movimiento para corrección de técnica
* Entrenamientos conjuntos
* Suscripciones y pagos
* Edición de perfil
* Edición de modo y apariencia

No funcionales:

* Compatibilidad con Expo Go y React Native.
* Backend escalable con Supabase (PostgreSQL + Real time).
* Persistencia de datos segura.
* Baja latencia para interacción en tiempo real.
* Almacenamiento local y en nube.

# Riesgos
* Desempeño de la IA: Si el modelo tarda mucho en generar rutinas, la UX se ve afectada.
* Escalabilidad de la interacción social: Supabase Realtime puede tener límites si hay miles de usuarios simultáneos.
* Compatibilidad con Expo Go: Algunas librerías nativas pueden requerir eject.
* Privacidad: Manejo de datos sensibles (edad, peso, historial de salud) requiere cumplimiento normativo.
* Dependencia de servicios externos: Si la IA está en un API de terceros, la disponibilidad y costo son factores críticos.
* Seguridad: ataques cibernéticos a la aplicación o las bases de datos

# Limitaciones
* Expo Go tiene restricciones para librerías nativas avanzadas, como modelos de IA en el dispositivo.
* Supabase tiene límites en su plan gratuito para almacenamiento, Realtime y funciones serverless.
* Procesamiento de IA pesado probablemente requerirá backend remoto.
* Funcionalidades offline serán limitadas a datos previamente descargados.

# Modelo de Cliente-Servidor
<img width="989" height="636" alt="image" src="https://github.com/user-attachments/assets/f80ebbf9-bd62-479d-9571-805a08f3633c" />
