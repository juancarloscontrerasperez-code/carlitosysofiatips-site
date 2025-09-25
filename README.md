# Carlitos & Sofía – Academia Piloto (2 módulos)

**Objetivo:** plataforma educativa estática (costo $0) para 2 videos con guía PDF y examen.  
- Progreso por usuario en el navegador (localStorage).  
- Aprobación si **video ≥ 80%** y **examen ≥ 70%**.  
- Desbloqueo del siguiente módulo y medalla final.  
- **Opcional (gratis):** registrar resultados en Google Sheets mediante Google Apps Script (instrucciones abajo).

---

## 📦 Contenido
- `index.html` – Login (nombre/empresa/email) y acceso al curso.
- `course.html` – Listado de módulos, progreso y export/reset local.
- `lesson.html` – Reproductor YouTube + guía PDF + examen.
- `assets/config.js` – Configuración del curso, preguntas y enlaces.
- `assets/app.js` – Lógica de progreso, evaluación y tracking.
- `assets/styles.css` – Estilos.
- `google-apps-script/Code.gs` – Endpoint de Apps Script para registro en planilla.

---

## 🚀 Cómo usar (rápido)
1. **Reemplaza** en `assets/config.js`:
   - `VIDEO_ID_1` y `VIDEO_ID_2` por tus IDs reales de YouTube (p. ej. https://youtu.be/`ABCD` → ID = `ABCD`).
   - `guidePdfUrl` por links a tus guías PDF (Drive público o cualquier hosting).
2. Abre `index.html` en tu navegador → completa email → entra al curso.
3. Ver ≥80% del video + aprobar ≥70% el examen → desbloquea siguiente módulo.

> 💡 Puedes alojarlo gratis en **GitHub Pages** o **Netlify** (arrastrar y soltar).

---

## 🧪 Consejos
- Deja los videos en **YouTube como NO LISTADO** y embédelos con su ID.
- Si la API de YouTube no carga (algunos bloqueadores), el progreso puede no avanzar. Como fallback, puedes bajar el umbral de video en `app.js` o pedir al alumno que quite el bloqueador temporalmente.

---

## 📝 Registro en la nube (opcional, gratis con Google)
Esto te permite ver quién aprobó (empresa, email, módulo, nota, % visto) en una planilla.

### A. Crear la planilla
1. Entra a Google Drive → `Nuevo` → `Hojas de cálculo` → **“CYS_Academia_Piloto”**.
2. En la primera fila crea encabezados:  
   `ts, courseId, moduleId, moduleTitle, name, email, company, score, watched, passed`

### B. Crear Apps Script web
1. En la planilla: `Extensiones` → `Apps Script`.
2. Crea un archivo `Code.gs` y pega el contenido de `google-apps-script/Code.gs` de este proyecto.
3. Reemplaza **`SPREADSHEET_ID`** por el ID de tu planilla (lo ves en la URL).
4. `Implementar` → `Implementar como aplicación web`:
   - **Descripción:** CYS API
   - **Ejecutar como:** Tú
   - **Quién tiene acceso:** Cualquiera con el enlace
5. Copia la **URL del despliegue**.

### C. Conectar desde la web
1. Abre `assets/config.js` y pega la URL en `GAS_LOG_URL`.
2. Sube los archivos al hosting (GitHub Pages/Netlify).
3. Listo: cada vez que un alumno envíe el examen, se registrará una fila.

### D. Dashboard (Looker Studio – gratis)
1. Entra a Looker Studio (Data Studio).  
2. Conecta la planilla de Google como fuente.  
3. Crea un tablero con filtros por **empresa**, **módulo**, **aprobado**.

---

## 🛡️ Privacidad y buenas prácticas
- No recolectes datos sensibles; email y empresa suelen ser suficientes.
- En el pie de `index.html` agrega un enlace a tu política de privacidad cuando la tengas.
- Si pasas a producción, considera OAuth o un LMS con cuentas por empresa.

---

## 🧩 Extender a más módulos
- Duplica un objeto `modules` en `config.js` con un nuevo `id`, `title`, `youtubeId`, `guidePdfUrl` y `quiz`.
- El sistema bloqueará automáticamente el módulo N+1 hasta que aprueben el N.

---

## ❓Soporte
- Si ves errores de CORS al llamar al Apps Script, verifica que la App esté desplegada con acceso “Cualquiera con el enlace”.
- Si el video no avanza progreso, revisa bloqueadores o la red corporativa.


---

## v0.3 (Gamificación)
- Modal de medalla 🥇 al aprobar un módulo (entre Módulo 1 y 2).
- Trofeo final 🏆 al completar todos los módulos (pantalla emergente y badge en curso).
- Estilos de modal y feedback visual inmediato.
