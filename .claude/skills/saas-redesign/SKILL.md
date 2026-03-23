---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with vertical sidebar navigation, consistent spacing, and a polished professional look. Use this skill when the user wants to transform a top navigation bar into a sidebar layout, modernize the UI, or apply SaaS design patterns.
---

# SaaS UI Redesign Skill

Transform a Vue 3 application from a basic or top-nav layout into a modern, polished SaaS-style interface.

## Overview

This skill redesigns the application layout with:
- Vertical navigation sidebar (collapsible) replacing any top navigation bar
- Sticky top header bar with filters/actions
- Consistent spacing, typography, and color system
- Professional card-based content areas
- Responsive behavior with auto-collapse on small screens

## Step-by-Step Process

### Step 1: Analyze Current Layout

Before making changes, read and understand:
1. `client/src/App.vue` - Current root layout and navigation
2. `client/src/main.js` - Router configuration and routes
3. All view files in `client/src/views/` - Page components
4. Any existing component files in `client/src/components/`
5. `client/src/api.js` - API client (to understand data flow)

Identify:
- Current navigation structure (top bar, tabs, sidebar, etc.)
- Route definitions and page names
- Filter/action bar placement
- Global vs scoped styles

### Step 2: Design the Layout Structure

The target layout is a **fixed sidebar + scrollable content area**:

```
+------------------+----------------------------------------+
|                  |  Top Header Bar (sticky)                |
|   Sidebar        |  [Filters]              [Profile/Actions]|
|   (fixed)        +----------------------------------------+
|                  |                                          |
|   Logo           |  Main Content Area                      |
|   Nav Items      |  (scrollable, padded)                   |
|   ...            |                                          |
|   Collapse Btn   |                                          |
+------------------+----------------------------------------+
```

**Sidebar specs:**
- Width: 240px expanded, 64px collapsed
- Fixed position, full viewport height
- White background with right border
- Contains: logo, nav items, collapse toggle at bottom
- Collapsible with smooth transition (0.2s ease)
- Tooltips on hover when collapsed

**Top header specs:**
- Sticky at top of content area
- Height: 56px
- Contains filter bar (left) and profile/actions (right)
- White background with bottom border

**Content area specs:**
- Left margin matches sidebar width
- Padding: 1.5rem 2rem
- Background: #f8fafc (light gray)

### Step 3: Implement the Sidebar

**IMPORTANT: Delegate all .vue file creation/modification to the `vue-expert` subagent.**

The sidebar component in App.vue should include:

#### Logo Area
```html
<div class="sidebar-logo">
  <!-- Expanded: show full name -->
  <div class="logo-full" v-if="!sidebarCollapsed">
    <span class="logo-name">Company Name</span>
    <span class="logo-subtitle">Product Subtitle</span>
  </div>
  <!-- Collapsed: show initials -->
  <div class="logo-initials" v-else>CN</div>
</div>
```

#### Navigation Items
Each nav item uses `router-link` with an SVG icon and label:
```html
<router-link
  to="/route"
  class="nav-item"
  :class="{ active: $route.path === '/route' }"
  data-tooltip="Page Name"
>
  <span class="nav-icon"><svg>...</svg></span>
  <span class="nav-label">Page Name</span>
</router-link>
```

SVG icons should be:
- 20x20 viewBox
- `stroke="currentColor"` with `stroke-width="1.5"`
- `stroke-linecap="round"` and `stroke-linejoin="round"`
- No fill (outline style)

Choose appropriate icons for each page:
- Dashboard/Overview: grid of 4 squares
- Inventory/Products: 3D box/cube
- Orders: clipboard/document with lines
- Finance/Spending: circle with dollar sign
- Analytics/Demand: trending up arrow with chart line
- Settings: gear
- Reports: bar chart
- Users: person silhouette

#### Collapse Toggle
```html
<button class="collapse-toggle" @click="toggleSidebar">
  <svg><!-- chevron left or right --></svg>
</button>
```

### Step 4: Apply the Design System

#### Color Palette
```css
/* Base colors */
--bg-page: #f8fafc;
--bg-card: #ffffff;
--border: #e2e8f0;
--border-hover: #cbd5e1;

/* Text */
--text-primary: #0f172a;
--text-secondary: #334155;
--text-muted: #64748b;
--text-faint: #475569;

/* Brand / Active */
--brand: #2563eb;
--brand-bg: #eff6ff;
--brand-light: #dbeafe;

/* Status */
--success: #059669;
--success-bg: #d1fae5;
--success-text: #065f46;
--warning-bg: #fed7aa;
--warning-text: #92400e;
--danger: #dc2626;
--danger-bg: #fecaca;
--danger-text: #991b1b;
--info-bg: #dbeafe;
--info-text: #1e40af;
```

#### Typography
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
-webkit-font-smoothing: antialiased;

/* Scale */
--text-xs: 0.75rem;    /* 12px - labels, badges */
--text-sm: 0.875rem;   /* 14px - body, table cells, nav */
--text-base: 0.938rem;  /* 15px - descriptions */
--text-lg: 1.125rem;   /* 18px - card titles */
--text-xl: 1.875rem;   /* 30px - page headings */
--text-2xl: 2.25rem;   /* 36px - stat values */

/* Weights */
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

#### Spacing
```css
/* Consistent spacing scale */
--space-1: 0.125rem;  /* 2px */
--space-2: 0.313rem;  /* 5px */
--space-3: 0.375rem;  /* 6px */
--space-4: 0.5rem;    /* 8px */
--space-5: 0.625rem;  /* 10px */
--space-6: 0.75rem;   /* 12px */
--space-8: 1rem;      /* 16px */
--space-10: 1.25rem;  /* 20px */
--space-12: 1.5rem;   /* 24px */
--space-16: 2rem;     /* 32px */
```

#### Border Radius
```css
--radius-sm: 5px;   /* tooltips */
--radius-md: 6px;   /* badges, nav items */
--radius-lg: 8px;   /* inputs, small cards */
--radius-xl: 10px;  /* cards, stat cards */
```

#### Shadows
```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04);
--shadow-md: 0 4px 12px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.08);
```

### Step 5: Style Core Components

#### Stat Cards
```css
.stat-card {
  background: white;
  padding: 1.25rem;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}
.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}
.stat-label {
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}
```

#### Cards
```css
.card {
  background: white;
  border-radius: 10px;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  margin-bottom: 1.25rem;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #e2e8f0;
}
.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}
```

#### Tables
```css
thead { background: #f8fafc; }
th {
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.5rem 0.75rem;
}
td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}
tbody tr:hover { background: #f8fafc; }
```

#### Badges
```css
.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}
/* Variants: .badge.success, .badge.warning, .badge.danger, .badge.info */
```

### Step 6: Add Responsive Behavior

Auto-collapse sidebar below 1024px:

```css
@media (max-width: 1023px) {
  .sidebar { width: 64px; }
  .sidebar .nav-label { opacity: 0; pointer-events: none; }
  .sidebar .nav-item { justify-content: center; padding: 0.625rem; }
  .content-area { margin-left: 64px; }
  /* Show tooltips on hover like collapsed state */
}
```

### Step 7: Add Transitions

All interactive elements should have subtle transitions:
```css
transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
```

Sidebar width transition: `transition: width 0.2s ease;`
Content margin transition: `transition: margin-left 0.2s ease;`

### Step 8: Verify and Test

After applying changes:
1. Start the dev servers using `/start`
2. Use Playwright MCP to navigate to `http://localhost:3000`
3. Take a screenshot to verify the new layout
4. Click through each nav item to ensure routing works
5. Test sidebar collapse/expand
6. Check responsive behavior by resizing

## Key Principles

- **No emojis** in the UI
- **Consistent spacing** - use the spacing scale, don't invent values
- **Subtle interactions** - hover states, transitions, shadows on hover
- **Clean borders** - 1px solid #e2e8f0 everywhere, no heavy box shadows
- **Professional typography** - Inter font, tight letter-spacing on headings (-0.025em)
- **Status colors** - green for success, blue for info, orange for warning, red for danger
- **White cards on gray background** - #ffffff cards on #f8fafc page background

## Files to Modify

At minimum, these files will need changes:
- `client/src/App.vue` - Layout structure, sidebar, global styles
- Individual view files in `client/src/views/` - Page-specific adjustments
- `client/src/main.js` - May need router updates if nav structure changes

## Delegation Rules

- **MUST delegate .vue file changes to `vue-expert` subagent** per CLAUDE.md rules
- Provide vue-expert with specific instructions for each file
- Include the full design system specs when delegating
