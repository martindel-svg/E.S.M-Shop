# ESM-Shop

Sitio estático de presentación de productos para E.S.M — Exclusive Scents & Merchandise.

## Descripción breve
Página estática (HTML/CSS/JS) con carrusel de productos, modales de detalles y compra, verificación por correo local (propietario: **martin.delgado@apc.edu.ec**), y panel de propietario para arrastrar/soltar imágenes (almacenadas en localStorage del navegador).

## Características principales
- Carrusel con transiciones y controles (flechas, teclado).  
- Modales: Ver detalles, Comprar y Pedir cotización.  
- Botones por producto: Ver detalles, Comprar y (en productos seleccionados) Pedir cotización.  
- Panel de propietario protegido por correo local (solo quien use martin.delgado@apc.edu.ec ve zonas de upload).  
- Arrastrar/soltar imágenes para QR y fondos de producto (guardadas en localStorage).  
- Cálculo de plan de pago a 6 meses en el modal de cotización (solo para productos configurados).  
- Rutas de imágenes relativas (carpeta `t.t.coss/`).

## Estructura de archivos
- `index.html` — archivo principal con todo el código (HTML / CSS / JS).  
- `t.t.coss/` — carpeta con imágenes usadas (ej.: `o.jpeg`, `oo.jpeg`, `ooo.jpeg`, `oooo.jpeg`, `phantom.avif`, `espada.jpeg`, `.t.jpeg`, `QR.png`).  
- `README.md` — este documento.

## Previsualización local
1. Abre la carpeta del proyecto en tu sistema.  
2. Sirve el sitio localmente (opcional pero recomendado) con un servidor estático:
   - Python 3: `python -m http.server 8000`  
   - Luego abre: `http://localhost:8000/`

Nota: si abres el archivo directamente (doble clic en `index.html`) funcionará, pero algunas funciones que dependen de contextos de servidor pueden requerir servirlo.

## Publicar en GitHub Pages (pasos rápidos)
1. Crea un repositorio en GitHub (público).  
2. Sube `index.html` y la carpeta `t.t.coss/` (puedes arrastrar y soltar los archivos desde la interfaz web).  
3. En el repositorio ve a Settings → Pages → Source → selecciona `main` branch y `/ (root)` → Save.  
4. GitHub generará la URL pública: `https://<tu-usuario>.github.io/<tu-repo>/`.  
5. Asegúrate de usar rutas relativas en `index.html` (ej.: `t.t.coss/o.jpeg`) para que las imágenes se muestren.

## Cómo añadir este README desde la web de GitHub (sin terminal)
1. Abre tu repositorio en GitHub.  
2. Pulsa el botón `Add file` → `Create new file`.  
3. Nombra el archivo `README.md`.  
4. Pega el contenido del README (el bloque de arriba).  
5. Baja a "Commit new file", escribe un mensaje (ej. `Add README`) y pulsa `Commit new file`.  

## Cómo añadir este README con terminal (comandos listos)
```bash
# en la carpeta del proyecto
git add README.md
git commit -m "Add README"
git push origin main

---

### Subir el README desde la interfaz web: pasos exactos rápidos
1. Abre https://github.com/ y entra en tu repo ESM-Shop.  
2. Click en "Add file" → "Create new file".  
3. En "Name your file" escribe README.md.  
4. Pega el contenido (el bloque Markdown de arriba).  
5. Abajo en "Commit new file" escribe “Add README” y pulsa el botón verde.  
6. Listo — el README aparecerá en la portada del repo.

---

### Si quieres que lo haga “por ti” manualmente
Dame permiso para guiarte en tiempo real: dime si prefieres que te pase los pasos para hacerlo por web (te doy capturas opcionales) o por terminal (te doy los comandos y qué pegar). Puedo también generar el archivo README.md y un comando curl/PowerShell para crear el archivo en tu máquina si quieres instrucciones más automáticas.
