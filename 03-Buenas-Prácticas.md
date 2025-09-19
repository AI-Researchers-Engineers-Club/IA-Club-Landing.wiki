Ideas de buenas prácticas que podemos seguir para mantener orden en el desarrollo del proyecto.

---

## Código
- Usar **linting y formateo automático** (ESLint, Prettier).  
- Dividir los componentes en **atómicos** (un boton, una card), **moleculares** (una seccion que use botones y cards) y **vistas** 
- Documentar los componentes con comentarios breves cuando sea necesario.  
- Separar las vistas de la principal para evitar **saturación**.

---

## Git
- Crear **issues en el repositorio** para cada actividad antes de empezar a trabajar, junto con una **revisión previa** de los issues en los que esté trabajando otra persona. Se puede estandarizar una **plantilla de issue**.  
- Abrir **ramas** correspondientes para cada issue.  
- Usar **convenciones de nombramiento** de ramas e issues. Ejemplos:
  - `feature/<nombre-funcionalidad>`: nuevas características  
  - `bugfix/<descripcion-breve>`: corrección de errores  
  - `hotfix/<descripcion-breve>`: cambios urgentes 
  - `docs/<descripcion-breve>`: cambios en la documentación  
  - `bug/<descripcion-breve>`: reporte de errores o defectos (para nombramiento de issues)
- Hacer **commits pequeños** y con mensajes claros (ejemplo: `feat: agrega formulario de contacto`).  
- Usar **pull requests** para revisar cambios antes de integrarlos a la rama principal.
