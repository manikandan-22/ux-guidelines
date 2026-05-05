# B2B SaaS UX Guidelines

Opinionated UX rules for AI coding agents building B2B SaaS products. Covers design system, layout, navigation, tables, forms, filters, accessibility, mobile, loading states, and error handling.

Built for Next.js + React + TypeScript + Tailwind. Rules are stack-agnostic where possible. Uses Lucide React as the icon library.

## Install as a Claude Code Skill

```bash
mkdir -p ~/.claude/skills/ux-guidelines
ln -s "$(pwd)/guidelines.md" ~/.claude/skills/ux-guidelines/SKILL.md
```

Or clone directly into your skills directory:

```bash
git clone https://github.com/manikandan-22/ux-guidelines ~/.claude/skills/ux-guidelines
mv ~/.claude/skills/ux-guidelines/guidelines.md ~/.claude/skills/ux-guidelines/SKILL.md
```

## Usage

Invoke manually in any Claude Code session:

```
/ux-guidelines
```

Or add to your project's `CLAUDE.md` to auto-apply on every UI task:

```md
Always invoke the ux-guidelines skill when building any UI page, component, or feature.
```

## What It Covers

| Section | Rules |
|---|---|
| Design System | Tokens, components, no raw values, no duplicates |
| Layout & Spacing | Responsive, uniform padding, breakpoints |
| Navigation & Routing | URL per page, filters as params, breadcrumbs |
| Data Display & Tables | Resizable/frozen columns, sort, export, bulk actions |
| Filters, Search & Pagination | 20-item threshold, cross-page search, URL persistence |
| Forms | Validation timing, inline errors, autosave |
| Components | Dropdowns, touch targets, buttons, icons, destructive actions |
| Loading & Feedback | Skeletons, 400ms threshold, toasts, optimistic UI |
| Empty & Error States | Empty states, inline errors, specific confirmations |
| Content & Copy | Title/sentence case, date/time formats |
| Modals & Overlays | No stacking, focus trap, single purpose |
| Accessibility | WCAG AA, focus rings, aria labels, keyboard nav |
| Mobile | Bottom sheets, safe area insets, touch targets |
| Error & Network | Offline banner, retry, session expiry, no data loss |

## Contributing

PRs welcome — open an issue first for significant changes.
