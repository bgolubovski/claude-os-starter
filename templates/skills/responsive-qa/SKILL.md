---
name: responsive-qa
description: Pre-ship visual QA for any web UI change - verify mobile, tablet, and desktop rendering before pushing. Use before shipping any UI/CSS change, or when the user asks "check mobile", "responsive check", or reports layout issues.
---

# Responsive QA

Run this before shipping ANY user-facing UI change. Mobile regressions are among the most common post-ship failures.

1. Start the project's dev/preview server (use `.claude/launch.json` config if present).
2. For each changed page/component, check three viewports via the preview tools:
   - Mobile 375x812, tablet 768x1024, desktop 1280x800
3. At each viewport: screenshot, and inspect the specific elements touched by the change (use element inspection for computed styles - do not judge colors/spacing from screenshots alone).
4. Check for the classic failures: horizontal overflow, overlapping elements, text truncation, touch targets under 40px, images not scaling, fixed elements covering content, modals unusable on mobile.
5. If dark mode is supported, spot-check it.
6. Report a pass/fail per viewport with screenshots of any failure. Fix failures before pushing - never ship with a known mobile break.
