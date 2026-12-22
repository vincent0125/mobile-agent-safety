# Upstream

The agent is built on an open-source phone-automation engine. Fixes that are general (not specific to our product) are offered back to that project.

- Merged 2026-12-22: https://github.com/wangzan101/Mika/pull/1529 — do not tap through the on-screen keyboard: when the point (or element) to tap is hidden behind the keyboard, nothing is tapped and the agent is told to hide the keyboard first, instead of pressing whatever key lies underneath. The maintainer extended it to all touch paths.
- Open pull request: https://github.com/wangzan101/Mika/pull/1551 — when typed text reads back wrong, clear the field until it reads back empty before typing again, instead of typing on top of the wrong text.
