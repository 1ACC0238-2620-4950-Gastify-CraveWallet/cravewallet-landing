# CraveWallet — Landing Page

Landing page oficial de **CraveWallet** (by **Gastify**), gestor de suscripciones, membresías y gastos de delivery desarrollado como proyecto de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC).

## Stack tecnológico

- **Framework:** Next.js 16 (App Router) + React 19 + TypeScript
- **Estilos:** Tailwind CSS v4 + Design System Material Design 3 (modo claro y oscuro)
- **Internacionalización (i18n):** Inglés por defecto (`/en`, `en-US`) y Español Latinoamérica (`/es`, `es-419`) mediante `lib/i18n.ts`, `proxy.ts` y `dictionaries/*.json`

## Desarrollo local

```bash
npm ci
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador (redirige automáticamente a `/en` por defecto o a `/es` si el navegador prefiere español).

Para verificar calidad de código y compilación de producción:

```bash
npm run lint
npm run build
```

---

## Cómo configurar los videos (About the Product & About the Team)

La sección de videos (`components/Videos.tsx`, ancla `#videos`) está lista para incrustar los videos **About the Product** y **About the Team** de YouTube exigidos por la rúbrica del curso. Mientras las URLs estén vacías (`""`), la sección no se renderiza en la página.

Para activarla, pega los enlaces de YouTube (acepta formatos `https://www.youtube.com/watch?v=...`, `https://youtu.be/...` o `https://www.youtube.com/embed/...`) en **`lib/videos.ts`**:

```ts
// lib/videos.ts
export const VIDEO_URLS = {
  aboutProduct: process.env.NEXT_PUBLIC_VIDEO_ABOUT_PRODUCT_URL ?? "https://www.youtube.com/watch?v=TU_ID_PRODUCTO",
  aboutTeam: process.env.NEXT_PUBLIC_VIDEO_ABOUT_TEAM_URL ?? "https://www.youtube.com/watch?v=TU_ID_EQUIPO",
} as const;
```

También puedes definir las variables de entorno `NEXT_PUBLIC_VIDEO_ABOUT_PRODUCT_URL` y `NEXT_PUBLIC_VIDEO_ABOUT_TEAM_URL` en Vercel o en `.env.local` sin modificar el código.

---

## Términos y Condiciones (`/[lang]/terms`)

La página de Términos y Condiciones está disponible en ambos idiomas (`/en/terms` y `/es/terms`) y enlazada desde el pie de página (`components/Footer.tsx`). Su contenido se encuentra en `dictionaries/en.json` y `dictionaries/es.json` bajo la clave `"terms"`.

Los diccionarios identifican a Gastify como proyecto académico de la UPC y muestran el correo del equipo para soporte, privacidad y solicitudes de eliminación de cuenta.
