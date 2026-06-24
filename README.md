# Invitación de Boda — Premium

Invitación de boda digital, premium y personalizable por invitado. Un solo template, infinitas invitaciones: el nombre del invitado y los pases se pasan por la URL.

## ✨ Características

- **Diseño premium** — paleta zafiro + dorado champagne, tipografía caligráfica (Pinyon Script) + serif refinado (Cormorant Garamond).
- **Animaciones cinematográficas** con GSAP + ScrollTrigger: parallax, línea de cronología que se dibuja al scroll, reveals encadenados.
- **Sobre interactivo** que se abre con una timeline orquestada.
- **Música de fondo** con control de play/pausa y fade-in suave.
- **Contador regresivo** en tiempo real hasta la fecha.
- **Cronología** del día, ubicación con enlace a Google Maps y sección de padrinos.
- **Responsive** y respeta `prefers-reduced-motion` (accesibilidad).

## 🧩 Personalización por invitado (query params)

La invitación se personaliza desde la URL, sin tocar código:

```
invitacion.html?invitado=Familia%20Pérez&pases=3
```

| Parámetro  | Descripción                          | Default            |
|------------|--------------------------------------|--------------------|
| `invitado` | Nombre que aparece en la portada     | `Estimado invitado`|
| `pases`    | Número de pases reservados           | `2`                |

## 🛠️ Panel de administración

Abre **`admin.html`** para generar links personalizados sin tocar código:
escribe el nombre del invitado y los pases, genera el link, cópialo o compártelo
por WhatsApp. Incluye lista de invitados (guardada en el navegador) y exportación a CSV.

## 🚀 Tecnologías

- HTML + [Tailwind CSS](https://tailwindcss.com/) (Play CDN)
- [GSAP](https://gsap.com/) + ScrollTrigger
- Google Fonts (Cormorant Garamond, Pinyon Script, Tenor Sans)

## 🎼 Música

La pieza de fondo es *Canon en D* de Johann Pachelbel (dominio público).
Para usar tu propia canción, reemplaza `music.mp3` en la raíz.

---

Hecho con cariño 💙
