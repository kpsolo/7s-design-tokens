# Project Rules & Guidelines: 7Slots Design Tokens

Refer to [claude.md](file:///c:/Work/7slots/claude.md) for full project context, theme baselines, and sync tools.

## 🎨 Color & Gradient Format Rules
* **Always use `rgba(...)` format**: For any transparent color or opacity values, always use standard comma-separated `rgba(r, g, b, a)` format (e.g. `rgba(78, 73, 62, 0.60)`).
* **Gradients**: All color stops with transparency in `linear-gradient(...)` and `radial-gradient(...)` must use `rgba(r, g, b, a)` format.
* **No Modern CSS Slash Syntax**: Never use or preserve CSS Color Module 4 slash syntax (`rgb(r g b / a)` or `hsl(h s l / a)`). Always convert to `rgba(r, g, b, a)`.

## 🤖 General Rules
* **Pure Config Repo**: Do not attempt to run or compile web applications.
* **Token Studio `-copy` Artifacts**: Strip or deduplicate `-copy` tokens.
* **Notes & Change Logs**: Record detailed changes in `notes-7sl-old.md` (Production) or `notes-7sl-v2.md` (V2).

## Figma: always fix component masters

* Prefer reusing or consolidating existing tokens over adding new component-specific roles. Audit direct and indirect consumers before repurposing a role; preserve unrelated appearances through existing appropriate aliases. Do not claim a token-count reduction unless tokens were actually removed after a usage audit.

* Before changing a component or nested element, resolve its main `COMPONENT` / `COMPONENT_SET` and inspect the owning parent master. Do not treat an assembled instance or preview as the source of truth.
* Fix the source master first, then verify both standalone and assembled instances. Preview-only changes must be explicitly labelled and must not be reported as a complete theme-switch fix.
* For a shared child (Button, Badge, Input, icon), inspect its own master and the parent master's overrides. A correct child master can still be masked by old fills, effects, typography or Tokens Studio bindings in the parent master.
* Global brand styling belongs in the shared child's semantic/contextual tokens and master. Context-specific styling belongs in the owning parent master; do not recolor every shared child for a single feature.
* Do not reset all instance overrides blindly. Preserve text, icon swaps, component properties, dimensions and content. Remove only the confirmed stale override after fixing its source.
* When replacing an icon asset, verify token bindings on the replacement vector: the new glyph may have lost the previous fill/stroke assignment.
* Keep image/icon/logo/provider assets linked. Do not detach assets as a shortcut for fixing UI bindings.
* Preserve existing 7slots token values and visual output during brand adaptations unless the user explicitly authorizes a change. Keep matching token paths across brand sets, reuse existing primitives and semantic/contextual roles where appropriate.
* Leave visible Figma annotations only for fundamental core, token architecture or component-logic changes. Do not annotate minor size, shadow or stale-override fixes. When needed, describe the logic and affected brands concisely near the source master; keep routine history in repository notes.
* If the user requests preview before approval, keep original masters and Git values unchanged until approval, except source changes explicitly authorized in the same request. Clearly distinguish Figma bindings, native instance overrides and repository token values.
