---
name: vue-optimize
description: Analyze all Vue 3 components for performance issues, code reuse opportunities, and structural problems, then automatically fix what can be safely changed. Use this skill when the user wants to optimize the frontend, find duplicated logic, or improve component quality.
---

# Vue Component Optimizer

Scan all `.vue` files under `client/src/`, analyze them for performance, reuse, and structure issues, then auto-fix safe improvements and report findings.

## Execution Steps

### Step 1: Discover all Vue files

Use Glob to find every `.vue` file under `client/src/`. Group them into:
- **Views**: `client/src/views/*.vue`
- **Components**: `client/src/components/*.vue`
- **Root**: `client/src/App.vue`

### Step 2: Read and analyze every file

Read each `.vue` file. For each file, evaluate the checklist below across three categories. Track every finding with its file path, line number, severity, and whether it is auto-fixable.

---

## Analysis Checklist

### A. Performance Issues

#### A1. Missing or index-based `v-for` keys (Critical, Auto-fix)
```vue
<!-- BAD -->
<div v-for="(item, index) in items" :key="index">
<!-- GOOD -->
<div v-for="item in items" :key="item.id">
```
**Detection**: Find all `v-for` directives. Flag if `:key` uses `index` or is missing entirely.
**Auto-fix**: Replace `:key="index"` with `:key="item.id"` (or `item.sku`, `item.order_number` — infer the unique identifier from the item's data structure). If no obvious unique key exists, report instead of fixing.

#### A2. Heavy computations in methods instead of computed (Warning, Auto-fix)
```js
// BAD — runs every render
methods: {
  getTotal() { return this.items.reduce((sum, i) => sum + i.price, 0) }
}
// GOOD — cached until dependencies change
const total = computed(() => items.value.reduce((sum, i) => sum + i.price, 0))
```
**Detection**: In Options API components, find methods that only read reactive data (no side effects, no params used from outside) — these should be computed properties. In Composition API, find functions in `setup()` that are called in the template without arguments and only derive from refs/reactive.
**Auto-fix**: Convert pure-getter methods to computed properties. For Options API, move from `methods` to `computed`. For Composition API, wrap in `computed()`.

#### A3. `v-if` vs `v-show` misuse (Info, Report only)
**Detection**: Find `v-if` on elements that toggle frequently (e.g., inside click handlers that toggle a boolean ref). Suggest `v-show` for those.
**Note**: This is context-dependent, so report only — don't auto-fix.

#### A4. Inline complex expressions in templates (Warning, Auto-fix)
```vue
<!-- BAD -->
<span>{{ items.filter(i => i.active).reduce((s, i) => s + i.val, 0) }}</span>
<!-- GOOD — extract to computed -->
<span>{{ activeTotal }}</span>
```
**Detection**: Find template expressions with `.filter()`, `.reduce()`, `.map()`, `.sort()`, or multiple chained operations.
**Auto-fix**: Extract to a computed property with a descriptive name, add it to the return statement.

#### A5. Missing `loading` and `error` state handling (Warning, Report only)
**Detection**: Components that call API functions but lack `v-if="loading"` / `v-else-if="error"` patterns.

#### A6. Unnecessary watchers that could be computed (Warning, Auto-fix)
```js
// BAD
watch(source, (val) => { derived.value = val * 2 })
// GOOD
const derived = computed(() => source.value * 2)
```
**Detection**: Find `watch` calls where the callback only assigns to a single ref, and the value is purely derived from the watched source.
**Auto-fix**: Replace with a computed property.

#### A7. Large component rendering (Info, Report only)
**Detection**: Templates with more than 200 lines, or components with more than 300 lines of script. Suggest splitting into sub-components.

---

### B. Code Reuse Opportunities

#### B1. Duplicated logic across components (Warning, Report only)
**Detection**: Find functions/blocks that appear in 2+ components with similar logic patterns:
- Same API call + loading/error pattern
- Same filter/sort logic
- Same formatting functions (date formatting, currency formatting, etc.)
- Same computed property patterns

**Report**: Group duplicates and suggest extracting into a composable (`composables/use*.js`).

#### B2. Duplicated styles across scoped CSS (Info, Report only)
**Detection**: Find CSS rules that are identical or near-identical across multiple scoped `<style>` sections (e.g., `.page-header`, `.card-header` overrides, identical chart styles).
**Report**: Suggest moving shared styles to `App.vue` global styles or a shared CSS file.

#### B3. Inline API base URLs (Warning, Auto-fix)
```js
// BAD
const response = await axios.get('http://localhost:8001/api/reports/quarterly')
// GOOD
import { api } from '../api'
const data = await api.getQuarterlyReports()
```
**Detection**: Find hardcoded `localhost:8001` URLs or direct `axios` imports in view components (should use the centralized `api.js`).
**Auto-fix**: If a matching `api.js` method exists, replace the call. If not, report and suggest adding one.

#### B4. Repeated utility functions (Warning, Auto-fix candidate)
**Detection**: Find identical or near-identical helper functions across components:
- `formatDate()`, `formatCurrency()`, `formatNumber()`
- `getStatusClass()`, `getChangeColor()`
**Auto-fix**: If a utility already exists in `utils/` or `composables/`, replace with an import. Otherwise, report as a candidate for extraction.

---

### C. Component Structure

#### C1. Options API vs Composition API inconsistency (Warning, Report only)
**Detection**: Identify components using Options API (`data()`, `methods`, `computed`, `mounted()`) vs Composition API (`setup()`, `ref()`, `computed()`, `onMounted()`).
**Report**: List which API style each component uses. Flag any using Options API since the project standard is Composition API.

#### C2. Missing prop validation (Warning, Report only)
**Detection**: Props defined as just a type without `required` or `default`:
```js
// Minimal
props: { data: Array }
// Better
props: { data: { type: Array, required: true } }
```

#### C3. Missing `name` property (Info, Auto-fix)
**Detection**: Components without an explicit `name` option.
**Auto-fix**: Add `name` based on the filename (e.g., `Dashboard.vue` → `name: 'Dashboard'`).

#### C4. Unused imports or variables (Warning, Auto-fix)
**Detection**: Imported modules/functions that are never referenced in template or script.
**Auto-fix**: Remove unused imports.

#### C5. Console.log statements (Warning, Auto-fix)
**Detection**: Find `console.log()` calls in production code (not in catch blocks).
**Auto-fix**: Remove `console.log` statements. Keep `console.error` and `console.warn` in error handlers.

#### C6. Prop mutation (Critical, Report only)
**Detection**: Direct assignment to `props.*` inside setup or methods.
**Report**: Flag and suggest using `emit` instead.

#### C7. Missing `emits` declaration (Info, Report only)
**Detection**: Components that call `emit()` but don't declare `emits: [...]`.

---

## Step 3: Apply auto-fixes

**IMPORTANT: Delegate all .vue file modifications to the `vue-expert` subagent** per CLAUDE.md rules.

Group auto-fixable issues by file. For each file that needs changes, delegate to a `vue-expert` agent with:
1. The full list of issues found in that file
2. The specific fix for each issue
3. Instructions to preserve all existing functionality

**Fix priority order:**
1. Critical issues first (bad keys, prop mutations)
2. Warnings (methods→computed, console.log removal, inline expressions)
3. Info-level improvements

**Safety rules:**
- Never change component behavior — only refactor structure
- Run the app after fixes to verify nothing breaks
- If a fix is ambiguous (e.g., unclear which field is the unique key), report it instead of guessing
- Don't touch template logic or data flow — only restructure how it's expressed

### Step 4: Generate summary report

After applying fixes, print a summary to the conversation:

```
## Vue Optimization Report

### Auto-fixed ({count} issues)
| File | Issue | Fix Applied |
|------|-------|-------------|
| ...  | ...   | ...         |

### Manual Review Needed ({count} issues)
| File:Line | Severity | Issue | Suggestion |
|-----------|----------|-------|------------|
| ...       | ...      | ...   | ...        |

### Code Reuse Opportunities
- **Composable candidate**: {description} — found in {file1}, {file2}, ...
- **Shared styles**: {description} — duplicated in {count} files

### Component Health Summary
| Component | API Style | Lines | Issues | Status |
|-----------|-----------|-------|--------|--------|
| ...       | Composition | 250 | 0    | Clean  |
| ...       | Options     | 315 | 3    | Needs work |
```

### Step 5: Verify fixes

After applying changes:
1. Check that the dev server still compiles without errors (check terminal for Vite errors)
2. If servers are running, use Playwright MCP to navigate to `http://localhost:3000` and verify the app still renders
3. Report any regressions

---

## Delegation Rules

- **MUST delegate .vue file changes to `vue-expert` subagent** per CLAUDE.md rules
- Provide vue-expert with the exact edits needed for each file
- When multiple files need fixes, launch parallel vue-expert agents for independent files
- Keep analysis and reporting in the main agent — only delegate file writes
