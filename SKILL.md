---
name: ui-ux-tester
description: "Comprehensive UI/UX testing and audit for web and mobile applications. Generates detailed test reports covering accessibility (WCAG 2.1 AA), usability (Nielsen's 10 Heuristics), visual design, responsiveness, and interaction patterns. Use when: test UI/UX, audit UI, review UX, usability test, check accessibility, evaluate design consistency, heuristic evaluation, UX report, validate interface, assess usability, or phrases like 'test UI', 'audit UX', 'check accessibility', 'usability review', 'UI quality check', 'interface audit'. Also trigger on 'how good is my UI', 'is my UI accessible', 'test my app's UX', 'review the interface'. Works with any web app, React/Vue/Angular/Svelte projects, or frontend codebase. Produces Markdown reports with severity ratings, evidence, and recommendations."
compatibility:
  required:
    - browser_mcp (for live testing) OR
    - read (for code-level audit)
---

# UI/UX Tester

Comprehensive testing and audit tool for evaluating UI/UX quality across web and mobile applications. Produces detailed, actionable reports with severity ratings, evidence, and recommendations.

## When to Apply

This skill should be used when the task involves **evaluating, testing, or auditing UI/UX quality** — not designing or building UI.

### Must Use

This skill must be invoked when:

- User explicitly asks to "test", "audit", "review", or "evaluate" UI/UX
- User wants to check accessibility compliance (WCAG, ARIA, contrast)
- User asks about usability issues or heuristic violations
- User requests a quality report for an interface
- User wants to validate design consistency or interaction patterns
- Pre-launch quality gate check
- Post-implementation UX validation

### Recommended

This skill is recommended when:

- User mentions "accessibility", "usability", "user experience quality"
- User asks "how good is my UI/UX"
- User wants to find UI/UX problems before users do
- User is comparing design iterations
- User needs evidence-based UX feedback

### Skip

This skill is not needed when:

- Building or designing new UI (use `ui-ux-pro-max` instead)
- Pure backend/API testing
- Performance testing unrelated to UI
- Writing UI components from scratch

**Decision criteria**: If the task is about **evaluating existing UI** rather than **creating new UI**, this skill should be used.

## Testing Framework

This skill uses three established frameworks to ensure comprehensive coverage:

### 1. Nielsen's 10 Usability Heuristics (Primary)

The gold standard for heuristic evaluation:

1. **Visibility of system status** — Keep users informed about what's happening
2. **Match between system and real world** — Use familiar language and concepts
3. **User control and freedom** — Provide "emergency exits" (undo, cancel, back)
4. **Consistency and standards** — Follow platform conventions and internal consistency
5. **Error prevention** — Prevent problems before they occur
6. **Recognition rather than recall** — Make objects, actions, and options visible
7. **Flexibility and efficiency of use** — Accommodate both novice and expert users
8. **Aesthetic and minimalist design** — Remove irrelevant information
9. **Help users recognize, diagnose, and recover from errors** — Clear error messages
10. **Help and documentation** — Provide searchable, task-focused help

### 2. WCAG 2.1 Level AA (Accessibility)

Web Content Accessibility Guidelines:

- **Perceivable** — Information must be presentable in ways users can perceive (text alternatives, captions, adaptable content, distinguishable content)
- **Operable** — Interface components must be operable (keyboard accessible, enough time, navigable, input modalities)
- **Understandable** — Information and UI operation must be understandable (readable, predictable, input assistance)
- **Robust** — Content must be robust enough for diverse user agents (compatible, parseable)

### 3. Shneiderman's 8 Golden Rules (Interaction Design)

1. Strive for consistency
2. Enable frequent users to use shortcuts
3. Offer informative feedback
4. Design dialog to yield closure
5. Offer simple error handling
6. Permit easy reversal of actions
7. Support internal locus of control
8. Reduce short-term memory load

## Testing Workflow

Follow this workflow for every test:

### Phase 1: Discovery (5 minutes)

1. **Identify the application**
   - If user provides a URL: use `browser_mcp` to navigate
   - If user points to codebase: use `read` to examine source files
   - If user provides screenshots: analyze images

2. **Understand the context**
   - What type of app is this? (e-commerce, SaaS, dashboard, mobile app, etc.)
   - Who are the target users?
   - What are the key user flows?

3. **List pages/routes to test**
   - Homepage / landing page
   - Primary user flows (signup, checkout, main feature)
   - Settings / profile pages
   - Error states (404, empty states, form validation errors)

### Phase 2: Accessibility Audit (10 minutes)

For each page, test:

#### A. Color Contrast (WCAG 2.1 AA)
- Normal text: minimum 4.5:1 contrast ratio
- Large text (≥18pt or ≥14pt bold): minimum 3:1
- UI components and graphical objects: minimum 3:1
- Use `browser_mcp` to inspect computed styles or use online contrast checkers

**How to test:**
```
browser_mcp(action="browser_screenshot")
browser_mcp(action="browser_get_content", args={format: "html"})
```

#### B. Keyboard Navigation
- All interactive elements reachable via Tab
- Logical tab order (matches visual order)
- Visible focus indicator (2-4px outline)
- No keyboard traps
- Escape closes modals/dropdowns

**How to test:**
```
Navigate with Tab key, Shift+Tab, Enter, Space, Arrow keys
Document any element that's not keyboard accessible
```

#### C. Screen Reader Compatibility
- All images have descriptive alt text (not "image123.jpg")
- Form inputs have associated labels (not just placeholders)
- ARIA labels for icon-only buttons
- Heading hierarchy (h1 → h2 → h3, no skipping)
- Landmark regions (main, nav, header, footer)

**How to test:**
```
browser_mcp(action="browser_get_content", args={format: "accessibility"})
Check for missing alt attributes, unlabeled form controls
```

#### D. Motion & Animation
- Respect `prefers-reduced-motion`
- No flashing content (>3 flashes per second)
- Auto-playing media has pause/stop controls

### Phase 3: Usability Heuristic Evaluation (15 minutes)

For each of Nielsen's 10 heuristics, evaluate:

#### 1. Visibility of System Status
- Loading indicators present?
- Progress feedback for multi-step processes?
- Confirmation messages after actions?
- Current location in navigation visible?

**Evidence to collect:**
- Screenshots of loading states
- Screenshots of success/error messages
- Navigation breadcrumbs or active state

#### 2. Match Between System and Real World
- Language familiar to users (no jargon)?
- Icons match real-world concepts?
- Information presented in natural order?
- Error messages in plain language?

**Evidence to collect:**
- Examples of confusing terminology
- Unfamiliar icon usage
- Unnatural information hierarchy

#### 3. User Control and Freedom
- Undo/redo available?
- Cancel buttons in dialogs?
- Back button works correctly?
- Can users exit unwanted states?

**Evidence to collect:**
- Test undo functionality
- Test cancel in forms/dialogs
- Test browser back button

#### 4. Consistency and Standards
- Consistent terminology throughout?
- Consistent visual design (colors, typography, spacing)?
- Follows platform conventions (web/mobile)?
- Consistent interaction patterns?

**Evidence to collect:**
- Inconsistent button styles
- Inconsistent terminology
- Non-standard interaction patterns

#### 5. Error Prevention
- Confirmations for destructive actions?
- Input validation before submission?
- Sensible defaults to prevent errors?
- Warnings before leaving unsaved work?

**Evidence to collect:**
- Test form validation
- Test delete/cancel actions
- Test navigation with unsaved changes

#### 6. Recognition Rather Than Recall
- Menus, options, actions visible?
- Search functionality available?
- Help text and instructions visible?
- Recent items/history accessible?

**Evidence to collect:**
- Hidden actions requiring memory
- Missing search functionality
- Instructions only in help docs

#### 7. Flexibility and Efficiency of Use
- Keyboard shortcuts for power users?
- Customization options (themes, layouts)?
- Accelerators (quick actions)?
- Tailored experiences for different user types?

**Evidence to collect:**
- Test keyboard shortcuts
- Look for customization options
- Identify missing accelerators

#### 8. Aesthetic and Minimalist Design
- No irrelevant information?
- Clean, focused interface?
- Appropriate use of white space?
- Visual hierarchy clear?

**Evidence to collect:**
- Cluttered interfaces
- Irrelevant information
- Poor visual hierarchy

#### 9. Help Users Recognize, Diagnose, and Recover from Errors
- Error messages specific and actionable?
- Error messages in user's language?
- Suggestions for fixing errors?
- Error states visually distinct?

**Evidence to collect:**
- Trigger form validation errors
- Test error messages
- Check error recovery paths

#### 10. Help and Documentation
- Help section searchable?
- Help is task-focused (not feature-focused)?
- Contextual help available?
- Tutorials/onboarding present?

**Evidence to collect:**
- Evaluate help section
- Check for contextual tooltips
- Test onboarding flow

### Phase 4: Visual Design Quality (10 minutes)

Evaluate:

#### A. Typography
- Base font size ≥16px
- Line height 1.4-1.6 for body text
- Font hierarchy clear (3-4 levels max)
- Readable font choices

#### B. Color Usage
- Primary color used consistently
- Semantic colors (success green, error red, warning yellow)
- Color not sole indicator (add icon/text)
- Dark mode support (if applicable)

#### C. Spacing & Layout
- Consistent spacing scale (4px or 8px grid)
- Adequate white space between elements
- Alignment consistent
- Grid system used

#### D. Visual Consistency
- Button styles consistent
- Icon style consistent (filled/outlined, size)
- Card/component styles consistent
- Shadow/elevation consistent

### Phase 5: Responsiveness (5 minutes)

Test at these breakpoints:

- **Mobile**: 375px (iPhone SE), 414px (iPhone 14 Pro Max)
- **Tablet**: 768px (iPad), 834px (iPad Pro)
- **Desktop**: 1280px, 1440px, 1920px

**What to check:**
- No horizontal scrolling
- Text readable without zoom
- Touch targets ≥44px on mobile
- Navigation adapts (hamburger menu on mobile)
- Images scale appropriately
- No layout breaking

**How to test:**
```
browser_mcp(action="browser_resize", args={width: 375, height: 667})
browser_mcp(action="browser_screenshot")
```

### Phase 6: Interaction Patterns (5 minutes)

Evaluate:

#### A. Form Interactions
- Labels visible (not just placeholders)
- Error messages near field (not just at top)
- Helper text for complex inputs
- Required fields clearly marked
- Submit button disabled until valid?

#### B. Feedback & Loading States
- Button shows loading state on click
- Skeleton loaders for content
- Success/error toasts
- Progress indicators for long operations

#### C. Navigation
- Current page highlighted
- Breadcrumbs for deep navigation
- Back button works as expected
- Deep linking supported

#### D. Empty States
- Helpful empty state messages
- Clear call-to-action in empty states
- Not just "No data"

#### E. Error Handling
- Graceful error messages
- Retry options
- Fallback UI for failed operations

## Report Generation

After completing all tests, generate a structured Markdown report with this exact format:

```markdown
# UI/UX Test Report: [Application Name]

**Tested by:** Pi Agent  
**Date:** [YYYY-MM-DD]  
**URL:** [if applicable]  
**Overall Score:** [X/100]  

## Executive Summary

[2-3 sentence overview of findings]

**Critical Issues:** [X]  
**Major Issues:** [X]  
**Minor Issues:** [X]  

## Accessibility (WCAG 2.1 AA)

**Score:** [X/100]

### Critical Issues
- [ ] [Issue description with screenshot reference]
  - **WCAG Criterion:** [e.g., 1.4.3 Contrast]
  - **Impact:** [Critical/High/Medium/Low]
  - **Recommendation:** [Specific fix]

### Major Issues
- [ ] [Issue description]
  - **WCAG Criterion:** [criterion]
  - **Impact:** High
  - **Recommendation:** [fix]

### Minor Issues
- [ ] [Issue description]
  - **WCAG Criterion:** [criterion]
  - **Impact:** Medium
  - **Recommendation:** [fix]

## Usability (Nielsen's Heuristics)

**Score:** [X/100]

### 1. Visibility of System Status
**Rating:** [Pass/Fail]  
**Issues Found:** [X]

- [ ] [Issue with evidence]
  - **Heuristic:** #1
  - **Severity:** Critical/Major/Minor
  - **Recommendation:** [fix]

### 2. Match Between System and Real World
[Continue for all 10 heuristics...]

## Visual Design Quality

**Score:** [X/100]

### Typography
- [ ] Base font size appropriate
- [ ] Line height adequate
- [ ] Font hierarchy clear

### Color Usage
- [ ] Consistent primary color
- [ ] Semantic colors used
- [ ] Color not sole indicator

### Spacing & Layout
- [ ] Consistent spacing scale
- [ ] Adequate white space
- [ ] Alignment consistent

## Responsiveness

**Score:** [X/100]

### Mobile (375px)
- [ ] No horizontal scroll
- [ ] Touch targets ≥44px
- [ ] Navigation adapts

### Tablet (768px)
- [ ] Layout optimal
- [ ] No breaking elements

### Desktop (1280px+)
- [ ] Max-width handled
- [ ] Large screens supported

## Interaction Patterns

**Score:** [X/100]

### Forms
- [ ] Labels visible
- [ ] Error messages contextual
- [ ] Helper text present

### Feedback
- [ ] Loading states present
- [ ] Success/error toasts
- [ ] Progress indicators

### Navigation
- [ ] Current page highlighted
- [ ] Back button works
- [ ] Deep linking supported

## Recommendations Priority Matrix

### Quick Wins (High Impact, Low Effort)
1. [Recommendation with expected impact]

### Strategic Improvements (High Impact, High Effort)
1. [Recommendation with expected impact]

### Nice to Have (Low Impact, Low Effort)
1. [Recommendation]

## Conclusion

[Summary of key findings and next steps]

## Appendix: Screenshots

[List of screenshots taken during testing with descriptions]
```

## Severity Ratings

Use this scale consistently:

- **Critical** — Blocks core functionality, severe accessibility barrier, or completely breaks user flow. Must fix before launch.
- **Major** — Significantly impairs usability or accessibility. Should fix before launch.
- **Minor** — Noticeable issue but doesn't block usage. Fix when possible.
- **Info** — Suggestion for improvement, not a violation.

## Scoring System

Calculate scores as follows:

**Overall Score (100 points total):**
- Accessibility: 25 points
- Usability: 30 points
- Visual Design: 20 points
- Responsiveness: 15 points
- Interaction Patterns: 10 points

**Deductions:**
- Critical issue: -10 points
- Major issue: -5 points
- Minor issue: -2 points

**Category Scores (100 points each):**
- Count violations in category
- Deduct based on severity
- Normalize to 100

## Testing Tools

### Browser MCP (Live Testing)

Use `browser_mcp` for:
- Taking screenshots
- Resizing viewport
- Extracting HTML/CSS
- Testing keyboard navigation
- Inspecting accessibility tree

### Code-Level Audit (Static Analysis)

Use `read` for:
- Checking semantic HTML
- Finding missing alt attributes
- Identifying accessibility patterns
- Reviewing CSS for responsive design
- Checking for ARIA usage

### Manual Testing

Some tests require human judgment:
- Visual appeal and aesthetics
- Information hierarchy effectiveness
- Content clarity and tone
- Overall user experience feel

## Common Issues Checklist

Use this as a quick reference during testing:

### Accessibility Red Flags
- [ ] Images without alt text
- [ ] Form inputs without labels
- [ ] Color-only indicators
- [ ] Low contrast text
- [ ] Missing focus indicators
- [ ] Auto-playing audio/video
- [ ] Non-keyboard-accessible interactive elements

### Usability Red Flags
- [ ] No loading indicators
- [ ] Unclear error messages
- [ ] No undo/cancel options
- [ ] Inconsistent terminology
- [ ] Hidden critical actions
- [ ] No search functionality
- [ ] Confusing navigation

### Visual Design Red Flags
- [ ] Inconsistent button styles
- [ ] Poor typography hierarchy
- [ ] Cluttered interface
- [ ] Inadequate white space
- [ ] Non-standard icon usage
- [ ] Poor color contrast
- [ ] Inconsistent spacing

### Interaction Red Flags
- [ ] Placeholder-only labels
- [ ] Errors only shown at top
- [ ] No loading states
- [ ] Unclickable-looking buttons
- [ ] No feedback on actions
- [ ] Broken empty states
- [ ] Poor error recovery

## Integration with Other Skills

This skill works well with:

- **`ui-ux-pro-max`** — Use design intelligence to fix issues found during testing
- **`docx`** — Generate formal Word reports for stakeholders
- **`diagram-creator`** — Create user flow diagrams showing problem areas
- **`playwright-recording`** — Record test sessions for evidence

## Examples

### Example 1: E-commerce Checkout Audit

**User request:** "Test the checkout flow of my e-commerce site at https://shop.example.com"

**Workflow:**
1. Navigate to checkout page
2. Test form accessibility (labels, errors, required fields)
3. Test keyboard navigation through form
4. Check contrast ratios
5. Test responsiveness on mobile
6. Evaluate progress indicators
7. Generate report focusing on checkout-specific issues

### Example 2: Dashboard UX Review

**User request:** "Review the UX of my admin dashboard"

**Workflow:**
1. Screenshot main dashboard view
2. Test navigation patterns
3. Evaluate information density
4. Check data visualization accessibility
5. Test filtering/search functionality
6. Assess empty states
7. Generate comprehensive report

### Example 3: Mobile App Interface Audit

**User request:** "Check the accessibility of my React Native app"

**Workflow:**
1. Examine source code for accessibility patterns
2. Check for accessibilityLabel usage
3. Verify touch target sizes
4. Review color contrast in design system
5. Test dynamic type support
6. Generate mobile-specific report

## Tips for Effective Testing

1. **Test real user flows** — Don't just check individual pages; test complete tasks
2. **Use real data** — Test with realistic content lengths and edge cases
3. **Think like a user** — What would confuse a first-time visitor?
4. **Document everything** — Screenshots, evidence, specific examples
5. **Prioritize ruthlessly** — Focus on critical and major issues first
6. **Be constructive** — Frame issues as opportunities for improvement
7. **Consider context** — A B2B dashboard has different needs than a consumer app

## Anti-Patterns to Avoid

- **Don't be overly critical** — Balance criticism with praise for good design
- **Don't ignore context** — A "violation" might be intentional for the target audience
- **Don't skip manual testing** — Automated checks miss nuanced UX issues
- **Don't focus only on violations** — Also highlight what's working well
- **Don't use jargon** — Write recommendations in plain language
- **Don't make assumptions** — Ask clarifying questions if context is unclear
