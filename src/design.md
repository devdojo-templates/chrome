# Chrome — design system

## Atmosphere

A personal site that behaves like a well-made object. One narrow column on white,
nothing centred, nothing decorated. The page holds still until you reach a row, and
then its title turns over in place — one revolution, and the only thing on the whole
site that moves. Restraint is the point: this is a place to read someone's writing and
see what they have built, and every choice defers to that.

There is no JavaScript in this template at all. The one piece of motion it has is
done in CSS, so it cannot fail to load.

Think a Linear changelog crossed with a printed letter. Confident, unhurried, quiet.

## Colors

| Role | Token | Value | Where it is allowed |
|---|---|---|---|
| Canvas | `--color-canvas` | `#ffffff` | The page. Always. |
| Surface | `--color-surface` | `#fafafa` | The one faint well a row settles into on hover; code blocks. |
| Ink | `--color-ink` | `#111113` | All primary type, the solid button, the hairline on hover. 19.0:1 on canvas. |
| Muted | `--color-muted` | `#6e6e76` | Dates, secondary lines, the tagline. 5.06:1 — clears AA for body. |
| Line | `--color-line` | `rgb(17 17 19 / 0.09)` | Every hairline. Alpha, never a solid grey. |
| Accent | `--color-accent` | `#111113` | The accent *is* the ink. Solid buttons only. |
| Accent ink | `--color-accent-ink` | `#ffffff` | Type sitting on the accent. |
| Live | `--color-live` | `#12a150` | The status dot on an active project. **Nothing else.** |

This template is achromatic on purpose. The green dot is the single chromatic moment on
the entire site; adding a second one dilutes it to nothing. If a surface needs emphasis,
it gets weight, size, or a hairline — never colour.

## Typography

Inter Tight for display, Inter for text. Both loaded from one Google Fonts link.

- **Greeting** — `.display-greeting`, `clamp(2rem, 5vw, 2.75rem)`, leading 1.08, tracking `-0.03em`
- **Page title** — `text-3xl sm:text-4xl font-semibold tracking-tight`
- **Section heading** — `text-base font-semibold`. Deliberately small: these are labels
  that name a list, not displays that announce a section.
- **Body** — `text-base/7` (16/28) everywhere, on mobile as well as desktop
- **Meta** — `text-base sm:text-sm`, muted, `tabular-nums` on anything with digits
- **Measure** — prose caps at `65ch`

Never `font-bold` on a heading; `font-semibold` is the top weight. Never a `leading-*`
class on a heading. Every heading carries `font-display`.

## Spacing & Radius

- Column `max-w-[42rem]`, `px-6`. One width, every page, so edges line up while scrolling.
- Page top `pt-14 sm:pt-20`; between sections `py-12 sm:py-16`; footer `py-12`.
- Rows are `rounded-xl` with `-mx-4 px-4` bleed, so the hover well extends past the text
  without the text itself moving.
- Generous *for a narrow column*. Marketing-page padding (`py-32`) reads as empty here.

## Components

- **Row** — the workhorse. A hairline-separated link carrying a title, a muted meta value,
  and an arrow that slides in on hover. Writing rows and project rows are the same object
  with different meta.
- **Button** — solid ink, `rounded-lg`, `text-base sm:text-sm font-medium`. Secondary is
  the same geometry with a hairline instead of a fill.
- **Status dot** — `size-1.5` circle: `bg-live` for active, `bg-muted/40` for everything else.
- **The roll** — a row title printed twice inside a mask, the twin absolutely
  positioned over the original. On hover the pair travels up one title height and the
  words turn over. Wrap-safe by construction: the mask is always exactly as tall as the
  real title, so a two-line title rolls as cleanly as a one-line one.
- **Margin note** — on `/writing` above `lg`, each date sits in the left margin as a
  marginal note. It is the only element permitted outside the column.

## Voice

First person, unhurried, specific. Short declaratives. Real years and real numbers.
Periods on standalone lines. Write like someone explaining their work to one person they
respect — not like a landing page.

## Anti-patterns

- Card grids of icon + heading + text. Rows and whitespace do this job.
- Centred sections. Nothing on this site is centre-aligned.
- A second accent colour, or the green used on anything but an active dot.
- Scroll reveals. The roll is the one motion moment; entrance animations blank
  thumbnails and dilute it.
- An eyebrow or kicker above a heading. The heading carries its own weight.
- Emoji standing in for an icon. Icons are drawn SVG at one stroke weight.

## Tokens

```css
@theme {
    --color-canvas: #ffffff;
    --color-surface: #fafafa;
    --color-ink: #111113;
    --color-muted: #6e6e76;
    --color-line: rgb(17 17 19 / 0.09);
    --color-accent: #111113;
    --color-accent-ink: #ffffff;
    --color-live: #12a150;

    --font-display: "Inter Tight", "Inter", ui-sans-serif, system-ui, sans-serif;
    --font-sans: "Inter", ui-sans-serif, system-ui, -apple-system, sans-serif;

    --ease-roll: cubic-bezier(0.16, 1, 0.3, 1);
}
```
