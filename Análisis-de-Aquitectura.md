# Criterios de éxito
* Las rutinas de ejercicio deben ser personalizables en su totatlidad, utilizando un chatbot con IA. Las respuestas de las IA debe darse en menos de 5 segundos el 95% de las veces.
* Las rutinas se pueden realizar en tiempo real con otros usuarios, la comunicación debe ser clara, efectiva y las llamadas no pueden tardar más de 3 segundos en cargar el 95% de las veces.
* La app debe cargar toda la información almacenada en las bases de datos en menos de 2 segundos el 95% de las veces.

# Historias de usuario

* Como usuario, quiero crear un perfil con mis objetivos y nivel físico, para que la app genere una rutina personalizada.
* Como usuario, quiero recibir nuevas rutinas adaptadas a mi progreso, para mejorar continuamente.
* Como usuario, quiero competir con amigos en retos semanales, para motivarme y seguir entrenando.
* Como usuario, quiero ver mi historial y métricas de progreso, para medir mis logros.
* Como usuario, quiero recibir notificaciones y recordatorios de mis entrenamientos.

# Requerimientos

Funcionales:

* Registro y autenticación de usuarios (Supabase Auth).
* Generación de rutinas con IA (puede ser un servicio externo o un modelo en el backend).
* Dashboard de progreso y métricas.
* Retos y ranking social (real-time con Supabase Realtime).
* Notificaciones push.

No funcionales:

* Compatibilidad con Expo Go y React Native.
* Backend escalable con Supabase (PostgreSQL + Realtime).
* Persistencia de datos segura y encriptada.
* Baja latencia para interacción en tiempo real.
* Soporte multilingüe si se desea expansión.

# Riesgos
* Desempeño de la IA: Si el modelo tarda mucho en generar rutinas, la UX se ve afectada.
* Escalabilidad de la interacción social: Supabase Realtime puede tener límites si hay miles de usuarios simultáneos.
* Compatibilidad con Expo Go: Algunas librerías nativas pueden requerir eject.
* Seguridad y privacidad: Manejo de datos sensibles (edad, peso, historial de salud) requiere cumplimiento normativo.
* Dependencia de servicios externos: Si la IA está en un API de terceros, la disponibilidad y costo son factores críticos.

# Limitaciones
* Expo Go tiene restricciones para librerías nativas avanzadas, como modelos de IA en el dispositivo.
* Supabase tiene límites en su plan gratuito para almacenamiento, Realtime y funciones serverless.
* Procesamiento de IA pesado probablemente requerirá backend remoto.
* Funcionalidades offline serán limitadas a datos previamente descargados.

# Modelo de Cliente-Servidor
<img width="811" height="510" alt="image" src="https://github.com/user-attachments/assets/4b6c58b5-b99f-4d73-acfd-b99aa9856a8a" />
