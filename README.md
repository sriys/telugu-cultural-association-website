# Telugu Cultural Association Website

A community website built for a nonprofit cultural association — sections for events, culture and heritage, a photo gallery, and a "join us" call to action for the local Telugu community.

Original design: https://www.figma.com/design/aSnfzZI0uxcCJv8HRFe8tN/Telugu-Cultural-Association-Website

## Why this is here

Built end-to-end with AI-assisted design-to-code tooling (Figma Make) for a real nonprofit organization, going from a design concept to a working, deployable site with almost no hand-written boilerplate — the kind of fast, low-cost web presence a small nonprofit couldn't otherwise easily afford. It's a small example of the same pattern the Claude Corps fellowship is built around: using AI tools to give under-resourced organizations capabilities they wouldn't otherwise have.

## Tech stack

- **React 18 + TypeScript**, built with **Vite**
- **Tailwind CSS** + **shadcn/ui** component library (Radix primitives)
- Framer Motion (`motion`) for animation, `recharts` for any data visuals, `react-router` for navigation

## Running it

```bash
npm install
npm run dev      # start the dev server
npm run build    # production build
```

## Attribution

UI components from [shadcn/ui](https://ui.shadcn.com/) (MIT license); photography from [Unsplash](https://unsplash.com) (Unsplash license). See `ATTRIBUTIONS.md`.
