# UI/UX Tester

[![MIT License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![UI/UX Testing](https://img.shields.io/badge/Testing-UI%2FUX-blue)](#)

> **Agent-agnostic** — works with Pi, Claude Code, Cursor, Windsurf, GitHub Copilot, Cody, Aider, and any AI coding agent that has browser automation and/or file reading capabilities.

A comprehensive **UI/UX testing & audit skill** that generates detailed, actionable test reports covering accessibility (WCAG 2.1 AA), usability (Nielsen's 10 Heuristics), visual design quality, responsiveness, and interaction patterns.

## Features

- **🎯 3 Framework Evaluation** — Nielsen's 10 Heuristics + WCAG 2.1 AA + Shneiderman's 8 Golden Rules
- **🔍 Live Browser Testing** — Works with any browser automation tool (Browser MCP, Playwright MCP, Puppeteer, built-in agent browser tools)
- **💻 Static Code Analysis** — Audit source code for accessibility and design patterns
- **📊 Structured Reports** — Generates Markdown reports with severity ratings (Critical / Major / Minor / Info)
- **📈 Scoring System** — Category scores (0-100) based on issue severity and density
- **✅ Common Issues Checklist** — Quick reference for accessibility, usability, and design red flags
- **📱 Responsiveness Testing** — Test across mobile (375px), tablet (768px), and desktop (1280px+)
- **🔗 Integration Ready** — Composable with design, doc generation, and diagramming tools

## Installation

### Pi Agent

```bash
# Via git package
pi install git:github.com/wildanfadh/pi-skill-ui-ux-tester

# Or manual clone
git clone https://github.com/wildanfadh/pi-skill-ui-ux-tester.git ~/.pi/agent/skills/ui-ux-tester
```

Then reload: `/reload`

### Claude Code

Add to your `~/.claude/instructions` or project-level instruction file:

```markdown
You have access to the UI/UX Tester skill located at [path-to-skill]/SKILL.md.
Consult this skill when the user asks to test, audit, or review UI/UX.
```

Or use Claude Code's skill loading if supported:

```bash
claude add-skill https://github.com/wildanfadh/pi-skill-ui-ux-tester
```

### Cursor / Windsurf / GitHub Copilot

Add the SKILL.md content to your project's agent instructions or rules file:

- **Cursor**: `.cursorrules` or Settings → Rules → User Rules
- **Windsurf**: `.windsurfrules`
- **GitHub Copilot**: `.github/copilot-instructions.md`

Reference:

```
Consult the UI/UX Tester methodology in [path-to-skill]/SKILL.md when the user asks to test, audit, or review UI/UX.
```

### Any Agent

Read the `SKILL.md` file and follow its workflow — the testing methodology, scoring system, and report format are all agent-agnostic. Use whatever browser tool your platform provides.

## Usage

### Quick Start

Ask your agent to test any web app:

> *"Test the UI/UX of my landing page at https://mysite.com"*

> *"Audit the accessibility of my dashboard"*

> *"Review the UX of my e-commerce checkout flow"*

> *"Is my app accessible and user-friendly? Check it."*

### Testing Workflow

The skill follows a structured 6-phase testing workflow:

| Phase | Duration | Focus |
|-------|----------|-------|
| 1. Discovery | 5 min | Identify app, context, and pages to test |
| 2. Accessibility Audit | 10 min | WCAG compliance, keyboard nav, screen reader |
| 3. Heuristic Evaluation | 15 min | Nielsen's 10 heuristics with evidence |
| 4. Visual Design | 10 min | Typography, color, spacing, consistency |
| 5. Responsiveness | 5 min | Mobile, tablet, desktop breakpoints |
| 6. Interaction Patterns | 5 min | Forms, feedback, navigation, empty states |

### Report Format

Each report includes:

```
# UI/UX Test Report: [App Name]

Executive Summary
├── Overall Score: [X/100]
├── Accessibility (WCAG 2.1 AA)
├── Usability (Nielsen's Heuristics)
├── Visual Design Quality
├── Responsiveness
└── Interaction Patterns

Recommendations Priority Matrix
├── Quick Wins (High Impact, Low Effort)
├── Strategic Improvements (High Impact, High Effort)
└── Nice to Have (Low Impact, Low Effort)
```

## Testing Frameworks

### 1. Nielsen's 10 Usability Heuristics
| # | Heuristic | Focus |
|---|-----------|-------|
| 1 | Visibility of system status | Loading indicators, feedback |
| 2 | Match between system and real world | Familiar language, icons |
| 3 | User control and freedom | Undo, cancel, back |
| 4 | Consistency and standards | Uniform design language |
| 5 | Error prevention | Validation, confirmations |
| 6 | Recognition rather than recall | Visible options, search |
| 7 | Flexibility and efficiency | Shortcuts, customization |
| 8 | Aesthetic and minimalist design | Clean, focused UI |
| 9 | Help users recover from errors | Clear error messages |
| 10 | Help and documentation | Task-focused help |

### 2. WCAG 2.1 Level AA
- **Perceivable** — Text alternatives, captions, adaptable, distinguishable
- **Operable** — Keyboard, enough time, navigable, input modalities
- **Understandable** — Readable, predictable, input assistance
- **Robust** — Compatible, parseable

### 3. Shneiderman's 8 Golden Rules
Consistency, shortcuts, feedback, closure, error handling, reversal, locus of control, memory load reduction.

## Scoring System

| Category | Weight |
|----------|--------|
| Accessibility | 25 pts |
| Usability | 30 pts |
| Visual Design | 20 pts |
| Responsiveness | 15 pts |
| Interaction Patterns | 10 pts |

**Severity Deductions:**
- Critical: -10 pts
- Major: -5 pts
- Minor: -2 pts

## Agent Compatibility

| Agent Platform | Browser Tool | File Read | Status |
|----------------|-------------|-----------|--------|
| **Pi** | `browser_mcp` (extension) | `read` | ✅ Full support |
| **Claude Code** | Playwright MCP / built-in | `read` | ✅ Full support |
| **Cursor** | Built-in browser | Built-in | ✅ Full support |
| **Windsurf** | Built-in browser | Built-in | ✅ Full support |
| **GitHub Copilot** | Playwright MCP | File context | ✅ Full support |
| **Cody (Sourcegraph)** | Playwright MCP | File context | ✅ Full support |
| **Aider** | Playwright MCP | `read` | ✅ Full support |
| **Any Agent** | Any browser tool | Any file access | ✅ Works |

The workflow is tool-agnostic — adapt the browser commands to whatever your agent supports. The SKILL.md provides guidelines for each major platform under "Testing Methods".

## Integration

This skill pairs well with:

| Tool/Skill | Purpose |
|------------|---------|
| Design skills (e.g., `ui-ux-pro-max`) | Fix issues found during testing |
| Document generation | Create formal Word/PDF reports for stakeholders |
| Diagram tools | Visualize user flows showing problem areas |
| Lighthouse / axe-core | Automated accessibility scoring |
| Screen recording tools | Record test sessions as evidence |

## Examples

### E-commerce Checkout Audit
```
Test the checkout flow of my e-commerce site at https://shop.example.com
```
→ Focuses on form accessibility, payment UI, progress indicators, mobile responsiveness

### Dashboard UX Review
```
Review the UX of my admin dashboard
```
→ Evaluates navigation patterns, information density, data visualization, empty states

### Landing Page Accessibility
```
Check if my landing page is accessible and user-friendly
```
→ Tests WCAG compliance, contrast ratios, keyboard navigation, first-time user experience

## Requirements

- **Browser automation tool** (Browser MCP, Playwright MCP, Puppeteer, or any agent's built-in browser) for live web testing
- **File read capability** for static code audit (optional, but recommended for thorough code-level checks)

## Contributing

Contributions are welcome! See our [Contributing Guidelines](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE) for details.

## Author

**wildanfadh** — [GitHub](https://github.com/wildanfadh)

---

*Compatible with Pi, Claude Code, Cursor, Windsurf, GitHub Copilot, Cody, Aider, and any AI coding agent.*
