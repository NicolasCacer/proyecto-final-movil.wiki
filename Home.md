## 📱 Descripción General

**GymCol** es una aplicación móvil de fitness desarrollada con Expo/React Native que combina entrenamientos personalizados, seguimiento nutricional y recomendaciones impulsadas por IA (Gemini).

En esta wiki se encuentra toda la información del proyecto, adicionalmente un análisis separado de la arquitectura y Figma:

* [Análisis de Arquitectura](https://github.com/NicolasCacer/proyecto-final-movil/wiki/An%C3%A1lisis-de-Aquitectura)
* [Diseño en FIGMA](https://www.figma.com/design/3HuzzzEKVk5raeRwXu5Y4i/Gym?node-id=0-1&t=qrYCoTVkPE7bFZdl-1)

---

## 🎯 Módulos Principales

### 1. **Autenticación y Perfiles** 
(auth) | `AuthContext`

- ✅ Registro multi-paso con validación de datos
- ✅ Login con email/contraseña
- ✅ Recuperación de contraseña
- ✅ Gestión de perfil de usuario con:
  - Datos personales (nombre, email, foto)
  - Métricas físicas (peso, altura, % grasa corporal)
  - Objetivos de fitness (peso objetivo, % grasa objetivo)
  - Nivel de actividad física
- ✅ Cálculo automático de meta calórica semanal con IA

### 2. **Entrenamiento / Rutinas**
training.tsx | `RutinaView`

- ✅ **Crear rutinas personalizadas:**
  - Asignar ejercicios con series, repeticiones y peso
  - Seleccionar grupo muscular (pecho, espalda, piernas, etc.)
  - Definir intensidad (baja, media, alta)
  - Asignar día de la semana
  
- ✅ **Rutinas con IA:**
  - Recomendación automática basada en perfil del usuario
  - Generación de rutinas personalizadas con Gemini API
  
- ✅ **Entrenar:**
  - Timer integrado con contador de series/repeticiones
  - Descanso automático entre series (20 segundos)
  - Registro de actividades completadas
  - Vista de calendario con rutinas programadas
  
- ✅ **Seguimiento:**
  - Marcar ejercicios como completados
  - Historial de actividades diarias

### 3. **Nutrición**
scanner.tsx | `useNutrition`

- ✅ **Registro de alimentos:**
  - Escaneo de códigos de barras
  - Agregar alimentos manualmente
  - Captura de macronutrientes (proteína, carbohidratos, grasas, kcal)
  
- ✅ **Seguimiento diario:**
  - Vista por comidas (Desayuno, Almuerzo, Merienda, Cena)
  - Desglose de macros por comida
  - Progreso hacia meta calórica diaria
  
- ✅ **Seguimiento semanal:**
  - Resumen de calorías por día
  - Promedio diario
  - Días con meta cumplida
  - Gráficos de tendencia

### 4. **Dashboard / Home**
`app/(main)/home.tsx`

- ✅ **Recomendaciones IA diarias:**
  - Ejercicio del día (con duración e intensidad)
  - Receta saludable del día
  - Basadas en perfil y objetivos del usuario
  
- ✅ **Métricas y gráficos:**
  - Actividad semanal en kcal quemadas
  - Progreso hacia objetivos
  - Información rápida del perfil

### 5. **Chat / Entrenador Virtual**
`app/(main)/chat.tsx`

- ✅ Conversación con IA (placeholder implementado)
- ✅ Historial de mensajes (almacenados en Supabase)
- ✅ Interfaz de chat intuitiva

### 6. **Entrenamientos en Vivo (Live Training)**
`app/(modals)/live-training.tsx`

- ✅ Crear sesiones de entrenamiento compartidas
- ✅ Unirse a sesiones con código de sala
- ✅ Seguimiento de participantes en tiempo real
- ✅ Sincronización con Supabase Real-time

### 7. **Suscripciones Premium**
subscription.ts | subscription

- ✅ Tres planes disponibles:
  - **Mensual:** $29,900
  - **Semestral:** $149,900 (17% descuento)
  - **Anual:** $259,900 (28% descuento)
  
- ✅ Características por plan:
  - Rutinas personalizadas con IA
  - Chat con entrenador virtual
  - Escaneo de alimentos
  - Tracking avanzado
  - Soporte prioritario
  
- ✅ Flujo de pago simulado

---

## 🎨 Interfaz y UX

### Tema Dinámico
ThemeProvider.tsx

- ✅ Modo claro/oscuro
- ✅ Colores personalizados
- ✅ Consistencia visual en toda la app

### Navegación
_layout.tsx | `app/(main)/_layout.tsx`

- ✅ Navegación con tabs en pantalla principal:
  - Home
  - Entrenamientos
  - Nutrición
  - Chat
  - Perfil

---

## 💾 Backend y Base de Datos

### Supabase Integration
DataContext.tsx

**Tablas principales:**
- `users` → Perfiles de usuarios
- `routines` → Rutinas de entrenamiento
- `exercises` → Ejercicios con detalles
- `activities` → Registro de actividades completadas
- `products` → Alimentos registrados
- `messages` → Historial de chat
- `sessions` → Sesiones de entrenamiento en vivo

**CRUD genérico** con métodos:
- `getAll()` - Obtener todos los registros
- `getById(id)` - Obtener por ID
- `create(payload)` - Crear nuevo registro
- `update(id, payload)` - Actualizar registro
- `delete(id)` - Eliminar registro

---

## 🤖 Integración con IA (Google Gemini)

### Recomendaciones personalizadas:

1. **Rutinas de entrenamiento:**
   - Prompt contextual con datos del usuario
   - Respuesta JSON estructurada con ejercicios completos
   - Duración, intensidad, grupo muscular, kcal quemadas

2. **Recetas diarias:**
   - Basadas en objetivos nutricionales
   - Imágenes de bancos confiables (Unsplash, Pexels)
   - Ingredientes y preparación

3. **Meta calórica semanal:**
   - Cálculo durante registro
   - Déficit sostenible según objetivo de peso

---

## 🔐 Seguridad

- ✅ Autenticación con Supabase Auth
- ✅ Filtrado de datos por usuario
- ✅ Variables de entorno para API keys
- ✅ Validación de formularios

---

## 📊 Funcionalidades Adicionales

- ✅ **Cámara:** Captura de foto de perfil
- ✅ **Almacenamiento:** Avatares en Supabase Storage
- ✅ **Animaciones:** Lottie para UI dinámico
- ✅ **Notificaciones:** Switch para habilitar/deshabilitar
- ✅ **Validación:** Multi-campo con mensajes de error

---

## 🛠️ Stack Tecnológico

| Aspecto | Tecnología |
|--------|-----------|
| Framework | React Native + Expo |
| Navegación | Expo Router |
| Estado | Context API + React Hooks |
| Backend | Supabase (PostgreSQL + Auth) |
| IA | Google Gemini 2.5 Flash |
| Almacenamiento | Supabase Storage |
| Real-time | Supabase Realtime |
| UI | React Native Paper, Ionicons |
| Animaciones | Lottie, Reanimated |

---

## 📂 Estructura de Carpetas Clave

```
app/
├── (auth)/          # Pantallas de autenticación
├── (main)/          # Pantallas principales con tabs
└── (modals)/        # Modales y pantallas secundarias

components/
├── training/        # Componentes de rutinas
├── nutrition/       # Componentes de nutrición
└── subscription/    # Componentes de suscripción

context/            # Contextos de estado global
hooks/              # Hooks personalizados
types/              # Definiciones TypeScript
utils/              # Funciones auxiliares
```

---

Esta aplicación es un **gestor integral de fitness** que combina entrenamientos, nutrición y IA para ofrecer experiencia personalizada 💪🥗🤖