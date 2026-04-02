# Fraxly Design System & Style Guide

This document outlines the visual design language used throughout the Fraxly codebase.

## 1. Brand Identity
*   **Name:** Fraxly
*   **Core Concept:** Modern, trustworthy, tech-forward marketplace for high-end talent.
*   **Visual Style:** Clean, airy, glassmorphic UI with vibrant gradients.

## 2. Color Palette

### Primary Gradients
Used for branding, logos, and high-emphasis text (`.gradient-text`).
*   **Start:** Purple-600 (`#9333ea`)
*   **Middle:** Indigo-600 (`#4f46e5`)
*   **End:** Blue-600 (`#2563eb`)

### Base Colors (CSS Variables)
*   **Primary (Ring/Focus):** HSL(262, 83%, 58%) &rarr; Vivid Purple
*   **Foreground (Text):** HSL(222.2, 84%, 4.9%) &rarr; Very Dark Blue/Gray (`#020817`)
*   **Background:** White (`#ffffff`)

### UI Colors (Tailwind Utilities)
*   **Body Background:** A subtle gradient mesh.
    *   `slate-50` (#f8fafc)
    *   `purple-50` (#faf5ff)
    *   `indigo-50` (#eef2ff)
*   **Muted Text:** `gray-600` (#4b5563)
*   **Borders:** `gray-200` (#e5e7eb) or White with 20% opacity for glass effects.
*   **Footer:** `gray-900` (#111827)

## 3. Typography

*   **Font Family:** System Default Sans-Serif (SF Pro, Inter, Roboto, Segoe UI).
*   **Scale:**
    *   **Hero Heading:** `text-4xl` (36px) to `text-7xl` (72px) / Weight: ExtraBold (800)
    *   **Section Heading:** `text-4xl` (36px) to `text-5xl` (48px) / Weight: Bold (700)
    *   **Card Heading:** `text-2xl` (24px) / Weight: Bold (700)
    *   **Body Text:** `text-lg` (18px) to `text-xl` (20px) / Weight: Regular (400)
    *   **Buttons/Nav:** `text-sm` (14px) / Weight: Medium (500)

## 4. Visual Effects & Materials

### Glassmorphism (`.glass-effect`)
Used on Cards, Navbar, and Floating Elements.
*   **Background:** White with 80% Opacity (`bg-white/80`)
*   **Blur:** Extra Large (`backdrop-blur-xl` / 24px)
*   **Border:** White with 20% Opacity (`border-white/20`)
*   **Shadow:** Extra Large (`shadow-xl`)

### Shadows
*   **Cards:** `shadow-lg` to `shadow-xl`
*   **Hover State:** `hover:shadow-2xl`

### Rounded Corners
*   **Buttons:** `rounded-md` (6px)
*   **Cards:** `rounded-2xl` (16px)
*   **Large Sections:** `rounded-3xl` (24px)
*   **Icons/Avatars:** `rounded-full`

## 5. Layout & Spacing

*   **Max Width:** `max-w-7xl` (1280px) centered with `mx-auto`.
*   **Section Spacing:** `py-24` (96px vertical padding).
*   **Grid System:** 
    *   Desktop: `grid-cols-3` or `grid-cols-4`
    *   Tablet: `grid-cols-2`
    *   Mobile: `grid-cols-1`
*   **Gaps:** Standard `gap-8` (32px) or `gap-12` (48px).

## 6. Animation (Framer Motion)
*   **Entrance:** Elements typically fade in (`opacity: 0` -> `1`) and slide up (`y: 30` -> `0`).
*   **Duration:** Standard duration is `0.5s` to `0.8s` with `easeOut` easing.
*   **Stagger:** List items and cards often use a staggered delay (`index * 0.15s`).
*   **Hover:** `scale-105` (5% growth) on interactive cards.

## 7. Component Library (shadcn/ui based)
*   **Buttons:**
    *   *Default:* Primary Purple background, White text.
    *   *Outline:* Transparent background, Border, Hover background accent.
    *   *Ghost:* No border/background, Hover background accent.
*   **Icons:** Lucide React icons, typically sized `h-8 w-8` (32px) for features or `h-5 w-5` (20px) for UI elements.