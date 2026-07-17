# Collin Hammond — Portfolio

A minimal, dark editorial portfolio built with Nuxt 3.

## Quick Start

```bash
# 1. Create a new Nuxt project
npx nuxi@latest init my-portfolio
cd my-portfolio

# 2. Replace the generated app.vue with the provided one
# Copy app.vue into the root of your project

# 3. Replace nuxt.config.ts with the provided one

# 4. Install dependencies & run
npm install
npm run dev
```

Then open http://localhost:3000

## Customization Checklist

- [ ] Update your email in the `contact-email` anchor tag in `app.vue`
- [ ] Update your GitHub and LinkedIn URLs in the contact section
- [ ] Swap in your real photo if desired (add an `<img>` to the hero)
- [ ] Add a projects section when you have work to showcase
- [ ] Deploy to Vercel: `npx vercel` (free, works great with Nuxt)

## Structure

This is a single-file portfolio — everything lives in `app.vue` for simplicity.
As it grows, you can break it into components under `/components`.

## Deployment (Vercel)

```bash
npm i -g vercel
vercel
```
