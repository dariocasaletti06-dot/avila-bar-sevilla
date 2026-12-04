---
name: react-bits-components
description: Use when a React or Next.js project needs one ready-made animated component (text effects, backgrounds, small interactions) from React Bits. Covers choosing, installing via the official CLI or manual copy, adapting to tokens, and the licence. Not for plain HTML sites. Run inside the motion-workflow skill.
---

# React Bits components

## First: does it fit?
- React Bits is for React projects only. On a plain HTML site, do NOT convert the site to React to use a component: build the effect with GSAP instead (`gsap-motion`).
- Use a component only if it is genuinely useful for the message. Avoid heavy animated backgrounds that do not improve it.

## Install (from the component's own page on reactbits.dev)
- Manual (good for understanding the files): open the demo → Code tab → pick language (JS/TS) and style (CSS/Tailwind) matching the project → copy the files into the components folder → install only the dependencies listed on that tab.
- CLI, e.g. TypeScript + Tailwind: `npx shadcn@latest add @react-bits/SplitText-TS-TW`. Use the exact command shown on the current component page, import from the path the CLI really created, and apply its Usage example. Never invent an import from a generic "react-bits" package.

## Brief to follow
Integrate [COMPONENT] from its official page: [URL]. Use the variant compatible with the project. List files and dependencies before changing anything. Adapt colours and type to the existing tokens. Verify mobile, reduced motion and static content.

## Licence
The repository declares MIT + Commons Clause, which is not plain MIT: you may use the components in a product, but not sell the components themselves. React Bits Pro is a separate offer. Record the licence in the project when you add one.
