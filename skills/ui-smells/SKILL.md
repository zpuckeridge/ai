---
name: ui-smells
description: >-
  Use when designing, building or reviewing any UI, page, component or
  interface copy, to avoid LLM UI smells: unmotivated decoration, monospace
  eyebrows, context leakage, fake telemetry, purple gradients, card
  inception, emoji decoration and performative marketing copy. The repo's
  own design system always wins.
---

# ui-smells

> *"The worst thing you can have in cinema is an unmotivated camera move. If you're panning across a scene, you better be following something moving through it, and that thing must have importance to the story. Otherwise, it's just 'Look at me, I'm a director' bullshit. A dolly-zoom that doesn't convey vertigo is just a director showing off a trick."*

LLM-built interfaces are full of unmotivated camera moves: parallax for its own sake, glowing purple orbs, glass blur, pulsing dots and metadata eyebrows. This skill is how to avoid them.

## Rule zero: the repo's design system wins

Before anything else, look for the project's own design language: `DESIGN.md`, a tokens or theme file (`tailwind.config.*`, `globals.css` variables, `tokens.json`), a brand doc, or an existing component library. If one exists, follow it, and treat it as overriding every smell below. A deliberate brand is not a smell. Examples: Haddon's olive, cream, gold and Geist look, and Listwell's Vercel `DESIGN.md` and Geist look.

The smells, especially Smell 4 and Smell 8 and anything about palette or type, only apply where no design system exists, or where new work drifts from it.

## The motivated move

Visual flourish and layout exist to **orient the user, communicate state and reduce friction**. For every animation, gradient, border, badge and label, ask: *does this show a state change, set hierarchy, or point at the next action?* If not, cut it.

## Why it happens (briefly)

Unconstrained models drift to the statistical average of generic Tailwind and Dribbble pages, and tend to favour things that look high-effort at a glance. They also leak their own prompt and implementation context into user-facing copy. That last one is the most actionable: watch for it in every string.

## The smells

### 1. Monospace eyebrows and tactical furniture
Tiny uppercase, tracked, monospace labels above every heading: `01 // CONFIGURATION MODULE`, `// SYSTEM STATUS: OPTIMAL`.
**Fix:** delete them. If the heading says what the section is, it needs no eyebrow. Monospace is for real code, terminal output, IDs and serial numbers.

### 2. Context leakage in copy
The UI explains its stack, architecture, the brief or the prompt: *"Built with Hugo. Written from Neovim."*, *"Real services, no mocks."*, *"One campus. One app."* (the client brief), *"100% client-side WebAssembly processing"* because someone asked for it to run in the browser. Status copy that reports the server's state rather than the user's (*"Not processed yet"*).
**Fix:** copy talks about the user's task, in the user's words. Implementation details stay in code and docs.
**Exception:** say it when it is the selling point and the user cares. *"Files never leave your device"* is right on a privacy tool, wrong on an internal utility.

### 3. Pulsing badges and fake telemetry
Pulsing green dots, `Live`, `Verified`, `Beta`, `AI-powered` pills, uptime counters and fake metrics on things that are static or default.
**Fix:** badges and status only for dynamic, critical or non-default states. A steady (not pulsing) status dot is fine on genuinely live data. Animate only on a real change, then stop.

### 4. Purple and aurora monoculture
Violet-to-indigo gradients, glowing blurred orbs behind the hero, glassmorphism, gradient text and animated gradient borders.
**Fix:** one deliberate accent colour on neutrals, used for primary actions and key states. Depth from elevation and contrast, not glow.

### 5. Fingernail cards and card inception
Everything in a small rounded bordered card, a rigid grid of a dozen identical cards, cards inside cards inside cards, three-column feature grids by default.
**Fix:** let whitespace, alignment and type contrast carry structure. Use a card only when the thing is a discrete, movable or clickable object. Never nest bordered containers more than one level.

### 6. Emoji decoration
`🚀 Fast performance`, `✨ Smart workflows`, `💡 Pro tip` on headings, nav and buttons.
**Fix:** no emoji in headings, buttons or navigation. Where an icon helps, use one consistent single-weight set (Lucide, Phosphor, Heroicons) and only when it adds clarity. Emoji that carry meaning are fine: flags in a country picker, reactions, user content.

### 7. Performative marketing copy
*Elevate, supercharge, unleash, streamline, empower, unlock, transform, seamless, intuitive.* "It's not just a dashboard, it's your command centre." Login screens with three slogans. Hints that repeat the button. Disabled buttons labelled with instructions (`[Select items to import]`).
**Fix:** literal, plain copy.
- Bad: *"Supercharge your team's velocity with next-generation issue tracking."* Good: *"Assign bugs, track progress, ship updates."*
- Bad: *"Welcome back, Alex! ✨ Ready to unleash today's potential?"* Good: *"Projects"*.
- Bad: `[Add a reference]` plus a sentence explaining it. Good: `[Add a known value]` and no sentence.
- A disabled button keeps its action label; explain why it's disabled only if that's not obvious.

### 8. The second-order "tasteful AI" trap
Overcorrecting into the indie-hacker look: oatmeal or cream paper backgrounds (`#FBF9F5`), editorial serifs (Fraunces, Playfair, Cormorant) with JetBrains Mono, terracotta, clay or sage accents, `//` on headings.
**Fix:** match the design to the medium and the domain. An inventory tracker should not look like an apothecary catalogue. This is only a smell when it's a default reached for without reason; an established brand that uses these choices is not.

## Do this instead

- **One accent colour**, chosen on purpose, on a neutral base.
- **A clear type scale** (a few sizes and weights, used consistently) to set hierarchy.
- **Spacing and dividers** to group content, not a border on everything.
- **Real states:** empty, loading, error and success for every view that fetches or changes data. Empty states say what to do next.
- **Visible focus states** on every interactive element, and full keyboard reach.
- **Accessible contrast:** WCAG AA at minimum (4.5:1 body text, 3:1 large text and UI controls).
- **Motion only for meaning:** transitions that show where something came from or went. Respect `prefers-reduced-motion`.

## Procedure

When building:

1. **Read the design system first** (rule zero). Note the tokens, type scale, components and voice you must use.
2. **Build the screen** with those, reaching for the "Do this instead" defaults where the system is silent.
3. **Audit** every visible string and every decoration against the checklist below. Read the copy aloud as the user would.
4. **Fix each red flag** before calling the work done. Don't report "done" with known smells left in.

When reviewing a PR, screen or screenshot:

- List each finding as: **location** (file and line, or screen and element), **smell** (number and name), **why** it is unmotivated here, and the **concrete fix** (the replacement copy or the change).
- Group by severity: *must fix* (leakage, fake states, accessibility, design-system drift) then *should fix* (decoration and copy).
- Skip anything the repo's design system deliberately calls for, and say so if it looks like a smell but isn't.
- If nothing is wrong, say so in one line.

## Checklist

| Check | Pass condition | Red flag |
| :--- | :--- | :--- |
| **Design system** | Uses the repo's tokens, type and components. | New colours, fonts or one-off components that bypass the system. |
| **Motivation** | Every animation, gradient and border communicates state or hierarchy. | "It looked too plain without it." |
| **Eyebrows** | Monospace and numbering only for real code, terminal output or IDs. | `01 // OVERVIEW - ACTIVE` above an H2. |
| **Telemetry** | Badges and status only for dynamic, critical or non-default states. | Pulsing green dots on static things; `Verified` on internal apps. |
| **Leakage** | Copy is about the user's task, not the stack or the prompt. | "Processed client-side in browser" where nobody asked; "Built with React". |
| **Copy voice** | Plain, functional nouns and verbs. | Elevate, unleash, supercharge, seamless, intuitive, empower. |
| **Containers** | Whitespace and type contrast structure the layout. | A dozen identical rounded bordered cards; cards in cards. |
| **Iconography** | One consistent icon set, each icon with a job. | Emoji on headers, buttons and nav. |
| **States** | Empty, loading, error and focus states exist and are designed. | Blank screens, spinners forever, invisible focus. |
| **Contrast** | WCAG AA or better. | Grey-on-grey text, low-contrast placeholder labels. |

## Summary rule

> **If a design choice only exists to announce that the creator knew how to make it, delete it.**
>
> Build tools that get out of the way. Make every pixel motivated.
