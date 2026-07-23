<p align="center">
  <img src="https://raw.githubusercontent.com/tailwindlabs/tailwindcss/HEAD/.github/logo-light.svg" alt="Tailwind CSS" width="350">
</p>

<h1 align="center">📘 Learn Tailwind CSS — The Complete Guide</h1>

<p align="center">
  <strong>From Zero to Hero — Everything you need to master Tailwind CSS</strong>
</p>

<p align="center">
  <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind_CSS-v4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"></a>
  <a href="#"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"></a>
  <a href="#"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome"></a>
  <a href="#"><img src="https://img.shields.io/badge/⭐-Star_This_Repo-yellow?style=for-the-badge" alt="Star"></a>
</p>

<p align="center">
  <a href="#-what-is-tailwind-css">What is Tailwind?</a> •
  <a href="#-installation--setup">Installation</a> •
  <a href="#-core-concepts">Core Concepts</a> •
  <a href="#-utility-classes-deep-dive">Utilities</a> •
  <a href="#-responsive-design">Responsive</a> •
  <a href="#-dark-mode">Dark Mode</a> •
  <a href="#-real-world-components">Components</a> •
  <a href="#-resources">Resources</a>
</p>

---

## 📋 Table of Contents

- [What is Tailwind CSS?](#-what-is-tailwind-css)
- [Why Tailwind CSS?](#-why-tailwind-css)
- [Installation & Setup](#-installation--setup)
- [Core Concepts](#-core-concepts)
- [Utility Classes Deep Dive](#-utility-classes-deep-dive)
  - [Layout](#1--layout)
  - [Flexbox & Grid](#2--flexbox--grid)
  - [Spacing](#3--spacing)
  - [Sizing](#4--sizing)
  - [Typography](#5--typography)
  - [Colors & Backgrounds](#6--colors--backgrounds)
  - [Borders](#7--borders)
  - [Effects & Filters](#8--effects--filters)
  - [Transitions & Animations](#9--transitions--animations)
  - [Transforms](#10--transforms)
- [Responsive Design](#-responsive-design)
- [State Variants (Hover, Focus, etc.)](#-state-variants)
- [Dark Mode](#-dark-mode)
- [Customization & Configuration](#%EF%B8%8F-customization--configuration)
- [Tailwind CSS v4 — What's New](#-tailwind-css-v4--whats-new)
- [Real-World Components](#-real-world-components)
- [Best Practices](#-best-practices)
- [Common Mistakes to Avoid](#-common-mistakes-to-avoid)
- [Resources](#-resources)
- [Contributing](#-contributing)

---

## 🌀 What is Tailwind CSS?

**Tailwind CSS** is a **utility-first CSS framework** that provides low-level utility classes to build custom designs directly in your HTML — without writing custom CSS.

Instead of writing this:

```css
/* Traditional CSS */
.card {
  display: flex;
  padding: 1rem;
  background-color: white;
  border-radius: 0.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

You write this:

```html
<!-- Tailwind CSS -->
<div class="flex p-4 bg-white rounded-lg shadow-md">
  <!-- Your content -->
</div>
```

> 💡 **Key Idea**: You compose designs using small, single-purpose utility classes rather than writing custom CSS for every component.

---

## 🤔 Why Tailwind CSS?

| Feature            | Traditional CSS                 | Tailwind CSS                        |
| ------------------ | ------------------------------- | ----------------------------------- |
| **Naming**         | You invent class names          | Use predefined utilities            |
| **File Size**      | Grows with every new style      | Only ships used utilities           |
| **Consistency**    | Manual enforcement              | Built-in design system              |
| **Responsiveness** | Media queries everywhere        | Simple prefix system (`md:`, `lg:`) |
| **Dark Mode**      | Complex implementation          | `dark:` prefix                      |
| **Customization**  | Unlimited but unguided          | Configurable design tokens          |
| **Learning Curve** | Low initially, complex at scale | Moderate initially, fast at scale   |

### ✅ Pros

- ⚡ **Rapid prototyping** — Build UIs incredibly fast
- 🎨 **Design consistency** — Enforced spacing, colors, and typography scale
- 📦 **Tiny production builds** — Tree-shaking removes unused CSS
- 🔧 **Highly customizable** — Extend or override the default theme
- 🧩 **Framework agnostic** — Works with React, Vue, Angular, Svelte, vanilla HTML
- 📱 **Mobile-first responsive** — Built-in breakpoint system

### ⚠️ Cons

- 📝 Long class strings in HTML
- 📚 Initial learning curve for utility names
- 🔄 Requires build step (or use CDN for prototyping)

---

## 🚀 Installation & Setup

### Method 1: Tailwind CLI (Recommended for Beginners)

```bash
# 1. Create your project
mkdir my-project && cd my-project

# 2. Install Tailwind CSS
npm install tailwindcss @tailwindcss/cli

# 3. Create your CSS input file
```

Create `src/input.css`:

```css
@import "tailwindcss";
```

Create `src/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link href="../dist/output.css" rel="stylesheet" />
    <title>My Tailwind Project</title>
  </head>
  <body class="bg-gray-100 min-h-screen flex items-center justify-center">
    <h1 class="text-4xl font-bold text-blue-600">Hello, Tailwind CSS! 🎉</h1>
  </body>
</html>
```

```bash
# 4. Build your CSS
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
```

---

### Method 2: Using Vite (Recommended for Projects)

```bash
# 1. Create a Vite project
npm create vite@latest my-app -- --template vanilla
cd my-app

# 2. Install Tailwind CSS and the Vite plugin
npm install tailwindcss @tailwindcss/vite

# 3. Configure the Vite plugin
```

Update `vite.config.js`:

```js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

Update `src/style.css`:

```css
@import "tailwindcss";
```

```bash
# 4. Start the dev server
npm run dev
```

---

### Method 3: CDN (Quick Prototyping Only)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <script src="https://cdn.tailwindcss.com"></script>
    <title>Quick Prototype</title>
  </head>
  <body
    class="bg-slate-900 text-white min-h-screen flex items-center justify-center"
  >
    <h1
      class="text-5xl font-extrabold bg-gradient-to-r from-cyan-400 to-blue-500 bg-clip-text text-transparent"
    >
      Hello Tailwind! 🚀
    </h1>
  </body>
</html>
```

> ⚠️ **Warning**: The CDN is for development/prototyping only. Don't use it in production.

---

### Method 4: Framework Integration

<details>
<summary><strong>🔵 Next.js (App Router)</strong></summary>

```bash
npx create-next-app@latest my-app
# Select "Yes" when asked about Tailwind CSS
cd my-app && npm run dev
```

</details>

<details>
<summary><strong>🟢 Vue.js (Vite)</strong></summary>

```bash
npm create vite@latest my-vue-app -- --template vue
cd my-vue-app
npm install tailwindcss @tailwindcss/vite
```

Update `vite.config.js`:

```js
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [vue(), tailwindcss()],
});
```

Add to your main CSS file:

```css
@import "tailwindcss";
```

</details>

<details>
<summary><strong>🟠 Svelte</strong></summary>

```bash
npx sv create my-svelte-app
cd my-svelte-app
npm install tailwindcss @tailwindcss/vite
```

Update `vite.config.ts`:

```ts
import { defineConfig } from "vite";
import { sveltekit } from "@sveltejs/kit/vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss(), sveltekit()],
});
```

Add to `src/app.css`:

```css
@import "tailwindcss";
```

</details>

<details>
<summary><strong>🔴 Angular</strong></summary>

```bash
ng new my-angular-app
cd my-angular-app
npm install tailwindcss
```

Add to `src/styles.css`:

```css
@import "tailwindcss";
```

</details>

---

## 🧠 Core Concepts

### 1. Utility-First Workflow

Every CSS property has a corresponding utility class:

```
CSS Property          →  Tailwind Class
─────────────────────────────────────────
display: flex         →  flex
padding: 1rem        →  p-4
margin-top: 0.5rem   →  mt-2
font-size: 1.5rem    →  text-2xl
color: #3B82F6       →  text-blue-500
border-radius: 0.5rem →  rounded-lg
```

### 2. The Spacing Scale

Tailwind uses a **consistent spacing scale** where `1 unit = 0.25rem (4px)`:

| Class   | Value      | Pixels  |
| ------- | ---------- | ------- |
| `p-0`   | `0`        | `0px`   |
| `p-px`  | `1px`      | `1px`   |
| `p-0.5` | `0.125rem` | `2px`   |
| `p-1`   | `0.25rem`  | `4px`   |
| `p-2`   | `0.5rem`   | `8px`   |
| `p-3`   | `0.75rem`  | `12px`  |
| `p-4`   | `1rem`     | `16px`  |
| `p-5`   | `1.25rem`  | `20px`  |
| `p-6`   | `1.5rem`   | `24px`  |
| `p-8`   | `2rem`     | `32px`  |
| `p-10`  | `2.5rem`   | `40px`  |
| `p-12`  | `3rem`     | `48px`  |
| `p-16`  | `4rem`     | `64px`  |
| `p-20`  | `5rem`     | `80px`  |
| `p-24`  | `6rem`     | `96px`  |
| `p-32`  | `8rem`     | `128px` |
| `p-40`  | `10rem`    | `160px` |
| `p-48`  | `12rem`    | `192px` |
| `p-56`  | `14rem`    | `224px` |
| `p-64`  | `16rem`    | `256px` |
| `p-72`  | `18rem`    | `288px` |
| `p-80`  | `20rem`    | `320px` |
| `p-96`  | `24rem`    | `384px` |

### 3. The Color System

Tailwind provides a comprehensive color palette with **shades from 50 to 950**:

```
Color     50    100   200   300   400   500   600   700   800   900   950
─────────────────────────────────────────────────────────────────────────
slate     ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
gray      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
red       ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
orange    ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
amber     ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
yellow    ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
lime      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
green     ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
emerald   ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
teal      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
cyan      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
sky       ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
blue      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
indigo    ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
violet    ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
purple    ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
fuchsia   ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
pink      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
rose      ░░░   ░░░   ░░▓   ▓▓▓   ▓▓▓   ███   ███   ███   ███   ███   ███
```

**Usage pattern**: `{property}-{color}-{shade}`

```html
<p class="text-blue-500">Blue text</p>
<div class="bg-emerald-100">Light green background</div>
<button class="border-purple-600">Purple border</button>
```

### 4. Arbitrary Values

Use square brackets `[]` for any custom value not in the default scale:

```html
<div class="w-[137px]">Custom width</div>
<div class="bg-[#1a1a2e]">Custom color</div>
<div class="text-[clamp(1rem,2.5vw,2rem)]">Fluid typography</div>
<div class="grid-cols-[200px_1fr_200px]">Custom grid</div>
<div class="top-[calc(100%-2rem)]">Calculated position</div>
```

### 5. Important Modifier

Prefix any utility with `!` to apply `!important`:

```html
<div class="!text-red-500">This text is always red</div>
```

### 6. Negative Values

Use the minus `-` prefix for negative values:

```html
<div class="-mt-4">Negative top margin</div>
<div class="-translate-x-1/2">Negative translate</div>
<div class="-rotate-45">Negative rotation</div>
```

---

## 🎯 Utility Classes Deep Dive

### 1. 📐 Layout

#### Display

| Class          | CSS                     |
| -------------- | ----------------------- |
| `block`        | `display: block`        |
| `inline-block` | `display: inline-block` |
| `inline`       | `display: inline`       |
| `flex`         | `display: flex`         |
| `inline-flex`  | `display: inline-flex`  |
| `grid`         | `display: grid`         |
| `inline-grid`  | `display: inline-grid`  |
| `hidden`       | `display: none`         |
| `table`        | `display: table`        |
| `contents`     | `display: contents`     |

#### Position

| Class      | CSS                  |
| ---------- | -------------------- |
| `static`   | `position: static`   |
| `relative` | `position: relative` |
| `absolute` | `position: absolute` |
| `fixed`    | `position: fixed`    |
| `sticky`   | `position: sticky`   |

#### Position Values (Top, Right, Bottom, Left)

```html
<div class="absolute top-0 left-0">Top-left corner</div>
<div class="absolute inset-0">Fill parent</div>
<div class="absolute inset-x-0 bottom-0">Full-width at bottom</div>
<div class="absolute inset-y-0 right-0">Full-height on right</div>
```

#### Z-Index

```html
<div class="z-0">z-index: 0</div>
<div class="z-10">z-index: 10</div>
<div class="z-20">z-index: 20</div>
<div class="z-30">z-index: 30</div>
<div class="z-40">z-index: 40</div>
<div class="z-50">z-index: 50</div>
<div class="z-auto">z-index: auto</div>
```

#### Overflow

```html
<div class="overflow-auto">Scroll when needed</div>
<div class="overflow-hidden">Hide overflow</div>
<div class="overflow-scroll">Always show scrollbar</div>
<div class="overflow-visible">Show overflow</div>
<div class="overflow-x-auto">Horizontal scroll</div>
<div class="overflow-y-hidden">Hide vertical overflow</div>
```

#### Container

```html
<div class="container mx-auto px-4">
  <!-- Responsive max-width container -->
</div>
```

---

### 2. 📦 Flexbox & Grid

#### Flexbox

```html
<!-- Direction -->
<div class="flex flex-row">Horizontal (default)</div>
<div class="flex flex-col">Vertical</div>
<div class="flex flex-row-reverse">Reversed horizontal</div>
<div class="flex flex-col-reverse">Reversed vertical</div>

<!-- Wrap -->
<div class="flex flex-wrap">Allow wrapping</div>
<div class="flex flex-nowrap">No wrapping</div>
<div class="flex flex-wrap-reverse">Reversed wrapping</div>

<!-- Justify Content (main axis) -->
<div class="flex justify-start">Start</div>
<div class="flex justify-center">Center</div>
<div class="flex justify-end">End</div>
<div class="flex justify-between">Space between</div>
<div class="flex justify-around">Space around</div>
<div class="flex justify-evenly">Space evenly</div>

<!-- Align Items (cross axis) -->
<div class="flex items-start">Align top</div>
<div class="flex items-center">Align center</div>
<div class="flex items-end">Align bottom</div>
<div class="flex items-stretch">Stretch (default)</div>
<div class="flex items-baseline">Align baseline</div>

<!-- Gap -->
<div class="flex gap-4">Gap on all sides</div>
<div class="flex gap-x-4">Horizontal gap</div>
<div class="flex gap-y-2">Vertical gap</div>
```

**Flex Item Properties:**

```html
<!-- Flex Grow / Shrink / Basis -->
<div class="flex-1">Grow and shrink (1 1 0%)</div>
<div class="flex-auto">Grow and shrink (1 1 auto)</div>
<div class="flex-initial">Shrink only (0 1 auto)</div>
<div class="flex-none">Don't grow or shrink</div>

<!-- Order -->
<div class="order-first">-9999</div>
<div class="order-last">9999</div>
<div class="order-1">order: 1</div>
<div class="order-2">order: 2</div>

<!-- Self Alignment -->
<div class="self-auto">auto</div>
<div class="self-start">flex-start</div>
<div class="self-center">center</div>
<div class="self-end">flex-end</div>
<div class="self-stretch">stretch</div>
```

#### CSS Grid

```html
<!-- Grid Template Columns -->
<div class="grid grid-cols-1">1 column</div>
<div class="grid grid-cols-2">2 columns</div>
<div class="grid grid-cols-3">3 columns</div>
<div class="grid grid-cols-4">4 columns</div>
<div class="grid grid-cols-6">6 columns</div>
<div class="grid grid-cols-12">12 columns</div>
<div class="grid grid-cols-none">No columns</div>

<!-- Grid Template Rows -->
<div class="grid grid-rows-1">1 row</div>
<div class="grid grid-rows-3">3 rows</div>
<div class="grid grid-rows-6">6 rows</div>

<!-- Column Span -->
<div class="col-span-1">Span 1 column</div>
<div class="col-span-2">Span 2 columns</div>
<div class="col-span-full">Span all columns</div>
<div class="col-start-2 col-end-4">Start at 2, end at 4</div>

<!-- Row Span -->
<div class="row-span-2">Span 2 rows</div>
<div class="row-span-full">Span all rows</div>

<!-- Gap -->
<div class="grid gap-4">Equal gap</div>
<div class="grid gap-x-8 gap-y-4">Different gaps</div>

<!-- Auto Flow -->
<div class="grid grid-flow-row">Row flow</div>
<div class="grid grid-flow-col">Column flow</div>
<div class="grid grid-flow-dense">Dense packing</div>
```

**Common Grid Layouts:**

```html
<!-- Responsive card grid -->
<div
  class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"
>
  <div>Card 1</div>
  <div>Card 2</div>
  <div>Card 3</div>
  <div>Card 4</div>
</div>

<!-- Sidebar layout -->
<div class="grid grid-cols-[250px_1fr] gap-4">
  <aside>Sidebar</aside>
  <main>Content</main>
</div>

<!-- Holy grail layout -->
<div class="grid grid-rows-[auto_1fr_auto] min-h-screen">
  <header>Header</header>
  <main class="grid grid-cols-[200px_1fr_200px]">
    <nav>Nav</nav>
    <article>Main</article>
    <aside>Sidebar</aside>
  </main>
  <footer>Footer</footer>
</div>
```

---

### 3. 📏 Spacing

#### Padding

```html
<!-- All sides -->
<div class="p-4">1rem padding all sides</div>

<!-- Individual sides -->
<div class="pt-4">padding-top</div>
<div class="pr-4">padding-right</div>
<div class="pb-4">padding-bottom</div>
<div class="pl-4">padding-left</div>

<!-- Axis -->
<div class="px-4">padding left + right</div>
<div class="py-4">padding top + bottom</div>
```

#### Margin

```html
<!-- All sides -->
<div class="m-4">1rem margin all sides</div>

<!-- Individual sides -->
<div class="mt-4">margin-top</div>
<div class="mr-4">margin-right</div>
<div class="mb-4">margin-bottom</div>
<div class="ml-4">margin-left</div>

<!-- Axis -->
<div class="mx-4">margin left + right</div>
<div class="my-4">margin top + bottom</div>

<!-- Auto (centering) -->
<div class="mx-auto">Horizontally centered</div>
<div class="ml-auto">Push to the right</div>

<!-- Negative margins -->
<div class="-mt-4">Negative top margin</div>
```

#### Space Between (Child Spacing)

```html
<!-- Horizontal spacing between children -->
<div class="flex space-x-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<!-- Vertical spacing between children -->
<div class="flex flex-col space-y-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

> 💡 **Tip**: Prefer `gap` over `space-x/y` when using Flexbox or Grid — it handles wrapping better.

---

### 4. 📐 Sizing

#### Width

| Class           | CSS                         |
| --------------- | --------------------------- |
| `w-0`           | `width: 0`                  |
| `w-1` to `w-96` | `width: 0.25rem` to `24rem` |
| `w-auto`        | `width: auto`               |
| `w-1/2`         | `width: 50%`                |
| `w-1/3`         | `width: 33.333%`            |
| `w-2/3`         | `width: 66.667%`            |
| `w-1/4`         | `width: 25%`                |
| `w-3/4`         | `width: 75%`                |
| `w-full`        | `width: 100%`               |
| `w-screen`      | `width: 100vw`              |
| `w-svw`         | `width: 100svw`             |
| `w-lvw`         | `width: 100lvw`             |
| `w-dvw`         | `width: 100dvw`             |
| `w-min`         | `width: min-content`        |
| `w-max`         | `width: max-content`        |
| `w-fit`         | `width: fit-content`        |

#### Height

| Class               | CSS                          |
| ------------------- | ---------------------------- |
| `h-0`               | `height: 0`                  |
| `h-1` to `h-96`     | `height: 0.25rem` to `24rem` |
| `h-auto`            | `height: auto`               |
| `h-1/2` to `h-full` | `height: 50%` to `100%`      |
| `h-screen`          | `height: 100vh`              |
| `h-svh`             | `height: 100svh`             |
| `h-lvh`             | `height: 100lvh`             |
| `h-dvh`             | `height: 100dvh`             |
| `h-min`             | `height: min-content`        |
| `h-max`             | `height: max-content`        |
| `h-fit`             | `height: fit-content`        |

#### Min/Max Width & Height

```html
<div class="min-w-0">min-width: 0</div>
<div class="min-w-full">min-width: 100%</div>
<div class="max-w-sm">max-width: 24rem</div>
<div class="max-w-md">max-width: 28rem</div>
<div class="max-w-lg">max-width: 32rem</div>
<div class="max-w-xl">max-width: 36rem</div>
<div class="max-w-2xl">max-width: 42rem</div>
<div class="max-w-4xl">max-width: 56rem</div>
<div class="max-w-7xl">max-width: 80rem</div>
<div class="max-w-full">max-width: 100%</div>
<div class="max-w-prose">max-width: 65ch (ideal for reading)</div>
<div class="max-w-screen-xl">max-width: 1280px</div>

<div class="min-h-screen">min-height: 100vh</div>
<div class="max-h-64">max-height: 16rem</div>
```

#### Size (Width + Height together)

```html
<div class="size-4">width: 1rem; height: 1rem</div>
<div class="size-8">width: 2rem; height: 2rem</div>
<div class="size-full">width: 100%; height: 100%</div>
```

---

### 5. ✍️ Typography

#### Font Family

```html
<p class="font-sans">System sans-serif font</p>
<p class="font-serif">Serif font</p>
<p class="font-mono">Monospace font</p>
```

#### Font Size

| Class       | Size       | Line Height |
| ----------- | ---------- | ----------- |
| `text-xs`   | `0.75rem`  | `1rem`      |
| `text-sm`   | `0.875rem` | `1.25rem`   |
| `text-base` | `1rem`     | `1.5rem`    |
| `text-lg`   | `1.125rem` | `1.75rem`   |
| `text-xl`   | `1.25rem`  | `1.75rem`   |
| `text-2xl`  | `1.5rem`   | `2rem`      |
| `text-3xl`  | `1.875rem` | `2.25rem`   |
| `text-4xl`  | `2.25rem`  | `2.5rem`    |
| `text-5xl`  | `3rem`     | `1`         |
| `text-6xl`  | `3.75rem`  | `1`         |
| `text-7xl`  | `4.5rem`   | `1`         |
| `text-8xl`  | `6rem`     | `1`         |
| `text-9xl`  | `8rem`     | `1`         |

#### Font Weight

| Class             | Weight |
| ----------------- | ------ |
| `font-thin`       | `100`  |
| `font-extralight` | `200`  |
| `font-light`      | `300`  |
| `font-normal`     | `400`  |
| `font-medium`     | `500`  |
| `font-semibold`   | `600`  |
| `font-bold`       | `700`  |
| `font-extrabold`  | `800`  |
| `font-black`      | `900`  |

#### Text Styling

```html
<!-- Color -->
<p class="text-gray-900">Dark text</p>
<p class="text-gray-500">Muted text</p>
<p class="text-blue-600">Blue text</p>

<!-- Alignment -->
<p class="text-left">Left aligned</p>
<p class="text-center">Center aligned</p>
<p class="text-right">Right aligned</p>
<p class="text-justify">Justified text</p>

<!-- Decoration -->
<p class="underline">Underlined</p>
<p class="overline">Overlined</p>
<p class="line-through">Strikethrough</p>
<p class="no-underline">No underline</p>
<p class="underline decoration-wavy decoration-red-500">Wavy red underline</p>
<p class="underline decoration-4 underline-offset-4">Thick offset underline</p>

<!-- Transform -->
<p class="uppercase">UPPERCASE</p>
<p class="lowercase">lowercase</p>
<p class="capitalize">Capitalize Each Word</p>
<p class="normal-case">Normal case</p>

<!-- Style -->
<p class="italic">Italic text</p>
<p class="not-italic">Normal text</p>

<!-- Line Height (Leading) -->
<p class="leading-none">line-height: 1</p>
<p class="leading-tight">line-height: 1.25</p>
<p class="leading-snug">line-height: 1.375</p>
<p class="leading-normal">line-height: 1.5</p>
<p class="leading-relaxed">line-height: 1.625</p>
<p class="leading-loose">line-height: 2</p>

<!-- Letter Spacing (Tracking) -->
<p class="tracking-tighter">-0.05em</p>
<p class="tracking-tight">-0.025em</p>
<p class="tracking-normal">0em</p>
<p class="tracking-wide">0.025em</p>
<p class="tracking-wider">0.05em</p>
<p class="tracking-widest">0.1em</p>

<!-- Word Break / Overflow -->
<p class="truncate">Truncate with ellipsis...</p>
<p class="text-ellipsis overflow-hidden">Text ellipsis</p>
<p class="text-clip overflow-hidden">Text clip</p>
<p class="break-words">Break long words</p>
<p class="break-all">Break all characters</p>

<!-- Whitespace -->
<p class="whitespace-normal">Normal wrapping</p>
<p class="whitespace-nowrap">No wrapping</p>
<p class="whitespace-pre">Preserve whitespace</p>
<p class="whitespace-pre-line">Preserve newlines</p>
<p class="whitespace-pre-wrap">Preserve whitespace + wrap</p>

<!-- Line Clamp -->
<p class="line-clamp-1">Single line truncation</p>
<p class="line-clamp-2">Two line truncation</p>
<p class="line-clamp-3">Three line truncation</p>
```

---

### 6. 🎨 Colors & Backgrounds

#### Text & Background Colors

```html
<!-- Text Colors -->
<p class="text-black">Black</p>
<p class="text-white">White</p>
<p class="text-transparent">Transparent</p>
<p class="text-current">Current color</p>
<p class="text-inherit">Inherited color</p>

<!-- Background Colors -->
<div class="bg-white">White background</div>
<div class="bg-black">Black background</div>
<div class="bg-transparent">Transparent background</div>
<div class="bg-slate-100">Light slate</div>
<div class="bg-blue-500">Blue</div>
```

#### Opacity

```html
<!-- Element Opacity -->
<div class="opacity-0">Invisible</div>
<div class="opacity-25">25% visible</div>
<div class="opacity-50">50% visible</div>
<div class="opacity-75">75% visible</div>
<div class="opacity-100">Fully visible</div>

<!-- Color Opacity (using slash syntax) -->
<div class="bg-blue-500/50">50% opacity blue background</div>
<div class="text-red-600/75">75% opacity red text</div>
<div class="border-green-500/30">30% opacity green border</div>
```

#### Gradients

```html
<!-- Linear Gradients -->
<div class="bg-gradient-to-r from-cyan-500 to-blue-500">Left to right</div>
<div class="bg-gradient-to-l from-cyan-500 to-blue-500">Right to left</div>
<div class="bg-gradient-to-t from-cyan-500 to-blue-500">Bottom to top</div>
<div class="bg-gradient-to-b from-cyan-500 to-blue-500">Top to bottom</div>
<div class="bg-gradient-to-br from-cyan-500 to-blue-500">
  Top-left to bottom-right
</div>
<div class="bg-gradient-to-tr from-pink-500 to-yellow-500">
  Bottom-left to top-right
</div>

<!-- Three-color gradient with via -->
<div class="bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500">
  Three-color gradient
</div>

<!-- Gradient with transparency -->
<div class="bg-gradient-to-t from-black/80 to-transparent">
  Fade to transparent (overlay)
</div>

<!-- Gradient Text -->
<h1
  class="bg-gradient-to-r from-purple-400 via-pink-500 to-red-500 bg-clip-text text-transparent text-5xl font-bold"
>
  Gradient Text
</h1>
```

#### Background Properties

```html
<!-- Background Size -->
<div class="bg-cover">Cover</div>
<div class="bg-contain">Contain</div>
<div class="bg-auto">Auto</div>

<!-- Background Position -->
<div class="bg-center">Center</div>
<div class="bg-top">Top</div>
<div class="bg-bottom">Bottom</div>
<div class="bg-left">Left</div>
<div class="bg-right">Right</div>

<!-- Background Repeat -->
<div class="bg-repeat">Repeat</div>
<div class="bg-no-repeat">No repeat</div>
<div class="bg-repeat-x">Repeat X</div>
<div class="bg-repeat-y">Repeat Y</div>

<!-- Background Attachment -->
<div class="bg-fixed">Fixed (parallax effect)</div>
<div class="bg-local">Local</div>
<div class="bg-scroll">Scroll</div>
```

---

### 7. 🔲 Borders

```html
<!-- Border Width -->
<div class="border">1px border all sides</div>
<div class="border-0">No border</div>
<div class="border-2">2px border</div>
<div class="border-4">4px border</div>
<div class="border-8">8px border</div>
<div class="border-t-2">Top border only</div>
<div class="border-r-2">Right border only</div>
<div class="border-b-2">Bottom border only</div>
<div class="border-l-4">Left border (accent style)</div>

<!-- Border Color -->
<div class="border border-gray-300">Gray border</div>
<div class="border border-blue-500">Blue border</div>
<div class="border border-transparent">Transparent border</div>

<!-- Border Style -->
<div class="border-solid">Solid (default)</div>
<div class="border-dashed">Dashed</div>
<div class="border-dotted">Dotted</div>
<div class="border-double">Double</div>
<div class="border-none">None</div>

<!-- Border Radius -->
<div class="rounded-none">No rounding (0)</div>
<div class="rounded-sm">Small (0.125rem)</div>
<div class="rounded">Default (0.25rem)</div>
<div class="rounded-md">Medium (0.375rem)</div>
<div class="rounded-lg">Large (0.5rem)</div>
<div class="rounded-xl">Extra large (0.75rem)</div>
<div class="rounded-2xl">2XL (1rem)</div>
<div class="rounded-3xl">3XL (1.5rem)</div>
<div class="rounded-full">Full (9999px) — circle/pill</div>

<!-- Individual Corner Rounding -->
<div class="rounded-t-lg">Top corners</div>
<div class="rounded-r-lg">Right corners</div>
<div class="rounded-b-lg">Bottom corners</div>
<div class="rounded-l-lg">Left corners</div>
<div class="rounded-tl-lg">Top-left only</div>
<div class="rounded-tr-lg">Top-right only</div>

<!-- Divide (borders between children) -->
<div class="divide-y divide-gray-200">
  <div class="py-2">Item 1</div>
  <div class="py-2">Item 2</div>
  <div class="py-2">Item 3</div>
</div>

<!-- Ring (focus ring / outline) -->
<button class="ring-2 ring-blue-500">Ring outline</button>
<button class="ring-2 ring-offset-2 ring-blue-500">Ring with offset</button>
<input class="focus:ring-2 focus:ring-blue-500 focus:outline-none" />

<!-- Outline -->
<button class="outline outline-2 outline-blue-500">Outline</button>
<button class="outline outline-offset-2 outline-blue-500">
  Outline with offset
</button>
```

---

### 8. ✨ Effects & Filters

#### Box Shadow

```html
<div class="shadow-sm">Small shadow</div>
<div class="shadow">Default shadow</div>
<div class="shadow-md">Medium shadow</div>
<div class="shadow-lg">Large shadow</div>
<div class="shadow-xl">Extra large shadow</div>
<div class="shadow-2xl">2XL shadow</div>
<div class="shadow-inner">Inner shadow</div>
<div class="shadow-none">No shadow</div>

<!-- Colored shadows -->
<div class="shadow-lg shadow-blue-500/50">Blue shadow</div>
<div class="shadow-xl shadow-cyan-500/40">Cyan shadow</div>
```

#### Filters

```html
<!-- Blur -->
<div class="blur-none">No blur</div>
<div class="blur-sm">Small blur</div>
<div class="blur">Default blur (8px)</div>
<div class="blur-md">Medium blur</div>
<div class="blur-lg">Large blur</div>
<div class="blur-xl">Extra large blur</div>
<div class="blur-2xl">2XL blur</div>
<div class="blur-3xl">3XL blur</div>

<!-- Brightness -->
<img class="brightness-50" />
<!-- 50% brightness -->
<img class="brightness-75" />
<!-- 75% brightness -->
<img class="brightness-100" />
<!-- Normal -->
<img class="brightness-125" />
<!-- 125% brightness -->
<img class="brightness-150" />
<!-- 150% brightness -->

<!-- Contrast, Saturate, Grayscale, Sepia, Invert -->
<img class="contrast-125" />
<img class="saturate-150" />
<img class="grayscale" />
<img class="sepia" />
<img class="invert" />

<!-- Backdrop Filter (for glassmorphism!) -->
<div class="backdrop-blur-md bg-white/30">Frosted glass effect</div>
<div class="backdrop-blur-xl bg-black/20 backdrop-saturate-150">
  Glass panel
</div>
```

#### Mix Blend Mode

```html
<div class="mix-blend-multiply">Multiply</div>
<div class="mix-blend-screen">Screen</div>
<div class="mix-blend-overlay">Overlay</div>
<div class="mix-blend-difference">Difference</div>
```

---

### 9. 🎬 Transitions & Animations

#### Transitions

```html
<!-- Transition Properties -->
<div class="transition-all">Transition all properties</div>
<div class="transition-colors">Transition colors only</div>
<div class="transition-opacity">Transition opacity only</div>
<div class="transition-shadow">Transition shadow only</div>
<div class="transition-transform">Transition transform only</div>
<div class="transition-none">No transition</div>

<!-- Duration -->
<div class="transition duration-75">75ms</div>
<div class="transition duration-100">100ms</div>
<div class="transition duration-150">150ms (default)</div>
<div class="transition duration-200">200ms</div>
<div class="transition duration-300">300ms</div>
<div class="transition duration-500">500ms</div>
<div class="transition duration-700">700ms</div>
<div class="transition duration-1000">1000ms</div>

<!-- Timing Function -->
<div class="transition ease-linear">Linear</div>
<div class="transition ease-in">Ease in</div>
<div class="transition ease-out">Ease out</div>
<div class="transition ease-in-out">Ease in-out</div>

<!-- Delay -->
<div class="transition delay-75">75ms delay</div>
<div class="transition delay-100">100ms delay</div>
<div class="transition delay-150">150ms delay</div>
<div class="transition delay-200">200ms delay</div>
<div class="transition delay-300">300ms delay</div>
<div class="transition delay-500">500ms delay</div>
<div class="transition delay-700">700ms delay</div>
<div class="transition delay-1000">1000ms delay</div>
```

**Practical Transition Example:**

```html
<button
  class="bg-blue-500 text-white px-6 py-3 rounded-lg
               transition-all duration-300 ease-in-out
               hover:bg-blue-600 hover:shadow-lg hover:scale-105
               active:scale-95"
>
  Click Me
</button>
```

#### Built-in Animations

```html
<div class="animate-spin">Spinning loader</div>
<div class="animate-ping">Ping effect (notification dot)</div>
<div class="animate-pulse">Pulse (skeleton loading)</div>
<div class="animate-bounce">Bouncing element</div>
<div class="animate-none">No animation</div>
```

**Skeleton Loading Example:**

```html
<div class="animate-pulse flex space-x-4">
  <div class="rounded-full bg-slate-200 h-10 w-10"></div>
  <div class="flex-1 space-y-4 py-1">
    <div class="h-2 bg-slate-200 rounded"></div>
    <div class="space-y-3">
      <div class="grid grid-cols-3 gap-4">
        <div class="h-2 bg-slate-200 rounded col-span-2"></div>
        <div class="h-2 bg-slate-200 rounded col-span-1"></div>
      </div>
      <div class="h-2 bg-slate-200 rounded"></div>
    </div>
  </div>
</div>
```

---

### 10. 🔄 Transforms

```html
<!-- Scale -->
<div class="scale-0">Scale to 0</div>
<div class="scale-50">Scale to 50%</div>
<div class="scale-75">Scale to 75%</div>
<div class="scale-90">Scale to 90%</div>
<div class="scale-95">Scale to 95%</div>
<div class="scale-100">Scale to 100% (normal)</div>
<div class="scale-105">Scale to 105%</div>
<div class="scale-110">Scale to 110%</div>
<div class="scale-125">Scale to 125%</div>
<div class="scale-150">Scale to 150%</div>
<div class="scale-x-50">Scale X only</div>
<div class="scale-y-75">Scale Y only</div>

<!-- Rotate -->
<div class="rotate-0">0 degrees</div>
<div class="rotate-1">1 degree</div>
<div class="rotate-2">2 degrees</div>
<div class="rotate-3">3 degrees</div>
<div class="rotate-6">6 degrees</div>
<div class="rotate-12">12 degrees</div>
<div class="rotate-45">45 degrees</div>
<div class="rotate-90">90 degrees</div>
<div class="rotate-180">180 degrees</div>
<div class="-rotate-45">-45 degrees</div>

<!-- Translate -->
<div class="translate-x-4">Move right 1rem</div>
<div class="-translate-x-4">Move left 1rem</div>
<div class="translate-y-2">Move down 0.5rem</div>
<div class="-translate-y-full">Move up 100%</div>
<div class="translate-x-1/2">Move right 50%</div>

<!-- Skew -->
<div class="skew-x-3">Skew X 3 degrees</div>
<div class="skew-y-6">Skew Y 6 degrees</div>
<div class="-skew-x-12">Skew X -12 degrees</div>

<!-- Transform Origin -->
<div class="origin-center">Center (default)</div>
<div class="origin-top">Top</div>
<div class="origin-top-right">Top right</div>
<div class="origin-right">Right</div>
<div class="origin-bottom-left">Bottom left</div>
```

**Centering with Transform:**

```html
<!-- Absolute center with translate -->
<div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
  Perfectly centered
</div>
```

---

## 📱 Responsive Design

Tailwind uses a **mobile-first** breakpoint system. Styles apply from the specified breakpoint **and up**.

### Breakpoints

| Prefix   | Min Width | CSS                          |
| -------- | --------- | ---------------------------- |
| _(none)_ | `0px`     | Default (mobile)             |
| `sm:`    | `640px`   | `@media (min-width: 640px)`  |
| `md:`    | `768px`   | `@media (min-width: 768px)`  |
| `lg:`    | `1024px`  | `@media (min-width: 1024px)` |
| `xl:`    | `1280px`  | `@media (min-width: 1280px)` |
| `2xl:`   | `1536px`  | `@media (min-width: 1536px)` |

### How It Works

```
Mobile (0px+)  →  sm (640px+)  →  md (768px+)  →  lg (1024px+)  →  xl (1280px+)  →  2xl (1536px+)
```

### Examples

```html
<!-- Font size increases at each breakpoint -->
<h1 class="text-xl sm:text-2xl md:text-3xl lg:text-4xl xl:text-5xl">
  Responsive Heading
</h1>

<!-- Responsive grid: 1 col → 2 cols → 3 cols → 4 cols -->
<div
  class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"
>
  <div>Card</div>
  <div>Card</div>
  <div>Card</div>
  <div>Card</div>
</div>

<!-- Show/hide at breakpoints -->
<div class="hidden md:block">Only visible on medium+ screens</div>
<div class="block md:hidden">Only visible on small screens</div>

<!-- Responsive padding -->
<div class="px-4 sm:px-6 md:px-8 lg:px-12">
  Padding increases with screen size
</div>

<!-- Responsive layout (stack on mobile, side-by-side on desktop) -->
<div class="flex flex-col md:flex-row gap-6">
  <div class="w-full md:w-1/3">Sidebar</div>
  <div class="w-full md:w-2/3">Main Content</div>
</div>

<!-- Responsive margin and text alignment -->
<div class="text-center md:text-left mx-auto md:mx-0">
  Centered on mobile, left-aligned on desktop
</div>
```

### Max-Width Breakpoints (v4)

In Tailwind v4, you can use `max-*` variants:

```html
<div class="max-md:hidden">Hidden on screens smaller than 768px</div>
<div class="max-lg:flex-col">Vertical on screens smaller than 1024px</div>
```

### Custom Breakpoints

In Tailwind v4, you can use arbitrary breakpoints:

```html
<div class="min-[900px]:flex">Flex at 900px+</div>
<div class="max-[600px]:hidden">Hidden below 600px</div>
```

---

## 🎭 State Variants

### Hover, Focus, Active

```html
<!-- Hover -->
<button class="bg-blue-500 hover:bg-blue-700">Hover me</button>
<a class="text-gray-600 hover:text-blue-600 hover:underline">Link</a>

<!-- Focus -->
<input
  class="border focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none"
/>

<!-- Focus Visible (keyboard focus only) -->
<button
  class="focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none"
>
  Keyboard focus only
</button>

<!-- Focus Within (parent when child is focused) -->
<div class="focus-within:ring-2 focus-within:ring-blue-500">
  <input type="text" />
</div>

<!-- Active (while clicking) -->
<button class="bg-blue-500 active:bg-blue-800 active:scale-95">Press me</button>

<!-- Visited -->
<a class="text-blue-600 visited:text-purple-600">Visited link</a>
```

### Group & Peer

```html
<!-- Group: Style children based on parent state -->
<div
  class="group cursor-pointer rounded-lg p-6 bg-white hover:bg-blue-500 transition"
>
  <h3 class="text-gray-900 group-hover:text-white transition">Card Title</h3>
  <p class="text-gray-500 group-hover:text-blue-100 transition">
    Card description
  </p>
  <span class="text-blue-500 group-hover:text-white transition"
    >Read more →</span
  >
</div>

<!-- Named Groups (for nested groups) -->
<div class="group/card">
  <div class="group/button">
    <span
      class="group-hover/card:text-blue-500 group-hover/button:text-red-500"
    >
      Responds to different parent hovers
    </span>
  </div>
</div>

<!-- Peer: Style siblings based on sibling state -->
<div>
  <input type="email" class="peer" placeholder="Email" />
  <p class="invisible peer-invalid:visible text-red-600 text-sm">
    Please enter a valid email
  </p>
</div>

<!-- Peer focus -->
<label class="peer-focus:text-blue-600 peer-focus:font-semibold">Email</label>
```

### Form States

```html
<!-- Disabled -->
<button class="disabled:opacity-50 disabled:cursor-not-allowed" disabled>
  Disabled button
</button>

<!-- Checked -->
<input type="checkbox" class="checked:bg-blue-500" />

<!-- Required -->
<input class="required:border-red-500" required />

<!-- Invalid -->
<input class="invalid:border-red-500 invalid:text-red-600" type="email" />

<!-- Placeholder -->
<input
  class="placeholder:text-gray-400 placeholder:italic"
  placeholder="Search..."
/>

<!-- Read-only -->
<input class="read-only:bg-gray-100" readonly value="Read-only value" />
```

### First, Last, Odd, Even

```html
<ul>
  <li class="first:pt-0 last:pb-0 first:rounded-t-lg last:rounded-b-lg">
    <!-- First and last item styling -->
  </li>
</ul>

<!-- Striped table rows -->
<tr class="odd:bg-white even:bg-gray-50">
  <td>Row content</td>
</tr>

<!-- First/Last of type -->
<div class="first-of-type:mt-0 last-of-type:mb-0">Item</div>
```

### Before & After Pseudo-elements

```html
<!-- Before pseudo-element -->
<span class="before:content-['→'] before:mr-2">Arrow before text</span>

<!-- After pseudo-element -->
<span class="after:content-['*'] after:text-red-500 after:ml-1"
  >Required field</span
>

<!-- Decorative line -->
<h2
  class="after:block after:w-12 after:h-1 after:bg-blue-500 after:mt-2 after:rounded"
>
  Section Title
</h2>

<!-- Empty content (for decorative elements) -->
<div
  class="before:content-[''] before:absolute before:inset-0 before:bg-black/50"
>
  Overlay effect
</div>
```

### Selection & Marker

```html
<!-- Text selection color -->
<p class="selection:bg-purple-300 selection:text-purple-900">
  Select this text to see the custom highlight color
</p>

<!-- List marker style -->
<ul class="marker:text-blue-500 list-disc pl-5">
  <li>Blue bullet point</li>
  <li>Another blue bullet</li>
</ul>
```

### Other Useful Variants

```html
<!-- Dark mode -->
<div class="dark:bg-gray-900 dark:text-white">Dark mode styles</div>

<!-- Print -->
<div class="print:hidden">Hidden when printing</div>

<!-- Portrait / Landscape -->
<div class="portrait:hidden">Hidden in portrait</div>
<div class="landscape:hidden">Hidden in landscape</div>

<!-- Motion preferences -->
<div class="motion-safe:animate-bounce">
  Only animates if user hasn't reduced motion
</div>
<div class="motion-reduce:animate-none">
  No animation for reduced motion preference
</div>

<!-- Right-to-left -->
<div class="rtl:space-x-reverse">Reverses spacing in RTL</div>

<!-- Open (for details/dialog) -->
<details class="open:bg-blue-50">
  <summary>Click to expand</summary>
  Content here
</details>

<!-- Has (parent with specific children) -->
<label class="has-[:checked]:bg-blue-50 has-[:checked]:ring-blue-500">
  <input type="checkbox" />
  <span>Option</span>
</label>
```

---

## 🌙 Dark Mode

### Method 1: Media Strategy (System Preference)

This is the default — it follows the user's OS preference.

```html
<div class="bg-white dark:bg-gray-900">
  <h1 class="text-gray-900 dark:text-white">Hello!</h1>
  <p class="text-gray-600 dark:text-gray-300">This follows system preference</p>
</div>
```

### Method 2: Selector Strategy (Manual Toggle)

In Tailwind v4, configure in your CSS:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Then toggle the `dark` class on the `<html>` element:

```html
<html class="dark">
  <body class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
    <!-- Dark mode content -->
  </body>
</html>
```

### Dark Mode Toggle (JavaScript)

```html
<button id="theme-toggle" class="p-2 rounded-lg bg-gray-200 dark:bg-gray-700">
  <span class="dark:hidden">🌙</span>
  <span class="hidden dark:inline">☀️</span>
</button>

<script>
  const toggle = document.getElementById("theme-toggle");

  // Check saved preference or system preference
  if (
    localStorage.theme === "dark" ||
    (!("theme" in localStorage) &&
      window.matchMedia("(prefers-color-scheme: dark)").matches)
  ) {
    document.documentElement.classList.add("dark");
  }

  toggle.addEventListener("click", () => {
    document.documentElement.classList.toggle("dark");
    localStorage.theme = document.documentElement.classList.contains("dark")
      ? "dark"
      : "light";
  });
</script>
```

### Dark Mode Design Patterns

```html
<!-- Card with dark mode -->
<div
  class="bg-white dark:bg-gray-800 rounded-xl shadow-lg dark:shadow-gray-900/30 p-6
            border border-gray-200 dark:border-gray-700"
>
  <h3 class="text-gray-900 dark:text-white font-semibold">Card Title</h3>
  <p class="text-gray-600 dark:text-gray-400 mt-2">Card description text</p>
  <button
    class="mt-4 bg-blue-500 dark:bg-blue-600 text-white px-4 py-2 rounded-lg
                 hover:bg-blue-600 dark:hover:bg-blue-700"
  >
    Action
  </button>
</div>
```

---

## ⚙️ Customization & Configuration

### Tailwind CSS v4 (CSS-based Configuration)

In v4, configuration is done in CSS instead of `tailwind.config.js`:

```css
@import "tailwindcss";

/* ── Custom Theme ── */
@theme {
  /* Colors */
  --color-primary-50: #eff6ff;
  --color-primary-100: #dbeafe;
  --color-primary-200: #bfdbfe;
  --color-primary-300: #93c5fd;
  --color-primary-400: #60a5fa;
  --color-primary-500: #3b82f6;
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;
  --color-primary-800: #1e40af;
  --color-primary-900: #1e3a8a;
  --color-primary-950: #172554;

  /* Fonts */
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-heading: "Outfit", ui-sans-serif, system-ui, sans-serif;

  /* Custom Spacing */
  --spacing-128: 32rem;
  --spacing-144: 36rem;

  /* Border Radius */
  --radius-4xl: 2rem;

  /* Shadows */
  --shadow-soft:
    0 2px 15px -3px rgb(0 0 0 / 0.07), 0 10px 20px -2px rgb(0 0 0 / 0.04);

  /* Breakpoints */
  --breakpoint-xs: 475px;
  --breakpoint-3xl: 1920px;

  /* Animations */
  --animate-fade-in: fade-in 0.5s ease-out;
  --animate-slide-up: slide-up 0.5s ease-out;
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**Usage:**

```html
<h1 class="font-heading text-primary-600">Custom heading</h1>
<div class="w-128 shadow-soft rounded-4xl">Custom card</div>
<div class="animate-fade-in">Fade in animation</div>
<div class="xs:block hidden">Visible on extra-small+</div>
```

### Tailwind CSS v3 (JS-based Configuration)

<details>
<summary><strong>Click to expand v3 config</strong></summary>

```js
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{html,js,jsx,ts,tsx,vue,svelte}"],
  darkMode: "class", // or 'media'
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#eff6ff",
          100: "#dbeafe",
          200: "#bfdbfe",
          300: "#93c5fd",
          400: "#60a5fa",
          500: "#3b82f6",
          600: "#2563eb",
          700: "#1d4ed8",
          800: "#1e40af",
          900: "#1e3a8a",
          950: "#172554",
        },
        brand: "#FF6B35",
      },
      fontFamily: {
        sans: ["Inter", "ui-sans-serif", "system-ui", "sans-serif"],
        heading: ["Outfit", "ui-sans-serif", "system-ui", "sans-serif"],
      },
      spacing: {
        128: "32rem",
        144: "36rem",
      },
      borderRadius: {
        "4xl": "2rem",
      },
      animation: {
        "fade-in": "fadeIn 0.5s ease-out",
        "slide-up": "slideUp 0.5s ease-out",
      },
      keyframes: {
        fadeIn: {
          "0%": { opacity: "0" },
          "100%": { opacity: "1" },
        },
        slideUp: {
          "0%": { opacity: "0", transform: "translateY(20px)" },
          "100%": { opacity: "1", transform: "translateY(0)" },
        },
      },
    },
  },
  plugins: [
    require("@tailwindcss/typography"),
    require("@tailwindcss/forms"),
    require("@tailwindcss/container-queries"),
  ],
};
```

</details>

### Adding Custom Utilities (v4)

```css
@import "tailwindcss";

/* Custom utility using @utility */
@utility text-shadow-sm {
  text-shadow: 0 1px 2px rgb(0 0 0 / 0.1);
}

@utility text-shadow-md {
  text-shadow: 0 2px 4px rgb(0 0 0 / 0.15);
}

@utility text-shadow-lg {
  text-shadow: 0 4px 8px rgb(0 0 0 / 0.2);
}

@utility text-shadow-none {
  text-shadow: none;
}

/* Custom component styles with @apply */
@layer components {
  .btn {
    @apply px-4 py-2 rounded-lg font-semibold transition-all duration-200;
  }
  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600 active:scale-95;
  }
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
}
```

---

## 🆕 Tailwind CSS v4 — What's New

Tailwind CSS v4 introduces significant changes. Here's what's different:

### Key Changes

| Feature               | v3                                    | v4                                 |
| --------------------- | ------------------------------------- | ---------------------------------- |
| **Configuration**     | `tailwind.config.js`                  | CSS-first with `@theme`            |
| **Import**            | `@tailwind base/components/utilities` | `@import "tailwindcss"`            |
| **Engine**            | PostCSS plugin                        | Standalone / Vite plugin / PostCSS |
| **Performance**       | Fast                                  | Up to **10x faster** full builds   |
| **CSS Nesting**       | Required plugin                       | Native support                     |
| **Container Queries** | Plugin required                       | Built-in                           |
| **3D Transforms**     | Not included                          | Built-in                           |
| **`@starting-style`** | Not included                          | Built-in                           |

### New v4 Syntax

```css
/* v3 */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* v4 */
@import "tailwindcss";
```

### CSS-first Configuration

```css
/* v4: Configure directly in CSS */
@import "tailwindcss";

@theme {
  --color-brand: #3b82f6;
  --font-display: "Satoshi", sans-serif;
}
```

### New Features in v4

```html
<!-- Container Queries (built-in) -->
<div class="@container">
  <div class="@sm:flex @md:grid @lg:grid-cols-3">
    Responds to container size, not viewport
  </div>
</div>

<!-- 3D Transforms -->
<div class="rotate-x-45 rotate-y-12 perspective-500">
  3D transformed element
</div>

<!-- not-* variant -->
<div class="not-first:mt-4">Margin on all except first</div>
<div class="not-last:border-b">Border on all except last</div>

<!-- inert variant -->
<div class="inert:opacity-50 inert:pointer-events-none">
  Inert state styling
</div>

<!-- nth-* variants -->
<div class="nth-3:bg-blue-100">Every 3rd item</div>
<div class="nth-last-2:font-bold">2nd from last</div>

<!-- starting style (for entry animations) -->
<dialog
  class="starting:open:opacity-0 starting:open:scale-95 
               open:opacity-100 open:scale-100
               transition-all duration-300"
>
  Animated dialog
</dialog>
```

---

## 🏗️ Real-World Components

### Navigation Bar

```html
<nav
  class="bg-white/80 backdrop-blur-md border-b border-gray-200 sticky top-0 z-50"
>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex items-center justify-between h-16">
      <!-- Logo -->
      <a
        href="#"
        class="text-xl font-bold bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent"
      >
        Brand
      </a>

      <!-- Navigation Links -->
      <div class="hidden md:flex items-center space-x-8">
        <a
          href="#"
          class="text-gray-600 hover:text-gray-900 transition-colors font-medium"
          >Home</a
        >
        <a
          href="#"
          class="text-gray-600 hover:text-gray-900 transition-colors font-medium"
          >Features</a
        >
        <a
          href="#"
          class="text-gray-600 hover:text-gray-900 transition-colors font-medium"
          >Pricing</a
        >
        <a
          href="#"
          class="text-gray-600 hover:text-gray-900 transition-colors font-medium"
          >About</a
        >
      </div>

      <!-- CTA Button -->
      <div class="flex items-center space-x-4">
        <button
          class="hidden sm:block text-gray-600 hover:text-gray-900 font-medium transition-colors"
        >
          Sign In
        </button>
        <button
          class="bg-blue-600 text-white px-5 py-2 rounded-lg font-medium
                       hover:bg-blue-700 transition-all duration-200 hover:shadow-lg hover:shadow-blue-500/25
                       active:scale-95"
        >
          Get Started
        </button>
      </div>
    </div>
  </div>
</nav>
```

### Hero Section

```html
<section
  class="relative overflow-hidden bg-gradient-to-br from-slate-900 via-blue-900 to-slate-900 min-h-screen flex items-center"
>
  <!-- Background pattern -->
  <div
    class="absolute inset-0 bg-[radial-gradient(circle_at_30%_20%,rgba(59,130,246,0.15),transparent_50%)]"
  ></div>
  <div
    class="absolute inset-0 bg-[radial-gradient(circle_at_70%_80%,rgba(139,92,246,0.1),transparent_50%)]"
  ></div>

  <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 sm:py-32">
    <div class="text-center max-w-4xl mx-auto">
      <!-- Badge -->
      <div
        class="inline-flex items-center px-4 py-1.5 rounded-full bg-blue-500/10 border border-blue-500/20 mb-8"
      >
        <span class="text-blue-400 text-sm font-medium"
          >✨ Introducing v2.0</span
        >
      </div>

      <!-- Heading -->
      <h1
        class="text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-extrabold text-white leading-tight"
      >
        Build Beautiful
        <span
          class="bg-gradient-to-r from-blue-400 via-purple-400 to-pink-400 bg-clip-text text-transparent"
        >
          Interfaces
        </span>
        <br />Faster Than Ever
      </h1>

      <!-- Subheading -->
      <p
        class="mt-6 text-lg sm:text-xl text-gray-300 max-w-2xl mx-auto leading-relaxed"
      >
        The modern utility-first CSS framework that gives you the power to build
        anything without leaving your HTML.
      </p>

      <!-- CTA Buttons -->
      <div
        class="mt-10 flex flex-col sm:flex-row items-center justify-center gap-4"
      >
        <a
          href="#"
          class="w-full sm:w-auto px-8 py-4 bg-blue-600 text-white rounded-xl font-semibold text-lg
                          hover:bg-blue-500 transition-all duration-300 hover:shadow-xl hover:shadow-blue-500/30
                          active:scale-95"
        >
          Get Started Free →
        </a>
        <a
          href="#"
          class="w-full sm:w-auto px-8 py-4 bg-white/10 text-white rounded-xl font-semibold text-lg
                          border border-white/20 hover:bg-white/20 transition-all duration-300
                          backdrop-blur-sm"
        >
          View Demo
        </a>
      </div>

      <!-- Stats -->
      <div class="mt-16 grid grid-cols-3 gap-8 max-w-lg mx-auto">
        <div>
          <div class="text-3xl font-bold text-white">10K+</div>
          <div class="text-gray-400 text-sm mt-1">Developers</div>
        </div>
        <div>
          <div class="text-3xl font-bold text-white">50M+</div>
          <div class="text-gray-400 text-sm mt-1">Downloads</div>
        </div>
        <div>
          <div class="text-3xl font-bold text-white">99%</div>
          <div class="text-gray-400 text-sm mt-1">Satisfaction</div>
        </div>
      </div>
    </div>
  </div>
</section>
```

### Card Component

```html
<div
  class="group bg-white rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300
            border border-gray-100 overflow-hidden hover:-translate-y-1"
>
  <!-- Image -->
  <div class="relative overflow-hidden">
    <img
      src="https://picsum.photos/400/250"
      alt="Card image"
      class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-500"
    />
    <div class="absolute top-3 right-3">
      <span
        class="bg-blue-500 text-white text-xs font-bold px-3 py-1 rounded-full"
        >NEW</span
      >
    </div>
  </div>

  <!-- Content -->
  <div class="p-6">
    <div class="flex items-center gap-2 mb-3">
      <span
        class="text-xs font-medium text-blue-600 bg-blue-50 px-2.5 py-0.5 rounded-full"
        >Design</span
      >
      <span class="text-xs text-gray-400">5 min read</span>
    </div>

    <h3
      class="text-lg font-bold text-gray-900 mb-2 group-hover:text-blue-600 transition-colors"
    >
      Getting Started with Tailwind CSS
    </h3>

    <p class="text-gray-500 text-sm leading-relaxed line-clamp-2">
      Learn how to build modern, responsive websites using the utility-first CSS
      framework that's taking the web development world by storm.
    </p>

    <!-- Footer -->
    <div
      class="flex items-center justify-between mt-5 pt-5 border-t border-gray-100"
    >
      <div class="flex items-center gap-3">
        <img
          src="https://i.pravatar.cc/32"
          alt="Author"
          class="w-8 h-8 rounded-full"
        />
        <span class="text-sm font-medium text-gray-700">John Doe</span>
      </div>
      <a
        href="#"
        class="text-sm font-semibold text-blue-600 hover:text-blue-700 transition-colors"
      >
        Read More →
      </a>
    </div>
  </div>
</div>
```

### Pricing Card

```html
<div
  class="relative bg-gradient-to-br from-blue-600 to-purple-700 rounded-3xl p-8 text-white
            shadow-xl shadow-blue-500/25 overflow-hidden"
>
  <!-- Background decoration -->
  <div
    class="absolute top-0 right-0 w-40 h-40 bg-white/10 rounded-full -translate-y-1/2 translate-x-1/2"
  ></div>

  <!-- Badge -->
  <span
    class="inline-block bg-yellow-400 text-yellow-900 text-xs font-bold px-3 py-1 rounded-full mb-6"
  >
    MOST POPULAR
  </span>

  <!-- Plan Name & Price -->
  <h3 class="text-2xl font-bold">Pro Plan</h3>
  <div class="mt-4 flex items-baseline gap-1">
    <span class="text-5xl font-extrabold">$29</span>
    <span class="text-blue-200">/month</span>
  </div>
  <p class="mt-2 text-blue-200">Perfect for growing businesses</p>

  <!-- Features -->
  <ul class="mt-8 space-y-4">
    <li class="flex items-center gap-3">
      <svg
        class="w-5 h-5 text-green-300 flex-shrink-0"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
        />
      </svg>
      <span>Unlimited projects</span>
    </li>
    <li class="flex items-center gap-3">
      <svg
        class="w-5 h-5 text-green-300 flex-shrink-0"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
        />
      </svg>
      <span>Advanced analytics</span>
    </li>
    <li class="flex items-center gap-3">
      <svg
        class="w-5 h-5 text-green-300 flex-shrink-0"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
        />
      </svg>
      <span>Priority support</span>
    </li>
    <li class="flex items-center gap-3">
      <svg
        class="w-5 h-5 text-green-300 flex-shrink-0"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
        />
      </svg>
      <span>Custom integrations</span>
    </li>
    <li class="flex items-center gap-3">
      <svg
        class="w-5 h-5 text-green-300 flex-shrink-0"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
        />
      </svg>
      <span>API access</span>
    </li>
  </ul>

  <!-- CTA -->
  <button
    class="mt-8 w-full bg-white text-blue-600 py-3 px-6 rounded-xl font-bold
                 hover:bg-blue-50 transition-all duration-200 active:scale-[0.98]"
  >
    Start Free Trial
  </button>
</div>
```

### Form Components

```html
<!-- Modern Form -->
<form class="max-w-md mx-auto space-y-6">
  <!-- Text Input -->
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1.5"
      >Full Name</label
    >
    <input
      type="text"
      placeholder="John Doe"
      class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-gray-50
                  focus:bg-white focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10
                  transition-all duration-200 outline-none
                  placeholder:text-gray-400"
    />
  </div>

  <!-- Email Input -->
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1.5">Email</label>
    <div class="relative">
      <span class="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400"
        >📧</span
      >
      <input
        type="email"
        placeholder="john@example.com"
        class="w-full pl-11 pr-4 py-3 rounded-xl border border-gray-300 bg-gray-50
                    focus:bg-white focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10
                    transition-all duration-200 outline-none
                    placeholder:text-gray-400"
      />
    </div>
  </div>

  <!-- Select -->
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1.5">Role</label>
    <select
      class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-gray-50
                   focus:bg-white focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10
                   transition-all duration-200 outline-none appearance-none cursor-pointer"
    >
      <option>Developer</option>
      <option>Designer</option>
      <option>Product Manager</option>
    </select>
  </div>

  <!-- Textarea -->
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1.5"
      >Message</label
    >
    <textarea
      rows="4"
      placeholder="Tell us about your project..."
      class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-gray-50
                     focus:bg-white focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10
                     transition-all duration-200 outline-none resize-none
                     placeholder:text-gray-400"
    ></textarea>
  </div>

  <!-- Checkbox -->
  <label class="flex items-center gap-3 cursor-pointer group">
    <input
      type="checkbox"
      class="w-5 h-5 rounded border-gray-300 text-blue-600 
                  focus:ring-blue-500/20 focus:ring-4 cursor-pointer"
    />
    <span
      class="text-sm text-gray-600 group-hover:text-gray-900 transition-colors"
    >
      I agree to the Terms and Conditions
    </span>
  </label>

  <!-- Submit Button -->
  <button
    type="submit"
    class="w-full bg-blue-600 text-white py-3.5 px-6 rounded-xl font-semibold
                 hover:bg-blue-700 transition-all duration-200
                 hover:shadow-lg hover:shadow-blue-500/25
                 active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed"
  >
    Submit
  </button>
</form>
```

### Glassmorphism Card

```html
<div class="relative">
  <!-- Background blobs -->
  <div
    class="absolute -top-10 -left-10 w-40 h-40 bg-purple-500 rounded-full mix-blend-multiply filter blur-xl opacity-70 animate-blob"
  ></div>
  <div
    class="absolute -bottom-10 -right-10 w-40 h-40 bg-yellow-500 rounded-full mix-blend-multiply filter blur-xl opacity-70 animate-blob animation-delay-2000"
  ></div>
  <div
    class="absolute -bottom-10 left-20 w-40 h-40 bg-pink-500 rounded-full mix-blend-multiply filter blur-xl opacity-70 animate-blob animation-delay-4000"
  ></div>

  <!-- Glass Card -->
  <div
    class="relative backdrop-blur-lg bg-white/30 rounded-2xl border border-white/20 
              shadow-xl p-8"
  >
    <h3 class="text-2xl font-bold text-gray-900">Glassmorphism</h3>
    <p class="mt-2 text-gray-700">
      A beautiful frosted glass effect using backdrop-blur.
    </p>
    <button
      class="mt-6 px-6 py-2.5 bg-white/50 backdrop-blur-sm rounded-lg font-medium
                   border border-white/30 hover:bg-white/70 transition-all"
    >
      Learn More
    </button>
  </div>
</div>
```

### Footer

```html
<footer class="bg-gray-900 text-gray-300">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
    <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
      <!-- Brand -->
      <div class="col-span-2 md:col-span-1">
        <h2 class="text-white text-xl font-bold">Brand</h2>
        <p class="mt-4 text-sm leading-relaxed">
          Building the future of web development with beautiful, responsive
          design.
        </p>
        <div class="flex gap-4 mt-6">
          <a
            href="#"
            class="w-10 h-10 bg-gray-800 rounded-lg flex items-center justify-center
                            hover:bg-blue-600 transition-colors"
            >𝕏</a
          >
          <a
            href="#"
            class="w-10 h-10 bg-gray-800 rounded-lg flex items-center justify-center
                            hover:bg-blue-600 transition-colors"
            >in</a
          >
          <a
            href="#"
            class="w-10 h-10 bg-gray-800 rounded-lg flex items-center justify-center
                            hover:bg-gray-700 transition-colors"
            >GH</a
          >
        </div>
      </div>

      <!-- Links -->
      <div>
        <h3 class="text-white font-semibold mb-4">Product</h3>
        <ul class="space-y-3 text-sm">
          <li>
            <a href="#" class="hover:text-white transition-colors">Features</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Pricing</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Changelog</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors"
              >Documentation</a
            >
          </li>
        </ul>
      </div>

      <div>
        <h3 class="text-white font-semibold mb-4">Company</h3>
        <ul class="space-y-3 text-sm">
          <li>
            <a href="#" class="hover:text-white transition-colors">About</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Blog</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Careers</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Contact</a>
          </li>
        </ul>
      </div>

      <div>
        <h3 class="text-white font-semibold mb-4">Legal</h3>
        <ul class="space-y-3 text-sm">
          <li>
            <a href="#" class="hover:text-white transition-colors">Privacy</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">Terms</a>
          </li>
          <li>
            <a href="#" class="hover:text-white transition-colors">License</a>
          </li>
        </ul>
      </div>
    </div>

    <!-- Bottom Bar -->
    <div class="mt-12 pt-8 border-t border-gray-800 text-sm text-center">
      © 2025 Brand. All rights reserved.
    </div>
  </div>
</footer>
```

---

## ✅ Best Practices

### 1. 📱 Mobile-First Approach

```html
<!-- ✅ Good: Start mobile, add breakpoints up -->
<div class="text-sm md:text-base lg:text-lg">Responsive text</div>

<!-- ❌ Bad: Desktop-first thinking -->
<div class="text-lg md:text-base sm:text-sm">Responsive text</div>
```

### 2. 🧩 Extract Reusable Components

```html
<!-- ❌ Bad: Repeating the same long class string -->
<button
  class="px-4 py-2 bg-blue-500 text-white rounded-lg font-semibold hover:bg-blue-600 transition"
>
  Button 1
</button>
<button
  class="px-4 py-2 bg-blue-500 text-white rounded-lg font-semibold hover:bg-blue-600 transition"
>
  Button 2
</button>

<!-- ✅ Good: Extract with @apply or component -->
```

```css
/* In your CSS */
@layer components {
  .btn-primary {
    @apply px-4 py-2 bg-blue-500 text-white rounded-lg font-semibold
           hover:bg-blue-600 transition-all duration-200 active:scale-95;
  }
}
```

```html
<button class="btn-primary">Button 1</button>
<button class="btn-primary">Button 2</button>
```

### 3. 🎨 Use the Design System

```html
<!-- ✅ Good: Use Tailwind's spacing scale -->
<div class="p-4 mt-6 gap-8">Consistent spacing</div>

<!-- ❌ Bad: Arbitrary values for common spacing -->
<div class="p-[17px] mt-[23px] gap-[31px]">Inconsistent spacing</div>
```

### 4. 🔄 Use `gap` over `space-x/y`

```html
<!-- ✅ Good: gap works with wrapping -->
<div class="flex flex-wrap gap-4">
  <div>Item</div>
  <div>Item</div>
</div>

<!-- ❌ Less ideal: space-x doesn't handle wrapping well -->
<div class="flex flex-wrap space-x-4">
  <div>Item</div>
  <div>Item</div>
</div>
```

### 5. ♿ Accessibility

```html
<!-- ✅ Good: Visible focus styles for keyboard users -->
<button
  class="focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none"
>
  Accessible button
</button>

<!-- ✅ Good: Screen reader text -->
<button>
  <svg><!-- icon --></svg>
  <span class="sr-only">Close menu</span>
</button>

<!-- ✅ Good: Reduced motion -->
<div class="motion-safe:animate-bounce motion-reduce:animate-none">
  Respects user preferences
</div>
```

### 6. 🏗️ Semantic HTML + Tailwind

```html
<!-- ✅ Good -->
<article class="bg-white rounded-lg p-6">
  <header class="mb-4">
    <h2 class="text-xl font-bold">Title</h2>
    <time class="text-sm text-gray-500">Jan 1, 2025</time>
  </header>
  <p class="text-gray-700">Content</p>
  <footer class="mt-4 pt-4 border-t">
    <a href="#" class="text-blue-600">Read more</a>
  </footer>
</article>
```

---

## ❌ Common Mistakes to Avoid

### 1. Overusing Arbitrary Values

```html
<!-- ❌ Bad -->
<div class="w-[327px] h-[183px] p-[13px] mt-[7px]">
  <!-- ✅ Good: Use the scale -->
  <div class="w-80 h-48 p-3 mt-2"></div>
</div>
```

### 2. Forgetting Responsive Design

```html
<!-- ❌ Bad: Fixed width on all screens -->
<div class="w-[1200px]">Content</div>

<!-- ✅ Good: Responsive max-width -->
<div class="w-full max-w-7xl mx-auto px-4">Content</div>
```

### 3. Too Many `@apply` Rules

```css
/* ❌ Bad: Recreating CSS with @apply defeats the purpose */
.header {
  @apply bg-white shadow-sm p-4;
}
.header-title {
  @apply text-xl font-bold;
}
.header-subtitle {
  @apply text-sm text-gray-500;
}
.header-link {
  @apply text-blue-500 hover:underline;
}

/* ✅ Good: Only extract truly reusable patterns */
.btn {
  @apply px-4 py-2 rounded-lg font-semibold transition-all;
}
```

### 4. Not Using Dark Mode from the Start

```html
<!-- ❌ Bad: Adding dark mode later is painful -->
<div class="bg-white text-gray-900">
  <!-- ✅ Good: Add dark mode from the beginning -->
  <div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white"></div>
</div>
```

### 5. Ignoring Content Paths

```js
// ❌ Bad: Missing content paths = missing utilities (v3)
module.exports = { content: [] };

// ✅ Good: Include all template files
module.exports = { content: ["./src/**/*.{html,js,jsx,ts,tsx}"] };
```

---

## 🧰 Useful Tailwind Plugins

### Official Plugins

| Plugin                             | Description                                     | Install                                |
| ---------------------------------- | ----------------------------------------------- | -------------------------------------- |
| **@tailwindcss/typography**        | Beautiful prose styles for markdown/CMS content | `npm i @tailwindcss/typography`        |
| **@tailwindcss/forms**             | Better default form styles                      | `npm i @tailwindcss/forms`             |
| **@tailwindcss/container-queries** | Container query support (v3)                    | `npm i @tailwindcss/container-queries` |
| **@tailwindcss/aspect-ratio**      | Aspect ratio utilities (v3)                     | `npm i @tailwindcss/aspect-ratio`      |

### Typography Plugin Usage

```css
/* v4 */
@import "tailwindcss";
@plugin "@tailwindcss/typography";
```

```html
<article class="prose prose-lg dark:prose-invert max-w-none">
  <h1>Article Title</h1>
  <p>This paragraph is automatically styled with beautiful typography.</p>
  <ul>
    <li>List items look great too</li>
    <li>No custom CSS needed</li>
  </ul>
  <blockquote>Blockquotes are elegantly styled</blockquote>
  <pre><code>Code blocks work perfectly</code></pre>
</article>
```

---

## 📖 Resources

### Official Resources

| Resource                         | Link                                                                               |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| 📘 Official Documentation        | [tailwindcss.com/docs](https://tailwindcss.com/docs)                               |
| 🎮 Tailwind Play (Online Editor) | [play.tailwindcss.com](https://play.tailwindcss.com)                               |
| 📝 Tailwind Blog                 | [tailwindcss.com/blog](https://tailwindcss.com/blog)                               |
| 🐙 GitHub Repository             | [github.com/tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) |

### Learning Resources

| Resource                                                                   | Description                |
| -------------------------------------------------------------------------- | -------------------------- |
| 🎥 [Tailwind Labs YouTube](https://www.youtube.com/@TailwindLabs)          | Official video tutorials   |
| 🎓 [Tailwind CSS Full Course](https://www.youtube.com/watch?v=lCxcTsOHrjo) | Free comprehensive course  |
| 📚 [Tailwind CSS Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet)   | Quick reference guide      |
| 🔍 [Tailwind CSS Search](https://tailwind.build/classes)                   | Searchable class reference |

### Component Libraries & UI Kits

| Library            | Description                         | Link                                                       |
| ------------------ | ----------------------------------- | ---------------------------------------------------------- |
| 🌸 **DaisyUI**     | Most popular component library      | [daisyui.com](https://daisyui.com)                         |
| 🎨 **Shadcn/UI**   | Copy-paste components for React     | [ui.shadcn.com](https://ui.shadcn.com)                     |
| 🧱 **Headless UI** | Unstyled, accessible components     | [headlessui.com](https://headlessui.com)                   |
| ⚡ **Flowbite**    | Open-source component library       | [flowbite.com](https://flowbite.com)                       |
| 🎯 **Preline UI**  | Open-source components              | [preline.co](https://preline.co)                           |
| 🏔️ **Tailwind UI** | Official premium components         | [tailwindui.com](https://tailwindui.com)                   |
| 🔮 **HyperUI**     | Free Tailwind components            | [hyperui.dev](https://hyperui.dev)                         |
| 🎭 **Meraki UI**   | Beautiful components                | [merakiui.com](https://merakiui.com)                       |
| 🛠️ **Catalyst**    | Application UI kit by Tailwind Labs | [catalyst.tailwindui.com](https://catalyst.tailwindui.com) |

### Tools

| Tool                                | Description                    | Link                                                                                                 |
| ----------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| 🎨 **Tailwind CSS Color Generator** | Custom color palette generator | [uicolors.app](https://uicolors.app/create)                                                          |
| 🌈 **Tailwind Gradient Generator**  | Visual gradient builder        | [tailwindcomponents.com/gradient](https://tailwindcomponents.com/gradient-generator)                 |
| 📏 **Tailwind CSS Converter**       | Convert CSS to Tailwind        | [tailwind-converter.netlify.app](https://tailwind-converter.netlify.app)                             |
| 🎯 **Tailscan**                     | Browser DevTools for Tailwind  | [tailscan.com](https://tailscan.com)                                                                 |
| ✏️ **Tailwind CSS IntelliSense**    | VS Code extension              | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) |

---

## 🗺️ Learning Roadmap

```
🟢 Beginner (Week 1-2)
├── Understand utility-first concept
├── Learn spacing scale (p-*, m-*)
├── Master Flexbox utilities
├── Learn typography utilities
├── Understand the color system
└── Build simple layouts

🟡 Intermediate (Week 3-4)
├── CSS Grid utilities
├── Responsive design (breakpoints)
├── State variants (hover, focus, group)
├── Dark mode implementation
├── Transitions & animations
├── Gradients & effects
└── Build complete pages

🟠 Advanced (Week 5-6)
├── Custom configuration (@theme)
├── Creating plugins
├── Arbitrary values & properties
├── Container queries
├── Performance optimization
├── Component extraction patterns
└── Build production applications

🔴 Expert (Ongoing)
├── Design system architecture
├── Advanced animation patterns
├── Accessibility best practices
├── Build & deploy optimization
├── Contributing to ecosystem
└── Teaching others
```

---

## 🤝 Contributing

Contributions are welcome! If you find errors or want to add more content:

1. **Fork** this repository
2. **Create** a new branch (`git checkout -b feature/improvement`)
3. **Commit** your changes (`git commit -am 'Add new section'`)
4. **Push** to the branch (`git push origin feature/improvement`)
5. **Open** a Pull Request

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use it for learning and teaching!

---

<p align="center">
  <strong>⭐ If this guide helped you, please give it a star!</strong>
</p>

<p align="center">
  Made with ❤️ for the Tailwind CSS community
  By Anis Izri
</p>

<p align="center">
  <a href="#-learn-tailwind-css--the-complete-guide">⬆️ Back to Top</a>
</p>
