# Desarrollo del Sistema: Scanner de Hojas de Vida
## Desarrollo del Reto 2 Magneto

**Autores:**
- Gabriela Sanabria  
- Juan Esteban Alzate  
- Juan José Rodríguez  
- María Alejandra Ocampo  

**Universidad EAFIT**  
**Ingeniería de Sistemas**  
**Docente:** Paola Andrea Noreña  

**Ingeniería de Software**  
**26 de junio de 2025**  

---

# Scanner de Hojas de Vida

## Contenido
1. [Generalidades del proyecto](#generalidades-del-proyecto)
   - [Descripción del problema y su solución](#descripcion-del-problema-y-su-solucion)
   - [Personas y roles del proyecto](#personas-y-roles-del-proyecto)
   - [Público objetivo y contexto](#publico-objetivo-y-contexto)
   - [Descripción del proceso de interacción](#descripcion-del-proceso-de-interaccion)
2. [Exploración de antecedentes y aplicaciones similares](#exploracion-de-antecedentes-y-aplicaciones-similares)
3. [Artefactos y Actividades Ágiles](#artefactos-y-actividades-agiles)
   - [Ceremonias Ágiles](#ceremonias-agiles)
   - [Visión de producto y User Story mapping](#vision-de-producto-y-user-story-mapping)
   - [Backlog de producto](#backlog-de-producto)
   - [Sprint Backlog](#sprint-backlog)
4. [Sketches Iniciales](#sketches-iniciales)
5. [Pruebas de aceptación](#pruebas-de-aceptacion)
6. [Diagrama de alto nivel](#diagrama-de-alto-nivel)
7. [Matriz de solución](#matriz-de-solucion)
8. [Referencias y fuentes](#referencias-y-fuentes)

---

## Generalidades del Proyecto

### Descripción del problema y su solución

**Problema:**  
En muchos empleos operativos, los candidatos aún entregan hojas de vida en formato físico. Esto genera pérdidas de documentos, desorganización y dificultades en la digitalización de los datos. Se estima que en algunos puntos de recepción pueden perderse hasta 500 hojas de vida por mes.

**Solución:**  
Se desarrollará una aplicación web accesible mediante un código QR en puntos físicos de recepción. Las opciones de digitalización incluyen:
1. Subida de archivo PDF con extracción automática de información.
2. Carga de imagen con tecnología OCR.
3. Llenado manual de formulario.

El sistema permitirá previsualizar y editar la información antes de enviarla a Magneto en formato JSON. La interfaz será mobile-first y mantendrá la identidad visual de Magneto.

### Personas y roles del proyecto

| Persona | Nombre | Rol |
|---------|----------------------|----------------------------------------|
| Scrum Master | Juan Esteban Alzate | Gestiona ceremonias ágiles y facilita comunicación. |
| Product Owner | Magneto (Juan Camilo Restrepo) | Define requisitos y prioriza backlog. |
| Líder Técnico | Santiago Sagobal | Supervisa arquitectura e integración de APIs. |
| Integrante 1 | María Alejandra Ocampo | Desarrolladora Frontend & Backend. |
| Integrante 2 | Gabriela Sanabria | Desarrolladora Frontend & Backend. |
| Integrante 3 | Juan José Rodríguez | Desarrollador Frontend & Backend. |
| Integrante 4 | Juan Esteban Alzate | Desarrollador Frontend & Backend. |

### Público objetivo y contexto

La plataforma **Hojii Scan** digitaliza hojas de vida mediante PDF, imágenes con OCR o formularios manuales. Los datos se envían a Magneto para su gestión. En futuras fases, se permitirá a reclutadores solicitar hojas de vida específicas.

### Descripción del proceso de interacción

- **Diagrama en Miro:** [Ver aquí](https://acortar.link/Jhf886)
- **Descripción:** El flujo se enfoca en la digitalización de hojas de vida. En esta fase, no se incluyen funcionalidades para reclutadores.

## Exploración de Antecedentes y Aplicaciones Similares

1. **[Hoja de vida online](https://www.hoja-de-vida.co/hoja-de-vida-online/)**  
   - Digitalización mediante plantillas predefinidas.
   - Diferenciación: Nuestra solución optimiza la plantilla para Magneto.

2. **[EditPad - Imagen a Texto (OCR)](https://www.editpad.org/tool/es/imagen-a-texto)**  
   - Convierte imágenes en texto digital.
   - Diferenciación: Nuestro sistema permite validar y editar antes de enviar.

3. **[Google Drive - Digitalización de Documentos](https://workspace.google.com/intl/es-419/products/drive/)**  
   - Escaneo y almacenamiento de documentos.
   - Diferenciación: Integración con Magneto y acceso mediante QR.

## Artefactos y Actividades Ágiles

### Ceremonias Ágiles

- Reuniones cada 10-15 días.
- Preguntas clave:
  1. ¿Qué hiciste la semana pasada?
  2. ¿Qué harás esta semana?
  3. ¿Tuviste problemas con las tareas?
- Comunicación en Teams.
- **Weeklys:** [Repositorio en GitHub](https://github.com/gabriela611/EAFIT-ING.-SOFTWARE-RETO-2/wiki)

### Visión de Producto y User Story Mapping

- **Miro:** [Enlace](https://miro.com/welcomeonboard/MTNVUFlkUVRxdXhXM1FoY1RVa0tXZDlOcjZleS9VcDZjMWxyRUhhZFVQTXRuRElra2tad0pGM3NYMUhXdml4T0VqQ2ViNEV4WXgwNjRVSjNvbEJtczhOTE5hQVhZUWJidzNkWEx2VWdyRGQ2U0ptelo1Yk5IdU52SFpKM0lKVVlNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=559505360018)

### Backlog de Producto y Sprint Backlog

Captura de pantalla de las 20 historias de usuario (ya se encuentran en el backlog)

## Sketches Iniciales

- **Figma:** [Ver diseño](https://www.figma.com/design/yt7Tzxfv2582Y8ci4dPi79/Hojii-Scan?node-id=0-1&m=dev&t=88GnpbmCoal0DasH-1)

## Pruebas de Aceptación

| ID | Escenario | Paso de Prueba | Resultado Esperado | Estado |
|----|-----------|----------------|--------------------|--------|
| US01 | Cargar PDF | Subir un archivo | Validación correcta | Pendiente |
| US02 | Código QR | Escanear QR | Acceso sin instalación | Pendiente |
| US03 | Confirmación | Enviar HV | Mensaje de éxito | Pendiente |
| US04 | OCR PDF | Subir PDF | Extraer datos clave | Pendiente |
| ... | ... | ... | ... | ... |

## Diagrama de Alto Nivel

![image](https://github.com/user-attachments/assets/80b0e0ed-1ba5-4947-8732-39c8bfd96a0f)

## Matriz de Solución

![image](https://github.com/user-attachments/assets/20983f10-b6be-40a2-95b0-d71912fd8b1b)

## Referencias y Fuentes

- [Hoja de vida online](https://www.hoja-de-vida.co/hoja-de-vida-online/)
- [EditPad - OCR](https://www.editpad.org/tool/es/imagen-a-texto)
- [Google Drive](https://workspace.google.com/intl/es-419/products/drive/)
- [Formato hoja de vida](https://www.sanmateo.edu.co/docs/hoja_de_vida.pdf)
- [Magneto](https://www.magneto365.com/es/blog/...)

---

¡Listo para pegar en GitHub! 🚀



























































































































