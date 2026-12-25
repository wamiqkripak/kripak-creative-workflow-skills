---
name: kripak-scroll-motion
description: Design reversible, accessible scroll-driven product reveals, coordinated product state, and performant browser animation.
---

# Scroll-linked motion

## Inputs

Inspect existing animation and rendering tools, supported devices, content order, product states and motion constraints. Choose one main storytelling sequence.

## Workflow

1. Define a normalized progress value and map it to meaningful states: arrival, reveal, peak and exit. Create an explicit description of the state at 0%, 25%, 50%, 75% and 100%.
2. Derive transforms, visibility, camera and related content from this state. Ensure the same progress always produces the same result, in both directions. Synchronize actual product name, price and selected material or variant through the same data model rather than unrelated timers.
3. Prefer one scroll controller and a measured composition. Keep information and controls accessible without animation. Provide a reduced-motion or static representation with equivalent meaningful content.
4. Bound work per frame, avoid repeated layout calculations, and pause expensive updates when the scene is outside the viewport or the document is hidden. Reuse loaded assets and verify the rendering and texture budget on target hardware.
5. Test the state sequence forward and backward, fast scrolling, jumps, resizing, keyboard and touch interaction, and reduced motion. Compare frame times before and after revisions and verify visual state as well as measurements.

## Deliver

A state diagram, documented progress mapping, understandable implementation, fallback behavior, and repeatable browser QA notes. Report where testing is unavailable rather than promising universal frame rates.

Further reading: [GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/), [Motion](https://motion.dev/docs), [Three.js](https://threejs.org/docs/), [MDN prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion).
