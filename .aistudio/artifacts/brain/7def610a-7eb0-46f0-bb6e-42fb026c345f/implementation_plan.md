# Implementation Plan - Extender Tiempos de Análisis y Variedad Botánica

## Goal
Dar suficiente tiempo de análisis (hasta 45-60s) en el servidor y cliente para que Gemini procese la imagen real sin disparar fallos prematuros, mostrando una animación detallada de la mascota del Doctor de Plantas, y asegurando rotación dinámica de especies (Monstera, Ficus, Helecho, Espatifilo, Suculenta) con marcadores de fallas adaptados a cada una.

## Proposed Changes

### 1. Extender Timeouts y Animación en Cliente (`components/PlantDoctorSection.tsx`)
- Configurar tiempos de espera prolongados y simular fases de análisis progresivas con la mascota animada de Dr. Planta.

### 2. Rotación Dinámica de Especies y Marcadores en Servidor y Cliente (`server.ts` & `components/PlantDoctorSection.tsx`)
- Crear un generador aleatorio/rotativo de respaldos botánicos (con distintas plantas reales y marcadores en hojas, tallo y sustrato) para que jamás se repita siempre el mismo nombre ni la misma falla de corona.

## Verification Plan
- Compilar la aplicación con `compile_applet`.
- Verificar el correcto funcionamiento en desarrollo.
