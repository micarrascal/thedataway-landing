# The Data Way

Landing page estática de The Data Way, creada con HTML y CSS, lista para
publicarse en Netlify. No requiere frameworks, compilación ni dependencias.

## Editar el sitio

- Cambia los textos y enlaces en `index.html`.
- Ajusta estilos y puntos de quiebre en `styles.css`, manteniendo la paleta y
  tipografía de marca.
- Reemplaza `images/isabel.jpg` por tu foto. Conserva el nombre y la ruta para
  que la página siga encontrándola.
- El formulario `newsletter` usa Netlify Forms y redirige a `/gracias/`. Al
  publicar, confirma que la detección de formularios esté habilitada en
  Netlify.
- Los logos y favicons en la raíz y `assets/` son copias de los archivos
  correspondientes del kit de marca.
- Si cambias el dominio o la página principal, actualiza `sitemap.xml`,
  `robots.txt` y las URL canónicas/Open Graph en `index.html`.

## Publicar en Netlify

1. Sube este repositorio a GitHub y, en Netlify, elige **Add new site → Import
   an existing project**.
2. Conecta GitHub, selecciona `thedataway-landing` y la rama `main`. No hace
   falta build command; `netlify.toml` configura el directorio de publicación
   como `.`.
3. Espera el deploy y verifica que el formulario aparezca en
   **Forms → newsletter** después de enviar una prueba.
4. En **Domain management**, añade `thedataway.co` y configura también
   `www.thedataway.co`. Marca el dominio que prefieras como principal.
5. En Namecheap, abre **Domain List → Manage → Nameservers**. Para usar Netlify
   DNS, copia allí los nameservers que Netlify muestra para el dominio y
   guarda el cambio. La propagación puede tardar; no reemplaces registros sin
   revisar antes si sostienen correo u otros servicios del dominio.
6. Cuando Netlify confirme el DNS, habilita HTTPS en **Domain management** y
   verifica que el certificado TLS esté activo.

Si prefieres conservar el DNS de Namecheap, usa los valores exactos de A/ALIAS
para el dominio raíz y CNAME para `www` que Netlify muestra en la configuración
del sitio; no uses valores copiados de otro sitio.

## Probar localmente

Abre `index.html` en un navegador o sirve la carpeta con cualquier servidor
estático local. El formulario solo enviará y guardará suscripciones cuando el
sitio esté desplegado en Netlify.
