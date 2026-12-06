<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=220&section=header&text=Zableke&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Gesti%C3%B3n%20de%20tutor%C3%ADas%20universitarias&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="Zableke"/>

## 🎓 Gestión de tutorías universitarias

![Next.js](https://img.shields.io/badge/Next.js-14477E?style=for-the-badge) ![TypeScript](https://img.shields.io/badge/TypeScript-14477E?style=for-the-badge) ![GraphQL](https://img.shields.io/badge/GraphQL-14477E?style=for-the-badge) ![Prisma](https://img.shields.io/badge/Prisma-14477E?style=for-the-badge) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14477E?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-14477E?style=for-the-badge) ![Playwright](https://img.shields.io/badge/Playwright-14477E?style=for-the-badge)

![Rol](https://img.shields.io/badge/Desarrollador%20principal%20%28en%20equipo%29-2BC0E4?style=flat-square) ![Código](https://img.shields.io/badge/C%C3%B3digo-privado-0F2027?style=flat-square&logo=github)

</div>

---

## 📌 Qué es
> Sistema para organizar tutorías: ofertas, horarios, inscripciones, asistencia y reportes, con roles diferenciados.

## ✨ Funciones
| | Función |
|:-:|---|
| ⚡ | Ofertas, horarios e inscripciones |
| ⚡ | Asistencia y reportes |
| ⚡ | Roles de administración, coordinación y tutoría |
| ⚡ | Notificaciones |

## 🙋 Mi aporte
- Reforzamiento de seguridad tras auditorías
- Suite E2E con Playwright y CI con lint, tipos y cobertura
- Diseño responsive y accesibilidad
- Manuales de usuario

## 🤝 Equipo y créditos
Hecho en equipo junto a:
- [@Menderin](https://github.com/Menderin)

## 🏗️ Arquitectura
```mermaid
flowchart LR
  U[Usuario] --> W[Next.js]
  W --> A[API GraphQL]
  A --> DB[(PostgreSQL)]
  A --> G[Google]
  classDef n fill:#14477E,stroke:#2BC0E4,color:#fff
  class A,DB,G,U,W n
```

> 🔒 El código es privado. Este repositorio solo muestra el proyecto: no contiene código fuente, credenciales ni datos personales.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=120&section=footer" width="100%" alt=""/>
