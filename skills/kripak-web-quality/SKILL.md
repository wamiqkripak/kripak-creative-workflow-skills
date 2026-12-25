---
name: kripak-web-quality
description: Review accessibility, responsiveness, functionality and browser performance with reproducible evidence before web release.
---

# Web quality review

## Inputs

Identify the target implementation, supported browsers and devices, key journeys, safe test environment, and any release or performance requirements. Inspect the actual project dependencies before applying framework advice.

## Workflow

1. Define expected outcomes for key journeys. Include a normal path, failure path, and applicable keyboard, touch and reduced-motion behavior. Test only accounts and data authorized for the task.
2. Run existing checks such as build, typecheck, lint and tests. Treat compilation as one signal, not a substitute for exercising the UI.
3. Inspect representative narrow, medium and wide viewports. Check navigation, semantics, alternative text, input labels, focus order and visibility, contrast, clipping, responsive images, and meaningful dynamic announcements.
4. For React or other interactive frameworks, check excessive client work, repeated requests, large resources, unnecessary re-rendering, and expensive layout or animations. Measure the actual target journey rather than judging performance from code size alone.
5. Reproduce and prioritize defects by impact and likelihood. Attach steps, expected/observed outcomes and a safe test for each critical fix. Rerun the affected journey after the fix.
6. Mark items passed, failed, not applicable or untested. Document the exact review scope, browser/device conditions, build and remaining release blockers.

## Deliver

A factual QA matrix, prioritized issues and repeatable verification steps. Do not claim confidence in untested paths or third-party services. Keep the production deployment separate from a private QA environment.

Primary references: [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills), [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/), [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web), [web.dev](https://web.dev/).
