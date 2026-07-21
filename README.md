# Flowtegrate — Landing Pages

Sitio de landings de oferta única para **flowtegrate.com**, construido en [Astro](https://astro.build) (cero JS por defecto, carga instantánea). Cada servicio vive en su propia página, con su propio botón de WhatsApp con texto pre-cargado distinto (así sabes de qué landing viene cada lead, sin analítica).

## Páginas incluidas

| Ruta | Servicio |
|---|---|
| `/` | Página madre — elige entre las dos ofertas |
| `/automatizacion-facturas` | Automatización de facturas (caso Constructora) |
| `/contenido-ia` | Pack de contenido con IA (caso Floralia) |

## ⚠️ Antes de publicar — reemplaza estos 3 placeholders

1. **Tu número de WhatsApp**: en `src/pages/index.astro`, `automatizacion-facturas.astro` y `contenido-ia.astro`, reemplaza `56900000000` por tu número real (formato `56 9 XXXX XXXX` sin espacios ni el `+`).
2. **Tu Web3Forms access key**: crea una gratis en [web3forms.com](https://web3forms.com) y reemplaza `WEB3FORMS_ACCESS_KEY` en `src/components/FormularioContacto.astro`.
3. **Las secciones "Caso real en desarrollo"**: apenas midas resultados reales (horas ahorradas, nº de facturas procesadas, etc.), reemplaza el texto honesto actual por el número exacto. Está marcado con `nota-honesta` en el CSS para que sea fácil de encontrar y actualizar.

## Desarrollo local

```bash
npm install
npm run dev       # http://localhost:4321
```

## Agregar una landing nueva (una oferta = un archivo)

1. Copia `src/pages/contenido-ia.astro` como punto de partida.
2. Guárdalo como `src/pages/nombre-de-tu-oferta.astro` — Astro la publica automáticamente en `flowtegrate.com/nombre-de-tu-oferta`.
3. Cambia el titular, el precio y el mensaje de WhatsApp pre-cargado.
4. Añade la tarjeta correspondiente en `index.astro` si quieres que aparezca en la página madre.

## Desplegar — GitHub + Cloudflare Pages

### 1. Subir el proyecto a GitHub
```bash
# Si aún no tienes un repo creado en github.com:
# 1. Ve a github.com → New repository → nómbralo "flowtegrate-landings" → NO marques "Add README" → Create repository

git remote add origin https://github.com/TU-USUARIO/flowtegrate-landings.git
git branch -M main
git push -u origin main
```

### 2. Conectar Cloudflare Pages
1. Entra a **dash.cloudflare.com** → **Workers & Pages** → **Create application** → pestaña **Pages** → **Connect to Git**.
2. Autoriza el acceso a GitHub y elige el repo `flowtegrate-landings`.
3. En la configuración de build:
   - **Framework preset:** Astro
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
4. Click **Save and Deploy**. En 1-2 minutos tendrás una URL tipo `flowtegrate-landings.pages.dev` funcionando.

### 3. Conectar el dominio flowtegrate.com
1. Dentro del proyecto de Pages → pestaña **Custom domains** → **Set up a domain** → escribe `flowtegrate.com`.
2. Si tu dominio ya usa Cloudflare como DNS, se activa automáticamente. Si no:
   - Ve a **Cloudflare** → agrega el sitio `flowtegrate.com` (plan gratis) → Cloudflare te da 2 nameservers.
   - Entra a donde compraste el dominio y reemplaza los nameservers actuales por los de Cloudflare.
   - Espera la propagación (minutos a un par de horas) y repite el paso de **Custom domains**.
3. Repite el mismo paso para `www.flowtegrate.com` si quieres que ambas versiones funcionen.

### 4. Cada vez que quieras actualizar el sitio
```bash
git add .
git commit -m "Actualiza landing de X"
git push
```
Cloudflare Pages reconstruye y publica automáticamente con cada `push` a `main` — no hay paso manual adicional.

## Límites del plan gratis (verificados, julio 2026)
- Cloudflare Pages: ancho de banda y solicitudes **ilimitados**, 500 builds/mes, 1 build concurrente, hasta 100 dominios personalizados por proyecto.
- Web3Forms: 250 envíos de formulario al mes, retención de envíos de 30 días (revisa tu email de notificación igual, no dependas solo del dashboard).

## Stack
- [Astro](https://astro.build) — HTML-first, cero JS por defecto
- Tipografías: Fraunces (display) + IBM Plex Sans (texto) + IBM Plex Mono (datos/precios), vía Google Fonts
- Sin frameworks de CSS — tokens de diseño propios en `src/styles/global.css`
