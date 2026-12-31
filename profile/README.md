<p align="center">
  <img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/logo.png" alt="mdocUI" width="400">
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@mdocui/core"><img src="https://img.shields.io/npm/v/@mdocui/core?label=%40mdocui%2Fcore&color=blue" alt="npm core"></a>
  <a href="https://www.npmjs.com/package/@mdocui/react"><img src="https://img.shields.io/npm/v/@mdocui/react?label=%40mdocui%2Freact&color=blue" alt="npm react"></a>
  <a href="https://www.npmjs.com/package/@mdocui/cli"><img src="https://img.shields.io/npm/v/@mdocui/cli?label=%40mdocui%2Fcli&color=blue" alt="npm cli"></a>
  <a href="https://github.com/mdocui/mdocui"><img src="https://img.shields.io/github/stars/mdocui/mdocui?style=social" alt="GitHub stars"></a>
</p>

Generative UI for LLMs using Markdoc `{% %}` tag syntax inline with markdown prose.

LLMs write natural markdown **and** drop interactive components — charts, buttons, forms, tables — all in the same stream. No custom DSL, no JSON blocks, no JSX confusion.

Shimmer placeholders, Zod prop validation, `contextData` passthrough, error boundaries, and verbosity prompt modes — all built in.

<p align="center">
  <img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/demo-ecommerce.gif" alt="mdocUI demo — streaming dashboard with charts, stats, and tables" width="800">
</p>

<table>
<tr><td align="center" width="50%"><a href="https://mdocui.dev/demo/analytics"><img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/demo-analytics.gif" alt="mdocUI Product analytics demo: stat grids, charts and cohort tables" width="400"></a><br><sub><b>Product analytics</b>: stat grids, charts and cohort tables</sub></td><td align="center" width="50%"><a href="https://mdocui.dev/demo/booking"><img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/demo-booking.gif" alt="mdocUI Booking assistant demo: forms, selects and availability badges" width="400"></a><br><sub><b>Booking assistant</b>: forms, selects and availability badges</sub></td></tr>
<tr><td align="center" width="50%"><a href="https://mdocui.dev/demo/trip"><img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/demo-trip.gif" alt="mdocUI Trip planner demo: day-by-day cards, budget bars and links" width="400"></a><br><sub><b>Trip planner</b>: day-by-day cards, budget bars and links</sub></td><td align="center" width="50%"><a href="https://mdocui.dev/demo/code"><img src="https://raw.githubusercontent.com/mdocui/.github/main/assets/demo-code.gif" alt="mdocUI Code helper demo: code blocks, before and after tabs, callouts" width="400"></a><br><sub><b>Code helper</b>: code blocks, before and after tabs, callouts</sub></td></tr>
</table>

```
The Q4 results show strong growth.

{% chart type="bar" labels=["Jan","Feb","Mar"] values=[120,150,180] /%}

Revenue grew **12%**. Want to dig deeper?

{% button action="send" label="Show by region" /%}
```

#### Packages

| Package | Description |
|---------|-------------|
| [`@mdocui/core`](https://github.com/mdocui/mdocui/tree/main/packages/core) | Streaming parser, component registry, system prompt generator |
| [`@mdocui/react`](https://github.com/mdocui/mdocui/tree/main/packages/react) | React renderer, 24 theme-neutral components, `useRenderer` hook |
| [`@mdocui/web-components`](https://github.com/mdocui/mdocui/tree/main/packages/web-components) | `<mdoc-ui>` custom element for any framework, or none |
| [`@mdocui/devtools`](https://github.com/mdocui/mdocui/tree/main/packages/devtools) | `<mdoc-devtools>` panel to inspect and replay a streamed reply |
| [`@mdocui/ai-sdk`](https://github.com/mdocui/mdocui/tree/main/packages/ai-sdk) | `<MdocMessage>` for AI SDK `useChat` messages |
| [`@mdocui/ag-ui`](https://github.com/mdocui/mdocui/tree/main/packages/ag-ui) | Stream AG-UI agent runs into a renderer |
| [`@mdocui/langchain`](https://github.com/mdocui/mdocui/tree/main/packages/langchain) | Stream LangChain and LangGraph output into a renderer |
| [`@mdocui/cli`](https://github.com/mdocui/mdocui/tree/main/packages/cli) | Scaffold, generate system prompts, preview |

#### Get started

```bash
pnpm add @mdocui/core @mdocui/react
```

#### For AI coding agents

Install the mdocUI skill in Claude Code:

```bash
mkdir -p .claude/skills/mdocui
curl -o .claude/skills/mdocui/SKILL.md https://raw.githubusercontent.com/mdocui/mdocui/main/SKILL.md
```

Then invoke with `/mdocui` in any conversation.

#### Links

- [Documentation](https://mdocui.github.io) | [Live Demo](https://mdocui.dev) | [Examples](https://github.com/mdocui/examples) | [SKILL.md](https://github.com/mdocui/mdocui/blob/main/SKILL.md) | [llms.txt](https://mdocui.github.io/llms.txt)
