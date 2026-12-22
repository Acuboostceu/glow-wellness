@AGENTS.md

# Glow Wellness website (glowpw.com)

Single-page marketing site for Glow Wellness, an acupuncture clinic in Newport Beach, CA.
Owner: Jiyeon Lee, L.Ac. Explain plans in Korean; keep all site copy in English.

## Deploy
- Push to `main` on GitHub → Vercel auto-deploys glowpw.com (1–2 min).
- Workflow: edit → `npx tsc --noEmit` → commit → `git push origin main`.
- Commit only the files you changed (`git add <file>`). Never `git reset --hard`,
  `git checkout .` or `git stash` without asking: the folder may hold uncommitted
  work or untracked photos (e.g. `public/PJiL.jpg`, `public/PJunK.jpg`) that must be kept.

## Code map
- `app/page.tsx` — the whole page (nav, hero, About, Modalities, Locations "Find us", Contact form, footer). Inline styles plus a `<style>` block at the top.
- `app/layout.tsx` — `<html lang="en">`, title, meta description (SEO).
- `app/api/contact/route.ts` — contact form → email to glowpw@gmail.com via Gmail SMTP (env: `GMAIL_USER`, `GMAIL_APP_PASSWORD` in `.env.local` / Vercel).

## Clinic facts (keep the site consistent with these)
- One location only: 2503 Eastbluff Dr. Suite 101, Newport Beach, CA 92660 (moved from #206E in Dec 2026).
- Hacienda Heights office is closed — do not mention it anywhere.
- Phones: 949-772-0033 (primary, shown first; also the only SMS/"Text us" number) and 949-537-9265 (old number, shown second).
  The 949-537-9265 number is planned to be removed around February 2027 — it appears in the Find us card and the Contact section (removed from the hero in Dec 2026 to simplify the hero's single CTA).
- Modalities: Acupuncture, Electroacupuncture, Moxibustion, Cupping, Cosmetic Acupuncture, Herbal Medicine (6 cards, 3×2 grid on desktop).
  Do not add microneedling unless the owner asks for it explicitly.
- Find us: info card (left) + Google Maps embed (right); stacks on mobile.
- Insurance section (below Modalities): in-network with ASH, Anthem Blue Cross PPO, MedRisk. Shows office@glowpw.com.
- Workers' Comp / Personal Injury section (below Contact, dark "for professionals" styling): referral info for attorneys/case managers.
  Shows office@glowpw.com and fax 833-510-0433.
- Office email: office@glowpw.com (Google Workspace, replaces the old glowpw@gmail.com for the contact form's "to" address and SMTP auth).

## Copy rules
- No outcome or efficacy promises (no "cures", "removes wrinkles", "anti-aging" claims). Use "support", "help", "may".

## Accessibility (ADA / WCAG 2.1 AA) — keep these when editing
- Text contrast ≥ 4.5:1, including text over gradient backgrounds (axe marks those "needs review"; check rendered pixels).
- Every form input has a `<label htmlFor>` + matching `id`; status messages stay inside the `role="status" aria-live="polite"` region.
- Keep the skip link, `<main id="main">`, visible `:focus-visible` outlines, `aria-hidden` on decorative SVGs/separators, `title` on the map iframe, and the footer accessibility statement.
- Links that open a new tab carry a screen-reader "(opens in a new tab)" note.
- After visual changes, run an axe-core scan (desktop 1280px + mobile 390px) and aim for 0 violations.
