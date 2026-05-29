# Guía para subir tu página a Netlify

## ⏱️ Tiempo total: ~10 minutos

---

## Paso 1 — Prepara la carpeta (1 min)

1. Abre el Explorador de Windows.
2. Ve a: `C:\Users\Daniel\OneDrive\Documentos\claude\tarejat de presentacion`
3. Crea una **carpeta nueva** en tu Escritorio llamada `daniel-web`.
4. Copia SOLO estos 3 archivos a `daniel-web`:
   - `index.html`
   - `styles.css`
   - `script.js`

> ⚠️ NO copies la carpeta `.claude/` ni `tarjeta.html` ni `GUIA-NETLIFY.md`. Solo los 3 archivos del sitio.

---

## Paso 2 — Sube a Netlify Drop (2 min)

1. Abre tu navegador y ve a: **https://app.netlify.com/drop**
2. Verás un recuadro grande que dice **"Drag and drop your site folder here"**.
3. Arrastra la carpeta `daniel-web` completa al recuadro.
4. Espera 10–20 segundos. Netlify subirá los archivos.
5. ✅ Te dará una URL tipo: `https://random-name-12345.netlify.app`

**Tu sitio ya está ONLINE y público.** Copia esa URL y pruébala en otro dispositivo.

---

## Paso 3 — Crea una cuenta gratis (3 min)

Para conservar tu sitio (sin cuenta se borra en 24h):

1. En la misma página, te aparecerá **"Sign up to claim your site"**.
2. Regístrate con tu email `danieljvolivares@gmail.com` o con Google.
3. Confirma tu correo.
4. Tu sitio quedará guardado permanentemente en tu dashboard.

---

## Paso 4 — Cambia el nombre del sitio (2 min)

Para tener una URL más profesional como `danielvillavicencio.netlify.app`:

1. Entra a tu dashboard de Netlify → click en tu sitio.
2. Click en **"Site configuration"** (en el menú lateral).
3. Click en **"Change site name"**.
4. Escribe: `danielvillavicencio` (o lo que prefieras).
5. Guarda. Tu URL será: `https://danielvillavicencio.netlify.app`

---

## Paso 5 (Opcional) — Conectar dominio propio (5 min)

Si compras un dominio (ej. `danielvillavicencio.com` en Namecheap o GoDaddy):

1. En Netlify → tu sitio → **"Domain management"** → **"Add custom domain"**.
2. Escribe tu dominio y sigue las instrucciones.
3. Netlify te dará 2 opciones:
   - **Más fácil**: cambiar los nameservers en tu proveedor de dominio a los de Netlify.
   - **Más técnica**: agregar registros DNS tipo A y CNAME.
4. Espera 1–24 horas a que se propague.
5. ✅ Tu sitio responderá en `https://danielvillavicencio.com` con HTTPS gratis incluido.

---

## 🔄 Cómo actualizar el sitio en el futuro

Cuando edites `index.html`, `styles.css` o `script.js`:

1. Entra a tu dashboard de Netlify.
2. Click en tu sitio → pestaña **"Deploys"**.
3. Verás un recuadro abajo: **"Drag and drop your site folder here to deploy"**.
4. Arrastra la carpeta `daniel-web` actualizada.
5. En 15 segundos los cambios estarán online.

---

## ✅ Checklist final

- [ ] Carpeta `daniel-web` creada con los 3 archivos
- [ ] Sitio subido a Netlify Drop
- [ ] Cuenta de Netlify creada y email confirmado
- [ ] Nombre del sitio cambiado a algo profesional
- [ ] (Opcional) Dominio propio conectado
- [ ] URL final guardada y compartida en tus redes

---

## 💡 Tips

- **Netlify es 100% gratis** para sitios estáticos como este (hasta 100GB de tráfico al mes).
- **HTTPS automático**: Netlify activa el candado verde sin que hagas nada.
- **Velocidad**: tu sitio carga desde CDN global, mucho más rápido que Wix.
- **Analytics**: puedes activar Netlify Analytics ($9/mes) o usar Google Analytics gratis insertando el script en `index.html`.

---

## 🆘 Si algo falla

- **El sitio no se ve bien**: revisa que los 3 archivos estén en la MISMA carpeta (no en subcarpetas).
- **Las fuentes no cargan**: necesitas conexión a internet en quien lo visite (las fuentes vienen de Google Fonts).
- **El dominio no conecta**: espera hasta 24h después de cambiar nameservers.
- **404 al refrescar**: no aplica a este sitio (es de una sola página).

¿Algún paso no salió? Vuelve y me dices qué pasó.
