# 🏆 SIS-TF - Sistema de Información de Torneos de Fútbol

Bienvenidos a la Wiki del proyecto **SIS-TF**, un sistema web para la gestión de torneos de fútbol institucionales. Esta Wiki contiene toda la documentación del proyecto, incluyendo requerimientos, diseño y planificación del desarrollo.

## 🎯 Objetivo del proyecto

Desarrollar una plataforma web que permita registrar equipos y jugadores, automatizar la programación de partidos, registrar resultados, calcular puntos y mostrar tablas de posiciones en tiempo real. El sistema estará orientado a instituciones educativas, recreativas o deportivas.

---

## 📚 Contenido de la Wiki

- [📋 Registro y Novedades del equipo](https://github.com/LigaDevPro/LigaDevProRepo/wiki/Registro-y-Novedades-del-Equipo)
- [📄 Documento IEEE830](https://github.com/LigaDevPro/LigaDevProRepo/wiki/Documento-IEEE830)
- [🧩 Historias de Usuario](https://github.com/LigaDevPro/LigaDevProRepo/wiki/Historias-de-Usuario)

---

## 👥 Equipo de desarrollo

- Ceballos Agustin – Scrum Master
- Ignacio Matías Cantoni – Developer/testing
- Scaccia Miguel – Developer/testing
- Rojas Walter Rodrigo – Developer
- Machado Juan Manuel – Developer
- Peralta Pablo – Developer

---

## 🛠️ Tecnologías utilizadas

- HTML, CSS
- Angular
- Git / GitHub

---

## 📆 Estado del proyecto

- [x] Documento de requerimientos
- [x] Historias de usuario
- [ ] Desarrollo de funcionalidades
- [ ] Pruebas de integración
- [ ] Entrega final

---
## 📋 Registro de Daily de los Sprints

Documentamos las reuniones diarias realizadas, detallando el progreso de las tareas asignadas, los impedimentos identificados, las acciones planificadas y las asistencias de los miembros del equipo.
[Registro](https://github.com/LigaDevPro/LigaDevProRepo/wiki/Historias-de-Usuario)

---

# ✅ Definition of Done - SIS-TF

La siguiente lista define cuándo una historia de usuario o funcionalidad puede considerarse “terminada” en el proyecto **SIS-TF**:

### 📌 Criterios generales

- [ ] El código implementa correctamente lo descrito en la historia de usuario.
- [ ] Se cumplen todos los criterios de aceptación.
- [ ] El código fue revisado por al menos un integrante del equipo (code review).
- [ ] La funcionalidad fue probada (pruebas unitarias o manuales).
- [ ] Está integrada a la rama principal del proyecto (main).
- [ ] No se generan errores en consola ni fallos visibles al usarla.
- [ ] Se actualizó la documentación, si corresponde.
- [ ] La interfaz es comprensible y funcional para el usuario final.
- [ ] La *issue* en GitHub fue cerrada correctamente y con comentarios claros.

---

💡 Esta definición busca asegurar la **calidad**, **coherencia** y **terminación real** de cada funcionalidad entregada dentro del proyecto.

### Sistema de branching

Nuestro proyecto utiliza un sistema de ramas basado en Git para organizar el desarrollo de manera eficiente y colaborativa. A continuación, se describen las ramas principales y las ramas individuales de los integrantes del equipo.

Ramas Principales

> main

* Rama principal del proyecto.
* Contiene el código en producción, es decir, la versión estable y funcional que está disponible para el usuario.
* Solo se actualiza mediante merges desde la rama develop cuando una versión está lista para ser lanzada.
* No se permite hacer commits directos en esta rama.

> develop

* Rama de integración para el desarrollo activo.
* Aquí se combinan todas las funcionalidades nuevas y correcciones antes de pasar a producción.
* Los integrantes del equipo realizan merges desde sus ramas individuales a develop después de revisiones.
* No se permite hacer commits directos en esta rama; solo se actualiza mediante pull requests aprobados.

### Ramas Individuales

Cada integrante del equipo tiene una rama propia para trabajar en sus tareas asignadas. Estas ramas se crean a partir de develop y se nombran con el nombre del integrante. Una vez completada una funcionalidad, se realiza un pull request hacia develop.