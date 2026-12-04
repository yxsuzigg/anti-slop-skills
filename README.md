<div align="center">

# Anti-Slop Skills

**Taste can be taught.**
A curated index of the best agent skills that stop AI-built websites from looking AI-built.

[**Live site → anti-slop-skills.vercel.app**](https://anti-slop-skills.vercel.app/)

<img src="assets/pendulum.gif" alt="A pendulum swings across the hero; its string splits the headline into a purple AI-default version and a clean black-and-white version." width="100%">

</div>

## The idea

A pendulum hangs over the first screen, and its string works like a blade. Everything to the left of the string is what a model ships when nobody steers it: a purple gradient, a sparkle emoji and "Elevate Your Workflow". Everything to the right is the same screen with a skill: one clean line in black and white. As the pendulum swings, the headline is cut in two and flips from one to the other.

The purple half is there on purpose. It is the "before" picture.

| AI default | With a skill |
|---|---|
| <img src="assets/hero-ai-default.png" alt="Hero with the purple AI-default headline"> | <img src="assets/hero-with-a-skill.png" alt="Hero with the clean headline"> |

## What's on the page

- **A live pendulum hero.** The swing is driven by real pendulum physics. You can grab the weight and throw it, or use the left and right arrow keys. A pause button stops it, and the page holds still for visitors who prefer reduced motion.
- **The six tells.** The patterns that give a generated site away, each paired with what a good skill does instead.
- **The skill index.** Twelve hand-picked skills for people who design websites, each with a preview, a short note on what it does, a one-click copy install command and a link to its repository. You can filter the list by Build new, Audit & fix, Motion and Writing.
- **Monochrome throughout.** Black, white and greys. The previews stay grayscale until you hover them.

<img src="assets/tells.png" alt="The six tells section" width="100%">
<img src="assets/skills.png" alt="The skill index with filter chips and cards" width="100%">

<p align="center"><img src="assets/mobile.png" alt="The hero on a phone" width="300"></p>

## The skills in the index

| Skill | By | What it is for |
|---|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Steer, critique and audit a UI; detects slop patterns |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Leonxlnx | Builds new frontends with a committed design language |
| [Frontend Design](https://github.com/anthropics/skills) | Anthropic | The original anti-template design skill for Claude |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | nextlevelbuilder | Searchable styles, palettes and font pairings |
| [Web Design Guidelines](https://github.com/vercel-labs/agent-skills) | Vercel | Audits UI code against Vercel's interface guidelines |
| [UI Skills](https://github.com/ibelick/ui-skills) | ibelick | Opinionated constraints for agent-built interfaces |
| [Emil Kowalski's skills](https://github.com/emilkowalski/skills) | Emil Kowalski | Animation rules, motion audits and reviews |
| [Humanizer](https://github.com/blader/humanizer) | blader | Removes the signs of AI writing from copy |
| [avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | funboy322 | Audits and rewrites AI-looking frontends |
| [Anti-Slop Design Skills](https://github.com/jhuse25/anti-slop-design-skills) | jhuse25 | Skills and agents for UI, decks and documents |
| [unslop UI](https://github.com/claudiusararu/unslop-ui-skill) | claudiusararu | A catalogue of about 100 AI design tells |
| [Anti-Slop Skills](https://github.com/samigiman/anti-slop-skills) | samigiman | Design, audit and copy clean-up skills |

These projects belong to their authors. Preview images on the site come from each project's GitHub page.

## Built with

One static HTML page with hand-written CSS and vanilla JavaScript. There is no framework and no animation library: the pendulum is a small physics loop, and the split is a clip path that follows the string. It is hosted on Vercel.

## About this repository

This is a showcase repository. The site's source code is not published here. To see the work, visit the [live site](https://anti-slop-skills.vercel.app/).

© 2026 yxsuzigg. All rights reserved. See [LICENSE](LICENSE).

<div align="center"><br><b>Made by yxsuzigg</b></div>
