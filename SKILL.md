---
name: "miniapp-skill"
description: "Build WeChat mini-programs with Taro/uni-app/native, i18n, package size control, and review compliance. Invoke when user wants to create a mini-program or miniapp."
---

# Miniapp Skill — WeChat Mini-Program Builder

A structured skill for building WeChat mini-programs from scratch, with optional multi-platform support (Alipay, Douyin, Baidu) via Taro or uni-app. Inherits lyj-skill's core frontend rules, adapted for the mini-program runtime.

## Workflow (MANDATORY)

Same as `lyj-skill`. Do NOT skip steps. Do NOT start coding before the plan is confirmed.

### Step 1: Receive the Idea

User describes the mini-program in natural language (usually imprecise). Acknowledge briefly and move to probing.

### Step 2: Multi-Round Probing (Loop Until Saturation)

**CRITICAL RULES — Use the `AskUserQuestion` tool:**
- Every question MUST be multiple-choice (2–4 options), so the user can click to select.
- Ask 1–4 questions per round. Keep each round focused.
- **Keep probing until the specification is "saturated"**.
- When in doubt, ask one more round rather than guessing.

Probe these dimensions across rounds:

| Dimension | What to Cover |
|-----------|---------------|
| **Languages** | Which languages? Default if unspecified. |
| **Pages** | What pages? Tab bar pages vs. subpages? Page hierarchy? |
| **Data** | Mock data, cloud database, external API, or user's backend? |
| **WeChat Features** | Login, payment, subscription messages, location, sharing? Confirm which are needed. |
| **CTA Actions** | What should each button do? If a WeChat open-type is involved (getUserInfo, contact, share), confirm behavior. |
| **Visual Style** | Color palette? Typography? Tab bar style? Custom navigation bar needed? |
| **Framework** | Taro / uni-app / native? If user unsure, recommend based on project complexity and cross-platform needs. |
| **Platforms** | WeChat only? Also Alipay/Douyin/Baidu? Default: WeChat only unless user requests others. |
| **Special Requests** | Any page without custom nav? Any extra features? |

### Step 3: Propose the Delivery Plan

Once saturated, present:

- **Framework** — with rationale for choice
- **Page list** — every page with route (tab bar vs. subpage)
- **Component tree** — shared components and page-specific ones
- **WeChat APIs** — which wx.* APIs will be used
- **Data model** — how data flows
- **Package strategy** — main package vs. subpackages, size estimates

**Do NOT start coding. Wait for user confirmation.**

### Step 4: Confirm

User reviews the plan. Adjust if needed. Only proceed when user says "ok" / "可以" / "开始".

### Step 5: Code

Implement following all constraints below, guided by `karpathy-guidelines`:
- Think before coding — surface assumptions
- Simplicity first — minimum code
- Surgical changes — touch only what's needed
- Goal-driven — verify each step

---

## Core Requirements (Non-Negotiable)

### Inherited from lyj-skill — Adapted for Mini-Program

#### 1. Multi-Language (i18n) — 100% Coverage
- Every text in every page MUST exist in all declared languages.
- Use mini-program i18n patterns: Taro-i18n, uni-app i18n, or custom WXS-based approach.
- Tab bar text, navigation titles, page content — all sync with locale.
- Language switcher must be present and functional.

#### 2. Visual Consistency Across All Pages
Five elements identical across pages:
- **Page title format** — consistent hierarchy
- **Layout logic** — rpx-based spacing, same grid/alignment
- **Brand color system** — same palette, adapted for WeChat design language
- **Font families** — system fonts (mini-program can't load custom web fonts by default)
- **Font sizes** — rpx-scaled uniform scale

#### 3. CTA Buttons Must Have Real Functionality
- Every button triggers a meaningful action.
- WeChat open-type buttons (`open-type="getUserInfo"`, `contact`, `share`, `getPhoneNumber`) must match the actual business need.
- If CTA logic is unclear, **ask the user immediately**.

#### 4. Navigation — Global by Default
- Tab bar (app.json tabBar) on main pages.
- Custom navigation bar if project requires it.
- Present on every page unless user explicitly removes it from a specific page.

#### 5. Responsive — All Devices
- rpx unit for all dimensions — auto-scales across different screen widths.
- Safe area adaptation (iPhone notch, bottom bar).
- Landscape and portrait both considered where applicable.
- No overflow, no clipped content at any screen size.

#### 6. When in Doubt, Ask First
- Any uncertainty must be surfaced before implementation.
- Mirroring `karpathy-guidelines` principle 1.

### Mini-Program Specific Rules

#### 7. Package Size Control — MANDATORY
- **Main package hard limit: 2MB.** Actively track and warn.
- **Total package limit: 20MB** (all subpackages combined).
- Auto-suggest:
  - Subpackage splitting when approaching limits
  - Image compression and external hosting
  - On-demand loading for heavy features
  - Code cleanup for unused dependencies
- When generating code, estimate impact on package size.

#### 8. WeChat Feature Integration
Default integration for common capabilities:
- `wx.login()` / `wx.getUserInfo()` — authentication
- `wx.requestPayment()` — payments (if needed)
- `wx.requestSubscribeMessage()` — subscription messages (if needed)
- `wx.getLocation()` — location (if needed)
- `wx.showShareMenu()` / `onShareAppMessage` — sharing

If user doesn't specify these, ask whether they're needed during probing.

#### 9. Review Compliance
Warn the user about content that may cause WeChat review rejection:
- Inducement to share (诱导分享)
- Virtual goods payments bypassing IAP (虚拟支付违规)
- Category mismatch (类目不符)
- Missing required qualifications for certain categories
- Sensitive content without proper disclaimers

Alert format: `⚠️ Review Risk: [specific concern]`

---

## Default Standards (Unless User Overrides)

| Area | Default |
|------|---------|
| **Accessibility (a11y)** | On — ARIA labels, focus management |
| **Data approach** | User specifies per project |
| **Visual style** | User describes per project |
| **Framework** | Auto-select based on project needs |
| **Platforms** | WeChat only unless user requests multi-platform |
| **Dark mode** | Support `@media (prefers-color-scheme: dark)` in WXSS if user requests |

## Framework Selection Guide

| Scenario | Recommendation |
|----------|---------------|
| Simple, WeChat-only, fast prototype | Native (WXML + WXSS + JS) |
| Medium complexity, React preference | Taro + React |
| Medium complexity, Vue preference | uni-app |
| Multi-platform (Alipay, Douyin, etc.) | Taro or uni-app |
| Complex state management needed | Taro + React + Redux/Zustand |

## Out of Scope

- Mini-games (WeChat mini-game engine, Canvas, physics)
- WeChat Cloud Development (unless user explicitly requests)
- Native plugin development (custom native components)
- Enterprise WeChat (企业微信) specific features
