# AI Architectural Guidance for LXST.digital

## Project Overview

LXST.digital is a high-performance, SEO-friendly website template built with Nuxt 4, Tailwind CSS 4, and shadcn-vue. It aims to provide a premium feel with clean, reusable code.

## Business Context & Goals

### 1. Positioning
- **Identity**: "We" (Agency Persona). A Digital Product Agency.
- **Tone**: Professional, High-End, Trustworthy, Innovative.

### 2. Services
- **Bespoke Websites**: CMS/CRM powered sites for niche industries (Barbershops, Pubs, DJs/Artists).
- **Web Applications**: Custom web software (e.g., DJ library management).
- **Tech Stack Support**: Maintenance/Upgrades for Nuxt/Vue/Laravel projects.

### 3. Target Audience
- Small businesses seeking premium digital presence.
- Artists/DJs needing professional tools.
- Existing site owners needing technical help.

## Key Architectures

### 1. Nuxt 4 App Directory

- All source files are located in the `app/` directory.
- `app/pages/` for routing.
- `app/components/` for reusable Vue components.
- `app/assets/` for global CSS and static assets.
- `app/lib/` for utility functions.

### 2. Tailwind CSS 4 (CSS-first)

- All theming lives in `app/assets/css/tailwind.css`; there is no `tailwind.config.js`.
- Tokens come in three layers: raw `--palette-*` values → semantic tokens (light in `:root`, dark in `.dark`) → `@theme` utilities. Re-skin by editing the palette; change rounding with `--radius`.
- The site is always dark: `nuxt.config.ts` sets `.dark` on `<html>` and there is no theme toggle. The light tokens are only used inside `.invert-theme`.
- Use `text-highlight` (not `text-primary`) for brand-green text and thin lines; `primary` is for solid fills and is too light to read as text in light mode.
- Wrap a region in `.invert-theme` to render it in the opposite mode (the contact page does this); components inside need no changes.
- Pages are assembled from `components/project/`: layout pieces (`Container`, `SiteSection`, `PageHero`, `SectionHeading`, `CtaBand`) and content pieces (`MetaList`, `RuledList`, `LabelledRows`, `StepGrid`, `FaqList`, `ProjectCard`, `ProjectRow`, `ChoiceChips`...). Shared content (services, projects) lives in `composables/project/data.ts`; navigation in `composables/project/navigation.ts`.
- **CRITICAL**: Use CSS variables defined in the theme for consistent styling.
    - **DO NOT** use arbitrary or default Tailwind colors like `bg-red-500` or `text-blue-600`.
    - **ALWAYS** use theme tokens (e.g., `bg-primary`, `text-muted-foreground`, `border-border`).
    - Verify colors in `app/assets/css/tailwind.css` before implementing.

### 3. Content from LXST.admin (headless CMS)

- Content comes from the `lxst.lxst.digital` tenant's API (`runtimeConfig.public.lxstApiBase`). Its MCP server (`.mcp.json`, token in `LXST_DIGITAL_MCP_TOKEN`) manages templates, pages, menus and forms.
- Each page calls `usePageContent(url, fromCms, fallback)` (`composables/project/cms.ts`): it renders the published CMS page's content, converted to component props, or the fallback written in the page until one is published. Services and projects live on the Services and Work pages (`useServices`, `useProjects`).
- Template field slugs are typed in `lib/lxst-api/content.ts`; keep them in step with the templates in LXST.admin.
- Header, footer and "elsewhere" links come from the `header`, `footer` and `elsewhere` menus; the contact form from the `contact` CRM form.

### 4. shadcn-vue Integration

- Foundational components are in `app/components/ui/`.
- Use the shadcn command to proactively identify and add missing, useful components: `npx shadcn-vue@latest add <component>`.
- Wrap shadcn components in domain-specific components when logic grows complex.

### 5. SEO and Performance

- Use `useSeoMeta` in every page.
- Use `<NuxtImg>` for all images to leverage Nuxt Image's optimization.
- Ensure all interactive elements are accessible (Aria-labels, proper focus states).

### 6. Responsiveness

- Ensure all designs are fully responsive (mobile-first approach).
- Test layouts across standard breakpoints to guarantee a seamless experience on all devices.

## Reusable Patterns

### Layouts

- Use `app/layouts/default.vue` for the main page structure.
- Define Slot-based layouts for flexibility.

### Data Fetching

- Use `useAsyncData` or `useFetch` for SSR-compatible data retrieval.
- Implement proper loading states using `Skeleton` components.

### Form Handling

- Use `shadcn-vue` form components combined with `vee-validate` if complex validation is needed.

### Styling & Reusability

- Avoid repeating complex class strings.
- Use Tailwind `@theme` variables or extract reusable components/utilities for repeated styles to reduce code duplication.

## AI Interaction Standards

- **Wait for Approval**: Always produce a detailed plan for approval (allowing for adjustments) before implementing any changes. Do not proceed to EXECUTION mode until the plan is approved.
- **Ask Before Guessing**: Do not guess. If there are any ambiguities or further details needed, pause and ask questions before implementing.
- **Proactive Search**: Use `grep_search` and `find_by_name` to understand existing patterns before proposing changes.

## Best Practices

- **Hydration**: Be careful with components that depend on client-only APIs (like `window`). Wrap them in `<ClientOnly>` if needed.
- **Micro-animations**: Use Tailwind transitions or libraries like `Motion` for subtle, premium micro-interactions.
- **Clean Code**: Follow the "Single Responsibility Principle" for components. If a component is getting too large, break it down.
