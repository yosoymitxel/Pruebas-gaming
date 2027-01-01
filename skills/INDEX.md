# Índice de skills locales

Generado por scripts/index-skills.sh. Detecta archivos locales; no certifica licencia, calidad ni ejecución.

- **adopt** — "Brownfield audit — do existing artifacts actually work? Numbered migration plan. Unlike /project-stage-detect, checks compliance not existence."  
  Ruta: .agents/skills/adopt/SKILL.md
- **ai-behavior-trees-utility-ai** — >  
  Ruta: .agents/skills/ai-behavior-trees-utility-ai/SKILL.md
- **animate-expo** — Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs on, which properties, spring or timing, how the gesture hands off, how it degrades. Writes the implementation with Reanimated, Gesture Handler, Expo Router and expo-haptics. Use when animating anything in an Expo app, adding gestures, sheets, screen transitions, press feedback or haptics, or fixing motion that stutters on device. For web animation use `emil-design-eng`.  
  Ruta: .agents/skills/animate-expo/SKILL.md
- **animation-vocabulary** — Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-band scroll" → Rubber-banding). Use when the user asks "what's it called when…", or describes a motion effect without knowing its name and wants the right word to prompt an AI or designer with. For naming an effect, not designing or building one.  
  Ruta: .agents/skills/animation-vocabulary/SKILL.md
- **antislop-code** — "Code comment hygiene for AI coding agents: remove generic AI-slop comments, keep the valuable ones, never touch the code. Load with the core."  
  Ruta: .agents/skills/antislop-code/SKILL.md
- **antislop-copywriting** — "Copy and text skill for antislop. Use when writing or editing prose: headlines, tone, CTAs, and anti-AI-writing patterns. Load with the core."  
  Ruta: .agents/skills/antislop-copywriting/SKILL.md
- **antislop-human** — "Human and accessibility skill for antislop. Contrast, keyboard, focus, states, and interaction affordances for real people. Includes the contrast checker. Load with the core."  
  Ruta: .agents/skills/antislop-human/SKILL.md
- **antislop-layoutmobile** — "Mobile layout skill for antislop. Use for layouts that reflow across screen sizes, phone to desktop: grids, overflow, tap targets. Load with the core."  
  Ruta: .agents/skills/antislop-layoutmobile/SKILL.md
- **antislop-pixel** — "Reproduce a web UI 1:1 (Reference Website) or extract a measured Design System spec (design.md) from Screenshots (single or multi-state), Live Links, or Screen Recordings. Runs Step 0 preflight readiness checks first, adapts keyframes to cover long scrolls cleanly, keeps debug artifacts in .antislop-pixel/, and enforces calibrated pixel, structural, and zoom gates."  
  Ruta: .agents/skills/antislop-pixel/SKILL.md
- **antislop-ui** — "UI and visual skill for antislop. Use when building or editing any interface: color, layout, components, motion, and page performance. Load with the core."  
  Ruta: .agents/skills/antislop-ui/SKILL.md
- **antislop** — "Anti Slop: Rules for AI Coding Agents. Use when a task generates, edits, or reviews UI, web pages, user-facing copy, or code comments. Not for backend, data, infrastructure, or test-only work."  
  Ruta: .agents/skills/antislop/SKILL.md
- **apple-design** — Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet interactions, momentum and interruptible transitions, translucent materials and depth, typography (optical sizing, tracking, leading), reduced-motion, or the design foundations (feedback, spatial consistency, restraint) behind Apple-style interfaces.  
  Ruta: .agents/skills/apple-design/SKILL.md
- **architecture-decision** — "Create an ADR documenting a technical decision: context, alternatives considered, consequences."  
  Ruta: .agents/skills/architecture-decision/SKILL.md
- **architecture-review** — "Traceability matrix mapping GDD requirements to ADRs. Finds gaps, cross-ADR conflicts, engine compatibility. PASS/CONCERNS/NOT ASSESSED/FAIL."  
  Ruta: .agents/skills/architecture-review/SKILL.md
- **art-bible** — "Author the Art Bible — visual identity gating asset production. Run before /map-systems."  
  Ruta: .agents/skills/art-bible/SKILL.md
- **ask-emil** — Ask which skill or flow fits your situation. A router over the skills in this repo.  
  Ruta: .agents/skills/ask-emil/SKILL.md
- **ask-sonner** — Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and persisting toasts, styling, theming and icons, positioning and multiple toasters. Use when working with Sonner or troubleshooting it — toasts that don't appear, appear twice, lose their styles, ignore Tailwind classes, sit behind a modal, or don't follow dark mode.  
  Ruta: .agents/skills/ask-sonner/SKILL.md
- **asset-audit** — "Audit assets against naming conventions, file size budgets, format standards. Finds orphaned assets, missing references."  
  Ruta: .agents/skills/asset-audit/SKILL.md
- **asset-spec** — "Per-asset visual specs plus AI generation prompts from GDDs and character profiles. After the art bible."  
  Ruta: .agents/skills/asset-spec/SKILL.md
- **audio-design** — >  
  Ruta: .agents/skills/audio-design/SKILL.md
- **balance-check** — "Find balance outliers, broken progressions, degenerate strategies, economy imbalances in formulas and data. 'Check game balance'."  
  Ruta: .agents/skills/balance-check/SKILL.md
- **bevy-ecs** — >  
  Ruta: .agents/skills/bevy-ecs/SKILL.md
- **brainstorm** — "Guides the user through finding and choosing a game concept. Use when the user wants game ideas, a new concept, a game jam idea, or to explore other directions, including dropping the current idea and starting over."  
  Ruta: .agents/skills/brainstorm/SKILL.md
- **break-ui** — Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long labels, non-Latin text, emoji, extreme numbers — then render it behind a "Demo data / Worst case" toggle and report everything that broke, with the fix for each. Use when the user asks to stress-test, break, or find edge cases in a component or screen, or to "try the worst case". For visual design critique use emil-design-eng; for motion use improve-animations.  
  Ruta: .agents/skills/break-ui/SKILL.md
- **bug-report** — "Structured bug report from a description, or analyze code for potential bugs. Reproduction steps, severity."  
  Ruta: .agents/skills/bug-report/SKILL.md
- **bug-triage** — "Re-evaluate open bugs — priority vs severity, assign to sprints, surface systemic trends. Run when the count grows."  
  Ruta: .agents/skills/bug-triage/SKILL.md
- **camera-systems** — >  
  Ruta: .agents/skills/camera-systems/SKILL.md
- **card-game** — >  
  Ruta: .agents/skills/card-game/SKILL.md
- **changelog** — "Old name of /write-changelog. Prints one line, then runs /write-changelog."  
  Ruta: .agents/skills/changelog/SKILL.md
- **choreograph** — Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one intentional motion instead of a pile of separate animations. Use when building or fixing a staggered list, a hero entrance, a view swap inside a container, a multi-step flow, an element leaving while its siblings close the gap, a morph between rich states, or any interaction with several moving parts (icon + background + lines, panel + content, items flying into a target). Triggers on — stagger, sequence, choreography, "one after another", crossfade, AnimatePresence mode, hero entrance, multi-step, useAnimate, "feels mechanical", "too much going on", "feels slow to open".  
  Ruta: .agents/skills/choreograph/SKILL.md
- **code-review** — "Architectural review of written code: coding standards, SOLID, testability, performance."  
  Ruta: .agents/skills/code-review/SKILL.md
- **consistency-check** — "Scan GDDs against the entity registry for cross-document conflicts. Grep-first approach targets conflicting sections, different stats."  
  Ruta: .agents/skills/consistency-check/SKILL.md
- **content-audit** — "Audit GDD content counts against what's implemented — planned vs built."  
  Ruta: .agents/skills/content-audit/SKILL.md
- **create-architecture** — "Author the architecture blueprint before code is written. Validates decisions against the pinned engine, flags knowledge gaps."  
  Ruta: .agents/skills/create-architecture/SKILL.md
- **create-control-manifest** — "Builds a short list of must-do and never-do coding rules per system from accepted ADRs. Use when the user wants programmer rules or a cheat sheet from the ADRs, or needs it regenerated after ADR changes."  
  Ruta: .agents/skills/create-control-manifest/SKILL.md
- **create-epics** — "Turns the GDDs and architecture into epics, one per architectural module. Use when the user wants to break the game into epics or plan the work before writing stories. Not for splitting one epic into stories."  
  Ruta: .agents/skills/create-epics/SKILL.md
- **create-game-assets** — >  
  Ruta: .agents/skills/create-game-assets/SKILL.md
- **create-stories** — "Breaks one epic into implementable stories with acceptance criteria. Use when the user wants stories for an epic or the next batch of work to build. Not for turning the whole design into epics."  
  Ruta: .agents/skills/create-stories/SKILL.md
- **cut** — "Proposes cuts and a polish list to finish the game from its brief and what is built; the person picks each cut. A game to sell also gets a release date and a feature freeze. Use when asked what to cut, how to finish or ship it, or for a polish list."  
  Ruta: .agents/skills/cut/SKILL.md
- **day-one-patch** — "Day-one launch patch — focused fix for known issues found after gold master. Mini-sprint with QA gate and rollback."  
  Ruta: .agents/skills/day-one-patch/SKILL.md
- **defold-core** — >  
  Ruta: .agents/skills/defold-core/SKILL.md
- **design-review** — "Reviews one design document for completeness, internal consistency, implementability, and design standards. Before handing to programmers."  
  Ruta: .agents/skills/design-review/SKILL.md
- **design-system** — "Section-by-section GDD authoring for one system — walks through each required section, cross-references dependencies."  
  Ruta: .agents/skills/design-system/SKILL.md
- **design-taste-frontend** — >-  
  Ruta: .agents/skills/design-taste-frontend/SKILL.md
- **taste-brand-mark** — Construct a one-colour logo, wordmark, lockups and favicon for a client whose page has no existing identity.  
  Ruta: .agents/skills/design-taste-frontend/subskills/brand-mark/SKILL.md
- **taste-style-character** — Use with character directions in Taste Skill for original figures that teach an interaction or react to state.  
  Ruta: .agents/skills/design-taste-frontend/subskills/character/SKILL.md
- **taste-data-picture** — Make a page claim visible as a time trace, comparison, range, schedule or meter. Use it when the reader needs to see a relationship between quantities or events.  
  Ruta: .agents/skills/design-taste-frontend/subskills/data-picture/SKILL.md
- **taste-illustrate** — Draw a product, its output or a game's world for a drawn page (a game, a mascot app, an illustrated brand) when suitable artwork is missing. Never for a photographic page.  
  Ruta: .agents/skills/design-taste-frontend/subskills/illustrate/SKILL.md
- **taste-image-direction** — Compose local photographs into an editorial sequence for a place, project or product. Use it when crop, scale and the relationship between frames can show more than a uniform gallery.  
  Ruta: .agents/skills/design-taste-frontend/subskills/image-direction/SKILL.md
- **taste-style-index** — Use with index directions in Taste Skill for a portfolio, catalogue, publication or schedule.  
  Ruta: .agents/skills/design-taste-frontend/subskills/index/SKILL.md
- **taste-mascot** — Draw an original SVG brand character and a small family of poses when a landing page has a recurring role for a host or guide.  
  Ruta: .agents/skills/design-taste-frontend/subskills/mascot/SKILL.md
- **taste-style-objects** — Use with object directions in Taste Skill for a product, material sample or still life.  
  Ruta: .agents/skills/design-taste-frontend/subskills/objects/SKILL.md
- **taste-style-operations** — Use with Taste Skill operations directions for scheduling, reconciliation, allocation, monitoring or review.  
  Ruta: .agents/skills/design-taste-frontend/subskills/operations/SKILL.md
- **taste-style-photographic** — Frame photos or film for Taste Skill on phones and desktops.  
  Ruta: .agents/skills/design-taste-frontend/subskills/photographic/SKILL.md
- **taste-style-print** — Use with print directions in Taste Skill for posters, publications and invitations.  
  Ruta: .agents/skills/design-taste-frontend/subskills/print/SKILL.md
- **taste-style-signal** — Use with signal directions in Taste Skill for software marketing, sound and data examples.  
  Ruta: .agents/skills/design-taste-frontend/subskills/signal/SKILL.md
- **taste-style-space** — Frame architecture, venues and routes in Taste Skill.  
  Ruta: .agents/skills/design-taste-frontend/subskills/space/SKILL.md
- **taste-style-type** — Use for type directions in Taste Skill and pages led by lettering.  
  Ruta: .agents/skills/design-taste-frontend/subskills/type/SKILL.md
- **taste-style-workspace** — Use with workspace directions in Taste Skill for editors, settings, dashboards and queues.  
  Ruta: .agents/skills/design-taste-frontend/subskills/workspace/SKILL.md
- **dev-story** — "Implements one story in code with tests, following its ADRs. Use when the user says to build, implement or start working on a story. Not for checking readiness beforehand or closing the story after."  
  Ruta: .agents/skills/dev-story/SKILL.md
- **dialogue-systems** — >  
  Ruta: .agents/skills/dialogue-systems/SKILL.md
- **ebitengine-game** — >  
  Ruta: .agents/skills/ebitengine-game/SKILL.md
- **emil-design-eng** — Build and polish UI motion and the invisible details that make an interface feel great. Decides whether something should animate, then picks the tool, properties, easing, duration, and exit, and writes it. Use when adding or changing an animation, transition, hover or press state, when polishing a popover, dropdown, tooltip, modal, toast, button, or card, or when asked what would make a component or page feel better. For React Native use animate-expo.  
  Ruta: .agents/skills/emil-design-eng/SKILL.md
- **estimate** — "Estimate task effort from complexity, dependencies, velocity, risk. Structured estimate with confidence levels."  
  Ruta: .agents/skills/estimate/SKILL.md
- **find-me-a-prompt** — Look at a project and find which prompts from aiforui.dev/prompts are worth running on it, then run the one you pick.  
  Ruta: .agents/skills/find-me-a-prompt/SKILL.md
- **fix-layout-shift** — Fix interfaces that move when they shouldn't, in one component or across a whole app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that jitters when a number updates, a label change that pushes its neighbors. Use for any layout shift, CLS, or jumpy content, even in a small snippet, and for flicker on load. For a whole app, it loads every page on a slow connection at mobile and desktop widths, records each shift with the elements that moved, fixes the cause instead of the symptom, and records a before/after video. For motion that feels wrong or drops frames use improve-animations.  
  Ruta: .agents/skills/fix-layout-shift/SKILL.md
- **fps-shooter** — >  
  Ruta: .agents/skills/fps-shooter/SKILL.md
- **game-ai** — >  
  Ruta: .agents/skills/game-ai/SKILL.md
- **game-docs** — >  
  Ruta: .agents/skills/game-docs/SKILL.md
- **game-feel** — >  
  Ruta: .agents/skills/game-feel/SKILL.md
- **game-jam** — >  
  Ruta: .agents/skills/game-jam/SKILL.md
- **game-loop** — >  
  Ruta: .agents/skills/game-loop/SKILL.md
- **game-project-orchestrator** — Use at the start of a game project or substantial game task to inspect the existing repository, select only relevant skills from this toolkit, plan minimal changes, and define verifiable gameplay, visual, and regression checks.  
  Ruta: .agents/skills/game-project-orchestrator/SKILL.md
- **game-project-skeleton** — Use when starting a videogame or reviewing a prototype that lacks common systems: menus, settings, pause, localization, themes, persistence, export/import, state ownership, input, results, and QA.  
  Ruta: .agents/skills/game-project-skeleton/SKILL.md
- **game-ui-ux** — >  
  Ruta: .agents/skills/game-ui-ux/SKILL.md
- **game-visuals** — >  
  Ruta: .agents/skills/game-visuals/SKILL.md
- **gate-check** — "Ready to advance between development stages? PASS/CONCERNS/NOT ASSESSED/FAIL with blockers and required artifacts. 'Can we move to production?'"  
  Ruta: .agents/skills/gate-check/SKILL.md
- **gestures** — Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing anything the user drags, swipes, flings, holds, or dismisses with a gesture — drawers, sheets, swipe-to-dismiss toasts and cards, drag-to-reorder, pull-to-refresh, hold-to-confirm — or when a gesture feels laggy, disconnected from the finger, jumps on release, or can't be caught mid-animation. Triggers on — gesture, drag, swipe, fling, sheet, snap points, Base UI Drawer, Vaul, Motion drag props, rubber-band, pull to refresh, hold to delete, touch-action, "doesn't follow my finger", "jumps when I let go", "can't grab it mid-animation".  
  Ruta: .agents/skills/gestures/SKILL.md
- **godot-2d-movement** — >  
  Ruta: .agents/skills/godot-2d-movement/SKILL.md
- **godot-3d-essentials** — >  
  Ruta: .agents/skills/godot-3d-essentials/SKILL.md
- **godot-animation** — >  
  Ruta: .agents/skills/godot-animation/SKILL.md
- **godot-audio** — >  
  Ruta: .agents/skills/godot-audio/SKILL.md
- **godot-csharp** — >  
  Ruta: .agents/skills/godot-csharp/SKILL.md
- **godot-export** — >  
  Ruta: .agents/skills/godot-export/SKILL.md
- **godot-gdscript-headless-testing** — >  
  Ruta: .agents/skills/godot-gdscript-headless-testing/SKILL.md
- **godot-gdscript** — >  
  Ruta: .agents/skills/godot-gdscript/SKILL.md
- **godot-multiplayer** — >  
  Ruta: .agents/skills/godot-multiplayer/SKILL.md
- **godot-nodes-scenes** — >  
  Ruta: .agents/skills/godot-nodes-scenes/SKILL.md
- **godot-physics** — >  
  Ruta: .agents/skills/godot-physics/SKILL.md
- **godot-resources** — >  
  Ruta: .agents/skills/godot-resources/SKILL.md
- **godot-shaders** — >  
  Ruta: .agents/skills/godot-shaders/SKILL.md
- **godot-signals-groups** — >  
  Ruta: .agents/skills/godot-signals-groups/SKILL.md
- **godot-tilemap** — >  
  Ruta: .agents/skills/godot-tilemap/SKILL.md
- **godot-ui-control** — >  
  Ruta: .agents/skills/godot-ui-control/SKILL.md
- **help** — "Old name of /next-step. Prints one line, then runs /next-step."  
  Ruta: .agents/skills/help/SKILL.md
- **hotfix** — "Emergency fix bypassing normal sprint process — hotfix branch, approvals tracked, backport verified, full audit trail."  
  Ruta: .agents/skills/hotfix/SKILL.md
- **impeccable** — "Use when the user wants to design, redesign, shape, critique, audit, polish, simplify, harden, animate, or otherwise improve a frontend interface: websites, landing pages, dashboards, product UI, components, forms, settings, onboarding, empty states, and native iOS or Android screens. Handles UX review, hierarchy, layout, typography, color, motion, UX copy, accessibility, responsive behavior, edge cases, and capturing or documenting design systems (DESIGN.md, tokens). Also for making bland UI bolder, loud UI quieter, or ambitious visual effects. Not for backend-only or non-UI tasks."  
  Ruta: .agents/skills/impeccable/SKILL.md
- **improve-animations** — Review, audit, and fix motion that already exists, in a diff, a component, or a whole app. Use when asked to review or improve animations, when one is janky, choppy, or drops frames, when asked why it's slow or whether `will-change` helps, when motion jumps, restarts, or ignores clicks if interrupted, when there's too much animation, or to find what should animate and doesn't. For building one new animation use emil-design-eng.  
  Ruta: .agents/skills/improve-animations/SKILL.md
- **input-systems** — >  
  Ruta: .agents/skills/input-systems/SKILL.md
- **itch-publish** — >  
  Ruta: .agents/skills/itch-publish/SKILL.md
- **launch-checklist** — "Launch readiness across every department: code, content, store, marketing, community, infrastructure, legal, go/no-go sign-offs."  
  Ruta: .agents/skills/launch-checklist/SKILL.md
- **learn-taste** — Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check.  
  Ruta: .agents/skills/learn-taste/SKILL.md
- **level-design** — >  
  Ruta: .agents/skills/level-design/SKILL.md
- **localize** — "Localization pipeline — find hardcoded strings, extract string tables, cultural review, VO, RTL, enforce string freeze."  
  Ruta: .agents/skills/localize/SKILL.md
- **love2d-core** — >  
  Ruta: .agents/skills/love2d-core/SKILL.md
- **map-systems** — "Decompose a concept into individual systems, map dependencies, prioritize design order, create the systems index."  
  Ruta: .agents/skills/map-systems/SKILL.md
- **milestone-review** — "Milestone progress review — completeness, quality metrics, risk, go/no-go recommendation. At checkpoints or before a deadline."  
  Ruta: .agents/skills/milestone-review/SKILL.md
- **mobile-native** — Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed. Covers sticky hover states, tap highlight flashes, the 100vh bug, inputs that zoom the page, laggy taps, pull-to-refresh hijacking scroll, content under the notch, long-press selecting button text, carousels that scroll the wrong way, mismatched status bars, and the rule that you test on real hardware. Use when a web app is being built for or reviewed on mobile, when something "works in Chrome but feels wrong on my phone", when building a PWA, a bottom sheet, a carousel, a full-screen layout, or any touch interaction. For motion itself use emil-design-eng; for React Native use animate-expo.  
  Ruta: .agents/skills/mobile-native/SKILL.md
- **next-step** — "Names the one next step: make a game, change it after play, grow it, or the next studio-mode step. Use when asked what to do next, or stuck."  
  Ruta: .agents/skills/next-step/SKILL.md
- **onboard** — "Onboarding doc for a new contributor or agent — project state, conventions, priorities relevant to the specified role."  
  Ruta: .agents/skills/onboard/SKILL.md
- **patch-notes** — "Player-facing patch notes from git history and changelogs. Translates developer language into player communication."  
  Ruta: .agents/skills/patch-notes/SKILL.md
- **perf-profile** — "Performance profiling — find bottlenecks, measure against budgets, produce ranked optimization recommendations."  
  Ruta: .agents/skills/perf-profile/SKILL.md
- **performance-optimization** — >  
  Ruta: .agents/skills/performance-optimization/SKILL.md
- **phaser-arcade-physics** — >  
  Ruta: .agents/skills/phaser-arcade-physics/SKILL.md
- **phaser-core** — >  
  Ruta: .agents/skills/phaser-core/SKILL.md
- **physics-tuning** — >  
  Ruta: .agents/skills/physics-tuning/SKILL.md
- **pick-ui-library** — Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling.  
  Ruta: .agents/skills/pick-ui-library/SKILL.md
- **pixijs-rendering** — >  
  Ruta: .agents/skills/pixijs-rendering/SKILL.md
- **platformer** — >  
  Ruta: .agents/skills/platformer/SKILL.md
- **playtest-report** — "Structured playtest report template, or turn existing playtest notes into structured feedback."  
  Ruta: .agents/skills/playtest-report/SKILL.md
- **ponytail-audit** — >  
  Ruta: .agents/skills/ponytail-audit/SKILL.md
- **ponytail-debt** — >  
  Ruta: .agents/skills/ponytail-debt/SKILL.md
- **ponytail-gain** — >  
  Ruta: .agents/skills/ponytail-gain/SKILL.md
- **ponytail-help** — >  
  Ruta: .agents/skills/ponytail-help/SKILL.md
- **ponytail-review** — >  
  Ruta: .agents/skills/ponytail-review/SKILL.md
- **ponytail-task-to-pr** — >  
  Ruta: .agents/skills/ponytail-task-to-pr/SKILL.md
- **ponytail** — >  
  Ruta: .agents/skills/ponytail/SKILL.md
- **procedural-gen** — >  
  Ruta: .agents/skills/procedural-gen/SKILL.md
- **project-settings** — "Shows or changes a project setting and where its value comes from. Use to check or set one."  
  Ruta: .agents/skills/project-settings/SKILL.md
- **project-stage-detect** — "Analyze project state, detect stage, identify gaps, recommend next steps. 'Where are we in development?'"  
  Ruta: .agents/skills/project-stage-detect/SKILL.md
- **propagate-design-change** — "Finds architecture decisions (ADRs) made stale by a changed GDD and walks through resolving each. Use when the user changed a number or rule in a GDD and asks which ADRs or architecture decisions are now out of date."  
  Ruta: .agents/skills/propagate-design-change/SKILL.md
- **prototype-fast** — >  
  Ruta: .agents/skills/prototype-fast/SKILL.md
- **prototype** — Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one that feels right.  
  Ruta: .agents/skills/prototype/SKILL.md
- **puzzle** — >  
  Ruta: .agents/skills/puzzle/SKILL.md
- **pygame-core** — >  
  Ruta: .agents/skills/pygame-core/SKILL.md
- **qa-plan** — "QA test plan for a sprint — classifies stories by Logic/Integration/Visual/UI, covers automated tests, manual cases, smoke scope."  
  Ruta: .agents/skills/qa-plan/SKILL.md
- **quick-design** — "Lightweight spec for small changes — tuning adjustments, minor mechanics. Embeds directly into stories; skips full GDD."  
  Ruta: .agents/skills/quick-design/SKILL.md
- **regression-suite** — "Map test coverage to GDD critical paths, find fixed bugs lacking regression tests, flag drift from new features."  
  Ruta: .agents/skills/regression-suite/SKILL.md
- **release-checklist** — "Pre-release checklist — build verification, certification requirements, store metadata, launch readiness."  
  Ruta: .agents/skills/release-checklist/SKILL.md
- **retrospective** — "Sprint or milestone retrospective from completed work, velocity, blockers. Actionable insights for the next iteration."  
  Ruta: .agents/skills/retrospective/SKILL.md
- **reverse-document** — "Writes missing design or architecture docs, or a game's brief, from code. Use when code or prototypes have no docs."  
  Ruta: .agents/skills/reverse-document/SKILL.md
- **review-all-gdds** — "Holistic cross-GDD review — contradictions between systems, dominant strategies, economic imbalance, cognitive overload, pillar drift."  
  Ruta: .agents/skills/review-all-gdds/SKILL.md
- **roblox-characters** — >  
  Ruta: .agents/skills/roblox-characters/SKILL.md
- **roblox-datastores** — >  
  Ruta: .agents/skills/roblox-datastores/SKILL.md
- **roblox-luau** — >  
  Ruta: .agents/skills/roblox-luau/SKILL.md
- **roblox-networking** — >  
  Ruta: .agents/skills/roblox-networking/SKILL.md
- **roblox-physics** — >  
  Ruta: .agents/skills/roblox-physics/SKILL.md
- **roblox-simulator-economy** — >  
  Ruta: .agents/skills/roblox-simulator-economy/SKILL.md
- **roblox-studio-workflow** — >  
  Ruta: .agents/skills/roblox-studio-workflow/SKILL.md
- **roblox-ui** — >  
  Ruta: .agents/skills/roblox-ui/SKILL.md
- **roguelike** — >  
  Ruta: .agents/skills/roguelike/SKILL.md
- **router** — >  
  Ruta: .agents/skills/router/SKILL.md
- **rpg** — >  
  Ruta: .agents/skills/rpg/SKILL.md
- **save-systems** — >  
  Ruta: .agents/skills/save-systems/SKILL.md
- **scope-check** — "Scope creep check — current scope versus the original plan. Flags additions, quantifies bloat, recommends cuts. 'Any scope creep?' Finishing a game from its brief is /cut's."  
  Ruta: .agents/skills/scope-check/SKILL.md
- **security-audit** — "Security audit — save tampering, cheat vectors, network exploits, data exposure, input validation. Before public or multiplayer release."  
  Ruta: .agents/skills/security-audit/SKILL.md
- **settings** — "Old name of /project-settings. Prints one line, then runs /project-settings."  
  Ruta: .agents/skills/settings/SKILL.md
- **setup-engine** — "Sets up and pins the engine version: web for a new project unless Godot, Unity or Unreal is named. Use to choose or upgrade it."  
  Ruta: .agents/skills/setup-engine/SKILL.md
- **shader-programming** — >  
  Ruta: .agents/skills/shader-programming/SKILL.md
- **skill-improve** — "Improve a skill via a test-fix-retest loop — static checks, targeted fixes, keep or revert on score change."  
  Ruta: .agents/skills/skill-improve/SKILL.md
- **skill-test** — "Validate skill files for structural compliance and behavioral correctness. Four modes: static linter, spec, category rubric, audit."  
  Ruta: .agents/skills/skill-test/SKILL.md
- **smoke-check** — "Critical-path smoke gate before QA hand-off — runs the automated suite. A failed check means the build is not QA-ready."  
  Ruta: .agents/skills/smoke-check/SKILL.md
- **soak-test** — "Soak test protocol for extended play — what to observe and log for slow leaks, fatigue, late-appearing edge cases."  
  Ruta: .agents/skills/soak-test/SKILL.md
- **sprint-plan** — "New or updated sprint plan from the current milestone, completed work, and available capacity."  
  Ruta: .agents/skills/sprint-plan/SKILL.md
- **sprint-status** — "Fast, concise sprint snapshot — burndown and emerging risks for situational awareness. 'How is the sprint going?'"  
  Ruta: .agents/skills/sprint-status/SKILL.md
- **start** — "Guides a first-time user through onboarding and picks the right workflow. Use when the user is new, just cloned or installed the studio, has no idea or engine yet, asks where to begin, or wants to bring in an existing game. A request for a game itself ('make me a game where...') is /prototype's."  
  Ruta: .agents/skills/start/SKILL.md
- **steam-publish** — >  
  Ruta: .agents/skills/steam-publish/SKILL.md
- **story-done** — "Closes a finished story: verifies each acceptance criterion, checks for design or ADR deviations and updates its status. Use when the user says a story is done, finished or ready to close."  
  Ruta: .agents/skills/story-done/SKILL.md
- **story-readiness** — "Checks whether a story is ready to implement: clear acceptance criteria, no open questions, valid ADR and dependencies. Use when the user asks if a story, or the sprint's stories, are ready to start or build."  
  Ruta: .agents/skills/story-readiness/SKILL.md
- **survival-crafting** — >  
  Ruta: .agents/skills/survival-crafting/SKILL.md
- **taste-copywriting** — >-  
  Ruta: .agents/skills/taste-copywriting/SKILL.md
- **team-audio** — "Orchestrate the audio team — audio-director, sound-designer, technical-artist, gameplay-programmer — direction through implementation."  
  Ruta: .agents/skills/team-audio/SKILL.md
- **team-combat** — "Orchestrate the combat team — game-designer, gameplay-programmer, ai-programmer, technical-artist, sound-designer, qa-tester — design through implement and validate."  
  Ruta: .agents/skills/team-combat/SKILL.md
- **team-level** — "Orchestrate the level team — level-designer, narrative-director, world-builder, art-director, systems-designer, qa-tester — for complete area creation."  
  Ruta: .agents/skills/team-level/SKILL.md
- **team-live-ops** — "Orchestrate the live-ops team — live-ops-designer, economy-designer, analytics-engineer, community-manager, writer — for a season or live event."  
  Ruta: .agents/skills/team-live-ops/SKILL.md
- **team-narrative** — "Orchestrate the narrative team — narrative-director, writer, world-builder, level-designer — for story, world lore, narrative-driven levels."  
  Ruta: .agents/skills/team-narrative/SKILL.md
- **team-polish** — "Orchestrate the polish team — performance-analyst, technical-artist, sound-designer, qa-tester — to optimize and harden a feature or area."  
  Ruta: .agents/skills/team-polish/SKILL.md
- **team-qa** — "Orchestrate the QA team through a full testing cycle — qa-lead strategy and test plan, qa-tester case writing, execution, sign-off."  
  Ruta: .agents/skills/team-qa/SKILL.md
- **team-release** — "Orchestrate the release team — release-manager, qa-lead, devops-engineer, producer — to execute a release from candidate to deployment."  
  Ruta: .agents/skills/team-release/SKILL.md
- **team-ui** — "Orchestrate the UI team through the UX pipeline — authoring, visual design, implementation, review, polish. Uses /ux-design, /ux-review, studio templates."  
  Ruta: .agents/skills/team-ui/SKILL.md
- **tech-debt** — "Track, categorize and prioritize technical debt across the codebase — scans for debt indicators, maintains a register."  
  Ruta: .agents/skills/tech-debt/SKILL.md
- **test-evidence-review** — "Quality review of test files and evidence — goes beyond existence, evaluates assertion coverage. ADEQUATE/INCOMPLETE/MISSING/NOT ASSESSED per story."  
  Ruta: .agents/skills/test-evidence-review/SKILL.md
- **test-flakiness** — "Find flaky tests from CI logs — aggregates pass rates, spots intermittent failures, recommends quarantine. After multiple runs."  
  Ruta: .agents/skills/test-flakiness/SKILL.md
- **test-helpers** — "Generate engine-specific test helper libraries — assertion utilities, factory functions, mocks in the engine's test folder. Reduces boilerplate."  
  Ruta: .agents/skills/test-helpers/SKILL.md
- **test-setup** — "Sets up the test framework and CI: tests/ directory, engine runner, GitHub Actions workflow. Use once, before the first sprint."  
  Ruta: .agents/skills/test-setup/SKILL.md
- **threejs-gltf-loading** — >  
  Ruta: .agents/skills/threejs-gltf-loading/SKILL.md
- **threejs-materials-lighting** — >  
  Ruta: .agents/skills/threejs-materials-lighting/SKILL.md
- **threejs-scene-setup** — >  
  Ruta: .agents/skills/threejs-scene-setup/SKILL.md
- **tower-defense** — >  
  Ruta: .agents/skills/tower-defense/SKILL.md
- **ui-research** — Research a UI question before building — open the products, open-source components, and docs that solve it best, measure what they do (states, keyboard, motion, copy), and turn it into one recommendation with exact values for this project. Can deliver the result as a handoff prompt for another agent. Use when the user asks to research a component, pattern, flow, or interaction, asks "how do the best apps do this?", wants references, prior art, or inspiration before designing, or asks for UI research to hand off. Not for research unrelated to interfaces. For building several versions to compare use prototype; for naming an effect use animation-vocabulary.  
  Ruta: .agents/skills/ui-research/SKILL.md
- **unity-animation** — >  
  Ruta: .agents/skills/unity-animation/SKILL.md
- **unity-build-pipeline** — >  
  Ruta: .agents/skills/unity-build-pipeline/SKILL.md
- **unity-build-size** — >  
  Ruta: .agents/skills/unity-build-size/SKILL.md
- **unity-csharp-scripting** — >  
  Ruta: .agents/skills/unity-csharp-scripting/SKILL.md
- **unity-input-system** — >  
  Ruta: .agents/skills/unity-input-system/SKILL.md
- **unity-navmesh** — >  
  Ruta: .agents/skills/unity-navmesh/SKILL.md
- **unity-physics** — >  
  Ruta: .agents/skills/unity-physics/SKILL.md
- **unity-scriptableobjects** — >  
  Ruta: .agents/skills/unity-scriptableobjects/SKILL.md
- **unity-tilemap-2d** — >  
  Ruta: .agents/skills/unity-tilemap-2d/SKILL.md
- **unreal-behavior-trees** — >  
  Ruta: .agents/skills/unreal-behavior-trees/SKILL.md
- **unreal-blueprints** — >  
  Ruta: .agents/skills/unreal-blueprints/SKILL.md
- **unreal-cpp-gameplay** — >  
  Ruta: .agents/skills/unreal-cpp-gameplay/SKILL.md
- **unreal-enhanced-input** — >  
  Ruta: .agents/skills/unreal-enhanced-input/SKILL.md
- **unreal-niagara** — >  
  Ruta: .agents/skills/unreal-niagara/SKILL.md
- **unreal-packaging** — >  
  Ruta: .agents/skills/unreal-packaging/SKILL.md
- **ux-design** — "Section-by-section UX spec authoring for a screen, flow or HUD. Reads the player journey to provide context; also project-wide accessibility."  
  Ruta: .agents/skills/ux-design/SKILL.md
- **ux-review** — "Validate a UX spec, HUD design or pattern library — accessibility, GDD alignment, readiness. APPROVED / NOT ASSESSED / NEEDS REVISION / MAJOR REVISION NEEDED."  
  Ruta: .agents/skills/ux-review/SKILL.md
- **vertical-slice** — "Pre-production validation — end-to-end build to confirm the full loop is achievable before committing to Production. After GDDs, architecture, UX specs."  
  Ruta: .agents/skills/vertical-slice/SKILL.md
- **visual-novel** — >  
  Ruta: .agents/skills/visual-novel/SKILL.md
- **web-design-guidelines** — Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".  
  Ruta: .agents/skills/web-design-guidelines/SKILL.md
- **web-game-playtest** — >  
  Ruta: .agents/skills/web-game-playtest/SKILL.md
- **write-changelog** — "Writes a changelog from git commits and sprint data. Use for an internal or player-facing one."  
  Ruta: .agents/skills/write-changelog/SKILL.md
- **write-swift** — How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, task groups), protocols and generics (some vs any), API design, performance and ARC, Swift Testing, macros, and the modern language features agents don't know about yet. Use when writing, reviewing, or migrating Swift, or when a concurrency error, a hang, a data race, a retain cycle, or a performance problem needs fixing.  
  Ruta: .agents/skills/write-swift/SKILL.md
- **adopt** — "Brownfield audit — do existing artifacts actually work? Numbered migration plan. Unlike /project-stage-detect, checks compliance not existence."  
  Ruta: .claude/skills/adopt/SKILL.md
- **ai-behavior-trees-utility-ai** — >  
  Ruta: .claude/skills/ai-behavior-trees-utility-ai/SKILL.md
- **animate-expo** — Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs on, which properties, spring or timing, how the gesture hands off, how it degrades. Writes the implementation with Reanimated, Gesture Handler, Expo Router and expo-haptics. Use when animating anything in an Expo app, adding gestures, sheets, screen transitions, press feedback or haptics, or fixing motion that stutters on device. For web animation use `emil-design-eng`.  
  Ruta: .claude/skills/animate-expo/SKILL.md
- **animated-sprites** — Create, repair, and review custom characters for 2D animation, animated sprite sheets, and custom Codex or ChatGPT pets, with consistent identity, readable motion, and timing-faithful previews.  
  Ruta: .claude/skills/animated-sprites/SKILL.md
- **animation-vocabulary** — Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-band scroll" → Rubber-banding). Use when the user asks "what's it called when…", or describes a motion effect without knowing its name and wants the right word to prompt an AI or designer with. For naming an effect, not designing or building one.  
  Ruta: .claude/skills/animation-vocabulary/SKILL.md
- **antislop-code** — "Code comment hygiene for AI coding agents: remove generic AI-slop comments, keep the valuable ones, never touch the code. Load with the core."  
  Ruta: .claude/skills/antislop-code/SKILL.md
- **antislop-copywriting** — "Copy and text skill for antislop. Use when writing or editing prose: headlines, tone, CTAs, and anti-AI-writing patterns. Load with the core."  
  Ruta: .claude/skills/antislop-copywriting/SKILL.md
- **antislop-human** — "Human and accessibility skill for antislop. Contrast, keyboard, focus, states, and interaction affordances for real people. Includes the contrast checker. Load with the core."  
  Ruta: .claude/skills/antislop-human/SKILL.md
- **antislop-layoutmobile** — "Mobile layout skill for antislop. Use for layouts that reflow across screen sizes, phone to desktop: grids, overflow, tap targets. Load with the core."  
  Ruta: .claude/skills/antislop-layoutmobile/SKILL.md
- **antislop-pixel** — "Reproduce a web UI 1:1 (Reference Website) or extract a measured Design System spec (design.md) from Screenshots (single or multi-state), Live Links, or Screen Recordings. Runs Step 0 preflight readiness checks first, adapts keyframes to cover long scrolls cleanly, keeps debug artifacts in .antislop-pixel/, and enforces calibrated pixel, structural, and zoom gates."  
  Ruta: .claude/skills/antislop-pixel/SKILL.md
- **antislop-ui** — "UI and visual skill for antislop. Use when building or editing any interface: color, layout, components, motion, and page performance. Load with the core."  
  Ruta: .claude/skills/antislop-ui/SKILL.md
- **antislop** — "Anti Slop: Rules for AI Coding Agents. Use when a task generates, edits, or reviews UI, web pages, user-facing copy, or code comments. Not for backend, data, infrastructure, or test-only work."  
  Ruta: .claude/skills/antislop/SKILL.md
- **apple-design** — Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet interactions, momentum and interruptible transitions, translucent materials and depth, typography (optical sizing, tracking, leading), reduced-motion, or the design foundations (feedback, spatial consistency, restraint) behind Apple-style interfaces.  
  Ruta: .claude/skills/apple-design/SKILL.md
- **architecture-decision** — "Create an ADR documenting a technical decision: context, alternatives considered, consequences."  
  Ruta: .claude/skills/architecture-decision/SKILL.md
- **architecture-review** — "Traceability matrix mapping GDD requirements to ADRs. Finds gaps, cross-ADR conflicts, engine compatibility. PASS/CONCERNS/NOT ASSESSED/FAIL."  
  Ruta: .claude/skills/architecture-review/SKILL.md
- **art-bible** — "Author the Art Bible — visual identity gating asset production. Run before /map-systems."  
  Ruta: .claude/skills/art-bible/SKILL.md
- **ask-emil** — Ask which skill or flow fits your situation. A router over the skills in this repo.  
  Ruta: .claude/skills/ask-emil/SKILL.md
- **ask-sonner** — Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and persisting toasts, styling, theming and icons, positioning and multiple toasters. Use when working with Sonner or troubleshooting it — toasts that don't appear, appear twice, lose their styles, ignore Tailwind classes, sit behind a modal, or don't follow dark mode.  
  Ruta: .claude/skills/ask-sonner/SKILL.md
- **asset-audit** — "Audit assets against naming conventions, file size budgets, format standards. Finds orphaned assets, missing references."  
  Ruta: .claude/skills/asset-audit/SKILL.md
- **asset-spec** — "Per-asset visual specs plus AI generation prompts from GDDs and character profiles. After the art bible."  
  Ruta: .claude/skills/asset-spec/SKILL.md
- **audio-design** — >  
  Ruta: .claude/skills/audio-design/SKILL.md
- **balance-check** — "Find balance outliers, broken progressions, degenerate strategies, economy imbalances in formulas and data. 'Check game balance'."  
  Ruta: .claude/skills/balance-check/SKILL.md
- **bevy-ecs** — >  
  Ruta: .claude/skills/bevy-ecs/SKILL.md
- **brainstorm** — "Guides the user through finding and choosing a game concept. Use when the user wants game ideas, a new concept, a game jam idea, or to explore other directions, including dropping the current idea and starting over."  
  Ruta: .claude/skills/brainstorm/SKILL.md
- **break-ui** — Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long labels, non-Latin text, emoji, extreme numbers — then render it behind a "Demo data / Worst case" toggle and report everything that broke, with the fix for each. Use when the user asks to stress-test, break, or find edge cases in a component or screen, or to "try the worst case". For visual design critique use emil-design-eng; for motion use improve-animations.  
  Ruta: .claude/skills/break-ui/SKILL.md
- **bug-report** — "Structured bug report from a description, or analyze code for potential bugs. Reproduction steps, severity."  
  Ruta: .claude/skills/bug-report/SKILL.md
- **bug-triage** — "Re-evaluate open bugs — priority vs severity, assign to sprints, surface systemic trends. Run when the count grows."  
  Ruta: .claude/skills/bug-triage/SKILL.md
- **camera-systems** — >  
  Ruta: .claude/skills/camera-systems/SKILL.md
- **card-game** — >  
  Ruta: .claude/skills/card-game/SKILL.md
- **changelog** — "Old name of /write-changelog. Prints one line, then runs /write-changelog."  
  Ruta: .claude/skills/changelog/SKILL.md
- **choreograph** — Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one intentional motion instead of a pile of separate animations. Use when building or fixing a staggered list, a hero entrance, a view swap inside a container, a multi-step flow, an element leaving while its siblings close the gap, a morph between rich states, or any interaction with several moving parts (icon + background + lines, panel + content, items flying into a target). Triggers on — stagger, sequence, choreography, "one after another", crossfade, AnimatePresence mode, hero entrance, multi-step, useAnimate, "feels mechanical", "too much going on", "feels slow to open".  
  Ruta: .claude/skills/choreograph/SKILL.md
- **code-review** — "Architectural review of written code: coding standards, SOLID, testability, performance."  
  Ruta: .claude/skills/code-review/SKILL.md
- **consistency-check** — "Scan GDDs against the entity registry for cross-document conflicts. Grep-first approach targets conflicting sections, different stats."  
  Ruta: .claude/skills/consistency-check/SKILL.md
- **content-audit** — "Audit GDD content counts against what's implemented — planned vs built."  
  Ruta: .claude/skills/content-audit/SKILL.md
- **create-architecture** — "Author the architecture blueprint before code is written. Validates decisions against the pinned engine, flags knowledge gaps."  
  Ruta: .claude/skills/create-architecture/SKILL.md
- **create-control-manifest** — "Builds a short list of must-do and never-do coding rules per system from accepted ADRs. Use when the user wants programmer rules or a cheat sheet from the ADRs, or needs it regenerated after ADR changes."  
  Ruta: .claude/skills/create-control-manifest/SKILL.md
- **create-epics** — "Turns the GDDs and architecture into epics, one per architectural module. Use when the user wants to break the game into epics or plan the work before writing stories. Not for splitting one epic into stories."  
  Ruta: .claude/skills/create-epics/SKILL.md
- **create-game-assets** — >  
  Ruta: .claude/skills/create-game-assets/SKILL.md
- **create-stories** — "Breaks one epic into implementable stories with acceptance criteria. Use when the user wants stories for an epic or the next batch of work to build. Not for turning the whole design into epics."  
  Ruta: .claude/skills/create-stories/SKILL.md
- **cut** — "Proposes cuts and a polish list to finish the game from its brief and what is built; the person picks each cut. A game to sell also gets a release date and a feature freeze. Use when asked what to cut, how to finish or ship it, or for a polish list."  
  Ruta: .claude/skills/cut/SKILL.md
- **day-one-patch** — "Day-one launch patch — focused fix for known issues found after gold master. Mini-sprint with QA gate and rollback."  
  Ruta: .claude/skills/day-one-patch/SKILL.md
- **defold-core** — >  
  Ruta: .claude/skills/defold-core/SKILL.md
- **design-review** — "Reviews one design document for completeness, internal consistency, implementability, and design standards. Before handing to programmers."  
  Ruta: .claude/skills/design-review/SKILL.md
- **design-system** — "Section-by-section GDD authoring for one system — walks through each required section, cross-references dependencies."  
  Ruta: .claude/skills/design-system/SKILL.md
- **design-taste-frontend** — >-  
  Ruta: .claude/skills/design-taste-frontend/SKILL.md
- **taste-brand-mark** — Construct a one-colour logo, wordmark, lockups and favicon for a client whose page has no existing identity.  
  Ruta: .claude/skills/design-taste-frontend/subskills/brand-mark/SKILL.md
- **taste-style-character** — Use with character directions in Taste Skill for original figures that teach an interaction or react to state.  
  Ruta: .claude/skills/design-taste-frontend/subskills/character/SKILL.md
- **taste-data-picture** — Make a page claim visible as a time trace, comparison, range, schedule or meter. Use it when the reader needs to see a relationship between quantities or events.  
  Ruta: .claude/skills/design-taste-frontend/subskills/data-picture/SKILL.md
- **taste-illustrate** — Draw a product, its output or a game's world for a drawn page (a game, a mascot app, an illustrated brand) when suitable artwork is missing. Never for a photographic page.  
  Ruta: .claude/skills/design-taste-frontend/subskills/illustrate/SKILL.md
- **taste-image-direction** — Compose local photographs into an editorial sequence for a place, project or product. Use it when crop, scale and the relationship between frames can show more than a uniform gallery.  
  Ruta: .claude/skills/design-taste-frontend/subskills/image-direction/SKILL.md
- **taste-style-index** — Use with index directions in Taste Skill for a portfolio, catalogue, publication or schedule.  
  Ruta: .claude/skills/design-taste-frontend/subskills/index/SKILL.md
- **taste-mascot** — Draw an original SVG brand character and a small family of poses when a landing page has a recurring role for a host or guide.  
  Ruta: .claude/skills/design-taste-frontend/subskills/mascot/SKILL.md
- **taste-style-objects** — Use with object directions in Taste Skill for a product, material sample or still life.  
  Ruta: .claude/skills/design-taste-frontend/subskills/objects/SKILL.md
- **taste-style-operations** — Use with Taste Skill operations directions for scheduling, reconciliation, allocation, monitoring or review.  
  Ruta: .claude/skills/design-taste-frontend/subskills/operations/SKILL.md
- **taste-style-photographic** — Frame photos or film for Taste Skill on phones and desktops.  
  Ruta: .claude/skills/design-taste-frontend/subskills/photographic/SKILL.md
- **taste-style-print** — Use with print directions in Taste Skill for posters, publications and invitations.  
  Ruta: .claude/skills/design-taste-frontend/subskills/print/SKILL.md
- **taste-style-signal** — Use with signal directions in Taste Skill for software marketing, sound and data examples.  
  Ruta: .claude/skills/design-taste-frontend/subskills/signal/SKILL.md
- **taste-style-space** — Frame architecture, venues and routes in Taste Skill.  
  Ruta: .claude/skills/design-taste-frontend/subskills/space/SKILL.md
- **taste-style-type** — Use for type directions in Taste Skill and pages led by lettering.  
  Ruta: .claude/skills/design-taste-frontend/subskills/type/SKILL.md
- **taste-style-workspace** — Use with workspace directions in Taste Skill for editors, settings, dashboards and queues.  
  Ruta: .claude/skills/design-taste-frontend/subskills/workspace/SKILL.md
- **dev-story** — "Implements one story in code with tests, following its ADRs. Use when the user says to build, implement or start working on a story. Not for checking readiness beforehand or closing the story after."  
  Ruta: .claude/skills/dev-story/SKILL.md
- **dialogue-systems** — >  
  Ruta: .claude/skills/dialogue-systems/SKILL.md
- **ebitengine-game** — >  
  Ruta: .claude/skills/ebitengine-game/SKILL.md
- **emil-design-eng** — Build and polish UI motion and the invisible details that make an interface feel great. Decides whether something should animate, then picks the tool, properties, easing, duration, and exit, and writes it. Use when adding or changing an animation, transition, hover or press state, when polishing a popover, dropdown, tooltip, modal, toast, button, or card, or when asked what would make a component or page feel better. For React Native use animate-expo.  
  Ruta: .claude/skills/emil-design-eng/SKILL.md
- **estimate** — "Estimate task effort from complexity, dependencies, velocity, risk. Structured estimate with confidence levels."  
  Ruta: .claude/skills/estimate/SKILL.md
- **find-me-a-prompt** — Look at a project and find which prompts from aiforui.dev/prompts are worth running on it, then run the one you pick.  
  Ruta: .claude/skills/find-me-a-prompt/SKILL.md
- **fix-layout-shift** — Fix interfaces that move when they shouldn't, in one component or across a whole app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that jitters when a number updates, a label change that pushes its neighbors. Use for any layout shift, CLS, or jumpy content, even in a small snippet, and for flicker on load. For a whole app, it loads every page on a slow connection at mobile and desktop widths, records each shift with the elements that moved, fixes the cause instead of the symptom, and records a before/after video. For motion that feels wrong or drops frames use improve-animations.  
  Ruta: .claude/skills/fix-layout-shift/SKILL.md
- **fps-shooter** — >  
  Ruta: .claude/skills/fps-shooter/SKILL.md
- **game-ai** — >  
  Ruta: .claude/skills/game-ai/SKILL.md
- **game-docs** — >  
  Ruta: .claude/skills/game-docs/SKILL.md
- **game-feel** — >  
  Ruta: .claude/skills/game-feel/SKILL.md
- **game-jam** — >  
  Ruta: .claude/skills/game-jam/SKILL.md
- **game-loop** — >  
  Ruta: .claude/skills/game-loop/SKILL.md
- **game-ui-ux** — >  
  Ruta: .claude/skills/game-ui-ux/SKILL.md
- **game-visuals** — >  
  Ruta: .claude/skills/game-visuals/SKILL.md
- **gate-check** — "Ready to advance between development stages? PASS/CONCERNS/NOT ASSESSED/FAIL with blockers and required artifacts. 'Can we move to production?'"  
  Ruta: .claude/skills/gate-check/SKILL.md
- **gestures** — Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing anything the user drags, swipes, flings, holds, or dismisses with a gesture — drawers, sheets, swipe-to-dismiss toasts and cards, drag-to-reorder, pull-to-refresh, hold-to-confirm — or when a gesture feels laggy, disconnected from the finger, jumps on release, or can't be caught mid-animation. Triggers on — gesture, drag, swipe, fling, sheet, snap points, Base UI Drawer, Vaul, Motion drag props, rubber-band, pull to refresh, hold to delete, touch-action, "doesn't follow my finger", "jumps when I let go", "can't grab it mid-animation".  
  Ruta: .claude/skills/gestures/SKILL.md
- **godot-2d-movement** — >  
  Ruta: .claude/skills/godot-2d-movement/SKILL.md
- **godot-3d-essentials** — >  
  Ruta: .claude/skills/godot-3d-essentials/SKILL.md
- **godot-animation** — >  
  Ruta: .claude/skills/godot-animation/SKILL.md
- **godot-audio** — >  
  Ruta: .claude/skills/godot-audio/SKILL.md
- **godot-csharp** — >  
  Ruta: .claude/skills/godot-csharp/SKILL.md
- **godot-export** — >  
  Ruta: .claude/skills/godot-export/SKILL.md
- **godot-gdscript-headless-testing** — >  
  Ruta: .claude/skills/godot-gdscript-headless-testing/SKILL.md
- **godot-gdscript** — >  
  Ruta: .claude/skills/godot-gdscript/SKILL.md
- **godot-multiplayer** — >  
  Ruta: .claude/skills/godot-multiplayer/SKILL.md
- **godot-nodes-scenes** — >  
  Ruta: .claude/skills/godot-nodes-scenes/SKILL.md
- **godot-physics** — >  
  Ruta: .claude/skills/godot-physics/SKILL.md
- **godot-resources** — >  
  Ruta: .claude/skills/godot-resources/SKILL.md
- **godot-shaders** — >  
  Ruta: .claude/skills/godot-shaders/SKILL.md
- **godot-signals-groups** — >  
  Ruta: .claude/skills/godot-signals-groups/SKILL.md
- **godot-tilemap** — >  
  Ruta: .claude/skills/godot-tilemap/SKILL.md
- **godot-ui-control** — >  
  Ruta: .claude/skills/godot-ui-control/SKILL.md
- **help** — "Old name of /next-step. Prints one line, then runs /next-step."  
  Ruta: .claude/skills/help/SKILL.md
- **hotfix** — "Emergency fix bypassing normal sprint process — hotfix branch, approvals tracked, backport verified, full audit trail."  
  Ruta: .claude/skills/hotfix/SKILL.md
- **impeccable** — "Use when the user wants to design, redesign, shape, critique, audit, polish, simplify, harden, animate, or otherwise improve a frontend interface: websites, landing pages, dashboards, product UI, components, forms, settings, onboarding, empty states, and native iOS or Android screens. Handles UX review, hierarchy, layout, typography, color, motion, UX copy, accessibility, responsive behavior, edge cases, and capturing or documenting design systems (DESIGN.md, tokens). Also for making bland UI bolder, loud UI quieter, or ambitious visual effects. Not for backend-only or non-UI tasks."  
  Ruta: .claude/skills/impeccable/SKILL.md
- **improve-animations** — Review, audit, and fix motion that already exists, in a diff, a component, or a whole app. Use when asked to review or improve animations, when one is janky, choppy, or drops frames, when asked why it's slow or whether `will-change` helps, when motion jumps, restarts, or ignores clicks if interrupted, when there's too much animation, or to find what should animate and doesn't. For building one new animation use emil-design-eng.  
  Ruta: .claude/skills/improve-animations/SKILL.md
- **input-systems** — >  
  Ruta: .claude/skills/input-systems/SKILL.md
- **itch-publish** — >  
  Ruta: .claude/skills/itch-publish/SKILL.md
- **launch-checklist** — "Launch readiness across every department: code, content, store, marketing, community, infrastructure, legal, go/no-go sign-offs."  
  Ruta: .claude/skills/launch-checklist/SKILL.md
- **learn-taste** — Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check.  
  Ruta: .claude/skills/learn-taste/SKILL.md
- **level-design** — >  
  Ruta: .claude/skills/level-design/SKILL.md
- **localize** — "Localization pipeline — find hardcoded strings, extract string tables, cultural review, VO, RTL, enforce string freeze."  
  Ruta: .claude/skills/localize/SKILL.md
- **love2d-core** — >  
  Ruta: .claude/skills/love2d-core/SKILL.md
- **map-systems** — "Decompose a concept into individual systems, map dependencies, prioritize design order, create the systems index."  
  Ruta: .claude/skills/map-systems/SKILL.md
- **milestone-review** — "Milestone progress review — completeness, quality metrics, risk, go/no-go recommendation. At checkpoints or before a deadline."  
  Ruta: .claude/skills/milestone-review/SKILL.md
- **mobile-native** — Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed. Covers sticky hover states, tap highlight flashes, the 100vh bug, inputs that zoom the page, laggy taps, pull-to-refresh hijacking scroll, content under the notch, long-press selecting button text, carousels that scroll the wrong way, mismatched status bars, and the rule that you test on real hardware. Use when a web app is being built for or reviewed on mobile, when something "works in Chrome but feels wrong on my phone", when building a PWA, a bottom sheet, a carousel, a full-screen layout, or any touch interaction. For motion itself use emil-design-eng; for React Native use animate-expo.  
  Ruta: .claude/skills/mobile-native/SKILL.md
- **next-step** — "Names the one next step: make a game, change it after play, grow it, or the next studio-mode step. Use when asked what to do next, or stuck."  
  Ruta: .claude/skills/next-step/SKILL.md
- **onboard** — "Onboarding doc for a new contributor or agent — project state, conventions, priorities relevant to the specified role."  
  Ruta: .claude/skills/onboard/SKILL.md
- **patch-notes** — "Player-facing patch notes from git history and changelogs. Translates developer language into player communication."  
  Ruta: .claude/skills/patch-notes/SKILL.md
- **perf-profile** — "Performance profiling — find bottlenecks, measure against budgets, produce ranked optimization recommendations."  
  Ruta: .claude/skills/perf-profile/SKILL.md
- **performance-optimization** — >  
  Ruta: .claude/skills/performance-optimization/SKILL.md
- **phaser-arcade-physics** — >  
  Ruta: .claude/skills/phaser-arcade-physics/SKILL.md
- **phaser-core** — >  
  Ruta: .claude/skills/phaser-core/SKILL.md
- **physics-tuning** — >  
  Ruta: .claude/skills/physics-tuning/SKILL.md
- **pick-ui-library** — Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling.  
  Ruta: .claude/skills/pick-ui-library/SKILL.md
- **pixijs-rendering** — >  
  Ruta: .claude/skills/pixijs-rendering/SKILL.md
- **platformer** — >  
  Ruta: .claude/skills/platformer/SKILL.md
- **playtest-report** — "Structured playtest report template, or turn existing playtest notes into structured feedback."  
  Ruta: .claude/skills/playtest-report/SKILL.md
- **ponytail-audit** — >  
  Ruta: .claude/skills/ponytail-audit/SKILL.md
- **ponytail-debt** — >  
  Ruta: .claude/skills/ponytail-debt/SKILL.md
- **ponytail-gain** — >  
  Ruta: .claude/skills/ponytail-gain/SKILL.md
- **ponytail-help** — >  
  Ruta: .claude/skills/ponytail-help/SKILL.md
- **ponytail-review** — >  
  Ruta: .claude/skills/ponytail-review/SKILL.md
- **ponytail-task-to-pr** — >  
  Ruta: .claude/skills/ponytail-task-to-pr/SKILL.md
- **ponytail** — >  
  Ruta: .claude/skills/ponytail/SKILL.md
- **procedural-gen** — >  
  Ruta: .claude/skills/procedural-gen/SKILL.md
- **project-settings** — "Shows or changes a project setting and where its value comes from. Use to check or set one."  
  Ruta: .claude/skills/project-settings/SKILL.md
- **project-stage-detect** — "Analyze project state, detect stage, identify gaps, recommend next steps. 'Where are we in development?'"  
  Ruta: .claude/skills/project-stage-detect/SKILL.md
- **propagate-design-change** — "Finds architecture decisions (ADRs) made stale by a changed GDD and walks through resolving each. Use when the user changed a number or rule in a GDD and asks which ADRs or architecture decisions are now out of date."  
  Ruta: .claude/skills/propagate-design-change/SKILL.md
- **prototype-fast** — >  
  Ruta: .claude/skills/prototype-fast/SKILL.md
- **prototype** — Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one that feels right.  
  Ruta: .claude/skills/prototype/SKILL.md
- **puzzle** — >  
  Ruta: .claude/skills/puzzle/SKILL.md
- **pygame-core** — >  
  Ruta: .claude/skills/pygame-core/SKILL.md
- **qa-plan** — "QA test plan for a sprint — classifies stories by Logic/Integration/Visual/UI, covers automated tests, manual cases, smoke scope."  
  Ruta: .claude/skills/qa-plan/SKILL.md
- **quick-design** — "Lightweight spec for small changes — tuning adjustments, minor mechanics. Embeds directly into stories; skips full GDD."  
  Ruta: .claude/skills/quick-design/SKILL.md
- **regression-suite** — "Map test coverage to GDD critical paths, find fixed bugs lacking regression tests, flag drift from new features."  
  Ruta: .claude/skills/regression-suite/SKILL.md
- **release-checklist** — "Pre-release checklist — build verification, certification requirements, store metadata, launch readiness."  
  Ruta: .claude/skills/release-checklist/SKILL.md
- **retrospective** — "Sprint or milestone retrospective from completed work, velocity, blockers. Actionable insights for the next iteration."  
  Ruta: .claude/skills/retrospective/SKILL.md
- **reverse-document** — "Writes missing design or architecture docs, or a game's brief, from code. Use when code or prototypes have no docs."  
  Ruta: .claude/skills/reverse-document/SKILL.md
- **review-all-gdds** — "Holistic cross-GDD review — contradictions between systems, dominant strategies, economic imbalance, cognitive overload, pillar drift."  
  Ruta: .claude/skills/review-all-gdds/SKILL.md
- **roblox-characters** — >  
  Ruta: .claude/skills/roblox-characters/SKILL.md
- **roblox-datastores** — >  
  Ruta: .claude/skills/roblox-datastores/SKILL.md
- **roblox-luau** — >  
  Ruta: .claude/skills/roblox-luau/SKILL.md
- **roblox-networking** — >  
  Ruta: .claude/skills/roblox-networking/SKILL.md
- **roblox-physics** — >  
  Ruta: .claude/skills/roblox-physics/SKILL.md
- **roblox-simulator-economy** — >  
  Ruta: .claude/skills/roblox-simulator-economy/SKILL.md
- **roblox-studio-workflow** — >  
  Ruta: .claude/skills/roblox-studio-workflow/SKILL.md
- **roblox-ui** — >  
  Ruta: .claude/skills/roblox-ui/SKILL.md
- **roguelike** — >  
  Ruta: .claude/skills/roguelike/SKILL.md
- **router** — >  
  Ruta: .claude/skills/router/SKILL.md
- **rpg** — >  
  Ruta: .claude/skills/rpg/SKILL.md
- **save-systems** — >  
  Ruta: .claude/skills/save-systems/SKILL.md
- **scope-check** — "Scope creep check — current scope versus the original plan. Flags additions, quantifies bloat, recommends cuts. 'Any scope creep?' Finishing a game from its brief is /cut's."  
  Ruta: .claude/skills/scope-check/SKILL.md
- **security-audit** — "Security audit — save tampering, cheat vectors, network exploits, data exposure, input validation. Before public or multiplayer release."  
  Ruta: .claude/skills/security-audit/SKILL.md
- **settings** — "Old name of /project-settings. Prints one line, then runs /project-settings."  
  Ruta: .claude/skills/settings/SKILL.md
- **setup-engine** — "Sets up and pins the engine version: web for a new project unless Godot, Unity or Unreal is named. Use to choose or upgrade it."  
  Ruta: .claude/skills/setup-engine/SKILL.md
- **shader-programming** — >  
  Ruta: .claude/skills/shader-programming/SKILL.md
- **skill-improve** — "Improve a skill via a test-fix-retest loop — static checks, targeted fixes, keep or revert on score change."  
  Ruta: .claude/skills/skill-improve/SKILL.md
- **skill-test** — "Validate skill files for structural compliance and behavioral correctness. Four modes: static linter, spec, category rubric, audit."  
  Ruta: .claude/skills/skill-test/SKILL.md
- **smoke-check** — "Critical-path smoke gate before QA hand-off — runs the automated suite. A failed check means the build is not QA-ready."  
  Ruta: .claude/skills/smoke-check/SKILL.md
- **soak-test** — "Soak test protocol for extended play — what to observe and log for slow leaks, fatigue, late-appearing edge cases."  
  Ruta: .claude/skills/soak-test/SKILL.md
- **sprint-plan** — "New or updated sprint plan from the current milestone, completed work, and available capacity."  
  Ruta: .claude/skills/sprint-plan/SKILL.md
- **sprint-status** — "Fast, concise sprint snapshot — burndown and emerging risks for situational awareness. 'How is the sprint going?'"  
  Ruta: .claude/skills/sprint-status/SKILL.md
- **start** — "Guides a first-time user through onboarding and picks the right workflow. Use when the user is new, just cloned or installed the studio, has no idea or engine yet, asks where to begin, or wants to bring in an existing game. A request for a game itself ('make me a game where...') is /prototype's."  
  Ruta: .claude/skills/start/SKILL.md
- **steam-publish** — >  
  Ruta: .claude/skills/steam-publish/SKILL.md
- **story-done** — "Closes a finished story: verifies each acceptance criterion, checks for design or ADR deviations and updates its status. Use when the user says a story is done, finished or ready to close."  
  Ruta: .claude/skills/story-done/SKILL.md
- **story-readiness** — "Checks whether a story is ready to implement: clear acceptance criteria, no open questions, valid ADR and dependencies. Use when the user asks if a story, or the sprint's stories, are ready to start or build."  
  Ruta: .claude/skills/story-readiness/SKILL.md
- **survival-crafting** — >  
  Ruta: .claude/skills/survival-crafting/SKILL.md
- **taste-copywriting** — >-  
  Ruta: .claude/skills/taste-copywriting/SKILL.md
- **team-audio** — "Orchestrate the audio team — audio-director, sound-designer, technical-artist, gameplay-programmer — direction through implementation."  
  Ruta: .claude/skills/team-audio/SKILL.md
- **team-combat** — "Orchestrate the combat team — game-designer, gameplay-programmer, ai-programmer, technical-artist, sound-designer, qa-tester — design through implement and validate."  
  Ruta: .claude/skills/team-combat/SKILL.md
- **team-level** — "Orchestrate the level team — level-designer, narrative-director, world-builder, art-director, systems-designer, qa-tester — for complete area creation."  
  Ruta: .claude/skills/team-level/SKILL.md
- **team-live-ops** — "Orchestrate the live-ops team — live-ops-designer, economy-designer, analytics-engineer, community-manager, writer — for a season or live event."  
  Ruta: .claude/skills/team-live-ops/SKILL.md
- **team-narrative** — "Orchestrate the narrative team — narrative-director, writer, world-builder, level-designer — for story, world lore, narrative-driven levels."  
  Ruta: .claude/skills/team-narrative/SKILL.md
- **team-polish** — "Orchestrate the polish team — performance-analyst, technical-artist, sound-designer, qa-tester — to optimize and harden a feature or area."  
  Ruta: .claude/skills/team-polish/SKILL.md
- **team-qa** — "Orchestrate the QA team through a full testing cycle — qa-lead strategy and test plan, qa-tester case writing, execution, sign-off."  
  Ruta: .claude/skills/team-qa/SKILL.md
- **team-release** — "Orchestrate the release team — release-manager, qa-lead, devops-engineer, producer — to execute a release from candidate to deployment."  
  Ruta: .claude/skills/team-release/SKILL.md
- **team-ui** — "Orchestrate the UI team through the UX pipeline — authoring, visual design, implementation, review, polish. Uses /ux-design, /ux-review, studio templates."  
  Ruta: .claude/skills/team-ui/SKILL.md
- **tech-debt** — "Track, categorize and prioritize technical debt across the codebase — scans for debt indicators, maintains a register."  
  Ruta: .claude/skills/tech-debt/SKILL.md
- **test-evidence-review** — "Quality review of test files and evidence — goes beyond existence, evaluates assertion coverage. ADEQUATE/INCOMPLETE/MISSING/NOT ASSESSED per story."  
  Ruta: .claude/skills/test-evidence-review/SKILL.md
- **test-flakiness** — "Find flaky tests from CI logs — aggregates pass rates, spots intermittent failures, recommends quarantine. After multiple runs."  
  Ruta: .claude/skills/test-flakiness/SKILL.md
- **test-helpers** — "Generate engine-specific test helper libraries — assertion utilities, factory functions, mocks in the engine's test folder. Reduces boilerplate."  
  Ruta: .claude/skills/test-helpers/SKILL.md
- **test-setup** — "Sets up the test framework and CI: tests/ directory, engine runner, GitHub Actions workflow. Use once, before the first sprint."  
  Ruta: .claude/skills/test-setup/SKILL.md
- **threejs-gltf-loading** — >  
  Ruta: .claude/skills/threejs-gltf-loading/SKILL.md
- **threejs-materials-lighting** — >  
  Ruta: .claude/skills/threejs-materials-lighting/SKILL.md
- **threejs-scene-setup** — >  
  Ruta: .claude/skills/threejs-scene-setup/SKILL.md
- **tower-defense** — >  
  Ruta: .claude/skills/tower-defense/SKILL.md
- **ui-research** — Research a UI question before building — open the products, open-source components, and docs that solve it best, measure what they do (states, keyboard, motion, copy), and turn it into one recommendation with exact values for this project. Can deliver the result as a handoff prompt for another agent. Use when the user asks to research a component, pattern, flow, or interaction, asks "how do the best apps do this?", wants references, prior art, or inspiration before designing, or asks for UI research to hand off. Not for research unrelated to interfaces. For building several versions to compare use prototype; for naming an effect use animation-vocabulary.  
  Ruta: .claude/skills/ui-research/SKILL.md
- **unity-animation** — >  
  Ruta: .claude/skills/unity-animation/SKILL.md
- **unity-build-pipeline** — >  
  Ruta: .claude/skills/unity-build-pipeline/SKILL.md
- **unity-build-size** — >  
  Ruta: .claude/skills/unity-build-size/SKILL.md
- **unity-csharp-scripting** — >  
  Ruta: .claude/skills/unity-csharp-scripting/SKILL.md
- **unity-input-system** — >  
  Ruta: .claude/skills/unity-input-system/SKILL.md
- **unity-navmesh** — >  
  Ruta: .claude/skills/unity-navmesh/SKILL.md
- **unity-physics** — >  
  Ruta: .claude/skills/unity-physics/SKILL.md
- **unity-scriptableobjects** — >  
  Ruta: .claude/skills/unity-scriptableobjects/SKILL.md
- **unity-tilemap-2d** — >  
  Ruta: .claude/skills/unity-tilemap-2d/SKILL.md
- **unreal-behavior-trees** — >  
  Ruta: .claude/skills/unreal-behavior-trees/SKILL.md
- **unreal-blueprints** — >  
  Ruta: .claude/skills/unreal-blueprints/SKILL.md
- **unreal-cpp-gameplay** — >  
  Ruta: .claude/skills/unreal-cpp-gameplay/SKILL.md
- **unreal-enhanced-input** — >  
  Ruta: .claude/skills/unreal-enhanced-input/SKILL.md
- **unreal-niagara** — >  
  Ruta: .claude/skills/unreal-niagara/SKILL.md
- **unreal-packaging** — >  
  Ruta: .claude/skills/unreal-packaging/SKILL.md
- **userinterface-wiki** — UI/UX best practices for web interfaces. Use when reviewing animations, CSS, audio, typography, UX patterns, prefetching, or icon implementations. Covers 11 categories from animation principles to typography. Outputs file:line findings.  
  Ruta: .claude/skills/userinterface-wiki/SKILL.md
- **ux-design** — "Section-by-section UX spec authoring for a screen, flow or HUD. Reads the player journey to provide context; also project-wide accessibility."  
  Ruta: .claude/skills/ux-design/SKILL.md
- **ux-review** — "Validate a UX spec, HUD design or pattern library — accessibility, GDD alignment, readiness. APPROVED / NOT ASSESSED / NEEDS REVISION / MAJOR REVISION NEEDED."  
  Ruta: .claude/skills/ux-review/SKILL.md
- **vertical-slice** — "Pre-production validation — end-to-end build to confirm the full loop is achievable before committing to Production. After GDDs, architecture, UX specs."  
  Ruta: .claude/skills/vertical-slice/SKILL.md
- **visual-novel** — >  
  Ruta: .claude/skills/visual-novel/SKILL.md
- **web-design-guidelines** — Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".  
  Ruta: .claude/skills/web-design-guidelines/SKILL.md
- **web-game-playtest** — >  
  Ruta: .claude/skills/web-game-playtest/SKILL.md
- **write-changelog** — "Writes a changelog from git commits and sprint data. Use for an internal or player-facing one."  
  Ruta: .claude/skills/write-changelog/SKILL.md
- **write-swift** — How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, task groups), protocols and generics (some vs any), API design, performance and ARC, Swift Testing, macros, and the modern language features agents don't know about yet. Use when writing, reviewing, or migrating Swift, or when a concurrency error, a hang, a data race, a retain cycle, or a performance problem needs fixing.  
  Ruta: .claude/skills/write-swift/SKILL.md

**Total de archivos SKILL.md detectados:** 426

**Skills externas identificadas para revisión, no instaladas localmente:** game-ui-ux, save-systems, input-systems. Consultar docs/CATALOGO.md.
