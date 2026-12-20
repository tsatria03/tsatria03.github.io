---
name: feedback_no_separate_asset_files
description: Keep the site hand-written static HTML; embed CSS and JS inline
metadata:
  type: feedback
---

The site is hand-written static HTML with no CSS files, no JS files, and no
build step. Tony prefers to keep it that way.

**Why:** It is simple, screen-reader friendly, and has nothing to break or build.
Tony asked whether CSS and JS can be embedded directly in the HTML, confirming
the no-separate-files preference.

**How to apply:** When styling, scripting, a favicon, or similar is needed, embed
it inline (a `<style>` or `<script>` element, inline `style` attributes, or a
data-URI favicon) rather than adding separate asset files, unless Tony asks
otherwise.
