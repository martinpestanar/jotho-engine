# 🎮 Johto Engine — Gamificación de Hábitos con Next.js 16 & Supabase

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Zustand](https://img.shields.io/badge/State-Zustand%205-443E38)]()

Aplicación web con arquitectura **Feature-Sliced Design** que integra seguimiento de hábitos, economía virtual auditada, **Supabase Realtime** y un contenedor de emulación Web (**EmulatorJS v4** en `iframe` seguro para SSR).

---

## 🏗️ Arquitectura y Stack

- **Framework:** Next.js 16 (App Router) + TypeScript
- **UI:** Tailwind CSS v4 + shadcn/ui + Framer Motion
- **Estado:** Zustand 5 (`useGameStore`: fase de sesión, balance y cola de eventos)
- **Backend / Datos:** Supabase JS v2 (Auth persistente, Realtime y SQL `get_policies.sql`)
- **Documentación interna:** `TECHNICAL_SUMMARY.md`, `ECONOMY_SYSTEM_RULES.md`, `DESIGN_SYSTEM.md`, `SAVE_SYSTEM_SAFETY_RULES.md`, `DOCUMENTACION_FASES.md`

---

## 🚀 Ejecución Local

```bash
git clone https://github.com/martinpestanar/jotho-engine.git
cd jotho-engine
npm install --legacy-peer-deps
npm run dev
```

Abre `http://localhost:3000` en tu navegador.

---

## 👤 Autor

**Martín Pestana** — *CRM, MarTech & AI Automation Specialist*  
[LinkedIn](https://www.linkedin.com/in/martinpestanar) · [GitHub](https://github.com/martinpestanar) · [Email](mailto:martinenrique.pe@gmail.com)
