# CSS Foundations: Selectors & CSS Types

This repository contains a single HTML demo that introduces the core ways CSS is applied to a webpage and how CSS selectors work.

The goal of this file is to help you understand **how CSS finds HTML elements** and **why certain styles override others**, before moving on to layout or advanced styling.

---

## What This Demo Covers

This demo focuses on two foundational ideas:

### 1. Ways to Write CSS

The file demonstrates all three common ways CSS can be applied:

- **External CSS**  
  Styles written in a separate `.css` file and linked in the `<head>`.  
  This is the preferred approach for most real-world projects.

- **Embedded CSS**  
  Styles written inside a `<style>` tag in the HTML file.  
  Useful for quick prototypes or single-page demos.

- **Inline CSS**  
  Styles written directly on an element using the `style` attribute.  
  These have the highest priority but are difficult to maintain at scale.

Seeing all three in one file makes the **cascade and priority rules visible**.

---

### 2. Core CSS Selector Types

The external stylesheet demonstrates common selectors you will use constantly:

- Element selectors (`p`, `section`)
- Class selectors (`.highlight`)
- ID selectors (`#page-title`)
- Descendant selectors (`section p`)
- Child selectors (`nav > ul > li`)
- Attribute selectors (`a[href]`)
- Pseudo-classes (`:hover`)
- Group selectors (`h2, h3`)
- Universal selector (`*`)

Each selector is used intentionally so you can see exactly what it targets.

---

## How to Use This File

1. Open `index.html` in a code editor (VS Code, Phoenix Code, etc.)
2. Read the HTML comments from top to bottom
3. Open the file in a browser
4. Go back and forth between the code and the browser as you read

This file is meant to be:
- edited
- broken
- rebuilt
- experimented with

---

## Suggested Experiments

Try the following as you work through the file:

- Comment out the external stylesheet and refresh
- Remove the embedded `<style>` block and observe what changes
- Remove the inline style and see which rules take over
- Add a new class and write a selector for it
- Change selector order in the CSS file and observe the cascade

If something doesn’t behave the way you expect, inspect:
1. Which selector matches
2. How specific it is
3. Where it appears in the file

---

## What This File Is (and Is Not)

**This is:**
- A learning-focused demo
- A reference for selector syntax
- A way to see the CSS cascade in action

**This is not:**
- A finished design
- A layout exercise
- A framework or template

There is intentionally very little visual styling.

---

## Why This Matters

Understanding selectors and the cascade is essential for:
- writing maintainable CSS
- avoiding unnecessary specificity
- debugging styles efficiently
- working confidently with larger codebases

Strong CSS starts with clear structure and predictable rules.

---

## Next Steps

Once you’re comfortable with:
- how selectors target elements
- how inline, embedded, and external styles interact

you’ll be ready to move into:
- specificity conflicts
- layout systems
- responsive design

This file is the foundation for all of that work.