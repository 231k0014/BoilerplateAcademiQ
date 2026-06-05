# AcademIQ — Configuración Inicial

## 1. Ficha Técnica del Entorno

* **Stack Tecnológico:**
  * **Frontend:** React 18 + TypeScript + Vite + Tailwind CSS
  * **Backend:** Node.js 20 LTS + Express + TypeScript
  * **Base de Datos:** PostgreSQL 16 + Prisma ORM 5
  * **Autenticación:** JWT (jsonwebtoken + bcrypt)
  * **Testing:** Vitest (frontend) + Jest (backend)

* **Justificación del Stack:** Se eligió React con TypeScript por ser el estándar de la industria para SPAs escalables con tipado seguro, reduciendo errores en proyectos colaborativos. Vite reemplaza a Webpack por su velocidad de HMR casi instantáneo. Node.js + Express permite usar el mismo lenguaje en ambas capas del proyecto, acortando la curva de aprendizaje. PostgreSQL es el motor relacional open-source más robusto, y Prisma actúa como ORM type-safe que genera automáticamente los tipos de la base de datos. Tailwind CSS permite estilar directamente en JSX y produce un bundle CSS mínimo en producción. Este stack es ampliamente demandado en el mercado laboral y cubre todos los conceptos vistos en la materia.

* **Herramientas de Desarrollo (Tooling):**
  * **IDE:** Visual Studio Code — editor más adoptado en la industria (>70% según Stack Overflow Survey 2024), extensible y liviano.
  * **Extensiones clave:** ESLint, Prettier, Prisma, Tailwind CSS IntelliSense, GitLens.
  * **Control de versiones:** Git + GitHub con flujo GitHub Flow (rama `main` protegida + ramas `feature/` por integrante).
  * **Entorno de ejecución:** Node.js v20 LTS instalado vía **nvm** para gestión de versiones sin conflictos.
  * **Gestor de paquetes:** **pnpm** — hasta 3× más rápido que npm, usa almacén centralizado (sin duplicación de dependencias) y soporta workspaces nativamente para el monorepo (client + server).

---

## 2. Ingeniería Aumentada

* **Prompt Utilizado:**

> **Rol:** Actúa como un arquitecto de software senior con 10 años de experiencia en aplicaciones web full-stack.
>
> **Tarea:** Genera la estructura completa de carpetas y archivos (boilerplate) para un proyecto llamado **AcademIQ**, una plataforma de gestión académica estudiantil. El proyecto es un monorepo con dos workspaces: `client` (frontend) y `server` (backend).
>
> **Stack tecnológico:**
> - Frontend: React 18 + TypeScript + Vite + Tailwind CSS
> - Backend: Node.js + Express + TypeScript
> - ORM: Prisma con PostgreSQL
> - Auth: JWT
>
> **Requisitos de estructura:**
> 1. El frontend debe seguir la arquitectura Feature-Based (carpetas por dominio: auth, subjects, tasks, grades).
> 2. El backend debe seguir el patrón MVC adaptado (routes → controllers → services → repository).
> 3. Incluye archivos de configuración: `.gitignore`, `tsconfig.json`, `eslint.config.js`, `.env.example`, `README.md`.
> 4. El `schema.prisma` debe incluir los modelos: `User`, `Subject`, `Task`, `Grade`, `StudyGroup`.
> 5. Genera el `package.json` raíz con scripts de workspace (`dev`, `build`, `lint`, `test`).
>
> **Formato de salida:** Árbol de directorios usando caracteres ASCII con una línea de comentario breve por cada archivo explicando su responsabilidad.
>

* **Ajuste Humano (Gobernanza):**
  La IA generó la carpeta `prisma/` dentro de `server/src/`, lo cual es incorrecto: el CLI de Prisma requiere que `schema.prisma` viva en la raíz del workspace (`server/prisma/`). Se reubicó manualmente. También se añadió `server/src/config/env.ts` para centralizar la validación de variables de entorno con `zod`, práctica de producción que la IA omitió. Finalmente, la IA colocó los tipos compartidos en una carpeta `/shared` dentro del servidor; se reorganizó como un workspace separado (`packages/shared`) para respetar la arquitectura de monorepo con pnpm. Estas tres correcciones demuestran que la IA genera una base útil pero requiere revisión técnica humana para garantizar estándares de calidad reales.

---

## 3. Instrucciones de Ejecución

Cualquier desarrollador puede clonar el repositorio y levantar el proyecto en 3 comandos:

1. **Clonar el repositorio:**
```bash
git clone https://github.com/tu-usuario/academiq.git && cd academiq
```

2. **Instalar dependencias y configurar base de datos:**
```bash
pnpm install && cp server/.env.example server/.env && cp client/.env.example client/.env && pnpm --filter server db:migrate
```
> *(Editar `server/.env` con las credenciales locales de PostgreSQL antes de migrar)*

3. **Ejecutar en entorno de desarrollo:**
```bash
pnpm dev
```
> Frontend disponible en `http://localhost:5173` · API en `http://localhost:3001/api`
