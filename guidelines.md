---
name: ux-guidelines
description: Use when building any UI page, component, table, form, modal, or feature — enforces design system, layout, navigation, data display, filters, pagination, forms, accessibility, mobile, loading states, error handling, and interaction standards for B2B SaaS products.
version: 1.0.0
user-invocable: true
---

# UX Guidelines

Stack: Next.js, React, TypeScript, Tailwind CSS. Rules are stack-agnostic where possible.
Icons: Lucide React. Custom SVGs only when absent from Lucide — match its style exactly.

---

## Design System

- Build a design system with tokens and components before building any page.
- Define all colors, spacing, typography, radii, shadows, motion, and z-index as tokens — never use raw values in pages.
- Use semantic token names (`color-primary`, `color-destructive`) not scale names (`blue-500`).
- All reusable UI lives in the design system — no one-off components in page files.
- No duplicate tokens or components — extend the design system, never bypass it.
- Refactor code as you go to keep it consistent with the design system.

---

## Layout & Spacing

- All pages must be mobile responsive.
- Apply uniform page padding via a single layout token — content must never touch viewport edges.
- Fill the full page width; limit max content width (e.g. 1280px) and center on wide screens.
- Use tight spacing between related elements, larger gaps between unrelated sections.
- Use cards or bordered containers to group related content.
- Support breakpoints: mobile (< 640px), tablet (640–1024px), desktop (> 1024px).

---

## Navigation & Routing

- Every page and section has its own URL.
- Every filter, sort, and search term is reflected as a URL query param; restore from params on load.
- Show breadcrumbs whenever navigation goes one level deep or more.
- Show an active state on the current nav item.
- Limit top-level nav items — group or progressively disclose large menus.
- Put the most important nav items at the start or end of nav lists, not the middle.
- Follow established conventions: logo top-left, global search top, primary nav left or top.
- Warn before navigating away from a page with unsaved changes.
- Scroll to top on route change unless restoring a previous scroll position.
- No tabs nested within tabs.

---

## Data Display & Tables

- Tables: resizable columns, frozen columns on horizontal scroll, sticky header, column visibility toggle, bulk row selection with bulk actions (delete, export, status change).
- Always apply a default sort — show the active sort column and direction explicitly.
- Row click behavior must be consistent throughout the app: either always open detail or always select, never mixed.
- Highlight the selected row using more than color alone.
- Truncate long cell values; show full content in a tooltip on hover.
- Provide CSV export on all paginated views.
- Dates: `23 Jan 2026`. Times: `2:30 PM`. Show relative time (`2 hours ago`) for recent entries with absolute on hover.
- Format numbers with locale separators (`1,000` not `1000`).

---

## Filters, Search & Pagination

- Paginate all views with more than 20 items.
- Search queries across all pages, not just the visible page.
- Filters, sort, and search are mandatory on all paginated views.
- Debounce search input by at least 300ms.
- Provide a × control inside the search input to clear it.
- Show active filters as dismissible chips/tags with a count badge when the panel is collapsed.
- Show a "Clear all filters" control whenever any filter is active.
- When search or filter returns nothing, show "No results for [term]" with a clear filters action — distinct from the empty state.
- Persist all filters, sort, and search in URL params.

---

## Forms

- Mark required fields with `*` or mark optional — never use both conventions on the same form.
- Show validation errors on blur — not on keystroke, not only on submit.
- Never rely solely on a disabled submit button to signal an invalid form — show inline errors too.
- Show errors inline, adjacent to the relevant field.
- Group related fields visually with a labeled section.
- Show character count for inputs with length limits.
- Use `readonly` when a value must be visible but not editable.
- Warn before tab close or navigation if a form has unsaved changes.
- Show a step indicator (current / total) for multi-step forms.
- Autosave long or complex forms where possible.

---

## Components

- Use custom dropdown components on desktop — never browser-default `<select>`.
- Dropdowns with more than 10 options must be searchable.
- On mobile, use native `<select>` when it improves the experience over a custom overlay.
- Minimum touch target size: 44×44px with adequate spacing between targets.
- One primary (filled/accent) button per section or view — all others secondary or ghost.
- Button text must never wrap or truncate — size the button to fit its label.
- All interactive elements (buttons, links, inputs) have distinct hover and active states.
- Icon-only buttons have a tooltip and an `aria-label`.
- All icons are from Lucide React, uniform in size and stroke weight.
- Confirm before any irreversible destructive action; for high-stakes deletions, require typing the item name.
- For reversible destructive actions (soft delete, archive), use toast + undo instead of a confirmation dialog.

---

## Loading, Feedback & Performance

- Use skeleton loaders for all pages and data-fetching states — no blank screens or bare spinners.
- Provide system feedback within 400ms for all user actions.
- Use optimistic UI for low-risk reversible operations (toggle, status change).
- Show a progress indicator for any operation expected to take longer than 400ms.
- Show a step indicator for multi-step flows.
- Respect `prefers-reduced-motion` for all transitions and animations.
- All CRUD operations show a toast — success and failure. Reversible destructive toasts include an Undo action.
- Toasts stack vertically (max 3 visible), are manually dismissible with ×, positioned bottom-right on desktop and bottom-center on mobile.
- Success toasts auto-dismiss after 4s; error toasts persist until dismissed.

---

## Empty & Error States

- Every list, table, and data view has an empty state: icon or illustration + specific message + action.
- Never use a generic "No data" message — be specific to the context.
- Form submission errors appear inline next to the relevant field, not only in a toast.
- Error messages state what went wrong and what the user can do next — never just an error code.
- Success confirmations are specific (`Invoice sent to Acme Corp`) not generic (`Success`).

---

## Content & Copy

- Title case: headings, button labels, nav items, column headers, tags, tab labels.
- Sentence case: body text, descriptions, placeholders, tooltips, helper text.
- Dates: `23 Jan 2026`. Times: `2:30 PM`. Numbers: `1,000`.
- Avoid jargon — write for the user's role, not for developers.
- Truncate long strings with a tooltip showing the full value.
- Link text must describe the destination — never "Click here" or "Learn more".

---

## Modals & Overlays

- Never open a modal on top of another modal.
- Each modal has a single clear purpose.
- Modal footer: max two actions — primary confirm and cancel.
- Always include an explicit × close control.
- Non-destructive modals dismiss on backdrop click; destructive ones require explicit button click.
- Trap focus inside an open modal; restore focus to the trigger on close.
- Announce modal open/close to screen readers via `role="dialog"` with `aria-modal`.

---

## Accessibility

- Color contrast: minimum 4.5:1 for text, 3:1 for UI elements and icons (WCAG AA).
- Never use color as the only means of conveying information — pair with text, icon, or pattern.
- All icon-only buttons have an `aria-label`.
- All interactive elements show a visible focus ring — never remove `outline` without a replacement.
- First focusable element on every page is a "Skip to main content" link.
- Announce dynamic content changes (search results, toasts, live counts) via `aria-live`.
- All images have descriptive `alt` text; decorative images use `alt=""`.
- All form inputs are associated with a visible `<label>` — never placeholder-only labeling.
- Keyboard navigation works for all interactive elements: dropdowns, modals, tables.

---

## Mobile

- Minimum touch target: 44×44px with adequate spacing between targets.
- Replace dropdown menus and context menus with bottom sheets on mobile.
- Handle safe area insets (notch, home indicator) on all fixed-position and full-screen layouts.
- Form fields scroll above the virtual keyboard when focused.
- Toasts are dismissible by swipe.
- No hover-only affordances — all interactions work with touch.

---

## Error & Network Handling

- Show an offline banner when connectivity is lost — never let operations fail silently.
- Failed API calls show a retry action, not just an error message.
- On session expiry, redirect to login with a message and preserve the intended URL as a redirect param.
- Never lose user-entered form data on network failure — cache and restore on retry.
- Log errors to an error tracking service (e.g. Sentry) — never expose stack traces in the UI.
