# 🏥 FSJB · Gestión Preferencial — Dashboard Consultorio 14

Dashboard de seguimiento de autorizaciones y citas para el segmento preferencial de la **Fundación San José de Buga**, consumiendo datos en tiempo real desde Google Sheets.

## 🌐 URL pública
Una vez publicado en GitHub Pages, el dashboard estará disponible en:
```
https://TU-USUARIO.github.io/fsjb-preferencial/
```

---

## 🚀 Publicación en GitHub Pages (paso a paso)

### Paso 1 — Crear el repositorio
1. Ir a [github.com/new](https://github.com/new)
2. Nombre del repositorio: `fsjb-preferencial`
3. Visibilidad: **Public** ✅
4. Clic en **Create repository**

### Paso 2 — Subir los archivos
**Opción A — Desde el navegador (más fácil):**
1. En el repositorio recién creado, clic en **"uploading an existing file"**
2. Arrastra el archivo `index.html` y suéltalo
3. Clic en **"Commit changes"**

**Opción B — Desde Git (si tienes Git instalado):**
```bash
git init
git add .
git commit -m "Dashboard FSJB Gestión Preferencial"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/fsjb-preferencial.git
git push -u origin main
```

### Paso 3 — Activar GitHub Pages
1. En el repositorio → pestaña **Settings**
2. Menú lateral → **Pages**
3. En *Source* seleccionar: **Deploy from a branch**
4. Branch: **main** / Folder: **/ (root)**
5. Clic en **Save**

⏳ En 1-2 minutos el sitio estará en línea en:
`https://TU-USUARIO.github.io/fsjb-preferencial/`

---

## 🔄 Actualizar datos

El dashboard lee el Google Sheet **automáticamente** en cada apertura.  
No necesitas hacer nada: cuando actualizas el Sheet, el dashboard refleja los cambios al refrescar la página.

Si cambias la URL del Google Sheet, edita esta línea en `index.html`:
```javascript
const CSV_URL = 'TU_NUEVA_URL_CSV';
```

---

## 📊 Indicadores incluidos

| Indicador | Descripción |
|---|---|
| Total ordenamientos | Conteo total del período filtrado |
| Tasa de autorización | % de órdenes con número de autorización registrado |
| Tasa de agendamiento | % de órdenes con cita asignada |
| Gestión efectiva | % con autorización Y cita (ciclo completo) |
| Prom. días autorización | Días promedio entre ordenamiento y autorización |
| Prom. días cita | Días promedio entre autorización y asignación de cita |
| Oportunidad autorización | % autorizadas en ≤2 días |
| Oportunidad cita | % citas asignadas en ≤5 días post-autorización |

---

## 🔒 Privacidad

Los nombres de pacientes se muestran **anonimizados** (solo iniciales + últimos 3 dígitos del N° de historia). Los datos reales del Sheet nunca se exponen en texto plano en el dashboard público.

---

## 🏗️ Tecnologías usadas

- HTML5 / CSS3 / JavaScript vanilla
- [Chart.js 4.4](https://www.chartjs.org/) — gráficos
- [PapaParse 5.4](https://www.papaparse.com/) — lectura CSV
- Google Sheets CSV público — fuente de datos
- GitHub Pages — hosting gratuito

---

*Desarrollado para la Coordinación de Planeación y Proyectos — FSJB*
