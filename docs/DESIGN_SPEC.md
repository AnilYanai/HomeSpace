# HomeSpace — UI/UX Design Spec (Visual Blueprint Only)

Last updated: 2026-12-25
Theme: **Joyful Orange & Sunlit White**

> **Rule:** Use this spec to build Angular components & CSS from scratch — don't copy prototype HTML.

---

## 1. Design Tokens

### Color Palette
| Token Name | Hex | Purpose |
| :--- | :--- | :--- |
| Pure White | `#FFFFFF` | Cards, right form panel, elevated inputs on focus |
| Warm Cream | `#FFFCF9` | Soft canvas background |
| Input Cream | `#FFFBF7` | Resting input fill |
| Soft Peach | `#FFF1E6` | Chips, segmented switch track, secondary buttons |
| Border Warm | `#F2D8C2` / `#F4DFCC` | Subtle borders & dividers |
| Citrus Orange | `#F97316` | Primary brand accent, focus ring, icons |
| Deep Tangerine | `#EA580C` | Gradient end, active tabs, hover/CTA |
| Primary Gradient | `#FF8338 → #EA580C` (135°) | Main CTA buttons |
| Hero Panel Gradient | `#FFA057 → #F97316 → #EA580C` (150°) | Left login brand stage |
| Warm Charcoal | `#231914` | Primary headings & body text |
| Warm Muted | `#8A6853` / `#9A7660` | Subtitles, resting labels, hints |
| Success Green | `#16A34A` / `#22C55E` | Online dot, unlock checkmark |
| Error Red | `#DC2626` | Inline validation errors |
| Warning Amber | `#D97706` | Caps Lock hint |

### Radii & Spacing
- **Main CTA / Inputs / Segmented Track:** `14px`
- **Cards / Modals:** `24px` (`30px` on large containers)
- **Chips / Pills / Settings Icon Button:** `9999px` (full pill)
- **Min font size:** `12px` (never smaller)
- **Base spacing unit:** `4px` (use multiples: `8, 12, 16, 20, 24, 32, 40`)

---

## 2. Screen 1 — Login & Sign Up (LOCKED)

### Layout Grid
- **Desktop (`> 860px`):** Full-viewport `100vh` 2-column CSS Grid (`1.08fr` left brand stage, `0.92fr` right pure white form panel).
- **Mobile (`≤ 860px`):** Single column stack — brand stage on top (`~300px` min height), form panel below. Keep floating care/vault/bill cards visible, scaled slightly (`~0.84`).

### Left Brand Stage (Orange Gradient)
1. **Top-left:** Small translucent square logo mark (`40×40px`, rounded `12px`) + bold `HomeSpace`.
2. **Center:** Cozy white house illustration with arched orange door, warm peach windows (`#FED7AA`), chimney cap, soft hills, static dawn glow behind house, and 2 simple static trees.
3. **3 floating mini-cards** positioned around the house (white `95%` opacity, rounded `16px`, soft shadow):
   - `8:00 AM Dose` / `Dad · Taken ✓` (top-left)
   - `Bills Logged` / `On budget` (top-right)
   - `Private Vault` / `Encrypted local` (bottom-left)
4. **Bottom-left:** Short headline — `Your house, calmly kept.`

### Right Form Panel (Pure White)
1. **Top bar (right-aligned):** **ONLY** one circular Settings gear icon button (`40×40px`, subtle border `#F2DFCE`, orange icon). **Do NOT display server IP/URL on the open screen.**
2. **Centered container** (`max-width: 380px`):
   - Heading: `Welcome back` (Sign in) / `Create account` (Sign up)
   - Subtitle: `Sign in to continue to HomeSpace.` / `Start with a simple personal account.`
   - **Sliding segmented switch:** `Sign in` | `Sign up` (NO household picker here!)
   - **Sign in fields:**
     - Username or email (floating label + left person icon)
     - Password (floating label + left lock icon + right show/hide eye toggle + Caps Lock warning)
     - Row: `Remember me` checkbox (left) + `Forgot password?` link (right)
     - Inline error text (hidden until invalid submit)
     - Primary button: `Sign In`
   - **Sign up fields:**
     - Full name, Email, Password (show/hide eye toggle)
     - Primary button: `Create Account`
     - Subtle helper line: `Create or join a home after signing in inside Settings.`
3. **Bottom center footer:** `HomeSpace · Open-source & self-hosted`

### Modals
- **Settings Gear Modal (`Server Settings`):** Server IP/URL input, `Test ping` button (calls `GET /api/health` and displays latency/error), `Cancel` + `Save` (saves to `localStorage`).
- **Forgot Password Modal:** Short note explaining ADMIN one-time reset code or host CLI reset.

### Allowed Animations (Keep Minimal & Calm!)
- **Chimney smoke:** 3 staggered white/cream circles rising slowly (`~5.2s`, ease-out, gentle left/right curl) — **must anchor origin to center of each circle (`transform-box: fill-box; transform-origin: center`)** and render behind chimney rim.
- **Floating micro-cards:** Very gentle vertical drift (`0 → -5px → 0`, `6.5–7.2s`, staggered delays).
- **UI interactions only:** Sliding segmented thumb (`340ms`), input focus ring (`180ms`), button press/spinner/checkmark draw, inline shake on invalid submit (`360ms`), modal pop-in (`260ms`).
- **Avoid:** Spinning suns, birds, sparkles, swaying trees, pulsing window colors, breathing halos.

---

## 3. Upcoming Screens (Design Next, One at a Time)
- **Screen 2:** Post-login Home Dashboard + Settings (with **Create Home** / **Join Home**)
- **Screen 3:** Expenses & Bills
- **Screen 4:** Health & Medications (with dose reminders)
- **Screen 5:** Family / Care Relationship Graph (Canvas 2D)
- **Screen 6:** Encrypted Notes Vault & AI / MCP Draft Inbox
