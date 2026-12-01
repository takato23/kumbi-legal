# Kumbi Public Legal & Support Static Site (`docs/public-site/`)

Este directorio resuelve el bloqueo de `kumbi-privacy` en `*.supabase.co` (donde el gateway de Supabase reescribe `Content-Type: text/html` a `text/plain` por políticas anti-phishing en subdominios compartidos).

Contiene páginas HTML5 estáticas puras, bilingües (`ES` / `EN`), responsivas, con modo claro/oscuro Valija Atelier y **cero trackers o scripts externos**:

- `/` (`index.html`) — Hub legal y soporte
- `/privacy/` (`privacy/index.html`) — Política de Privacidad (ES / EN)
- `/terms/` (`terms/index.html`) — Términos de Uso y Suscripción + enlace a Apple Standard EULA (ES / EN)
- `/support/` (`support/index.html`) — Centro de Soporte, FAQ y contacto directo (ES / EN)

## Cómo publicarlo en 2 minutos

### Opción A — Dominio propio (`https://no-tengo-nada-para-ponerme.app`) en Cloudflare Pages / Vercel / Netlify
1. Subí o apuntá el directorio de salida a `docs/public-site`.
2. Verificá que `https://no-tengo-nada-para-ponerme.app/privacy/` y `https://no-tengo-nada-para-ponerme.app/support/` respondan `HTTP 200` con `Content-Type: text/html; charset=utf-8`.
3. `notengonadapraponerme/Info.plist` ya trae configuradas esas URLs exactas (`APP_PRIVACY_POLICY_URL` y `APP_SUPPORT_URL`).

### Opción B — GitHub Pages (gratis, HTTPS inmediato)
1. Creá un repositorio público liviano (p. ej. `kumbi-legal`) y copiá el contenido de `docs/public-site/` a la raíz de `main`.
2. Activá **Settings → Pages → Deploy from a branch (`main` / `/root`)**.
3. Actualizá en `notengonadapraponerme/Info.plist` (y en App Store Connect):
   - `APP_PRIVACY_POLICY_URL` → `https://<tu-usuario>.github.io/kumbi-legal/privacy/`
   - `APP_SUPPORT_URL` → `https://<tu-usuario>.github.io/kumbi-legal/support/`
   (o configurá `no-tengo-nada-para-ponerme.app` como *Custom domain* en GitHub Pages y no tenés que tocar `Info.plist`).
