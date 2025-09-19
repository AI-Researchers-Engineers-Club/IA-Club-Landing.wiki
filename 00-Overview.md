Estaré definiendo lo que hay hasta ahora en la landing

---

## Estado actual

- Se definieron componentes de secciones usando **componentes atómicos re utilizables**.  
- Los usuarios y credenciales se están manejando a mano en un archivo **js**.  
- Se esta usando **Pinia** con persistencia en **LocalStorage** para cada sección que se rellena por medio del panel de los miembros del comité → se guarda en su respectivo store (ejemplo: `src/stores/sesionsStore.js`).  
- El panel se maneja en una **view separada**: `AddInfoFormView` y tiene sus respectivos componentes de formularios.  
- Estos componentes manejan el almacenamiento junto con su respectivo archivo de la carpeta **stores** y pasan la información (o no, si no es necesario) a un componente más individual para presentar la información.   **Ejemplo:**  Desde `Sesions.vue` traigo los datos de LocalStorage y los paso al componente `Sesion.vue` usado para presentar una sesión individual.

---

## Areas de trabajo

Podemos categorizar los pendientes en:  
- [**Visuales**](01-Visual)  
- [**Funcional**](02-Funcional)  
- [**Buenas prácticas**](03-Buenas-Prácticas)  

Cada una tiene su página específica con checlist tentativos en esta Wiki.
