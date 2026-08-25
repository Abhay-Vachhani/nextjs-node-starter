---
trigger: always_on
---

# Next.js / Frontend Development Rules

## Files and Imports

- Use `.jsx` for all React files.
- Use `@/...` aliases for all internal frontend imports.
- Never use long relative imports such as `../../../components/button`.
- Use `const ComponentName = () => {}` syntax for React components.
- Keep component file names in `kebab-case`.

## Next.js Routes and Server Components

- Every Next.js route must use a `page.jsx` file.
- Every `page.jsx` must remain a Server Component.
- Never add `"use client"` to `page.jsx`.
- Prefer Server Components and server-side rendering whenever possible.
- Keep data fetching, authentication, permissions, and business logic server-side whenever possible.
- Avoid client-side API requests when the same data can be loaded on the server.
- Create a dedicated folder for every route.
- Keep route-specific components and logic inside the related route folder.
- Never place page-specific components in the root shared components directory.
- Use route groups only when they improve organization without changing URLs.

## Client Components

- Create separate Client Component files when client-side behavior is required.
- Add `"use client"` only to files that actually require client-side behavior.
- Keep Client Components as small as possible.
- Move only state, effects, browser APIs, event handlers, and other browser-only behavior into Client Components.
- Pass server-rendered data to Client Components through props whenever possible.
- Never convert an entire page into a Client Component for a small interactive feature.

## Component Organization

- Keep page-specific components close to their related route.
- Place components reused across multiple pages in the root `components` directory.
- Place general reusable components under `components/shared/`.
- Group shared components into descriptive folders when appropriate.

## Shadcn

- Prefer existing Shadcn components whenever suitable.
- Extend Shadcn components instead of rebuilding equivalent UI from scratch.
- Keep generated Shadcn components in the project's configured UI components directory.
- Preserve Shadcn accessibility behavior and component APIs.
- Customize Shadcn components using Tailwind classes and existing theme tokens.

## Styling

- Use the configured `tweakcn` theme for colors, borders, radii, shadows, and other visual tokens.
- Use Tailwind classes and theme tokens for styling.
- Never use custom colors.
- Never hard-code hex, RGB, HSL, or inline color styles.
- Never use arbitrary color values.
- Never use custom border-radius values.
- Never use arbitrary radius classes such as `rounded-[10px]`.
- Use only radius utilities provided by the configured theme.
- Never use custom shadows.
- Never use arbitrary shadow values such as `shadow-[...]`.
- Use only shadow utilities and tokens provided by the configured theme.
- Never introduce styling that bypasses the `tweakcn` theme.
- Ensure styling works with light mode, dark mode, and future themes.
- Never modify `globals.css` directly unless the user explicitly requests it.

## Environment Variables

- Never expose server-only environment variables to Client Components.
- Use `NEXT_PUBLIC_` only for values intentionally exposed to the browser.

## Next.js APIs

- Always use `next/image` instead of HTML `<img>` when appropriate for application images.
- Always use `next/link` for internal navigation.
- Use standard `<a>` elements for external links or when `next/link` is inappropriate.
