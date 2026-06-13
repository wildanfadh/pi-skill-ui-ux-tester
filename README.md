# UI/UX Tester

[![Pi Skill](https://img.shields.io/badge/Pi-Skill-7C3AED)](https://github.com/earendil-works/pi-coding-agent)
[![MIT License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![UI/UX Testing](https://img.shields.io/badge/Testing-UI%2FUX-blue)](#)

A comprehensive **UI/UX testing & audit skill** for [pi](https://github.com/earendil-works/pi-coding-agent) agents. Generates detailed, actionable test reports covering accessibility (WCAG 2.1 AA), usability (Nielsen's 10 Heuristics), visual design quality, responsiveness, and interaction patterns.

## Features

- **🎯 3 Framework Evaluation** — Nielsen's 10 Heuristics + WCAG 2.1 AA + Shneiderman's 8 Golden Rules
- **🔍 Live Browser Testing** — Uses `browser_mcp` to navigate, screenshot, and inspect web apps
- **💻 Static Code Analysis** — Audit source code for accessibility and design patterns via `read`
- **📊 Structured Reports** — Generates Markdown reports with severity ratings (Critical / Major / Minor / Info)
- **📈 Scoring System** — Category scores (0-100) based on issue severity and density
- **✅ Common Issues Checklist** — Quick reference for accessibility, usability, and design red flags
- **📱 Responsiveness Testing** — Test across mobile (375px), tablet (768px), and desktop (1280px+)
- **🔗 Integration Ready** — Works with `ui-ux-pro-max`, `docx`, `diagram-creator`, `playwright-recording`

## Installation

### Install as Pi Package

```bash
pi install npm:pi-skill-ui-ux-tester
```

Or from git:

```bash
pi install git:github.com/wildanfadh/pi-skill-ui-ux-tester
```

### Manual Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/wildanfadh/pi-skill-ui-ux-tester.git ~/.pi/agent/skills/ui-ux-tester
   ```

2. Add to your pi settings (`~/.pi/agent/settings.json` or `.pi/settings.json`):

   ```json
   {
     "skills": ["~/.pi/agent/skills/ui-ux-tester"]
   }
   ```

3. Reload pi:

   ```
   /reload
   ```

## Usage

### Quick Start

Ask your pi agent to test any web app:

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

## Requirements

- **Pi Coding Agent** (any recent version)
- **browser_mcp** extension (for live web testing) — install from [browsermcp.io](https://browsermcp.io)
- OR file system access for static code audits

## Integration with Other Skills

| Skill | Purpose |
|-------|---------|
| `ui-ux-pro-max` | Fix issues found during testing with design intelligence |
| `docx` | Generate formal Word reports for stakeholders |
| `diagram-creator` | Visualize user flows showing problem areas |
| `playwright-recording` | Record test sessions as evidence |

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

## Configuration

No additional configuration required. The skill auto-detects available tools (`browser_mcp` or `read`).

## Contributing

Contributions are welcome! See our [Contributing Guidelines](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE) for details.

## Author

**wildanfadh** — [GitHub](https://github.com/wildanfadh)

---

*Built for [Pi Coding Agent](https://github.com/earendil-works/pi-coding-agent)*
