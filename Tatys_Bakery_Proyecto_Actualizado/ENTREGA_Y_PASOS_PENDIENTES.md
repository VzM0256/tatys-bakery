# Taty’s Bakery — paquete académico actualizado

## Cambios incluidos
- Metadatos SEO específicos por página (títulos y descripciones).
- URL canónica absoluta para cada página.
- Metadatos Open Graph y Twitter para compartir enlaces.
- Datos estructurados `WebSite` limitados a identificar el sitio como proyecto académico no oficial.
- `sitemap.xml` con las cuatro rutas públicas.
- `robots.txt` actualizado con la ubicación del sitemap.
- Página `404.html` personalizada.
- Encabezados HTTP básicos de seguridad en `vercel.json`.
- Se conserva el carácter demostrativo: el formulario no envía pedidos ni procesa pagos.

## Publicación en Vercel
1. Descarga/descomprime este ZIP.
2. Sustituye los archivos del proyecto conectado a Vercel por el contenido de esta carpeta (o sube los cambios al repositorio GitHub).
3. Haz commit y push a la rama de producción configurada en Vercel.
4. Espera el despliegue y revisa:
   - https://tatys-bakery.vercel.app/robots.txt
   - https://tatys-bakery.vercel.app/sitemap.xml
   - https://tatys-bakery.vercel.app/404
5. Prueba las cuatro páginas en móvil y escritorio.

## Google Search Console
Requiere acceso del propietario a Google:
1. Añadir la propiedad de dominio o prefijo de URL `https://tatys-bakery.vercel.app/`.
2. Completar la verificación que Google solicite.
3. En Sitemaps, enviar `sitemap.xml`.
4. Inspeccionar la URL principal y solicitar indexación si procede.
5. Guardar capturas de la propiedad verificada, sitemap enviado y estado de indexación.

## Google Business Profile
No se creó ni modificó una ficha comercial. El sitio es explícitamente un proyecto académico independiente y no acredita autorización para administrar el perfil de Taty’s Bakery. Solo el propietario/representante autorizado debe crear, reclamar o verificar una ficha real.

## Dominio propio
No se compró ni configuró un dominio personalizado. Para ello se necesita elegir y adquirir el dominio, tener acceso al registrador y añadirlo en Vercel con sus registros DNS.

## Evidencias que faltan después del despliegue
- Captura de las páginas en escritorio y móvil.
- Captura de `robots.txt` y `sitemap.xml` ya publicados.
- Captura de Vercel mostrando el deployment de producción.
- Captura de Search Console después de verificar y enviar el sitemap.
- Evidencia del dominio propio y/o Google Business únicamente si se contratan/configuran con autorización.

## Nota de transparencia
El proyecto sigue siendo una demostración universitaria no oficial. No se debe presentar como sitio oficial del negocio, ni publicar datos de contacto, dirección, precios o fotografías reales sin autorización.
