# Polish and Craft

Advanced visual techniques, animation patterns, and responsive details.
Read when elevating an interface from functional to polished.

---

## The Details That Separate Good from Great

Sections 2, 3, 5 and 8 are **brand context only, once, on purpose**: the AI
Slop Detector flags them when they show up by reflex (CC-02, CC-03, VD-03).
Section 6 is safe on sticky navs and overlays, and nowhere else.

### 1. Staggered Animations
Multiple elements appearing together should stagger by 50-80ms:
```css
.card:nth-child(1) { animation-delay: 0ms; }
.card:nth-child(2) { animation-delay: 60ms; }
.card:nth-child(3) { animation-delay: 120ms; }
```

### 2. Colored Shadows
Tint shadows with the element's color for depth that feels real:
```css
.card-blue {
  background: #3B82F6;
  box-shadow: 0 8px 24px rgba(59, 130, 246, 0.25);
}
```

### 3. Subtle Background Texture
Barely-visible noise prevents the "flat CSS" feel:
```css
.surface {
  background-image: url("data:image/svg+xml,..."); /* noise pattern */
  background-size: 200px;
  opacity: 0.03;
}
```

### 4. Border Light Effect (Dark Mode)
1px semi-transparent white border adds definition:
```css
.card-dark {
  border: 1px solid rgba(255, 255, 255, 0.06);
}
.card-dark:hover {
  border-color: rgba(255, 255, 255, 0.1);
}
```

### 5. Micro-Gradients on Buttons
Subtle top-to-bottom gradient adds physicality:
```css
.btn-primary {
  background: linear-gradient(
    180deg,
    hsl(220 80% 52%) 0%,    /* slightly lighter */
    hsl(220 80% 48%) 100%   /* slightly darker */
  );
}
```

### 6. Backdrop Blur
Frosted-glass effect for sticky navs and overlays:
```css
.sticky-nav {
  backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 255, 255, 0.8);
}
```

### 7. Inner Shadows for Inputs
Recessed feel on text fields:
```css
.input {
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.06);
}
```

### 8. Gradient Text (Sparingly)
For the hero heading only, in two tones of the brand color. Never the default
indigo/purple-to-pink range: that is the palette CC-01 flags.
```css
.hero-heading {
  background: linear-gradient(135deg, var(--brand-500), var(--brand-700));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

---

## Animation CSS Reference

### Motion numbers (single source)

This section owns every duration, curve and magnitude value in these skills.
`ui-designer`, `ux-designer`, `design-system` and `creative-coding` cite it
instead of keeping their own table. If another file disagrees, this one wins and
the other file is the bug.

**Duration steps**

| Token | Value | Use | Range in practice |
|---|---|---|---|
| `--duration-fast` | 100ms | Hover, press, toggle, color change | 100-150ms |
| `--duration-base` | 200ms | Tooltip, popover, dropdown, accordion | 150-250ms |
| `--duration-slow` | 300ms | Dialog, sheet, side panel entering | 250-300ms |
| none | 300-400ms | Page or route transition (brand pages up to 500ms) | |

- Direct feedback to a pointer or a key (the fast step) never passes ~200ms.
  Slower reads as lag.
- Exit is one step faster than enter: a dialog enters at slow and leaves at
  base (200ms).
- Stagger: 50-80ms between items of one group, ~100ms between sections.
- Skeleton shimmer: 1500ms loop, linear.

**Magnitude**

- Dialogs and popovers scale from 0.95-0.96 to 1. Never from 0, and not from
  0.8.
- A button presses to ~0.96.
- Entering elements translate 8-12px, not 40px.

**Curves**

| Situation | Family |
|---|---|
| Entering | ease-out |
| Leaving | ease-in |
| Moving or resizing in place | ease-in-out |
| Progress, shimmer, marquee | linear |
| Dragged or dismissible | spring, no bounce |

Two sets of values are valid. Pick one per project and tokenize it; do not mix
them on one screen.

| Family | Standard | Expo |
|---|---|---|
| ease-out | `cubic-bezier(0, 0, 0.2, 1)` | `cubic-bezier(0.16, 1, 0.3, 1)` |
| ease-in | `cubic-bezier(0.4, 0, 1, 1)` | `cubic-bezier(0.7, 0, 0.84, 0)` |
| ease-in-out | `cubic-bezier(0.4, 0, 0.2, 1)` | `cubic-bezier(0.65, 0, 0.35, 1)` |

Standard is what Tailwind's `ease-out`, `ease-in` and `ease-in-out` utilities
resolve to, so a shadcn project is already on it. Expo lands harder and is the
set the CSS below uses.

### Easing Functions
```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);      /* entering */
  --ease-in: cubic-bezier(0.7, 0, 0.84, 0);        /* exiting */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);   /* repositioning */
  --spring: cubic-bezier(0.34, 1.56, 0.64, 1);     /* overshoot: brand only, never on dialogs or cards (MO-01) */
}
```

### Common Transitions
```css
/* Button interactions: name the properties, never `transition: all` */
.btn {
  transition: background-color 120ms var(--ease-out),
              box-shadow 120ms var(--ease-out),
              transform 120ms var(--ease-out);
}

/* Card hover */
.card { transition: transform 200ms var(--ease-out),
                    box-shadow 200ms var(--ease-out); }
.card:hover { transform: translateY(-2px); }

/* Modal enter */
@keyframes modal-in {
  from { opacity: 0; transform: scale(0.95) translateY(8px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}
.modal { animation: modal-in 250ms var(--ease-out); }

/* Fade in up (for page content) */
@keyframes fade-in-up {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Skeleton shimmer */
@keyframes shimmer {
  from { background-position: -200% 0; }
  to { background-position: 200% 0; }
}
.skeleton {
  background: linear-gradient(90deg,
    var(--gray-200) 25%, var(--gray-100) 50%, var(--gray-200) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s linear infinite;
}
```

### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Responsive Patterns

### Mobile-First Component Adjustments

| Component | Mobile | Tablet | Desktop |
|---|---|---|---|
| Nav | Bottom tabs or hamburger | Top nav, simplified | Full top nav + sidebar |
| Buttons | Full width, 48px height | Auto width, 40px | Auto width, 36-40px |
| Cards | Single column, full width | 2 columns | 3-4 columns |
| Tables | Card view or horizontal scroll | Visible with scroll | Full table |
| Modals | Full screen (sheet) | Centered, 480px max | Centered, type-based |
| Forms | Single column, large targets | Single or two column | Two column for long forms |
| Typography | Base 16px | Base 16px | Base 16px (scale up headings) |

### Touch Target Rules
- Recommended: 44×44pt (Apple HIG) / 48×48dp (Material)
- Floor: 24×24px, or enough spacing around a smaller target (WCAG 2.2, SC 2.5.8)
- Space between targets: at least 8px
- The center of the screen is the easiest area to reach and tap accurately;
  edges and corners are the hardest (Steven Hoober's observational studies,
  UXmatters, 2013-2017). The popular "bottom is easiest" thumb-zone map is a
  simplification: keep frequent actions away from the corners, not just low

### Viewport Tricks
```css
/* Proper mobile viewport height (accounts for browser chrome) */
.full-height { height: 100dvh; }

/* Safe area for notched phones */
.container {
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
  padding-bottom: env(safe-area-inset-bottom);
}
```

---

## Color Accessibility Quick Reference

| Element | Minimum Contrast | Standard |
|---|---|---|
| Body text | 4.5:1 | WCAG AA |
| Large text (24px, or ~18.7px bold: 18pt / 14pt) | 3:1 | WCAG AA |
| UI components (borders, icons) | 3:1 | WCAG AA |
| Body text (enhanced) | 7:1 | WCAG AAA |

**Testing tools:**
- Chrome DevTools → Inspect → Color picker shows contrast ratio
- WebAIM Contrast Checker
- Stark (Figma plugin)

**Rule:** Never use color alone to convey meaning. Always pair with icon,
text, pattern, or position.

---

## Icon Consistency Checklist

- Same stroke weight across the entire set (1.5px or 2px)
- Same corner treatment (rounded or sharp — pick one)
- Same optical size (if 24px grid, icons fill ~20px)
- Consistent level of detail (don't mix simple and complex)
- Pixel-snap to whole values at common sizes
- Test at smallest rendered size to verify clarity
