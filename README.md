# SVG Rendering Test

This repo demonstrates the SVG rendering limitation in Sourcegraph.

---

## Test 1: Markdown image syntax (relative path)

![Architecture Diagram](./docs/diagram.svg)

---

## Test 2: Markdown image syntax (without ./)

![Architecture Diagram](docs/diagram.svg)

---

## Test 3: HTML img tag

<img src="./docs/diagram.svg" alt="Architecture Diagram" width="300"/>

---

## Test 4: HTML img tag with absolute path

<img src="docs/diagram.svg" alt="Architecture Diagram" width="300"/>

---

## Test 5: Link instead of embed (WORKAROUND)

Click to view: [Architecture Diagram](./docs/diagram.svg)

---

## Expected Behavior

| Test | GitHub | Sourcegraph |
|------|--------|-------------|
| Test 1-4 (SVG embedded) | ✅ Renders | ❌ Broken image |
| Test 5 (SVG linked) | ✅ Opens file | ✅ Opens and renders |
| Test 6 (PNG embedded) | ✅ Renders | ✅ Renders |

---

## Root Cause

Sourcegraph serves raw files with `Content-Type: text/plain` for security (XSS prevention).  
Browsers refuse to render images when Content-Type says "text".

---

---

## Test 6: PNG comparison (should work)

![Architecture Diagram PNG](./docs/diagram.png)

---

## Test 7: Mermaid diagram (native support)

```mermaid
graph LR
    A[Service A] --> B[Service B]
    B --> C[(Database)]
```

---

## Test 8: Externally hosted SVG (GitHub raw)

![External SVG](https://raw.githubusercontent.com/aditiabhang/svg-test-repo/main/docs/diagram.svg)

---

## Workarounds

1. **Link instead of embed** — SVGs render correctly when opened directly
2. **External hosting** — Use a CDN with proper Content-Type headers
3. **Convert to PNG** — Raster images handle this more gracefully
