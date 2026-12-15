## colours — tokens only, never values

**A template never writes a colour value.** Not a hex, not `rgb()`/`hsl()`, not a
Tailwind arbitrary value like `bg-[#1e40af]`. `abbycli check` refuses one
(`ABBY_TEMPLATE_HARDCODED_COLOR`), and it refuses it because a literal is the one
colour on the page the tenant's brand cannot reach.

At serve time abby-api injects the tenant's brand as
`<style id="rpt-theme">:root{ --tenant-*; --brand-* }</style>`, overriding the values the
design system's tokens are declared with. Every token utility resolves through that
block, so it retints per tenant — on screen, in the PDF export, with no rebuild:

| What the template writes | Result |
| --- | --- |
| `bg-primary`, `text-foreground`, `border-border` | follows the tenant's theme |
| `#1e40af` in an inline `<style>` | that blue for every tenant, forever |
| `bg-[#1e40af]` | the same — and on a deployment serving the prebuilt stylesheet the class does not exist at all, so the element renders **unstyled** with nothing reporting it |
| `text-red-600`, `text-negative` | correct — accounting colours are fixed on purpose |

The trap is that a hardcoded colour looks right. The values an agent reaches for —
`#16a34a`, `#f8fafc`, `#0f172a`, `#e2e8f0`, `#2563eb` — are the design system's own
*unthemed defaults*, so the page renders perfectly in every preview and on any tenant
that has not set a brand, and never moves for one that has.

**And a palette of your own can render colours you never chose.** The design system
declares its tokens as `:root` custom properties — `--background`, `--foreground`,
`--card`, `--muted`, `--accent`, `--border`, `--input`, `--primary`, `--ring` and the
rest. A template that declares its own `:root { --accent: #16a34a; … }` is writing the
same NAMES, at the same specificity, and the inlined stylesheet lands later in `<head>`,
so the design system wins. Measured on the old scaffold template: of the six properties
it declared, four collided (`--accent`, `--border`, `--card`, `--muted`), and its
"green" eyebrow rendered as the design system's pale-orange hover surface on every
served page — not the wrong tenant's green, a colour nobody picked.

The worst of the four was `--muted`. The template meant it as grey TEXT (`#64748b`) and
wrote `p { color: var(--muted) }`; the token of that name is a pale SURFACE. Measured on
the assembled page, its body copy came out at **1.17:1 contrast** — near-white ink on a
white card, effectively invisible — against 10.35:1 for the same copy written as
`text-muted-foreground`. WCAG asks 4.5:1. Do not name your own `:root` colour variables;
use the tokens, which already have these names and the right values.

### The vocabulary

| Use for… | Utility |
| --- | --- |
| Page ground | `bg-background` / `text-foreground` |
| Any boxed surface — tables, sections, KPI cards | `bg-card` / `text-card-foreground` |
| Table heads, zebra rows, captions, secondary text | `bg-muted` / `text-muted-foreground` |
| Every rule and box border | `border-border` (`border-input` on form controls) |
| Brand fills — header bands, primary buttons | `bg-primary` + `text-primary-foreground` |
| Brand-coloured links and active states | `text-primary` |
| A subtle wash | `bg-primary/10`, `bg-muted/40` — the opacity form composites, so one class is right in both modes |
| Focus rings | `focus:ring-2 focus:ring-primary` |

**Financial meaning is fixed and never tenant-tinted.** A loss is red for every tenant,
so these are separate tokens from the brand and are always the right answer:

| Use for… | Utility |
| --- | --- |
| Negative amounts, losses, unfavourable variance | `text-negative` |
| Profit, favourable variance | `text-positive` |
| Aging severity, current → 90+ | `text-severity-1` … `text-severity-5` |
| A pale status fill and the ink on it | `bg-<role>-surface` / `text-<role>-foreground` for `negative`, `positive`, `caution`, `warning`, `critical` |
| A destructive UI action (a delete button) | `text-destructive` — **not** an accounting negative |

The stock ramps (`red-*`, `emerald-*`, `green-*`, `amber-*`, `orange-*`, `slate-*`) are
also fixed and also fine; the semantic names above are preferred because they carry the
meaning and have their own dark values.

### Three rules that cost a rewrite when missed

- **Never `text-white` (or `#fff`) on a brand fill.** A tenant's brand may be yellow.
  `text-primary-foreground` resolves to a foreground the server picks by WCAG contrast —
  white on a dark brand, near-black on a light one. `check` errors on `text-white` /
  `text-black` in the same class attribute as `bg-primary*` / `bg-secondary*` /
  `bg-brand-accent`. On a fixed palette it is fine: `text-white` on `bg-red-600` is a
  contrast decision the tenant never moves, and is not flagged.
- **Never write a `dark:` variant, a `@media (prefers-color-scheme: dark)` block, or your
  own dark palette.** The tokens flip by themselves, and dark mode is driven by the
  viewer's choice (`?theme=dark`), not by the operating system — a
  `prefers-color-scheme` block fights it and wins on the wrong machines.
- **If you genuinely need CSS a utility cannot express, reference the token, not a
  value:** `color: var(--muted-foreground)`, `border-color: var(--border)`,
  `background: var(--positive-surface)`. Those follow the theme exactly as the utilities
  do — it is the literal that does not. `check` allows them, and allows
  `color-mix(in oklab, var(--tenant-primary) 12%, transparent)` for a derived tint.

The one place a literal is still reasonable is a chart's series palette, where the value
has to reach a `<canvas>` or an inline-SVG fill that no CSS variable can style. Read the
brand from `window.__TENANT__` (`primaryColor`, `secondaryColor`, `accentColor`,
`selectionColor`) rather than typing hexes — those are the same four colours that drive
the CSS tokens. `check` warns rather than errors on a colour inside `<script>` for
exactly this reason.

### Proving it

`abbycli preview --theme loud` stages the draft and opens it under a deliberately
magenta fake tenant palette (also `violet`, `crimson`, `navy`, `teal`, or your own
`#rrggbb[,secondary[,accent[,selection]]]`). A report that follows the theme is
unmistakably repainted; one that hardcoded its colours looks exactly as it did. That is
the whole check, and it takes one look.

### Named CSS colors

Bare CSS named colors such as `red` and `rebeccapurple` are literal values too.
`check` refuses them in CSS declarations, inline styles, SVG color attributes,
and color-valued Tailwind arbitrary utilities such as `bg-[red]`. Use the same
theme or financial tokens you would use instead of a hex literal. Fixed utility
classes such as `text-red-600` remain legal. Color words in prose, selectors,
comments, strings and asset URLs are not color values; `transparent` and
`currentColor` remain legal.
