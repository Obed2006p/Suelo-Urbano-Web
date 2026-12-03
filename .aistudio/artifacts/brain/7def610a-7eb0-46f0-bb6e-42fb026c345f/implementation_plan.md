# Implementation Plan - Robustecer Doctor de Plantas y Fallbacks en Servidor y Cliente

## Goal
Asegurar que el Doctor de Plantas identifique siempre el nombre real de la planta (evitando "Planta en recuperacion botanica") y genere marcadores visuales variados (no solo corona) tanto en entorno local como en Vercel, respaldado por el servidor (`server.ts`).

## Proposed Changes

### 1. Actualizar el Fallback en el Servidor (`server.ts`)
- Añadir un conjunto de plantas de respaldo variadas (Monstera, Helecho, Bugambilia, Suculenta, etc.) y marcadores visuales dinámicos según el nombre detectado o la consulta para que en Vercel nunca devuelva datos genéricos estáticos.

### 2. Validar y Sanitizar en el Cliente (`components/PlantDoctorSection.tsx`)
- Asegurar que si la IA o el respaldo devuelven un nombre genérico, se reemplace o complemente inteligentemente con una especie tropical/ornamental común y marcadores diversificados (follaje, nutrición, corona).

## Verification Plan
- Compilar la aplicación con `compile_applet`.
- Verificar el comportamiento en el servidor.
