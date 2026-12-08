# Healink · Frontend

Interfaz web de Healink, una plataforma para campañas de salud cardiovascular en zonas rurales de Caldas. Proyecto del curso Proyecto Integrador de la Universidad de Caldas, 2025-1.

**Backend:** [Healink-UC/Spring-Logic](https://github.com/Healink-UC/Spring-Logic) · **Demo:** [next-front-sandy.vercel.app](https://next-front-sandy.vercel.app) (el backend de la demo ya no está activo, así que las funciones que dependen de la API no responden)

## Paneles por rol

- **Entidad de salud:** postula campañas y registra médicos, auxiliares y embajadores.
- **Embajador:** inscribe pacientes.
- **Paciente:** responde el triaje inicial y consulta sus citaciones y seguimientos.
- **Auxiliar:** gestiona las citaciones de cada campaña, ordenadas por prioridad de riesgo.
- **Médico:** atiende las citaciones y registra datos clínicos, diagnósticos y prescripciones; al cerrar la atención se generan los seguimientos.
- **Administrador:** registra entidades de salud.

## Stack

Next.js 14, TypeScript, Tailwind CSS, componentes shadcn/ui, React Hook Form con Zod y Sentry.

El proyecto partió de la plantilla de citas médicas de JavaScript Mastery ([adrianhajdin/healthcare](https://github.com/adrianhajdin/healthcare)) y se adaptó al backend en Spring Boot.

## Cómo correrlo

1. `npm install`
2. Crea `.env.local` con `NEXT_PUBLIC_API_URL` apuntando al backend, por ejemplo `http://localhost:8080/api`.
3. `npm run dev`

## Equipo

[OverHCV](https://github.com/OverHCV) · [julio03-student](https://github.com/julio03-student) · [camian0](https://github.com/camian0) · [JuanDaDiaz1005](https://github.com/JuanDaDiaz1005)
