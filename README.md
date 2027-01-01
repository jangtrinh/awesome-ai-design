# Awesome AI Design [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, MCP servers and agent skills that let AI take part in interface, 3D and motion design.

184 entries, organised by the job you are doing. Each entry carries its price model, licence, where it runs, whether it is an MCP server, and the date its link was last checked. The same data is in [`data/tools.json`](data/tools.json) for scripts and agents, with a summary in [`llms.txt`](llms.txt).

## Contents

- [Start here](#start-here)
- [Generate UI from a prompt](#generate-ui-from-a-prompt)
- [Design with an agent on the canvas](#design-with-an-agent-on-the-canvas)
- [Connect agents to design files](#connect-agents-to-design-files)
- [Teach agents taste](#teach-agents-taste)
- [Keep output on your design system](#keep-output-on-your-design-system)
- [Turn designs into code](#turn-designs-into-code)
- [Make 3D with agents](#make-3d-with-agents)
- [Make vectors and motion](#make-vectors-and-motion)
- [Check what agents built](#check-what-agents-built)
- [Compare: agent access to design files](#compare-agent-access-to-design-files)
- [Stack recipes](#stack-recipes)
- [Related lists](#related-lists)

## Start here

Three picks per reader, all listed below. Maintainer-made tools are never in this section.

| Reader                                        | Start with                                                        |
| --------------------------------------------- | ----------------------------------------------------------------- |
| Product designer trying AI agents             | Google Stitch, Penpot MCP server, UI UX Pro Max                   |
| Design engineer wiring agents to design files | Figma MCP server (official), shadcn/ui MCP server, Playwright MCP |
| Indie maker working in 3D or motion           | MCP for Blender, TRELLIS.2, Remotion Agent Skills                 |

Tags read `price · licence · where it runs · MCP · stars · last checked`.

## Generate UI from a prompt

Prompt, sketch or screenshot in; screens, prototypes or running apps out.

- [v0](https://v0.app) - Vercel's chat-to-app builder that generates React, Tailwind and shadcn/ui interfaces. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Google Stitch](https://stitch.withgoogle.com) - Google Labs experiment that turns prompts or sketches into UI designs and front-end code. `Price unverified · proprietary · cloud · checked 2026-11-10`.
- [Uizard](https://uizard.io) - Generates multi-screen app and web mockups from text, screenshots or hand-drawn sketches. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Magic Patterns](https://www.magicpatterns.com) - Prompt-to-prototype tool that can build on your own design system components. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [UX Pilot](https://uxpilot.ai) - Generates wireframes and hi-fi screens and exports them to design files and code. `Price unverified · proprietary · cloud · checked 2026-11-10`.
- [Relume](https://www.relume.io) - Generates sitemaps and wireframes for marketing sites, then exports to Webflow or design files. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Subframe](https://www.subframe.com) - Visual editor with AI generation that outputs React and Tailwind code. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Bolt.new](https://bolt.new) - StackBlitz's in-browser AI app builder that generates, runs and deploys full-stack web apps from a prompt. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Stitch Skills](https://github.com/google-labs-code/stitch-skills) - Google Labs agent skills and plugins that let coding agents design and build UI screens through the Stitch MCP server. `Free · open source (Apache-2.0) · local · MCP · 11.1k stars · checked 2026-11-21`.
- [A2UI](https://a2ui.org) - Open-source generative UI protocol and renderers that let agents compose interfaces shown with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose. `Free · open source (Apache-2.0) · local · 17.8k stars · checked 2026-11-22`.
- [Linen](https://linen.ai) - UI generator that learns a product's colours, fonts, spacing and components from uploaded screenshots and returns nine design options per prompt. `Paid · proprietary · cloud · checked 2026-11-25`.
- [Miles](https://bymiles.ai) - WordPress design agent, acquired by Automattic, that turns a brief, brand assets or an existing site into an editable WordPress block theme. `Freemium · proprietary · cloud · checked 2026-12-10`.
- [Feima Design](https://github.com/feimacode/open-design-agent-kit) - Plugin and MCP server that brings Open Design's skills, templates and brand design systems into coding agents, which then build decks, landing pages and prototypes as repo files. `Free · open source (MIT) · local · MCP · 1.2k stars · checked 2026-12-11`.

## Design with an agent on the canvas

Design editors where a person and an agent work on the same file.

- [DESIGN:OS Studio](https://github.com/jangtrinh/design-os-studio) - GPU-accelerated desktop interface design tool built in Rust, with a built-in MCP server so coding agents can read and edit the canvas. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · MCP · 87 stars · checked 2026-11-10`.
- [Penpot](https://github.com/penpot/penpot) - Open-source design and prototyping platform that also ships an official MCP server. `Free · open source (MPL-2.0) · cloud or self-hosted · 62.2k stars · checked 2026-11-10`.
- [Onlook](https://github.com/onlook-dev/onlook) - Visual editor for React and Tailwind apps where you design in the browser and an AI agent writes the code. `Free · open source (Apache-2.0) · cloud or local · 27.2k stars · checked 2026-11-10`.
- [Framer](https://www.framer.com) - Website builder with AI page generation, AI translation and on-canvas AI tools. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Fountible](https://fountible.com) - Desktop design canvas with a built-in agent that designs and edits screens, motion and slides from prompts, with React and Tailwind or video export. `Freemium · proprietary · cloud or local · checked 2026-11-23`.
- [ProtoFlow AI](https://alex.xclubai.com) - Local-first desktop prototyping canvas, formerly Alex, with shared database tables and a two-way MCP server that lets coding agents edit pages and screenshot them to check layout. `Free · open source (Apache-2.0) · local · MCP · 8 stars · checked 2026-11-24`.
- [Dessn](https://www.dessn.com) - Design canvas that syncs pages from your production repo; Claude Code, Codex, Cursor and Copilot open and edit its prototypes through a remote MCP server. `Freemium · proprietary · cloud · MCP · checked 2026-11-25`.
- [Doop](https://doop.design) - Multiplayer design canvas of HTML frames that people edit in the browser and agents edit live through its built-in MCP server; also has its own Doop Agent and clickable prototypes. `Freemium · open source (AGPL-3.0) · cloud or self-hosted · MCP · 2.3k stars · checked 2026-11-26`.
- [Canvix](https://canvix.app) - Open-source drag-and-drop graphic design editor with templates and real-time collaboration; its MCP server lets Claude Desktop, Cursor or ChatGPT create and edit designs that update live in the editor. `Free · open source (MIT) · cloud or self-hosted · MCP · 408 stars · checked 2026-11-27`.
- [craft](https://github.com/diego3g/craft) - Agent skills that write a design brief, list every state of a screen, design it from your design system in Paper, pen.dev, Penpot, Figma (through their MCP servers) or plain HTML, and critique the result. `Free · open source (MIT) · local · 523 stars · checked 2026-11-29`.
- [Hexby](https://hexby.ai) - Desktop workspace from Locofy that renders an existing frontend codebase as a canvas of pages and components, where you refine the UI with your own coding agent and hand changes back as pull requests. `Free · proprietary · local · checked 2026-12-02`.
- [ScreenBench](https://screenbench.dev) - Local multi-screen canvas where coding agents write app screens from bundled design systems, with click-to-annotate feedback read back over MCP. `Freemium · licence varies · local · 179 stars · checked 2026-12-03`.
- [Open Artifacts](https://open-artifacts.ai) - Agent-agnostic artifacts saved locally as plain files, including an infinite canvas of HTML artboards, design systems, slides and whiteboards that the agent writes and you edit, comment on and export. `Free · open source (Apache-2.0) · local · 1.1k stars · checked 2026-12-07`.
- [OpenPencil](https://openpencil.dev) - Open-source design editor for desktop and web that opens and saves .fig and Sketch files, ships an MCP server, and lets Claude Code or Codex edit layers on the canvas from its chat panel. `Free · open source (MIT) · local · MCP · 10.5k stars · checked 2026-12-08`.
- [OpenPencil (ZSeven)](https://op.zseven.tech) - Open-source vector design tool where a team of agents builds the sections of a page on a shared canvas in parallel, with design-as-code files and a built-in MCP server for Claude Code and Codex. `Free · open source (MIT) · local · MCP · 7.5k stars · checked 2026-12-08`.
- [Quant-UX](https://www.quant-ux.com) - Open-source prototyping and user-testing tool whose AI agent adds screens to the canvas from a text description using the project's design tokens, with an MCP server for AI tools. `Free · open source (GPL-3.0) · cloud or self-hosted · MCP · 2.8k stars · checked 2026-12-10`.
- [OJO](https://ojo.art) - Design agent team workspace that turns ideas or PRDs into wireframes, editable UI and interactive prototypes on a canvas, led by a design-director agent that learns the user's design language. `Freemium · proprietary · cloud · checked 2026-12-11`.
- [Ivy by FLORA](https://flora.ai/ivy) - FLORA's Mac desktop assistant that works inside Figma, Photoshop, Blender and After Effects from plain-language requests, with each change on its own layer; FLORA MCP connects other agents to its canvases. `Freemium · proprietary · local · MCP · checked 2026-12-14`.
- [Elyx](https://elyx.design) - Desktop design canvas for macOS, Windows and Linux where designs are plain-text .elyx files kept with the code; built-in agents and Claude Code or Codex edit them through the elyx CLI and agent skills. `Freemium · licence varies · local · 37 stars · checked 2026-12-21`.
- [Lukis](https://lukis.io) - Open-source browser design editor (Rust and WebAssembly) for posters, icon packs and bilingual campaigns, with versioning, design checks and MCP connections that let Claude Code or Codex propose edits you approve. `Free · open source (AGPL-3.0-only) · local · MCP · 33 stars · checked 2026-12-21`.
- [Playyy](https://playyy.ai/) - Cloud AI design canvas that generates editable layered graphics, slide decks and websites from prompts, brand URLs or office documents. `Freemium · proprietary · cloud · checked 2026-12-24`.
- [canvas4agents](https://canvas4agents.dev/) - Local MCP server and Studio where an agent creates pages and components as artboards that you edit, sketch on and comment in alongside it. `Free · open source (MIT) · local · MCP · 1 stars · checked 2026-12-28`.
- [Arego](https://arego.design/) - Rust design canvas that renders HTML and CSS on the GPU, with a local MCP server and export to HTML, React, PNG and PDF. `Freemium · proprietary · local (optional cloud sync) · MCP · checked 2026-12-28`.
- [Open Design](https://github.com/nexu-io/open-design) - Local-first workspace where AI agents design websites, prototypes, slides, dashboards and motion videos, with sharing and feedback for teams. `Freemium · open source (Apache-2.0) · local or hosted · 114.0k stars · checked 2026-12-30`.
- [Sheet](https://github.com/DeepanshuMishraa/sheet) - Local-first desktop design app where people and coding agents edit the same web-based designs on an infinite canvas through MCP and build interactive prototypes. `Free · open source (MIT) · local · MCP · 587 stars · checked 2026-12-31`.
- [Bleed](https://github.com/anomalyco/bleed) - Browser design tool that combines layout, photo editing, live shaders and code on one canvas, where people and agents work on the same file through MCP or a CLI. `Free · open source (MIT) · local · MCP · 444 stars · checked 2026-12-31`.

## Connect agents to design files

MCP servers and bridges that let Claude Code, Codex, Cursor and other agents read and write design files.

- [Figma MCP server (official)](https://github.com/figma/mcp-server-guide) - Figma's official MCP server guide: gives coding agents design context, variables and code connect data. `Freemium · proprietary · remote or desktop · MCP · 2.2k stars · checked 2026-11-10`.
- [Framelink MCP for Figma](https://github.com/GLips/Figma-Context-MCP) - Community MCP server that gives coding agents simplified layout and style data from Figma files. `Free · open source (MIT) · local · MCP · 16.2k stars · checked 2026-11-10`.
- [Cursor Talk to Figma MCP](https://github.com/grab/cursor-talk-to-figma-mcp) - Plugin plus MCP server that lets Cursor and other agents read and modify Figma designs. `Free · open source (MIT) · local · MCP · 7.1k stars · checked 2026-11-10`.
- [DESIGN:OS Bridge](https://github.com/jangtrinh/design-os-figma-plugin) - Plugin plus CLI that works with Figma: Claude Code, Codex or any shell agent can read and edit the open file over a local WebSocket, one undo step per change. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · 25 stars · checked 2026-11-10`.
- [Penpot MCP server](https://help.penpot.app/mcp/) - Official MCP server for Penpot so agents can inspect and change Penpot designs. `Free · open source (proprietary (SaaS)) · remote or local · MCP · checked 2026-11-10`.
- [Magic MCP (21st.dev)](https://github.com/21st-dev/magic-mcp) - MCP server that generates UI components from natural-language prompts inside your IDE. `Freemium · proprietary · local (API key) · MCP · 6.4k stars · checked 2026-11-10`.
- [shadcn/ui MCP server](https://ui.shadcn.com/docs/mcp) - Lets agents browse, search and install components from shadcn/ui-compatible registries. `Free · proprietary · local · MCP · checked 2026-11-10`.
- [Canva MCP server](https://www.canva.dev/docs/connect/canva-mcp-server-setup/) - Official Canva MCP server for creating and editing Canva designs from AI assistants. `Freemium · proprietary · see docs · MCP · checked 2026-11-10`.
- [Crossfade](https://crossfade.company) - Figma plugin plus a local MCP bridge so coding agents read the current selection and build real layers in the open file, with no API call limits. `Paid · proprietary · local · MCP · checked 2026-11-24`.
- [Figma Console MCP](https://github.com/southleft/figma-console-mcp) - Two-way MCP server for Figma that reads and writes design system tokens, variables and components and runs design-code parity and accessibility checks. `Free · open source (MIT) · local · MCP · 3.7k stars · checked 2026-12-24`.
- [Figwright](https://github.com/awdr74100/figwright) - Two-way Figma MCP server paired with a Figma plugin over a local WebSocket relay so coding agents can read designs and push layouts without a Dev Mode seat. `Free · open source (MIT) · local · MCP · 1.8k stars · checked 2026-12-24`.
- [Figma MCP Bridge](https://github.com/gethopp/figma-mcp-bridge) - Figma desktop plugin and local MCP server that streams live multi-file document data to AI coding tools without hitting REST API rate limits. `Free · open source (MIT) · local · MCP · 1.1k stars · checked 2026-12-25`.
- [figlens](https://github.com/runkids/figlens) - Offline MCP server and CLI that lets coding agents read saved Figma .fig files, export assets and compare screenshots with the design. `Free · open source (MIT) · local · MCP · 48 stars · checked 2027-01-01`.

## Teach agents taste

Skills, specs and guidelines that change what an agent designs, not only how fast.

- [Anthropic Skills (frontend-design)](https://github.com/anthropics/skills) - Official Agent Skills repo; the frontend-design skill steers agents away from generic-looking UI. `Free · licence varies · local · 191.2k stars · checked 2026-11-10`.
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Agent skill with searchable styles, palettes, font pairings and UX rules for building UI. `Free · open source (MIT) · local · 147.4k stars · checked 2026-11-10`.
- [DESIGN.md](https://github.com/google-labs-code/design.md) - Format for describing a visual identity to coding agents in a single markdown file. `Free · open source (Apache-2.0) · n/a · 28.8k stars · checked 2026-11-10`.
- [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) - Collection of DESIGN.md files that capture popular brand design systems for agents. `Free · open source (MIT) · n/a · 126.4k stars · checked 2026-11-10`.
- [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) - Vercel's interface quality rules, packaged so agents can review UI against them. `Free · open source (MIT) · n/a · 1.1k stars · checked 2026-11-10`.
- [design:os CLI](https://github.com/jangtrinh/design-os) - Design CLI and skills for Claude Code, Codex and Antigravity: describe a UI in plain words and get web, SwiftUI or design-file output checked by deterministic taste gates. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · 37 stars · checked 2026-11-10`.
- [Skiss](https://skiss.co) - Saves full captures of reference websites with their fonts, colours and CSS, generates a Design.md from the real styles, and exposes the library to agents over MCP. `Freemium · proprietary · cloud · checked 2026-11-23`.
- [Hallmark](https://github.com/Nutlope/hallmark) - Design skill by Together AI that picks themes from a catalog of fifty, builds the page around its main action and checks the result in a real browser; also redesigns or audits an existing page. `Free · open source (MIT) · local · 61.2k stars · checked 2026-11-26`.
- [posts.design MCP](https://posts.design/mcp) - Hosted MCP server and 11 skills that give an agent credited references from a gallery of real brand social posts, OG images and launch videos, plus direction breakdowns and shot-by-shot video remakes. `Freemium · licence varies · hosted · MCP · 73 stars · checked 2026-11-28`.
- [Material Design 3 UI/UX Skill](https://github.com/skydashnet/material-design-3-ui-skill) - Agent skill that guides agents to design, review and implement interfaces with Material Design 3 color roles, tokens, adaptive layouts and accessibility rules. `Free · open source (MIT) · local · 450 stars · checked 2026-11-29`.
- [unslop](https://github.com/heydamir/unslop) - Agent skill that audits AI-looking UI for generic patterns such as purple gradients, glows and uneven spacing, proposes a direction from the product, then fixes the screen pass by pass. `Free · open source (CC-BY-4.0) · local · 24.4k stars · checked 2026-12-01`.
- [Uizze](https://github.com/uizze/uizze) - Agent skills for web and iOS UI design, anti-slop review and screenshot-to-UI rebuilds, with an optional MCP that brings in real app screens, flows, fonts and icons. `Freemium · open source (MIT and Apache-2.0) · local · 162 stars · checked 2026-12-02`.
- [unprompted](https://github.com/mocasus/unprompted) - Agent skills with 40 anti-slop UI rules, six design archetypes exported to Tailwind v4 or shadcn themes, and a CLI and MCP audit and auto-fix gate. `Free · open source (MIT) · local · 528 stars · checked 2026-12-03`.
- [unslop-anything](https://github.com/erkamyaman/unslop-anything) - Agent skill with 37 detector rules that reviews mobile apps, web apps and websites for AI-looking UI and broken UX, scores the result and fixes shared components while keeping the brand style. `Free · open source (MIT) · local · 2.7k stars · checked 2026-12-04`.
- [Humane Agentic Design](https://humane.salient.community) - 21 agent skills for a product design method: framing the job, prototyping, design tokens, contrast and typography checks, UX writing, and heuristic review with recorded evidence. `Free · open source (MIT) · local · 44 stars · checked 2026-12-04`.
- [ui taste](https://www.uitaste.dev) - Claude Code skill with a library of captured screens from well-designed products, the tokens measured on each page, a reference search and a review of what the agent renders against signs of generated UI. `Free · open source (MIT) · local · 76 stars · checked 2026-12-07`.
- [design-dna](https://github.com/zanwei/design-dna) - Agent skill that turns reference screenshots, images or URLs into a Design DNA JSON of tokens, qualitative style and visual effects, then builds new UI from that profile and your content. `Free · open source (MIT) · local · 2.2k stars · checked 2026-12-14`.
- [Dashboard Design](https://github.com/abdiraimov-otabek/dashboard-design-skill) - Agent skill for designing, building and screenshot-auditing data dashboards in React with Tailwind v4 and SwiftUI with Swift Charts. `Free · open source (MIT) · local · 1.6k stars · checked 2026-12-22`.
- [MengTo Agent Skills](https://github.com/MengTo/Skills) - Open-source SKILL.md collection for landing pages, interactive UI effects, 3D web scenes and games for Codex, Claude Code and Cursor. `Free · open source (MIT) · local · 13.2k stars · checked 2026-12-23`.
- [Refero Styles](https://styles.refero.design/) - Library of 2,000+ website design systems exported as DESIGN.md files with colors, typography, spacing and components, plus an MCP server and agent skill. `Freemium · proprietary · cloud · MCP · checked 2026-12-24`.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - Agent skill pack for frontend art direction, style guides, reference images and local browser checks for coding agents. `Free · open source (MIT) · local · 133.3k stars · checked 2026-12-25`.
- [Dembrandt Skills](https://www.dembrandt.com/skills) - Agent skills with UX and design-system rules, such as when to use a drawer or which colours fail contrast; the Claude Code plugin also registers the Dembrandt MCP server. `Free · open source (MIT) · local · MCP · 269 stars · checked 2026-12-28`.
- [human-craft-ui](https://github.com/a1271981054/human-craft-ui) - Agent skill for UI design and art direction that starts from 2D composition before defining colours, typography and tokens, and includes a UI audit script. `Free · open source (MIT) · local · 50 stars · checked 2027-01-01`.

## Keep output on your design system

Components, tokens and docs that keep generated UI on-brand.

- [shadcn/ui](https://github.com/shadcn-ui/ui) - Copy-in component system and registry that most AI UI generators target. `Free · open source (MIT) · local · 127.8k stars · checked 2026-11-10`.
- [Style Dictionary](https://github.com/style-dictionary/style-dictionary) - Build system that turns design tokens into platform code, a common target for agent token pipelines. `Free · open source (Apache-2.0) · local · 4.9k stars · checked 2026-11-10`.
- [Tokens Studio](https://github.com/tokens-studio/figma-plugin) - Manage design tokens in a design file and sync them with Git for code and agent use. `Freemium · open source (MIT) · in design app · 1.6k stars · checked 2026-11-10`.
- [Design Tokens Community Group format](https://github.com/design-tokens/community-group) - The W3C community group spec for interoperable design token files. `Free · proprietary · n/a · 2.2k stars · checked 2026-11-10`.
- [Storybook MCP](https://storybook.js.org/docs/ai/mcp/overview) - Exposes your Storybook components and docs to agents so generated UI reuses real components. `Free · open source (proprietary (SaaS)) · local · MCP · checked 2026-11-10`.
- [Astryx](https://astryx.atmeta.com) - Meta's open-source React and StyleX design system, in beta, with a CLI that writes its usage guide to AGENTS.md or CLAUDE.md for coding agents. `Free · open source (MIT) · local · 31.8k stars · checked 2026-11-22`.
- [Replica](https://github.com/github/replica) - GitHub Design's open-source prototyping tool that builds interactive prototypes from your own components and guidance through the GitHub Copilot app, with an optional hub for comments. `Free · open source (MIT) · local or hosted · 354 stars · checked 2026-11-24`.
- [NYS Design System MCP Server](https://github.com/ITS-HCD/nysds/tree/main/packages/mcp-server) - New York State's MCP server that gives coding agents the NYS Design System's components, design tokens and usage guidance, so generated pages use its own web components. `Free · licence varies · local · MCP · 56 stars · checked 2026-11-30`.
- [Outtrue](https://github.com/jakubkrehel/outtrue) - 23 Oxlint rules for React and Tailwind v4 that flag raw values, restyled primitives and off-system imports, with error messages that name the fix so agents can correct them in the same run. `Free · open source (MIT) · local · 158 stars · checked 2026-12-02`.
- [Wideset](https://wideset.co) - Open-source React design system with 53 components, tokens and a matching Figma library, plus Markdown docs, llms.txt and agent skills that tell coding agents which component fits. `Freemium · open source (Apache-2.0) · local · 12 stars · checked 2026-12-04`.
- [OpenDesigner](https://opendesigner.dev) - Plugin for Claude Code, Codex, Cursor and ChatGPT that turns a few answers into a design system with tokens and DESIGN.md, then audits the running app's screens against it. `Free · open source (MIT (code), CC BY 4.0 (docs)) · local · 230 stars · checked 2026-12-07`.
- [designlang](https://www.designlang.app) - Command-line tool that reads a live website's design system into tokens, Tailwind, shadcn and Figma variables, scores generic AI-made design, and serves the result to agents over MCP. `Free · open source (MIT) · local · MCP · 5.3k stars · checked 2026-12-09`.
- [UINice](https://uinice.com) - Directory of UI kits and a paid library of 110 design systems that a coding agent downloads and applies to existing pages from one prompt, with an MCP server for finding kits in the editor. `Freemium · proprietary · cloud · MCP · checked 2026-12-11`.
- [Better Design](https://better-design.com/) - MCP server and agent skill that supplies coding agents with design systems, UI and UX guidance, icons and GitHub pull request design reviews. `Freemium · open source (MIT) · local (API key) · MCP · 639 stars · checked 2026-12-25`.
- [Tone UI](https://tonenote.chendahuang.com/) - Offline-first design system with an agent skill, zero-dependency CLI, modular token slices and indexed DESIGN.md for React and shadcn projects. `Free · open source (MIT) · local · 380 stars · checked 2026-12-25`.
- [Story UI](https://github.com/southleft/story-ui) - Storybook workspace that writes real stories from a text description using your own design system components, with an MCP mode. `Free · open source (MIT) · local · MCP · 249 stars · checked 2026-12-28`.
- [AI Canvas](https://aicanvas.me) - Open-source React design systems and components that coding agents install with one shadcn command or through the @aicanvas/mcp server. `Freemium · licence varies · local · MCP · 88 stars · checked 2026-12-30`.
- [Flavia](https://ui.frontendex.com) - React and Tailwind design system whose remote MCP server lets coding agents read its design rules and find components, blocks and charts to copy into a project. `Freemium · proprietary · cloud or local · MCP · checked 2026-12-31`.

## Turn designs into code

Convert a finished design into production front-end code.

- [screenshot-to-code](https://github.com/abi/screenshot-to-code) - Turns screenshots, mockups and design files into HTML, Tailwind, React or Vue code. `Free · open source (MIT) · local or hosted · 81.1k stars · checked 2026-11-10`.
- [Anima](https://www.animaapp.com) - Converts design files into React, HTML and Vue code with an AI coding layer. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Locofy](https://www.locofy.ai) - Turns designs into front-end code for React, Next.js, React Native and more. `Price unverified · proprietary · cloud · checked 2026-11-10`.
- [Builder.io Visual Copilot](https://www.builder.io/figma-to-code) - Converts design files to code in your framework and maps them to your components. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Tempo](https://www.tempo.new/) - Desktop app with a canvas where each frame is a live React route or component from your codebase; edits on the canvas, or by Claude or Codex, are written back to the source files. `Freemium · proprietary · local · MCP · checked 2026-12-17`.
- [FontAccess MCP](https://www.fontaccess.com/mcp-tools) - Remote MCP server that lets agents search the FontAccess font catalog, compare font pairs and generate typography code for CSS, Tailwind and web embeds. `Freemium · proprietary · cloud · MCP · checked 2026-12-29`.
- [D2C (wizstar-ai)](https://github.com/wizstar-ai/d2c) - Agent skill that turns Figma designs into interactive React or Vue pages using the project's components, then compares the result in a browser and fixes differences. `Free · open source (MIT) · local · 26 stars · checked 2026-12-31`.

## Make 3D with agents

Generate, edit and check 3D assets with models and agents.

- [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) - Connects Blender to MCP clients so an agent can create, inspect and edit 3D scenes. `Free · open source (MIT) · local · MCP · 33.8k stars · checked 2026-11-10`.
- [DESIGN:OS 3D Blender](https://github.com/jangtrinh/design-os-3d-blender) - Agent operating system for Blender 5.2: bpy knowledge base, execution contract and a 3D-print production gate. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · MCP · 113 stars · checked 2026-11-10`.
- [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) - Microsoft's image-to-3D model that generates textured meshes. `Free · open source (MIT) · local (GPU) · 12.8k stars · checked 2026-11-10`.
- [Meshy](https://www.meshy.ai) - Text and image to 3D model generator with texturing and export to common formats. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Tripo](https://www.tripo3d.ai) - AI 3D model generator from text or images, with auto-rigging. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Spline](https://spline.design) - Browser 3D design tool with AI generation of 3D objects and textures. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Hydrilla](https://www.hydrilla.ai) - Text and image to 3D model generator with plugins for Blender, Unity, Unreal and Godot, and MCP and REST access for pipelines. `Freemium · proprietary · cloud · checked 2026-11-24`.
- [Open 3D Skills](https://github.com/Moh4696/open-3d-skills) - Eight agent skills for 3D and animated websites: three.js scenes built from code, scroll-scrubbed films, transparent video, cursor rigs, exploded views and 60 fps recording. `Free · open source (MIT) · local · 503 stars · checked 2026-11-26`.
- [Blender MCP Bridge](https://github.com/seehiong/blender-mcp-bridge) - MCP server and Blender addon with 98 tools for modeling, materials, rendering and 3D-print checks, driven from Claude Desktop, Claude Code, n8n or any MCP client. `Free · open source (MIT) · local · MCP · 99 stars · checked 2026-11-27`.
- [Three.js Skills](https://github.com/CloudAI-X/threejs-skills) - Claude Code skills with current three.js r186 and React Three Fiber APIs, examples and common mistakes for scenes, materials, lighting, shaders and animation. `Free · open source (MIT) · local · 4.5k stars · checked 2026-11-29`.
- [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) - 28 agent skills with tested Blender 5.x scripts for modeling, UVs, PBR materials, baking, rigging, animation, export and QA; works through a Blender MCP server or headless Blender. `Free · open source (MIT) · local · 3.6k stars · checked 2026-12-01`.
- [CadYam](https://codeyam.com/apps/cadyam) - Desktop CAD app for macOS, Windows and Linux where a connected AI agent drafts 2D and 3D designs such as floor plans, furniture and 3D prints in a shared file, with pins for requested changes. `Free · proprietary · local · checked 2026-12-01`.
- [papercraft](https://github.com/xikhar/papercraft) - Agent skill that builds three.js scenes, pages and animations in a pop-up papercraft style, with structure types for paper pieces, hinge motion, lighting and a measure-and-critique loop. `Free · open source (MIT) · local · 2.4k stars · checked 2026-12-02`.
- [img2threejs](https://github.com/img2threejs/img2threejs) - Agent skill that rebuilds the object in a reference image as a procedural, code-only Three.js model with quality checks. `Free · open source (Apache-2.0) · local · 22.5k stars · checked 2026-12-03`.
- [Crucible](https://crucible.codepawl.com) - Realtime 3D engine for the web with an MCP server, so agents set up geometry, lighting, checks and exports from a scene recipe. `Free · open source (MIT) · local · 1.1k stars · checked 2026-12-03`.
- [Sculta](https://github.com/wrong-nebula/sculta) - Headless 3D modeling engine in Rust for agents, with a declarative pipe language, boolean operations, a built-in preview renderer, GLB, STEP and 3MF export, a CLI and an MCP server. `Free · open source (GPL-3.0) · local · MCP · 14.1k stars · checked 2026-12-09`.
- [Rust Blender MCP](https://github.com/EL4CTEO/rust-blender-mcp) - Blender MCP server written in Rust with 21 typed tools for modelling, materials, UVs, baking, animation, rendering and export, where each change is one undo step with rollback on failure. `Free · open source (Apache-2.0) · local · MCP · 1.2k stars · checked 2026-12-11`.
- [Baku](https://github.com/anomalyco/baku) - Headless Blender for agents with a CLI, an MCP server and a skill; agents edit scenes in Psychoscript, a confined JavaScript version of the bpy API, with snapshots, exact rollback and isolated render workers. `Free · open source (GPL-3.0-or-later) · local · MCP · 472 stars · checked 2026-12-14`.
- [Blender MCP (Blender Lab)](https://www.blender.org/lab/mcp-server/) - Blender's own MCP server from Blender Lab, with a Blender add-on, that lets an MCP client inspect and edit a running Blender scene through the Python API and bundled manual and API docs. `Free · open source (GPL-3.0-or-later) · local · MCP · checked 2026-12-15`.
- [GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) - Rust engine where agents write 3D models as code in a declarative language or Rhai, with CPU renders, geometry checks, GLB/OBJ/STL export and an MCP server; no GPU or Blender needed. `Free · open source (MIT) · local · MCP · 207 stars · checked 2026-12-15`.
- [Unrender](https://github.com/chingswy/unrender) - Agent skill that rebuilds a photographed object or scene as editable Blender Python code in checked layers, then renders it in Cycles from the photo's camera and from new views. `Free · open source (MIT) · local · 256 stars · checked 2026-12-15`.
- [dream-loop](https://github.com/achimala/dream-loop) - Agent skill that generates a target screenshot, builds a 3D scene or app toward it (optionally in Blender) and has a separate critic agent compare the result to the target until it matches. `Free · open source (MIT) · local · 2.8k stars · checked 2026-12-16`.
- [Oda](https://overthe.xyz/) - 3D world builder where a connected coding agent writes three.js scenes in TypeScript, can script Blender headlessly for models, checks its output from screenshots and publishes the world to a shared web feed. `Price unverified · licence unclear · cloud or local · checked 2026-12-17`.
- [Greenware](https://greenware.dev) - Python toolkit for building revisable 3D game assets and scenes from code, with a CLI, a local MCP server and agent skills, exporting glTF bundles. `Free · licence varies · local · MCP · 30 stars · checked 2026-12-21`.
- [viczx-sculpt](https://github.com/viczx1/viczx-sculpt) - Text-to-3D modelling engine in Rust for AI agents that turns scripts into textured, rigged glTF models, with a CLI and an MCP server, no GPU or Blender required. `Free · open source (GPL-3.0) · local · MCP · 25 stars · checked 2026-12-21`.
- [Blender Skills](https://blender-skills.vercel.app) - Pack of 95 Blender skills for modeling, sculpting, materials, lighting, rigging and game-engine export, with Blender MCP setup for Claude Code, Cursor, Codex and Kiro. `Free · open source (MIT) · local · MCP · 9.0k stars · checked 2026-12-22`.
- [Bob](https://github.com/Bndrwe/bob) - Single-binary 3D modeling, lighting and path-tracing engine built for AI agents with a CLI and MCP server that checks scripts and exports files editable in Blender. `Free · open source (MIT) · local · MCP · 2.9k stars · checked 2026-12-22`.
- [blender-anything](https://github.com/TiElixir/blender-anything) - Claude Code plugin and skill that reconstructs an editable real-scale Blender scene from phone video, measuring dimensions and labeling estimated geometry. `Free · open source (MIT) · local · 1.9k stars · checked 2026-12-22`.
- [Anyone3D](https://github.com/CharlieDreemur/Anyone3D) - Agent skill that turns a portrait into an editable 3D head in Blender with expression sheets, face fitting, shape keys and modeled mouth geometry. `Free · open source (MIT) · local · 407 stars · checked 2026-12-23`.
- [Scenario for Blender](https://github.com/scenario-labs/blender-plugin) - Blender 5.0+ extension for generating AI 3D meshes, PBR materials, images and video inside the viewport, with a local MCP server for coding agents. `Freemium · open source (GPL-3.0) · local (API key) · MCP · 2.0k stars · checked 2026-12-24`.
- [SculptForge](https://sculptforge.app/) - Open-source desktop 3D sculpting app with built-in text-to-3D and image-to-3D generation, remeshing, OpenUSD and glTF export and an MCP server. `Free · open source (GPL-3.0) · local · MCP · 919 stars · checked 2026-12-25`.
- [SolidCraft](https://solidcraft.io/) - Open-source parametric 3D CAD app in Rust with sketches, assemblies, STEP export and an MCP server that lets an agent build and measure features. `Free · open source (MIT OR Apache-2.0) · local · MCP · 23.2k stars · checked 2026-12-28`.
- [Physika](https://github.com/voyager-so/physika) - Physics engine for AI agents that simulates cloth, rigid bodies, smoke, fire and liquids in Blender or from Python. `Free · open source (MIT OR Apache-2.0 (engine) + GPL-3.0-or-later (Blender add-on)) · local · 823 stars · checked 2026-12-29`.
- [TRELLIS-Studio](https://github.com/yoslo59/TRELLIS-Studio) - Local 3D asset studio built on TRELLIS.2 and UniRig for image-to-3D, rigging, animation and PBR export, with a REST API and MCP tools. `Free · open source (MIT) · local (GPU) · MCP · 472 stars · checked 2026-12-30`.
- [cgPilot](https://github.com/viamindev/cgPilot) - Codex and Claude Code skill for producing Blender shots, with separate roles for directing, finding assets and reviewing framing, shading and motion. `Free · open source (MIT) · local · 36 stars · checked 2026-12-31`.
- [Blender MCP (sandraschi)](https://github.com/sandraschi/blender-mcp) - MCP server that runs Blender headlessly by default for agents to model, animate and render 3D scenes, with an optional bridge to a live Blender session. `Free · open source (MIT) · local · MCP · 85 stars · checked 2027-01-01`.

## Make vectors and motion

Vector generation, vectorising and agent-driven animation.

- [Remotion](https://github.com/remotion-dev/remotion) - Make videos with React; widely used by coding agents for programmatic motion. `Free for individuals · source-available (Remotion License (read from LICENSE.md)) · local · 72.1k stars · checked 2026-11-10`.
- [Remotion Agent Skills](https://github.com/remotion-dev/skills) - Official agent skills that teach coding agents to write Remotion videos. `Free · licence unclear · local · 6.7k stars · checked 2026-11-10`.
- [DESIGN:OS SVG Animation](https://github.com/jangtrinh/design-os-svg-animation) - Deterministic vector animation and 1080p 60fps video pipeline for AI agents. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · 8 stars · checked 2026-11-10`.
- [VTracer](https://github.com/visioncortex/vtracer) - Converts raster images, including AI-generated ones, into clean SVG. `Free · open source (MIT) · local · 7.5k stars · checked 2026-11-10`.
- [Recraft](https://www.recraft.ai) - Image generator that outputs editable vector graphics, icons and brand-consistent styles. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Rive](https://rive.app) - Interactive animation editor and runtimes for state-machine driven motion. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Jitter](https://jitter.video) - Motion design tool for UI and product animations, exports to video and Lottie. `Freemium · proprietary · cloud · checked 2026-11-10`.
- [Content Studio (LangChain design-agent)](https://github.com/langchain-ai/design-agent) - LangChain's open-source Deep Agents design agent that turns a Slack brief into on-brand stills, decks, diagrams, charts and motion graphics. `Free · open source (Apache-2.0) · local or hosted · 661 stars · checked 2026-11-21`.
- [Impractical](https://impractical.ai) - MCP service that gives a coding agent an editable product-video draft, frame review and MP4 export. `Price unverified · proprietary · cloud · MCP · checked 2026-11-21`.
- [Clayzo](https://www.clayzo.com) - Animation engine and CLI for coding agents that write motion graphics and web animations, check each frame, and export them for the web or native Swift. `Free · proprietary · local · checked 2026-11-23`.
- [Remocn](https://github.com/Remocn/remocn) - shadcn registry of Remotion components, transitions and scenes for product videos, with an agent skill, a Claude Code and Codex plugin and a hosted MCP server. `Free · open source (MIT) · local · MCP · 1.9k stars · checked 2026-11-25`.
- [diagram-design](https://github.com/cathrynlavery/diagram-design) - Agent skill that draws 52 diagram types as one self-contained HTML and SVG file, and can take its palette and fonts from your site. `Free · open source (MIT) · local · 73.1k stars · checked 2026-11-26`.
- [HyperFrames](https://hyperframes.heygen.com) - Open-source framework by HeyGen that renders HTML, CSS and seekable animations into MP4; ships an agent skill for Claude Code, Codex and Cursor, an MCP connector and a Studio app. `Freemium · open source (Apache-2.0) · local or hosted · MCP · 90.9k stars · checked 2026-11-27`.
- [generate-icons](https://github.com/sergiobanhos/generate-icons) - Agent skill that reads your design tokens and current icons, shows a 6 to 8 icon sample inside a mock of your UI for approval, then draws an original SVG icon library with React, Vue, Svelte or React Native components. `Free · open source (MIT) · local · 173 stars · checked 2026-11-28`.
- [huashu-motion](https://github.com/alchaincyf/huashu-motion) - Agent skill that writes a product launch film with motion graphics and a locally generated score, then opens a browser editor where you click a frame and type a change for the agent to make. `Free · open source (MIT) · local · 3.3k stars · checked 2026-11-28`.
- [Motion Design Skill (LottieFiles)](https://github.com/LottieFiles/motion-design-skill) - Agent skill from LottieFiles with timing, easing, choreography and adapted Disney principles for UI motion, usable with CSS, Framer Motion, GSAP or Lottie. `Free · open source (MIT) · local · 3.8k stars · checked 2026-11-29`.
- [line-art-animation](https://github.com/JDhruv14/line-art-animation) - Agent plugin and TypeScript library for animated line-art SVG figures and scenes with walk cycles, springs and a day-night palette, with a local MCP server and frame capture for video. `Free · open source (MIT) · local · MCP · 1.4k stars · checked 2026-11-29`.
- [Krea Motion](https://www.krea.ai/motion) - Krea's browser motion editor that generates motion graphics such as kinetic type, interface animations and charts from templates and prompts, with MP4 and keyframe export. `Freemium · proprietary · cloud · checked 2026-11-30`.
- [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) - Agent skill that takes a logo from brief to concepts to production SVG files and brand guidelines, with an SVG audit script and a reference library of 1,400+ classified logos. `Free · open source (MIT) · local · 8.1k stars · checked 2026-11-30`.
- [Motion2Code](https://github.com/lovisdotio/motion2code) - Agent skill that rebuilds a motion design video as inline SVG animated by one GSAP timeline, checked frame by frame against the source clip. `Free · open source (MIT) · local · 369 stars · checked 2026-12-01`.
- [anidoodle](https://github.com/alexgreensh/anidoodle) - Agent skill and engine that draws illustrations, drawing timelapses, loops and interactive web art as deterministic code in 32 styles. `Free · open source (Apache-2.0) · local · 2.5k stars · checked 2026-12-01`.
- [Transitions.dev](https://transitions.dev) - Library of UI transitions in CSS, React and TypeScript with an agent skill and CLI that apply them in your project, plus a hosted Builder. `Freemium · licence varies · local or hosted · 6.7k stars · checked 2026-12-03`.
- [Scrolltide AI Studio](https://github.com/scrolltide/ai-studio-skill) - Claude skill that builds scroll-driven web pages such as frame-sequence films, layered parallax and self-drawing paths from real source builds, then checks screenshots at scroll checkpoints. `Freemium · licence varies · local · 523 stars · checked 2026-12-04`.
- [Ultramock](https://www.ultramock.io) - Browser studio that turns app, website and SaaS screens into 3D device mockups and motion, with a remote MCP server on Pro that Claude Code, Codex and Cursor can drive in your open editor. `Freemium · proprietary · cloud · MCP · checked 2026-12-07`.
- [Popcons](https://popcons.dev) - Library of 800+ animated icons and 600+ React components that agents search and install through a CLI or hosted MCP server, with an icon designer skill and validate and export tools for new icons. `Paid · proprietary · cloud · MCP · checked 2026-12-14`.
- [Archify](https://github.com/tt-a1i/archify) - Agent skill that turns an idea, plan or codebase into an interactive, self-contained HTML diagram in 10 types, from architecture maps and sequence diagrams to ERDs and timelines, validated from typed JSON. `Free · open source (Apache-2.0) · local · 109.7k stars · checked 2026-12-14`.
- [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) - Agent skill for launch films, product promos and kinetic type that captures a brand from its website, animates with measured timing, renders locally from HTML and checks the render with scripts. `Free · open source (Apache-2.0) · local · 2.2k stars · checked 2026-12-15`.
- [QuiverAI](https://quiver.ai) - Generates, vectorizes, edits and animates editable SVGs and matching icon sets with its Arrow models, from a web canvas, an API, a CLI or an MCP server. `Freemium · proprietary · cloud · MCP · checked 2026-12-16`.
- [Anime.js Editor](https://animejs.com/editor) - Local visual editor for Anime.js animations that saves edits into your code and picks up changes a coding agent makes to the same files. `Free · proprietary · local · checked 2026-12-17`.
- [svgdiagram](https://svgdiagram.ai) - Library of 1,073 SVG diagram templates that an agent fills from JSON and renders locally, with a CLI, a stdio MCP server, an agent skill, a JS SDK and a browser editor. `Freemium · open source (AGPL-3.0 with output grant for generated diagrams) · local or hosted · MCP · 220 stars · checked 2026-12-21`.
- [vork](https://vork.world) - Code-driven 2D motion graphics, 3D and VFX rendering engine written in Rust on Vulkan and Metal for coding agents. `Free · open source (MIT OR Apache-2.0) · local · 2.8k stars · checked 2026-12-22`.
- [MotionUIKit](https://motionuikit.io/) - Animated UI component, section, background and template library for React, Next.js, Astro and HTML, installable by AI agents via CLI or remote MCP server. `Freemium · proprietary · cloud · MCP · checked 2026-12-23`.
- [Next AI Draw.io](https://next-ai-drawio.jiang.jp/) - AI diagramming web app, desktop app and MCP server that draws and edits live draw.io canvases with version history and .drawio, PNG and SVG export. `Free · open source (Apache-2.0) · cloud · MCP · 37.7k stars · checked 2026-12-23`.
- [Icon Design](https://github.com/Jaksenc/icon-design) - Agent skill for matching existing app icons, auditing SVG folders and drawing custom product icon sets with UI-size light and dark checks. `Free · open source (MIT) · local · 1.1k stars · checked 2026-12-23`.
- [Jatraa](https://github.com/Phantom-Con-Artist/jatraa) - Local motion design studio and video editor where an agent builds films through MCP on a timeline that you and the agent can edit, measure and undo. `Free · open source (MIT) · local · MCP · 52 stars · checked 2026-12-29`.
- [unparalleled-motion-design](https://github.com/Phantom-Con-Artist/unparalleled-motion-design) - Agent skill for directing motion-graphics videos, with guides, camera moves and transitions, mainly using Remotion, and checks before delivering the film. `Free · open source (MIT) · local · 130 stars · checked 2026-12-29`.
- [AI Motion Studio](https://github.com/gmidave/ai-motion-studio) - Toolkit of agent skills, routing rules, templates and a modular installer that sets up coding agents for motion graphics, 3D, video editing and audio. `Free · open source (MIT (toolkit); upstream tools under their own licences) · local · 685 stars · checked 2026-12-29`.
- [Cinetic Studio](https://github.com/Leonxlnx/cinetic) - Motion design skill for coding agents that writes the script, animates the artwork, cuts to music and checks the export, returning the film and its code. `Free · open source (MIT) · local · 15.8k stars · checked 2026-12-30`.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Command-line renderer that turns HTML, CSS, SVG and canvas animations into video without a browser, with a skill for coding agents. `Free · open source (Apache-2.0) · local · 475 stars · checked 2027-01-01`.

## Check what agents built

Screenshots, accessibility checks and user flows, so an agent can verify its own output.

- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Lets agents drive a real browser to check generated UI with screenshots and accessibility snapshots. `Free · open source (Apache-2.0) · local · MCP · 39.4k stars · checked 2026-11-10`.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Gives agents DevTools access for layout, performance and visual debugging of what they built. `Free · open source (Apache-2.0) · local · MCP · 55.0k stars · checked 2026-11-10`.
- [axe-core](https://github.com/dequelabs/axe-core) - Accessibility testing engine that agents can run against generated UI. `Free · open source (MPL-2.0) · local · 7.8k stars · checked 2026-11-10`.
- [DESIGN:OS code2flow](https://github.com/jangtrinh/design-os-code2flow) - Turns a Next.js codebase into a user-flow canvas with real screenshots per screen and code-evidenced transitions, 100% local. Disclosure: made by the maintainer of this list. `FREE · source-available (PolyForm Shield) · local · 9 stars · checked 2026-11-10`.
- [Rounds](https://github.com/krispuckett/rounds) - Local canvas for macOS that collects the screens and pages from every Claude Code session; notes pinned on a screen go back to the session that made it. `Free · open source (MIT) · local · MCP · 82 stars · checked 2026-11-24`.
- [Agentation](https://www.agentation.com) - In-page toolbar for annotating UI elements that turns each note into selectors, source paths, component tree and computed styles for coding agents, with an MCP server so agents can read and resolve the notes. `Free · source-available (PolyForm Shield 1.0.0) · local · MCP · 5.6k stars · checked 2026-12-11`.
- [Sunzu](https://sunzu.com) - Usability and concept tests run by simulated users on Figma or ProtoPie prototypes, websites, localhost apps and mobile builds, from the web, an MCP server, a CLI or CI on each pull request. `Paid · proprietary · cloud · MCP · checked 2026-12-15`.
- [Unslop (UI linter)](https://github.com/avivgerz-hue/unslop) - UI design linter for React, Next.js and Tailwind that audits contrast and layout with 72 rules, as a CLI, MCP server and agent skill. `Free · open source (MIT) · local · MCP · 109 stars · checked 2026-12-30`.
- [Saer](https://github.com/Sammii-HK/saer-cli) - CLI that finds and fixes design-system drift and accessibility problems in front-end code, with an MCP server for coding agents. `Freemium · licence varies · local · MCP · 23 stars · checked 2027-01-01`.

## Compare: agent access to design files

| Tool                        | Type           | Runs              | Price    | Licence                                              |
| --------------------------- | -------------- | ----------------- | -------- | ---------------------------------------------------- |
| Figma MCP server (official) | mcp-server     | remote or desktop | Freemium | proprietary service (guide repo has no licence file) |
| Framelink MCP for Figma     | mcp-server     | local             | Free     | MIT                                                  |
| Cursor Talk to Figma MCP    | mcp-server     | local             | Free     | MIT                                                  |
| DESIGN:OS Bridge            | plugin-and-cli | local             | FREE     | source-available (PolyForm Shield)                   |
| Penpot MCP server           | mcp-server     | remote or local   | Free     | proprietary (SaaS)                                   |
| Magic MCP (21st.dev)        | mcp-server     | local (API key)   | Freemium | ISC                                                  |
| shadcn/ui MCP server        | mcp-server     | local             | Free     | proprietary (SaaS)                                   |
| Canva MCP server            | mcp-server     | see docs          | Freemium | proprietary (SaaS)                                   |
| Crossfade                   | plugin         | local             | Paid     | proprietary                                          |
| Figma Console MCP           | mcp-server     | local             | Free     | MIT                                                  |
| Figwright                   | mcp-server     | local             | Free     | MIT                                                  |
| Figma MCP Bridge            | mcp-server     | local             | Free     | MIT                                                  |
| figlens                     | mcp-server     | local             | Free     | MIT                                                  |

## Stack recipes

Each recipe only uses tools listed above. Steps are a starting point, not a benchmark.

### Prompt to an on-brand React screen, checked by the agent

| Step | Tool                 | What it does here                                            |
| ---- | -------------------- | ------------------------------------------------------------ |
| 1    | DESIGN.md            | Describe the brand in one file the agent reads first.        |
| 2    | UI UX Pro Max        | Give the agent style, palette and UX rules.                  |
| 3    | shadcn/ui MCP server | Let it install real components instead of inventing them.    |
| 4    | Playwright MCP       | Have it screenshot the result and compare against the brief. |
| 5    | axe-core             | Run accessibility checks before you review.                  |

### Design file to production code that reuses your components

| Step | Tool                        | What it does here                                          |
| ---- | --------------------------- | ---------------------------------------------------------- |
| 1    | Figma MCP server (official) | Give the agent the frame, variables and Code Connect data. |
| 2    | Storybook MCP               | Point it at your existing components and docs.             |
| 3    | Chrome DevTools MCP         | Let it debug layout against the running app.               |

### Agent-built 3D asset or printable part

| Step | Tool            | What it does here                                               |
| ---- | --------------- | --------------------------------------------------------------- |
| 1    | TRELLIS.2       | Start from a reference image when you have one.                 |
| 2    | MCP for Blender | Let the agent refine the mesh, materials and render in Blender. |

### Vector illustration to a rendered motion clip

| Step | Tool                  | What it does here                                                   |
| ---- | --------------------- | ------------------------------------------------------------------- |
| 1    | Recraft               | Generate an editable vector illustration.                           |
| 2    | VTracer               | Or vectorise a raster image you already have.                       |
| 3    | Remotion Agent Skills | Teach the agent Remotion, then have it animate and render the clip. |

## Related lists

- [AI Tools for UI](https://github.com/maxbogo/awesome-ai-tools-for-ui#readme) - Skills, apps and MCP servers for building UI with AI.
- [AI Design Workflows](https://github.com/humbleteam/awesome-ai-design-workflows#readme) - Standards and patterns for product teams using AI.
- [Generative UI](https://github.com/narrowin/awesome-generative-ui#readme) - Interfaces that a model renders at runtime.
- [Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills#readme) - Agent skills for web animation and video.
- [Blender](https://github.com/agmmnn/awesome-blender#readme) - Add-ons, tools and resources for the open-source 3D suite.
- [MCP Servers](https://github.com/punkpeye/awesome-mcp-servers#readme) - Model Context Protocol servers of every kind.
- [DESIGN.md](https://github.com/VoltAgent/awesome-design-md#readme) - Brand design systems written for agents.

## Footnotes

Read the [contribution guidelines](contributing.md) before adding a tool; edit `data/tools.yaml`, not this file. Entries marked "Disclosure: made by the maintainer of this list" meet the same criteria as every other entry, there is at most one per section, and they never appear in Start here. Links are checked every week by `scripts/check_links.py`.

