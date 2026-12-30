# V2 Redesign Change Log & Notes (`notes-7sl-v2.md`)

This file records the detailed history of modifications, token specs, and redesign updates for the V2 design system stream located in `/V2/`.

---

## 📌 Change Log Index
- **Initial Setup**: Dedicated change log for `/V2/` design system redesign (`7sb.7slot_new.json`).


## 2026-11-27 — Winnita V2 core draft (local, not published)

Scope: only `V2/Winnita new.json` → `core`. The 7slots base file, production themes, semantic/contextual layers, typography, component geometry and theme activation were not changed.

144 core paths retained. Production reference: Figma Living Documentation `69957:50485`, set `7slots.winnita`, exported 926 tokens. GitHub base commit: `6f28fed`.

- Green CTA anchors: 500 `#39CC59`, 400 `#4DD16A` (hover), 600 `#33B850` (pressed). State-to-step mapping is planned only; current semantic gradients are still inherited.
- Blue: 500 `#0A5AC9`, 50 `#EBF1FF`, 100 `#DEE8FF`, 200 `#C4CEE6`, 300 `#4090FF`, 600 `#0848A1`.
- Neutral production anchors: 25 `#F8F8F9`, 200 `#C6CCE0`, 300 `#A1A6B0`, 400 `#525252`, 500 `#313644`, 600 `#192947`, 700 `#14213A`. Supporting steps are proposed draft values.
- Status anchors remain separate: success `#0BB12F`, danger `#DE3838`, warning `#FF9B25`. Transparent status/red placeholders were filled with draft LCH shade ramps. Red 500/600 `#FF5050`/`#E64848` retain production secondary anchors; red button roles are not activated.
- Brand-60, white and purple remain inherited. Brand-60 alpha aliases keep their original cross-links to grey. They must be reviewed during semantic mapping.
- Literal alpha copies in brand palettes now reference their own base step; alpha amounts retained.
- New shades and ramps are a proposal, not production values. No theme switch: core alone does not create the final white theme.

Changed token objects: 77. No new core paths.


## 2026-11-27 — Winnita light semantic draft (local, not published)

- Preserved all 1655 token paths: 144 core, 139 semantic, 950 contextual, 422 other. Core remains identical to the preceding Winnita core draft.
- Mapped 96 semantic token objects to light surfaces, dark content, blue navigation/focus and solid primary states. Retained 16 decorative gradients and white banner content.
- Primary: default brand-10/500, hover /400, active /600, disabled rgba(57, 204, 89, 0.4). Secondary stays blue provisionally: product action mapping must decide where red belongs.
- Updated 125 contextual objects for buttons, input, header/sidebar/menu, tabs, dropdown, popup and game-thumbnail labels/placeholders. All component geometry and typography definitions remain unchanged.
- Remaining unchanged contextual tokens with direct core references: 476. Remaining contextual literal/gradient values: 68. These are inventory candidates, not confirmed bugs. The theme is not yet audited across all product screens.
- Verified existing references and acyclic alias graph across the full set. 7slots base file is byte-identical to HEAD.
- Figma preview uses isolated instances/copies only; base component definitions and global 7slots variable values remain unchanged. No activation or GitHub push.

- Visual review: category-card background now aliases semantic.background.slate-4 (221 changed objects total: 96 semantic, 125 contextual). Isolated preview uses local paint/font overrides because many source components have baked colors. Preview is a snapshot, not a globally activated Figma theme.

- Header control preview refinement: profile, notification and balance use semantic.background.slate-4 (#EBF1FF), dark icon role (#525252), notification danger fill (#DE3838) and on-brand white badge text. Restored previously white profile/wallet icon fills on the isolated instances, with pill/circle backgrounds matching the requested production reference. Deposit geometry/color and base 7slots assets unchanged. This is a preview-only override; no new JSON paths or theme activation.

- Production computed-style check (https://winnita.com/it/): neutral category navigation Novità rgb(82,82,82) (#525252); active Popolare rgb(10,90,201) (#0A5AC9); body Provider and game title rgb(25,41,71) (#192947). The old hero navigation uses white/green and is not the new header reference. New Winnita header Casino uses blue selection, Sport/Live neutral #525252. Header default text contextual links now use semantic.text.default.secondary; body primary remains #192947. No #484848 substitution.

## 2026-11-27 — Winnita draft prepared for publication

Prepared the preceding core and light semantic drafts for GitHub publication at user request. Initial upload attempts were blocked by GitHub access. GitHub CLI is now authenticated as JacobSave and repository write access (push: true) has been verified; publication is authorized. Token scope is exclusively `V2/Winnita new.json`; accompanying changes only document this work. `V2/7sb.7slot_new.json`, production themes and theme activation remain unchanged. Supporting palette shades and secondary action mapping remain draft; the isolated Figma preview includes paint overrides and is not a global theme activation.

## 2026-11-27 — Winnita rounded buttons

Only border-radius.button.sm/md/lg now alias border-radius.core.full (9999), giving pill/circle silhouettes equivalent to the old Winnita radius-44 reference at current button heights. Colors, type, sizes, spacing and base 7slots tokens are unchanged. Isolated Winnita preview standard buttons receive matching local radius overrides; global component masters remain unchanged.

## 2026-11-27 — Approved Winnita button colors and outlines

Source of truth: Figma button matrix `70010:103030` within `70010:102981`, 120 variants. Only `V2/Winnita new.json` token values are updated.

- Secondary: core.red.400 is now the production hover anchor #FF6161 (replaces the provisional generated shade); semantic background secondary aliases red.500 / red.400 / red.600, with red.500 at alpha 0.4 for disabled. Contextual secondary fills inherit these roles. White content and transparent borders remain unchanged.
- Tertiary: semantic fill aliases grey.600 at alpha 0.1 in all four states; borders are grey.400 / grey.500 / grey.600 / grey.300 at alpha 0.6 for disabled. Existing dark text roles are preserved.
- Static: transparent fills and the same neutral border states as Tertiary. Its active contextual fill now aliases semantic.background.brand.static.default: the shared semantic static.active and pregame overlay remain unchanged.
- Ghost (existing JSON name ghost-popup): transparent fill in all states; green borders use brand-10.500 / .400 / .600 / .500 at alpha 0.4 for disabled. Added four semantic.text.button.ghost-popup roles to preserve the approved darker text shades (.600 / .400 / .700 / .600a40) without direct contextual-to-core links.
- Primary green colors, pill radii, typography, size, padding, effects and border widths are unchanged. Component effects and per-variant opacity remain inherited Figma component properties; they are not newly exported as color tokens.

40 token objects affected: 1 core, 34 semantic (including 4 additions), 5 contextual. All previous paths retained; total 1659 tokens. Validated 300 fill/border/text comparisons across 120 Figma variants (one 8-bit step allowed for color/alpha serialization), alias graph without missing references or cycles, and byte-identical 7slots base. No production theme or theme activation changes.

## 2026-11-27 — Approved Winnita button typography

Visual approval: Figma `70018:106767` / button set `70018:106816`, 60 text variants using Akshar Medium 500 with UPPER case. Updated only text.button-small, text.button-medium and text.button-large in V2/Winnita new.json: fontWeight references text.strong → Medium (500), and textCase references text-case.uppercase. Existing foundation values and shared text.strong/text.strongest roles are unchanged. Font family, size, line height, spacing, colors and radii are unchanged. All 1659 token paths retained; recursive aliases checked without missing targets/cycles. The 7slots base is byte-identical to origin/main.

## 2026-11-27 — Approved Winnita button sizing and cross-brand schema alignment

User approved the visual size trial in Figma 70018:106767 and an identical token path/type structure in the new 7slots and Winnita sets. Both V2 files now contain 1674 tokens. Production themes and activation files remain unchanged.

Winnita changes:
- Text button heights SM/MD/LG: 22/32/40; font sizes 14/15/17px; line heights 16/15/18px; letter spacing 0/0.2/0.5px. Existing Medium 500 and uppercase are retained.
- Horizontal padding 12/16/16, text-wrapper horizontal padding 0, gap 4, vertical padding 2/4/4. Added button.padding-vertical roles.
- Icon glyph size 16/24/24; icon-only button dimensions 20/32/32, with 2/4/4 inset. Added button.icon-only-type.padding roles. Colors, outlines, effects and pill radii remain unchanged. Auto-layout Hug/Fill is still a Figma component property rather than a JSON token.

Shared structural additions:
- size.20px/22px/32px; font-size.15px/17px; line-height.15px; letter-spacing.0px/0-2px/0-5px. Existing shared size, font-scale and spacing values are unchanged.
- Both sets receive the six padding roles. Their 7slots defaults preserve the existing configuration (vertical padding 0, icon-only horizontal inset 8); the new roles are available for component binding, not an automatic global Figma update.
- Added the four semantic.text.button.ghost-popup states to 7slots, preserving its own core references. Existing contextual Ghost text links now route through them. Winnita already has the same paths.

Validation: exact token path/type parity; no deleted original paths; recursive references valid and acyclic; all 1655 pre-existing 7slots token values resolve identically (including preserved modifier metadata). Winnita dimension, padding and composite typography values match the approved matrix. 7slots gains 19 paths and changes four equivalent aliases; Winnita gains 15 paths and updates 20 existing token objects.

## 2026-11-30 — Approved Winnita input adaptation

Approved visual: Figma `70039:92321`; final report `70047:77114`; old production token reference `69957:50485`. Scope: existing tokens in V2/Winnita new.json only, plus documentation. No new token paths.

24 token objects changed:
- 19 existing contextual.input color roles: white hover surfaces; #0A5AC9 hover border; #C6CCE0 at 50% for disabled border; label/empty placeholder #222E46; filled value #14213A; helper #222E46 at 65%; error text #DE3838. Disabled label uses rgba(34,46,70,0.65), while disabled value uses rgba(20,33,58,0.65). Seven icon roles use #14213A at the role-specific 0.5/0.7/0.8 alpha, or 0.4 disabled, as documented in the approved report.
- Existing border-radius.input.sm/md now store 2 directly. Shared border-radius.core.200 remains 8; no new radius primitive.
- border.input.active.width now aliases border-width.025 (1) instead of .050 (2); primitive border widths unchanged.
- Existing text.sm: {main}, {Light}, 13px, lineHeight {sm}=16px, tracking -0.2px, textCase {text-case.none}. Existing text.md: {main}, {Light}, fontSize {font-size.17px}, lineHeight {lg}=24px, tracking {letter-spacing.0px}, textCase none. No text.input-* or new semantic.input roles.

Preserved: 40/48 input height roles, all other geometry tokens, core/semantic definitions, input placeholder.invert scenarios, button tokens, selection-controls/Selection-block tokens, and the complete 7slots V2 file. White hover is the explicitly chosen new visual, although the old export has #F8F8F9. New standalone red error text is preserved instead of the old colored error strip.

Validation: 1674 paths/types retained and equal across new 7slots/Winnita; full recursive alias graph checked with no missing targets/cycles; exact resolved typography, hover/focus color and border width assertions; approved change whitelist; byte-identical 7slots file. Shared text.sm/text.md have no direct consumers in other JSON token values, but Figma can apply them directly outside inputs: those brand-level style consumers are intentionally affected and have not all been visually audited. No production themes, metadata or activation settings changed.

## 2026-11-30 — Approved Winnita Chips & Tags

Source: approved isolated Figma preview `70063:79090`, 15 Chips and 3 Tag variants. Updated only 21 existing contextual.chips/contextual.tag color token objects in V2/Winnita new.json.

- Chips Normal/Static: default border aliases the existing neutral border #C6CCE0; hover/active border uses the existing blue role #0A5AC9. Default/hover text is #192947 and active text is #0A5AC9. Default/hover icons #525252; active icons #0A5AC9. Fills remain transparent.
- Tag: default/hover borders #0A5AC9; disabled border #C6CCE0. Hover fill reuses core.brand-30.500a10 (blue at alpha 0.1). Existing text states #313644/#A1A6B0 remain unchanged; disabled close icon is rgba(161, 166, 176, 0.5).
- Existing main=Akshar and text.md-strong/text.sm-strong retain Medium 500. No typography values changed. Chips heights 32 and radius 8; Tag height 24 and radius 4 remain unchanged. Hug behavior and frame background are Figma properties, not new JSON tokens.

Validation: 1674 identical paths/types across 7slots and Winnita, no new/deleted tokens, no missing references/cycles, expected resolved colors and 10% blue hover, whitelist restricted to Chips/Tag color roles. Complete 7slots file, core/semantic, typography, geometry, input/button/selection tokens, production themes and activation settings remain unchanged.

## 2026-11-30 — Approved Winnita Chips & Tags radius and font binding correction

Approved Figma preview `70066:79384`: all 15 Chips and 3 Tag variants use radius 2px, matching Winnita inputs. Updated only existing border-radius.chips (8 → 2) and border-radius.tag (4 → 2) values; no new primitive or token paths. Sizes/heights remain 32px Chips and 24px Tag.

Akshar Medium 500 is already provided by main and existing text.md-strong/text.sm-strong composites in Winnita. No shared typography values need changing. The Figma preview fixes local font-family overrides and assigns the existing typography paths to previously unbound Chips labels. These Figma layer bindings are not stored in this JSON token repository.

Validation: only two Winnita token values changed, identical 1674 paths/types across brands, recursive references checked; 7slots, typography and previously approved colors unchanged.

## 2026-11-30 — Approved Winnita Accordion and bullet

Visual preview 70076:78115; new source 70066:79652; legacy FAQ 70066:79658. Default/open/content states preserved.

Three existing Winnita token changes: contextual.accordion.background.fill = #ECF4FF; contextual.bullet.fill.default = #DCE7F5; border-radius.bullet → border-radius.input.md (2px). No new paths. 7slots, shared card radius and typography unchanged. Shared bullet consumers in Winnita inherit its updated fill/radius.

Required Figma component configuration (not stored or applied by token JSON):
- Accordion radius: rebind card.general to existing border-radius.input.md = 2. Shared card.general remains 12.
- Question: existing primitives main=Akshar, Regular, font-size.17px, lg=24px, letter-spacing.0px. Foreground semantic.text.default.heading #313644. Do not change text.ml-strong globally.
- Answer: existing text.md (Akshar Light 17/24, tracking 0), foreground core.grey.700 #14213A.
- Number: existing text.sm (Akshar Light 13/16, tracking -0.2). Number and Point foreground semantic.text.default.heading #313644; Point previously used semantic.icon.banner-cart.primary.
- Right dropdown wrapper: 20×20, padding 2, radius border-radius.bullet and fill contextual.bullet.fill.default, matching the left number badge. Arrow #525D72 remains local preview color; no arrow-specific token added.
- Desktop width 560; padding top/right/bottom 12, left 16; gap 16; closed height 48; open/content Hug height (112/220 for current samples). Preserve nested instances, arrow direction and content slot. Mobile variant not included in this preview.

Token JSON alone does not export local Figma font, layout or binding edits. Apply these component instructions together with the token update to reproduce the approved preview.

## 2026-11-30 — Winnita core radius architecture correction

Supersedes earlier literal radius assignments and the bullet-to-input alias. User approved adapting the existing Winnita core scale while preserving component references from 7slots.

Winnita border-radius.core.100/200/300 now equal 2 (previously 4/8/12). Restored original 7slots aliases for input.sm/md and chips → core.200, tag and bullet → core.100. card.general retains its original core.300 reference and now resolves to 2. No new tokens. core.0=0, core.400=16 and core.full=9999 remain unchanged; Winnita button sm/md/lg keep their previously approved core.full aliases.

All direct component radius consumers of the three adjusted steps (each now 2):
- border-radius.card.general
- border-radius.input.sm
- border-radius.input.md
- border-radius.chips
- border-radius.tag
- border-radius.checkbox
- border-radius.dropdown-menu
- border-radius.bullet
- border-radius.popover
- border-radius.banner.label
- border-radius.switcher.item
- border-radius.switcher.general
- border-radius.datepicker.all
- border-radius.datepicker.item
- border-radius.header.desktop.special-menu-item
- border-radius.header.mobile-top-up
- border-radius.header.general
- border-radius.menu-item
- border-radius.category-item
- border-radius.menu-item-mob
- border-radius.menu.item.new
- border-radius.segment-control.item
- border-radius.homepage.nav-menu.general
- border-radius.homepage.nav-menu.button
- border-radius.filter&sort.button
- border-radius.toggle-button
- border-radius.thumb-games
- border-radius.upload-files.drag&drop
- border-radius.toast&cookies
- border-radius.gamehall.thumb-providers
- border-radius.lottery-tournament.ticket-number
- border-radius.lottery-tournament.players-place
- border-radius.profile.status
- border-radius.wheel.block

Validation: 8 token objects changed, 1674 identical paths/types across brands, complete reference graph valid and acyclic, approved input/chips/tag/bullet/card radii resolve to 2 and buttons to 9999. 7slots byte-identical; no color, typography, production theme or activation changes. This affects every existing Winnita component bound to these core steps, beyond the already reviewed specimens. Local Figma overrides must still use token bindings; this commit does not rewrite layers.

## 2026-11-30 — Approved graduated Winnita radius scale

Supersedes the preceding flattened core.100/200/300 = 2 configuration. Winnita now uses core.0/100/200/300/400/full = 0/2/4/8/16/9999. No new token paths. Existing input.sm/md, chips, tag, bullet and card.general all alias core.100 and resolve to the approved 2px. Button sm/md/lg continue to alias core.full. Other component references remain unchanged and receive their corresponding scale value. 7slots remains byte-identical.

Six token objects changed: core.200, core.300, input.sm, input.md, chips, card.general. Tag and bullet already referenced core.100. Other component radius changes from the previous flattened scale:
- border-radius.dropdown-menu: 2 → 8
- border-radius.popover: 2 → 8
- border-radius.banner.label: 2 → 8
- border-radius.switcher.item: 2 → 8
- border-radius.switcher.general: 2 → 8
- border-radius.datepicker.all: 2 → 8
- border-radius.datepicker.item: 2 → 4
- border-radius.header.desktop.special-menu-item: 2 → 4
- border-radius.header.mobile-top-up: 2 → 4
- border-radius.header.general: 2 → 8
- border-radius.menu-item: 2 → 4
- border-radius.category-item: 2 → 4
- border-radius.menu-item-mob: 2 → 8
- border-radius.segment-control.item: 2 → 8
- border-radius.homepage.nav-menu.general: 2 → 8
- border-radius.homepage.nav-menu.button: 2 → 4
- border-radius.filter&sort.button: 2 → 4
- border-radius.toggle-button: 2 → 4
- border-radius.thumb-games: 2 → 8
- border-radius.upload-files.drag&drop: 2 → 8
- border-radius.toast&cookies: 2 → 8
- border-radius.gamehall.thumb-providers: 2 → 8
- border-radius.lottery-tournament.players-place: 2 → 4
- border-radius.profile.status: 2 → 4
- border-radius.wheel.block: 2 → 8

Validation: 1674 identical token paths/types between brands, no missing aliases/cycles, all six approved 2px component roles and all three pill buttons resolve correctly. No color, typography, production theme, activation or Figma layer changes. Other scale consumers have not received a new visual review.

## 2026-11-30 — Final Accordion preview with user-remapped icon roles

Approved preview: Figma `70082:78104`, based on user-updated source `70080:701340`. Supersedes the previous recommendation to bind Point to a text-heading role and to square the dropdown wrapper. No token JSON changes are required: the approved palette/radius values already exist on main.

Final component mapping:
- All three dropdown arrow vectors and the Point ellipse use `semantic.icon.default.primary` → core.grey.400 → #525252. Keep Number on semantic.text.default.heading (#313644). Do not modify semantic.icon.banner-cart.primary.
- Dropdown wrapper retains border-radius.core.full; Number/Point wrappers retain border-radius.bullet → core.100 → 2. All wrappers use contextual.bullet.fill.default #DCE7F5.
- Accordion retains contextual.accordion.background.fill #ECF4FF and border-radius.card.general → core.100 → 2.
- Existing preview geometry: desktop width 560, padding 12/12/12/16, gap 16; closed/open/content heights 48/112/220 for current sample content. Open heights follow content.
- Approved local typography: Question Akshar Regular 17/24 tracking 0; Answer Akshar Light 17/24 tracking 0; Number Akshar Light 13/16 tracking -0.2. The cloned Question and Number still carry source Tokens Studio metadata text.ml-strong/text.sm-strong respectively, which resolve differently in JSON. These local visual overrides are NOT encoded by a JSON token change and can be reset by reapplying those composites. Use existing primitive references for these layer properties or reconcile layer bindings before a full token reapply; do not claim token synchronization alone reproduces the typography.

This commit records Figma component application instructions only. It neither exports Figma layers nor changes shared typography, color or radius tokens. New 7slots and Winnita token JSON files remain byte-identical to the preceding commit.

## 2026-11-30 — Approved Winnita shadow scale and Datepicker fixes

11 existing token objects changed, no new paths. Only V2/Winnita new.json and documentation. The approved new light-theme proposal is intentionally not an exact copy of production: retain a usable subtle shadow scale.

shadow.drop.xs/sm/md/ml/lg/xl: x=0, y=1/2/4/6/8/12px, blur=2/4/8/16/24/32px, spread=0, rgba(25, 41, 71, alpha) at 0.04/0.06/0.08/0.10/0.12/0.16. Retained original object/array shapes and existing names/types. Generic depth, blur and core color tokens unchanged.

shadow.datepicker and shadow.dropdown menu now use an explicit zero-size transparent shadow referencing core.white.a0 (existing Tokens Studio alpha modifier = 0). Their former drop.md/drop.xl references are intentionally overridden for the agreed border-only UI. border-radius.datepicker.all/item → core.100 (2px). contextual.datepicker.item.text.disabled → core.grey.300 (#A1A6B0). Datepicker bottom-fill remains unchanged.

Figma preview 70091:77360 has 1px #C6CCE0 outlines around calendar/month-list and no container shadows. These outlines require Figma component stroke bindings to existing border-width.025 and core.grey.200; token JSON alone does not add missing strokes to components. Global dropdown components are not visually re-audited by this export.

Direct consumers retaining the revised base shadow scale:
- shadow.button.primary.default
- shadow.button.primary.hover
- shadow.button.primary.active
- shadow.button.primary.disabled
- shadow.button.tertiary.default
- shadow.button.tertiary.hover
- shadow.button.tertiary.disabled
- shadow.button.tertiary.active
- shadow.button.secondary.default
- shadow.button.secondary.disabled
- shadow.button.secondary.hover
- shadow.button.secondary.active
- shadow.button.static.default
- shadow.button.static.disabled
- shadow.button.static.hover
- shadow.button.static.active
- shadow.button.ghost-popup.default
- shadow.button.ghost-popup.disabled
- shadow.button.ghost-popup.active
- shadow.popup
- shadow.segment-control.item.fill.active
- shadow.popover
- shadow.homepage.collections
- shadow.homepage.slider.payment-block
- shadow.bonus.Slade
- shadow.notification

Validation: identical 1674 paths/types across V2 brands; exact 11-token change whitelist; all references including modifier metadata checked for missing targets/cycles; core.white.a0 alpha-zero modifier verified; 7slots SHA256 unchanged (78ad3a25594f6cff6687a92d4fed030057fa765d73c0e5a5c62a59b02b12048d). No shared core, typography, production themes or activation files changed. Existing special-effect shadows outside the drop scale are preserved. Prior Link/Toggle-button preview color proposals are not included.

## 2026-11-30 — Approved dropdown hover and fade through existing core palette

Preview 70099:82376. Hover contextual.dropdown-menu.item.fill.hover now references semantic.background.slate-4 → core.brand-30.50 (#EBF1FF) with the existing Tokens Studio alpha modifier mechanism at 0.65; over white this rounds to #F2F6FF. Selected remains opaque slate-4. No shared semantic/core values changed and no new paths. Modifier is intentional: the hover fill is translucent, so it composites differently on non-white surfaces.

Existing contextual.dropdown-menu.ovelray-fill retains its original spelling and gradient geometry but switches dark brand-60 stops to core.white.a0/core.white.a100. All dropdown item text/icon/surface/border roles already resolve through semantic/core references. Figma preview keeps token assignments; raw appearance alone does not update exported token JSON. 7slots unchanged. Approved for export; validated 1674 paths/types, two-token whitelist, alias graph and #F2F6FF white-surface composite.

## 2026-11-30 — Approved Winnita base text scale and line-height alignment (local)

No new tokens. scale-1…8 = 13/16/17/20/22/24/28/34px. Existing text.xs/xs-strong/xs-stronger use scale-1 and xs (13/16); text.sm variants use scale-2 and ml (16/20); text.md variants use scale-3 and lg (17/24). Existing weights, tracking and casing unchanged. Button-small/medium/large font sizes use scale-1/2/3 (13/16/17); approved button line-height, weight, casing and tracking unchanged. Header/large text scale consumers follow the new scale but have not been visually approved anew. No special-size migration or fixed-size token additions.

Input helper layers using text.sm must be remapped to the appropriate 13px text.xs role to preserve prior size; this JSON update does not modify Figma assignments. text.xs retains its existing weight/tracking, so exact Light13/16 tracking -0.2 helper preservation needs separate layer binding review. Button-medium now has size16/line15 as previously agreed to change sizes only; inspect clipping in the next visual review. These limitations are not silently changed through unrelated foundation tokens.

Validation: token paths/types unchanged, all nine base text roles resolve to expected size/line pairs, non-size/non-line typography fields and button line-heights preserved, 7slots byte-identical. Prepared locally, not pushed.

### Final typography export

User approved immediate GitHub export. Corrected existing line-height aliases: text.button-medium → sm (16/16), heading.ml → lg (22/24), complete-registration-btn → ml (17/20). header.desctop.menu-items already aliases heading.ml and inherits22/24 without modifying its reference. Supersedes prior size16/line15 warning. Validated 19 changed existing tokens, 1674 identical paths/types, complete reference graph, zero new tokens and byte-identical 7slots. Colors/radii/shadows unchanged.

Figma helper remap is still separate: text.sm now16/20;13/16 helpers should use text.xs with reviewed weight/tracking (existing text.xs Regular differs from prior Light helper). No Figma layers changed by this commit. Upper heading scale consumers and compact special display lines are not fully visually audited. This section supersedes earlier local/not-pushed status for this typography package.

## 2026-11-30 — Approved Winnita ordinary text weights

text.normal/strong/stronger → Light300/Regular400/Medium500. text.strongest remains Bold700. Ordinary xs/sm/md/ml/lg variants consistently reference these roles; xs-stronger/ml-stronger now use stronger instead of strongest. Button composites use Medium directly to preserve500; affected Teko headings use Semibold to preserve600. Other specialized direct weight consumers retain prior resolved weights through named primitives. No size/line/tracking/casing changes, no new tokens, 7slots byte-identical.

Indirect composite aliases inheriting the new ordinary text weights: homepage.nav-menu.mobile.tab. These are intentional ordinary-role consumers; preview before broad application. All non-ordinary direct typography composites compare resolved-equal; all ordinary weights validated300/400/500. Approved for GitHub export after alias and schema validation. Figma helper remap to text.xs remains separate; weight now Light300, prior helper tracking -0.2 still needs review.

## 2026-11-30 — Winnita dropdown radius2px

Approved border-radius.dropdown-menu alias changed from core.300 (8) to core.100 (2). No core scale, other token or 7slots changes. Existing reference target and resolved2 verified.

## 2026-11-30 — Approved Winnita Filter & Sorting

Preview70119:84314, source70117:93802. Existing contextual.filter&sort.item states use white default, neutral border, blue hover/active border and icon/text roles; hover reuses contextual.dropdown-menu.item.fill.hover (slate-4/core.brand-30.50 at65% alpha, #F2F6FF over white), active fill semantic.background.slate-4 #EBF1FF. Radius filter&sort.button → core.100 (2). All colors resolve through existing semantic/core aliases; no new tokens.

Typography already supplies text.md-strong Akshar Regular17/24 and md-stronger Medium17/24 from prior commits. Default/hover text #192947, icons #525252; active text/icons #0A5AC9; neutral border #C6CCE0. Existing generic Chips definitions are unchanged: preview adds light active fill locally for the composed row, while standalone Chips active fill remains transparent in JSON. No blanket Chip changes in this export.

Validated 11 changed token objects restricted to filter item roles and its radius,1674 matching paths/types, alias graph valid including alpha modifier target, 7slots byte-identical. No global core/semantic/typography changes.

## 2026-11-30 — Winnita heading.ml Regular (local)

Approved heading.ml fontWeight Semibold600 → Regular400. Existing font family Teko, scale-5=22px, line-height lg=24px unchanged. All existing consumers, including header.desctop.menu-items alias, inherit400. No core, schema or 7slots changes. Figma preview70125:87894 already shows Regular. Approved for publication by user.

Heading.ml Regular change approved for export. Verified sole token difference is fontWeight, resolves400 at22/24; 7slots byte-identical. Supersedes local/not-pushed status above.

## 2026-11-30 — Approved Winnita blue footer context palette

Figma preview70125:87894 on Footer page27973:135825. Seven existing contextual.footer token changes: fill → core.brand-60.600 (#243464); block.fill/social.fill → core.brand-60.400 (#344E84); block-links.link.default → core.brand-30.50 (#EBF1FF), hover → core.white.a100; text.secondary → core.white.a70; text-overlay gradient core.white.a0 → core.brand-60.600. Heading/text.primary already use core.brand-30.50. All colors sourced from existing core, no core or shared semantic edits. This is the approved nearest-core preview, not exact production #1A3271.

Figma-only component assignments: SEO heading and secondary text use footer.heading/text.secondary, primary text uses footer.text.primary; text links and language dropdown arrow use footer.block-links.link.default/hover. Language arrow ID I70124:86394;46908:334561;9012:2130. Previously inherited generic light-page colors must not be globally overridden. Local social button backgrounds should bind footer.social.fill rather than shared header roles. Preview still contains 7slots logo/content placeholders; no branding asset replacement in this token export.

Validation:1674 identical paths/types, exact seven-token whitelist within footer contexts, complete references incl alpha modifiers valid, unchanged core/semantic and 7slots bytes. No new tokens. Layer remaps are stored in Figma, not by token JSON.

## 2026-11-30 — Approved 7slots footer contextual alias correction (local)

User explicitly approved correcting three existing 7slots footer roles after color-only Figma comparison70132:3519/3649. contextual.footer.heading → semantic.text.default.heading; footer.text.primary → semantic.text.default.primary; footer.text.secondary → semantic.text.default.secondary. This changes previously unused/mismatched footer role outputs from blue tones to existing white/white70 so remapped footer layers preserve their former generic semantic appearance. No core/semantic definition, typography, button/input or Winnita token changes. No new paths. Existing other consumers of these footer roles inherit the corrected values. Prepared locally, not pushed.

Footer alias correction approved for GitHub export. Figma social wrappers additionally rebind fill header.desktop.special-menu-item.current.fill → contextual.footer.social.fill and radius header.desktop.special-menu-item → border-radius.core.200 (7slots8/Winnita4). These are layer assignments, not JSON changes. Layer changes currently applied to working footer70122:459601 and comparison copies70132:3519/3649; original reference46916:341566 remains untouched. User requested visible change annotations next to the original reference for future7slots edits.

## 2026-12-01 — Approved Winnita disabled selection controls

Preview70156:415992, old reference70158:416148.14 existing contextual disabled color roles changed: checkbox/radio selected+unselected fill → core.grey.50 (#F0F2F5); corresponding borders → core.grey.200 (#C6CCE0); disabled checkbox check and radio bullet → core.grey.200. Toggle selected+unselected disabled fill → core.grey.200 and bullet → core.grey.100 (#E3E7EE). Default/hover states, geometry, core and 7slots token JSON unchanged; no new paths.

Figma binding correction: selected hover checkbox check-mark wrapper border uses contextual.selection-controls.controls.checkbox.border.selected.hover instead of radio-button.border.selected.hover. Applied in Winnita copy and explicitly approved original7slots layer46964:328671. This removes stray green wrapper border, without changing check glyph or checkbox fill/size. Annotation70163:1067 on Forms page. This is a Figma assignment fix, not a JSON value edit.

Validation: exact14 disabled-role whitelist,1674 identical paths/types across V2 brands, complete reference graph checked, core and7slots byte-identical.

## 2026-12-01 — List item migration and Winnita bullet binding

Figma-only migration:92 live Old instances replaced with New (9 Number,83 Bullet). Original text, numbers, widths and parent placement verified against backup. No source hyperlinks found.20 email rows grew2px due to new marker minimum height.97 additional API references belong to detached deleted branches without a PAGE; these were excluded. Four unused Old component variants (two7slots/twoWinnita) then deleted after confirming no live uses. No JSON value or core changes required. Backup and verification are in workspace outputs/list-old-new-live-backup-2026-12-01.json and list-old-new-verification-2026-12-01.json.

Latest Winnita copy70187:102886: ellipse I70187:102891;60267:100175 now uses semantic.icon.default.primary instead of semantic.icon.banner-cart.primary, resolving core.grey.400 #525252. Previous edited copies were replaced by user; the fix was applied again to the actual current copy and visually checked on white. This layer binding is saved in Figma; GitHub token JSON cannot apply it to a new clone automatically. Source7slots bullet binding remains unchanged.

This commit documents the completed Figma work only. Token files, core and theme activation remain unchanged.

## 2026-12-01 — Approved Winnita button loader white (local)

Preview70197:132930. Existing contextual.loader.button reference changed core.grey.800 → core.white.a100 (#FFFFFF), matching filled green/red button labels. Default loader stays core.brand-10.500 (#39CC59), dark-surface loader stays core.white.a100. Only one token object changes, no new paths, no core/7slots edits. Existing Figma animation/template arcs were assigned contextual.loader.default where unbound, preserving geometry. Preview backgrounds are demonstration-only, not loader component fills. Token change prepared locally, not pushed.

Loader button change approved for GitHub export; verified exactly one token difference and unchanged7slots. Supersedes local/not-pushed status.

## 2026-12-01 — Approved Winnita Toast light surfaces, no shadow

Visual preview70202:16712 based on source47027:141097. Four existing token updates: contextual.notifications.fill → core.white.a100; notifications.border → core.grey.200 (#C6CCE0); notifications.close → semantic.icon.default.primary (#525252); shadow.notification now a zero-size transparent effect referencing core.white.a0. Base shadow.drop scale remains available unchanged.

All eight Action/Simple and Success/Warning/Error/Info variants retained. Status colors and existing typography/radius/button tokens unchanged. Shared notifications roles may also affect other Winnita notification components; those are not newly visually reviewed. Figma cards have1px outline, but original instances lacking a stroke require component stroke setup; JSON cannot add one automatically. Preview small unsupported Proxima Nova badge replaced locally with Akshar Regular while preserving11px size. Original7slots component and token values unchanged.

Validation: exact4-token whitelist,1674matching paths/types, alias graph including alpha-zero modifier checked; core and7slots byte-identical. No new tokens.

## 2026-12-01 — Toast source border binding restored

Follow-up to the Toast export70f526b: user-created copies lost the outline because the original component had strokes=[] and strokeWeight=0. All8 Action/Simple status variants in original47027:141097 and current Winnita copy70205:355843 now have an Inside1px stroke with Tokens Studio borderColor → contextual.notifications.border and borderWidth → border-width.025. Verified all16 component variants have both assignments and width1.

7slots uses its existing transparent border value, preserving its appearance; Winnita resolves core.grey.200 (#C6CCE0). A visible before/after annotation was added by the original Toast. This supersedes the earlier statement that the original component remained untouched: its border setup is now corrected, while its token values remain unchanged. The assignments are saved in Figma; this commit documents them and does not apply layer bindings through GitHub. No token JSON, core, schema, or theme activation changes are needed.

## 2026-12-01 — Approved transparent Winnita Tertiary default fill

contextual.button.tertiary.fill.default now references core.white.a0 instead of semantic.background.brand.tertiary.default. The existing alpha modifier resolves to fully transparent, replacing the prior10% dark fill. Applies to every Winnita Tertiary default-state consumer, not only Toast/Popover. Borders, text, dimensions, radii, hover/active/disabled states, shared semantic definitions and7slots remain unchanged. Exactly one existing token value changed; no new paths.

Figma approval previews: Toast70214:16951 and Popover70210:16730; five Tertiary buttons have transparent fill. Their temporary fill assignments currently reference core.white.a0 directly and can be rebound to contextual.button.tertiary.fill.default after sync. Light-blue notification surfaces in these previews are a separate Figma-only change and are not exported by this button commit.

## 2026-12-01 — Approved Winnita light-blue notification fill exported

contextual.notifications.fill → core.brand-30.50 (#EBF1FF), replacing core.white.a100. Matches production-reference section70205:724894 and approved Toast70214:16951/Popover70210:16730 previews. This supersedes their previous Figma-only background status. Existing Toast/Popover surfaces and pointers bound to this shared role inherit the light-blue fill; other notification consumers of the same role inherit it too. Border, text, buttons, status colors, shadows and radii are unchanged by this export. Exactly one existing token value changed, with a direct existing core alias; no new paths, core edits or7slots changes.

## 2026-12-01 — Approved notification radius2 and heading/status bindings

Existing Winnita border-radius.popover and border-radius.toast&cookies now reference border-radius.core.100 (2) instead of core.300 (8). The shared toast&cookies role also affects its other existing consumers, including Cookies. Exactly two token aliases changed; core, heading definitions and7slots JSON remain unchanged.

Current Figma copies: Toast70215:726275 and Popover70215:726629. All11 notification surfaces were previewed with2px radius; their temporary direct core.100 radius assignments can be rebound to the matching component radius role after sync. Ten title/message layers now use existing heading.ml (Teko Regular400,22/24); body text remains Akshar. These typography assignments are stored in Figma, not introduced as new JSON tokens or changes to shared text composites.

Eight Toast cards use their existing contextual.notifications.toast.status.success/warning/error/info colors for borders. Image Popover uses the existing success role. Geometry is1px top/right/bottom and6px left, Inside. This individual-side stroke geometry is a Figma component setting, not a new token; uniform borderWidth application may reset it and requires component-level review. Popover action surfaces retain the neutral border treatment. Original7slots components were not changed in this package. GitHub stores existing radius values and this record; it cannot apply Figma layer assignments or asymmetric strokes automatically.

## 2026-12-01 — Current Winnita Toast title bindings reapplied

User replaced the previous Toast preview with current copy70215:726791. All8 Action/Simple title layers now reference existing heading.ml instead of text.ml-stronger/text.ml-strong: Teko Regular400,22px font size,24px line height, zero tracking. Body typography is unchanged. Layer IDs:70215:726798,726815,726832,726849,726866,726878,726890,726902 (same70215 prefix). Screenshot verified after reassignment. This is a Figma-only binding correction; heading.ml already has the desired values in GitHub. No token JSON or7slots changes. Git synchronization alone does not remap typography bindings on newly duplicated source components.

## 2026-12-01 — Winnita Toast neutral borders replace status stripes

Current Toast70215:726791: all8 Action/Simple cards now use contextual.notifications.border (#C6CCE0) and border-width.025 (1px), Inside on all four sides. Explicit strokes were restored where missing. Status-colored borders and6px left stripes are superseded for Toast; status icon colors remain unchanged. This does not change the separately previewed image Popover status border. Existing JSON already defines the required border color and width; no token value changes or new paths were needed. The correction is saved as Figma component geometry and Tokens Studio assignments.7slots is unchanged. This commit documents the Figma-only correction; GitHub synchronization cannot create a missing component stroke.

## 2026-12-01 — Approved Winnita Cookies preview

Preview70226:16928 below source47117:7573, with Mobile70226:16930 and Desktop70226:16934 variants. Existing contextual.notifications.fill resolves #EBF1FF; borderColor assigned contextual.notifications.border (#C6CCE0), borderWidth assigned border-width.025 (1px Inside); border-radius.toast&cookies already resolves2px; shadow.notification resolves no visible shadow. Existing text.sm supplies Akshar Light300,16/20; text.button-small supplies Akshar Medium500,13/16 uppercase. Primary button fill #39CC59,22px height and pill radius retained through existing button tokens. No separate content heading exists. Text, cookie icon and original layout retained; visual preview verified.

No token values or paths needed changing: required definitions were already exported in earlier notification/button commits. This commit records approval and Figma-only stroke assignments.7slots source and JSON remain unchanged. GitHub synchronization does not add a missing stroke to source or newly duplicated components automatically.


## 2026-12-01 — Approved Winnita Sticky notification preview

Preview70230:16951 based on70228:740753. Ten existing token aliases updated: sticky-notifications.fill.default → core.grey.500 (#313644); fill.error → core.validation.danger.a20 (20% existing danger color). Success already references core.brand-10.100 (#D9F5E0). All utility-button border/text states → core.white.a100, except disabled → core.white.a50. Core and7slots unchanged; no new paths. Graphite is the nearest selected existing core shade, not exact old-reference #202830.

Figma-only assignments: strip copy uses white text and envelope treatment; both badge outer rings now borderColor → core.white.a100, preserving red centers. Body Akshar Light and utility text Medium; success/error radius2. Existing generic static text roles must not be globally recolored for the dark strip. These layer assignments are saved in Figma; token JSON cannot remap source instances automatically. Preview-only Cyrillic button samples retain their text. No original7slots component changes.


## 2026-12-01 — Sticky badge ring follows strip background

User corrected the white-ring interpretation. Both badge outer strokes in preview70230:16951 now use contextual.sticky-notifications.fill.default (#313644), matching the strip and visually cutting the white button border around the red dot. Red center and utility button white border remain unchanged. This supersedes the white core.white.a100 badge-ring instruction above. Figma IDs: I70230:16966;60574:1112449;60574:1112455 and I70230:16967;60574:1112455. Existing JSON already supplies the required fill.default value, so this is a Figma binding-only correction; no token JSON, core or7slots changes.


## 2026-12-01 — Current Sticky notification bindings corrected after duplication

Current Winnita copy70228:740848 replaced the earlier preview. Strip text I70228:740863;60574:1112446 now uses core.white.a100 instead of semantic.text.static.secondary. Envelope vector fill/stroke assignments use core.white.a100. Both badge outer borders use contextual.sticky-notifications.fill.default, matching the dark strip; red centers retained. Utility-button showcase set70228:740850 fill is also assigned contextual.sticky-notifications.fill.default. Success/Error status and close vectors use existing core.grey.700 for dark contrast. Screenshot verified with white strip text/envelope, dark badge ring, dark utility backdrop and readable status icons.

These are Figma layer assignments, not missing JSON definitions: no token value, core, schema or7slots changes. GitHub synchronization alone cannot replace inherited bindings on freshly duplicated components. This commit documents the corrected current copy; prior deleted-preview IDs are historical.


## 2026-12-02 — Sticky copy70236:355 binding correction

Corrected the user-provided current Winnita copy70236:355. Strip text I70236:370;60574:1112446 now uses core.white.a100; envelope vector fills/strokes use core.white.a100. Status and close vectors use semantic.icon.default.primary (#525252), replacing white on-brand/static roles; this supersedes the earlier core.grey.700 preview instruction for these icons. Both badge outer strokes reference contextual.sticky-notifications.fill.default (#313644), replacing the invalid parent path without .default. Utility-button showcase set70236:357 background follows the same strip fill role. Screenshot verified with readable white strip text, grey status icons and badge ring matching the strip.

Figma-only binding correction: existing token values already resolve correctly. No JSON value/schema/core/7slots changes. Git synchronization alone does not remap inherited layer assignments on other or newly duplicated copies.


## 2026-12-02 — Sticky source bindings and shared contextual roles

User approved a structural correction rather than repeated preview-only edits. Added four identical paths to both V2 sets: contextual.sticky-notifications.text.default/text.status/icon.default/icon.status.7slots aliases preserve prior roles: text.default/status → semantic.text.static.secondary; icon.default → core.grey.900a80; icon.status → semantic.icon.brand.on-brand-secondary. Winnita text.default/icon.default → core.white.a100; text.status → semantic.text.static.secondary; icon.status → semantic.icon.default.primary. Existing7slots token objects are byte-value-equivalent; no core changes.

Winnita fill.error now references existing solid core.validation.danger.100, removing the leftover outer lighten modifier. This supersedes danger.a20: translucent red was unsuitable over the dark page backdrop. The Figma preview uses a pale solid illustrative swatch #FFE8E8; exact LCH-resolved danger.100 should be confirmed by Tokens Studio Apply, not treated as this hex value.

Updated original component group47571:27678 (including main strip60574:1112442, status components60627:141248/60574:1112423, badge source60574:1112454) and current Winnita copy70236:461. Main/status text and glyphs bind the four roles; badge border references fill.default. Utility-button showcase backgrounds follow fill.default. Original source paint properties were not recolored. Annotation70242:355 beside source explains the change. Future duplicates inherit corrected source bindings; pre-existing detached copies may still need migration.

Validation:1678 identical paths/types; all references valid; four additions per set; only prior token value/object changed is Winnita fill.error. Current Winnita screenshot inspected. Actual Tokens Studio7slots→Winnita→7slots Apply cycle has NOT been executed: the plugin must first sync the new repository paths. Source envelope vectors exposed empty paint arrays in API; source binding was assigned without paint mutation and should be checked during that real Apply cycle. No claim of completed end-to-end plugin switching.


## 2026-12-02 — Approved Winnita Scroll light surfaces

Preview70246:4 below original46855:586721. Four existing aliases changed: contextual.scroll.fill.default → core.grey.200 (#C6CCE0); fill.transparent → core.grey.300 (#A1A6B0); contextual.slider.carousel.dots → core.grey.200; contextual.progress-bar.normal.primary.container → core.grey.100 (#E3E7EE). Active track remains existing core.brand-30.600 (#0848A1). Geometry, radii, typography definitions and other horizontal-scroll roles unchanged. Primary progress container is shared: its other existing consumers inherit the new light track. No new paths/core/7slots changes. Preview visually checked on white; no original component binding changes required.


## 2026-12-02 — Approved Winnita Popup preview and radii

Preview70260:76 below source47113:504664 retains new slotted Popup structure. Seven existing Winnita aliases updated: contextual.popup.bottom.fill → core.brand-30.50 (#EBF1FF); four desktop and two mobile top corner radius roles → border-radius.core.100 (2px). Mobile bottom corner roles remain core.0. All core and7slots JSON values unchanged; no new paths.

Figma-only preview bindings: inner close glyphs use contextual.popup.close-icon-fill, bottom surfaces use contextual.popup.bottom.fill instead of the misleading contextual.popup.overlay role, and Popup surface outlines use contextual.popup.border with border-width.025. Existing text/heading/button definitions reused; placeholder banners and underlying screen still belong to7slots.

Source structural fix explicitly approved: Bottom-content62297:330386/62295:327467 and preview70260:116/133 bind radius core.0; outer source and preview normal-with-bottom components clip content. This removes independent bottom24px radii that conflicted with Winnita2px. Source outer radii preserved (desktop currently hardcoded24, mobile top16/bottom0); no assertion that these source values equal existing7slots desktop token16. Annotation70262:149 explains the change. Desktop/mobile previews checked after fix. Token Studio Apply to source corner roles still needs review because original hardcoded geometry and token defaults differ; do not silently normalize7slots24→16.


## 2026-12-02 — Shared Popup heading path, Winnita Regular uppercase

User requires identical component typography bindings across brands. Retain source heading.lg-stronger; supersedes Winnita-only heading.ml/xl remapping proposals. Winnita heading.lg-stronger now uses accent Teko, Regular400, scale-7=28px, line-height xl=32px and textCase uppercase. Existing7slots definition unchanged. No new paths/core changes; heading.xl remains unchanged. One existing typography token object updated.

File audit found304 text layers bound to heading.lg-stronger across35 pages; applying Winnita intentionally updates all those consumers, not only Popup. Current copy70267:692335 already uses this path; two bound text layers were previewed with Teko Regular28/32 uppercase. Other current copy colors/body typography had7slots appearance at inspection; only requested title styling was previewed, not a fully applied Winnita theme. Figma source heading binding remains unchanged.


## 2026-12-02 — Prepared common Popup bottom/close/radius bindings

Explicitly approved source mapping correction.7slots bottom.fill now aliases existing core.brand-60.600a60 (same prior contextual.popup.overlay output), bottom.border → core.white.a0, close-icon-fill → core.white.a85 (same prior glyph value). Winnita bottom.fill → core.white.a0 and bottom.border → core.grey.200.5 existing aliases total, no new paths/core changes. This intentionally changes previously mismatched/unused7slots contextual role definitions while preserving the original source-layer outputs; any other consumers of these roles inherit the corrected values.

Figma source47113:504664 and current copy70267:692335 updated: bottom fill/border use common bottom roles, stroke top1px and other sides0; inner close glyphs use close-icon-fill; mobile Popup and banner corner bindings use existing popup.mobile roles (7slots16/0, Winnita2/0).32 planned layer changes. Four original bottom fill paint arrays verified unchanged after remapping. Annotation70277:459 explains before/after. Screenshot of light current theme inspected; full Tokens Studio7slots/Winnita Apply-cycle not executed. Individual corner plugin assignments should be verified during that cycle. Prepared locally; not pushed yet.


Correction to Popup binding audit: official Tokens Studio Inspect documentation lists borderRadiusTopLeft/TopRight/BottomLeft/BottomRight, not Figma API names topLeftRadius/etc. Earlier individual-corner assignments were invalid for Tokens Studio Apply. Corrected source47113:504664 and latest copy70279:693402, removed invalid shared-data keys and conflicting uniform radius assignments. Top-only stroke now uses borderWidthTop→border-width.025, other three side-width keys→border-width.0.44 property updates; source dark-bottom/white85-close and current Winnita2px screenshot inspected. Annotation70277:459 supplemented. Real plugin Apply remains to be verified after repository sync. See https://docs.tokens.studio/debug/inspect-tokens .


## 2026-12-02 — Approved Winnita Links preview

Preview70281:323 below source47108:29858 contains all18 Link variants. Reused existing typography bindings: text.sm/text.md → Akshar Light300,16/20 and17/24; sm-stronger/md-stronger → Medium500. Existing semantic.link.default/accent/static default roles resolve core.brand-30.500 (#0A5AC9), hover roles core.brand-30.300 (#4090FF). Existing link.plain.default/hover decorations retained (none/underline). Showcase background changed to white locally for visual inspection; component labels/content preserved. No new tokens, no changed bindings or token values.7slots source unchanged. Git commit records approval only; current token JSON already supplies the demonstrated styles.


## 2026-12-02 — Links native font binding conflict corrected

Current Winnita copy70279:694040 initially showed mixed Inter Default and Akshar Hover states. Default text layers additionally carried legacy native Figma fontFamily/fontWeight variable bindings. Removed those conflicting native font bindings in source47108:29858 and current copy, preserving Tokens Studio typography paths and source Inter appearance. Current copy18 variants verified Akshar Light/Medium, Default #0A5AC9 and Hover #4090FF with existing semantic.link roles; showcase COMPONENT_SET background is white. Source annotation created beside Link source. The mutation request timed out but subsequent canvas read verified it had completed; no duplicate correction was applied. No token JSON values or paths changed; source binding cleanup is Figma-only. Full Tokens Studio re-Apply remains to be verified by user.


## 2026-12-02 — Approved soft Winnita Progress palette

Preview70290:18 based on46674:465763,17variants. Eleven existing progress-bar aliases updated: normal.primary track/container → brand-30.300/100; secondary track/container/border → grey.300/100/200; static track/container → grey.300/100; outline primary/static track/container → brand-30.100/grey.200. All colors reference existing core. Text aliases, geometry, pill radii and7slots unchanged. Shared Primary container/track consumers, including the Scroll specimen, inherit the softer palette. No new paths.

Figma-only preview: text.xs-strong rendered Akshar Regular13/16, two stale radius references progress corrected to border-radius.progress in copy. These source radius bindings and generic text role consumers still require separate source review before global migration. The Links text-decoration NONE workaround is not included in this Progress export.


## 2026-12-02 — Local Statuses restoration and Winnita preview (not pushed)

Added11 identical missing context paths to both sets: status.fill.normal five states, content.normal five states, fill.transparency.info. Fill normal states reference existing core validation500, info accent, neutral grey100 in Winnita/brand-30.50 in7slots; normal content white except default grey400. Info transparency uses existing brand-30.500a10. Winnita existing transparency default fill/content corrected to grey50/grey400. No new core colors. Statuses source bindings and visual paints untouched.

Important: original7slots missing-role paints are historical hardcoded shades (#13BE66 green, #FFAA00 warning, #FA1D1D red, #0F87E7 blue, #DBE9FF neutral and #555163 content) and do NOT exactly match current core aliases. Restored7slots definitions are proposals using existing core, not an exact visual preservation claim. Do not push/apply these additions without accepting that difference or resolving an exact-match policy. User was informed; original untouched. Current source snapshot available in tool evidence.

Preview70296:58 contains20variants, Akshar Regular via existing sm/md-strong tokens, radius8 via existing switcher.general role (shared value not modified). Winnita status colors resolved with coloraide LCH math matching Tokens Studio darken/lighten algorithm; no literal colors stored in status JSON. Both sets1689matching paths/types; references valid. The separately pending text-decoration.none NONE workaround remains local and excluded from this package approval. Not pushed.

Statuses restoration approved for GitHub export. User explicitly chose existing core values over exact legacy layer shades;7slots colors will follow its core after Apply. No new/modified core tokens. Radius7slots12px and Winnita8px via existing switcher.general preserved. Prior not-pushed/proposal restriction superseded for this package; Links NONE workaround remains excluded.


## 2026-12-02 — Approved filled Success/Warning dark content

In both sets contextual.status.content.normal.success and .warning now reference core.grey.600 instead of white.a100.7slots resolves #1B2442, Winnita #192947. User explicitly approved this7slots visual change for legibility. Figma source47042:43894 updated8text/dot layers (large/small2statuses), with annotation beside it. Fill colors, geometry, radii, transparent statuses, Error/Info and core definitions unchanged. Exact2-token whitelist verified per set; paths/types unchanged. Unapproved Links NONE workaround excluded from export.


## 2026-12-02 — Approved Winnita Switcher light palette

Four existing contextual.switcher aliases changed: fill → core.grey.50 (#F0F2F5); item.fill.active → core.white.a100; item.fill.hover → core.brand-30.50 (#EBF1FF); item.border.active → core.grey.200 (#C6CCE0). Default item remains transparent, existing dark text roles preserved. Current copy70306:569745 had correct assignments but inherited old dark token values, unlike prior preview70301:12. Source now includes Male/Female variants; palette applies to both. No new paths, no core/radius/typography/segment-control/7slots edits. Exact4-token whitelist validated.

Obsolete local text-decoration.none NONE workaround discarded without export after user confirmed Links already work. No Links token changes in this commit.


## 2026-12-02 — Tabs Winnita

Approved preview70310:199: active green line (brand-10.500), hover without underline, primary dark hover/active text, secondary default. Light placeholder icons use existing grey200/300/100. Section active blue50, normal/banner dividers use existing semantic divider. Shared badge unchanged. Added identical contextual.tabs.typography path in both brands: 7slots aliases text.md-stronger (same visual); Winnita aliases heading.ml (Teko Regular22/24). Source and preview typography bindings migrated together; source annotation documents binding-only change. Core and all pre-existing 7slots values unchanged.


## 2026-12-02 — Static Progress text on white showcase surfaces

Figma section70330:59398, page46674:465714: Static outline value46694:445455 and circle percentage46694:445450 changed fill binding from semantic.text.static.primary to existing semantic.text.static.secondary. In 7slots primary resolves to light grey50 and disappears on white; secondary aliases dark core.grey.900a80. Winnita secondary aliases core.grey.400. Same binding across themes; no core, semantic values, token paths or JSON changes. White showcase rectangles retained. Annotation added beside source. This commit documents Figma bindings only; Git/Token Studio sync cannot apply node remapping by itself.


## 2026-12-02 — Timer Winnita

Approved preview70339:68. Existing timer cell fill/text retained (white and static secondary). Winnita border.light → core.grey.200, dots → core.grey.300. Shared contextual.timer.typography.xl added in both sets: 7slots heading.xl-stronger unchanged visual, Winnita heading.xl-strong Teko Medium500 28/32. Cell radius binds existing border-radius.input.md: 7slots8px, Winnita2px. Shared contextual.timer.number-cell.shadow preserves existing manual 7slots shadow (legacy color retained, dimensions from depth); Winnita aliases existing zero shadow.input.default. No Core changes. Old/M2 retained and live usages not replaced. Source and preview bindings unified; source annotation records binding-only migration.


## 2026-12-02 — Tooltip Winnita and responsive shared layout

Approved preview70346:346; responsive examples70350:550. Min144/max360, fixed width resizable and height hugs content, nested wrappers/text/button stretch. Source7slots shares layout migration and annotation; existing colors/fonts/shadow preserved. New identical paths contextual.tooltip.border (7 transparent, Win grey200), contextual.tooltip.typography.label (7text.sm, Wintext.sm-strong), border-radius.tooltip.sm/md (7core100/core300=4/12; Wincore100=2). Win secondary text now static.secondary; shadow.tooltip aliases existing zero shadow.input.default. Amounts/currency retain text.md-strong (WinAksharRegular17/24). Arrow adds open border contour and fill-colored join mask, same construction both themes. No Core changes.


## 2026-12-02 — Winnita game thumbnails

Preview70360:4297 approved. Win radius thumb-games→core100=2 incl nested masks and provider-strip bottom-only corners. More normal/card grey50, border transparent; blue existing semantic content. Loader brand30.100 with grey300 mark. Overlay→brand30.700 alpha80 (existing core approximation #063D78; production CSS rgba17,47,110,.8); no Core addition. Shared contextual.thumb-games.typography.demo: 7 text.md-strong / Win text.md. Overlay Demo/restriction text rebind white banner semantic, description retains text.sm. Malformed contextual.thumb-games .overlay remapped to contextual.thumb-games.overlay in source+preview. Source7 existing values retained. Winnita loader SVG remains preview-specific asset, not switchable via color tokens; original7 loader retained. Shared labels/favorites and button component styles not globally changed.


## 2026-12-02 — Winnita thumbnail gradient and white favorite stars

Approved follow-up: Winnita contextual.thumb-games.overlay becomes linear-gradient(0deg, core.brand-30.700 at0%, core.brand-30.600a60 at79.69%, core.brand-30.800a30 at100%). Existing core aliases only; mirrors source7 gradient positions/direction with blue Winnita palette. Replaces prior flat alpha80 overlay. Figma source+current copy70363:174013 favorite star glyphs rebound from semantic.link.default.default to existing semantic.icon.banner-cart.primary, ensuring white on game images/overlay in both brands. Star change is Figma binding-only. Source7 overlay65880:761117 and all7 JSON values unchanged; Core unchanged.


## 2026-12-02 — Darker Winnita overlay approved

Approved comparison70372:147: bottom core.brand-60.600 #243464 at100%; middle core.grey.600 #192947 at80%, position79.69%; top core.grey.700 #14213A at70%. Two identical contextual.thumb-games.overlay-stops.middle/top aliases added to both sets for alpha modifiers, avoiding new Core colors and invalid rgba(hex, alpha) syntax. Only Winnita overlay consumes these helpers; 7slots existing tokens unchanged. Typography/radius not modified by this follow-up.


### 2026-12-03 — Winnita Nav-menu exact pale-cyan primitive (local, not pushed)

Approved reference surface #E3F9FF is now core.brand-30.25 in Winnita. Added the matching path in 7slots as an alias to existing core.brand-30.50, without changing any existing 7slots token. Four existing Winnita contextual fills (menu-item.fill.active and mob.fill.default/active-login/active-logout) reference the new primitive. Preview70497:24012 restored to exact pale cyan. JSON parsed and existing 7slots values compared against HEAD successfully. Remaining navigation token/binding package and publication are pending; this entry does not claim that radii, tracking or control remaps have been exported.


### 2026-12-03 — Approved Winnita navigation publication package

Supersedes local/pending status above. Updated existing menu-item active fill/border and mobile icon/text/fill/border roles, mobile and navigation-control radii to core.full; text.xs-strong now references new letter-spacing.minus-0-2px (-0.2px). Added matching negative primitive to both sets; existing positive0-2px/button-medium tracking is unchanged. core.brand-30.25 is #E3F9FF in Winnita and aliases existing core.brand-30.50 in7slots.1701 matching token paths; existing7slots tokens deep-compared unchanged. JSON aliases checked for missing references; changed alias chains resolve correctly. No new grey primitive: control borders use existing core.grey.200 (#C6CCE0).

Figma approved preview70497:24012 uses existing text.md-strong for Providers Regular17/24; white provider/search surfaces remapped to contextual.homepage.nav-menu.button.fill.default, borders to existing input border roles, radius to border-radius.homepage.nav-menu.button, and control icons to core.grey.600. These are Figma assignments, not automatic changes to every original source instance. Mobile category icons use mob roles instead of desktop default. Original7slots component cleanup remains incomplete (Breakpoints menu min-height and inherited Brionis search icons); excluded from publication. Apply should be reviewed on the approved Winnita preview; audit original template bindings before claiming whole-file theme-switch parity.


### 2026-12-03 — Shared Winnita xs tracking

User approved global tracking consistency. Existing text.xs and text.xs-stronger now also reference letter-spacing.minus-0-2px, matching text.xs-strong. These are shared typography tokens: all Winnita consumers of these styles inherit -0.2px after Apply. Font weights unchanged (Light300 / Regular400 / Medium500). Current Winnita section70489:502135 category labels remapped to text.xs Default and text.xs-stronger Active; reference70489:502779 and dark7slots section untouched. Only two composite values changed, no new tokens, no7slots edits.


### 2026-12-03 — Winnita navigation controls radius2

User requested2px corners on desktop category items and provider/search controls including mobile providers. Updated existing Winnita border-radius.menu-item, homepage.nav-menu.general and homepage.nav-menu.button to core.100=2. Mobile category circles retain menu-item-mob→core.full. Source mobile controls (Search+providers only) remapped menu-item-mob→homepage.nav-menu.general: both7slots roles resolve12 so original visual preserved. Current Winnita70509:205390 corners updated. No7slots JSON changes, no new tokens. Figma source bindings must be included when cloning; JSON alone does not remap controls.


### 2026-12-03 — Provider/search control binding fix

Added matching contextual.navmenu.control.fill.default and contextual.navmenu.control.icon to both sets, entirely from existing core.7slots fill→brand-30.50a25 (same previous category-role alias), icon→white.a100; Winnita fill→white.a100, icon→grey.600. Existing7slots values unchanged. Source Search+providers frames remapped away from category fill/border to new control fill + semantic.border.static.default; radius returned to menu-item-mob (7slots12 / Winnitafull). Original native paints preserved. Web Providers obsolete icon.general→existing contextual.input.icon.invert.tertiary (7slotswhite50 matches native; Winnita dark50). Current white section70513:209033 updated and rendered with visible icons and roundedwhite controls. Category circles/web2px remain unchanged. Core not extended.


### 2026-12-03 — Winnita Header item hover

Approved Winnita-only contextual.header.item.fill.hover: core.brand-10.400a10→existing core.brand-30.500a10 (blue10%). All other header tokens/core/7slots unchanged. Four-state preview70520:24007 on navigation page: Defaultgrey, Hoverblue/pale blue, Selectedblue/transparent, Disabledgrey; existing text.md-strong AksharRegular17/24, radius2. Header source originals unchanged.


### 2026-12-03 — Categories item arrow visibility

Winnita contextual.homepage.section-item.nav-arrow.fill→core.white.a100; border→core.grey.200. Only2existing aliases changed; no new tokens/core/7slots edits.5Figma arrow glyph bindings in source70489:502037 switched semantic.icon.banner-cart.primary→existing contextual.navmenu.control.icon. Both7slots aliases resolvewhite100; source paints unchanged. Winnita glyph darkgrey600. Category gift illustrations remain externalassets. Preview70521:31848 uses existing category/text roles and text.md-strong; arrow native6px radii left unchanged (no dedicated radius binding yet).


### 2026-12-03 — Blue Categories item Hover

Approved Winnita contextual.category-item.fill.hover→core.brand-30.100 (#DEE8FF), replacing semantic.background.slate-1 warmgrey. One existing contextual token changed, no new paths/core/7slots edits. Default remainsblue50, Selected retainsblue border. Preview70521:31848 verified.


### 2026-12-03 — Category arrow radius

Added matching border-radius.core.150 intermediate step (7slots6, Winnita3) and border-radius.homepage.section-item.nav-arrow (7slots→core150=6; Winnita→core100=2). New paths needed because original arrows were hardcoded6 with no existing6radius primitive.5source shape bindings now use arrow radius role; original concrete7slots6 unchanged. All pre-existing JSON values compared unchanged in both sets, path parity and references checked. Prior preview70521:31848 has been removed by user; current copy may require Apply from updated source.


### 2026-12-03 — Master-first rule and Winnita Menu shadow audit

Added mandatory master-first Figma workflow to AGENTS.md: inspect own and parent masters, preserve content/property overrides, validate assembled instances, retain assets, annotate source and distinguish preview from publication.

Menu sources46959:216476 (7slots) and70540:43311 (Winnita) inspected. Shared Button masters27592:30462/31649,46587:109994,27592:31453/31661,46549:482129 already have no DropShadow (Tertiary retains BackgroundBlur). Unwanted shadows are legacy native effect overrides inside menu masters, not a missing brand token: offset0,2 / blur8 / opacity50%, with old/current variable bindings and no Tokens Studio boxShadow assignment. Removed DropShadow from19Button instances inside physical Winnita Menu COMPONENT variants; retained all BackgroundBlur and other effects. Nested balance-menu child inspected separately under its owning Winnita master. Original7slots masters, Button masters, all token JSON and common shadow scale unchanged. Previewed menu alterations are Figma-only; committing workflow documentation does not publish new menu/token values. Tab-bar theme package remains preview-only pending implementation/publication; adding its new state was a separate Figma source change.


### 2026-12-03 — Approved Tab-bar and global Winnita Warning Badge publication

Supersedes preview-only status. Winnita Tab-bar whitefill, grey300defaulticons, blue500activeicons, grey60080%defaulttext, green500specialcircle/whiteglyph, blueprogress/upicons and white/blue50Up surfaces with grey200border. Warning Badge globally (not onlyTab-bar) uses existing core.validation.warning.500 (#FF9B25); sharedBadge masters alreadyuse contextual.badge.warning.fill/text. Tab-bar badge.fill aliases same globalrole inWinnita; prior7slots value untouched. Shadows Tabbackground andnewUp shadowrole transparentviaexistingcorewhitea0/zero dimensions. ExistingWinnita coreandcommonshadow.drop scale untouched.

7matching role additions per set: border-radius.tab-bar.top/bottom/special (7slots12/0/full; Winnita0/0/full), contextual.tab-bar.panel.border (7slotstransparent / Winnitagrey200), contextual.tab-bar.typography.default/active (7slotsexistingxs-strong/xs-stronger; Winnitaexistingxs/xs-stronger), shadow.up-button (7slotsexistingdrop.md / Winnitazero).1712matching paths, allaliaseschecked/acyclic. All pre-existing7slots JSON tokens deep-compared unchanged.

Figma source70489:502035:71staleassignments to10missingtransparent helperroles cleared withoutcreating redundanttokens,39roleassignments addedinmasters; snapshots ofnativepaints/radii/effects unchanged.4demonstrationpanelinstances hadstale rootassignments updatedaftermasters. Captions use contextualtypographyaliases;SpecialActive70537:32625 retained. Badgeinstance directcore overrides→existingglobalcontextual.badge.warning.fill. Paneltop/bottomassignedseparatecontextualradiusroles;centralcircleusesroleinstead ofdirectcore.full. Upmasters usecontextshadow.up-button. Finalsource tokenpathlist has no missingroles.

FinalWinnita QA frame70570:44553 generatedfrompreparedJSON values inclalpha, typography,radii,effects; visuallyverified. This is not a recorded interactiveTokensStudioApplycycle; user shouldrefresh/applyfromGit tocorrectedmastersandcheckownexistingclonesforstaleoverrides. Original7slots nativevisualsunchanged. GlobalWarningBadgecolour/trackingexistingstylesarebrandwidebyexplicituserapproval.


### 2026-12-03 — Winnita mobile header: existing roles only

Approved preview70579:44795 / dedicated Winnita preview masters70577:44724 retained. Source section70557:349882, shared header60129:405616, Balance60217:47175 and owning controls variants inspected. Eleven Tokens Studio color assignments corrected master-first: Balance amount banner-cart.primary→semantic.text.default.primary; balance arrow default.secondary→contextual.input.icon.invert.secondary; burger vector inside owning header controls banner-cart.primary→contextual.navmenu.control.icon. These existing roles resolve to identical original7slots white100/white70. Native paints, geometry, fonts and effects of original7slots masters were not changed; global Button/icon asset masters were not recolored. Existing invalid bare/new header border assignments in the scoped source were targeted to the existing transparent border.default role. Legacy Mobile Header/old2 retained.

Only two existing Winnita JSON values changed: contextual.header.desktop.special-menu-item.balance.fill→core.white.a0 (shared mobile/desktop balance surface); shadow.header.general-current→zero depth/blur with core.white.a0. No new paths/core values;7slots JSON byte-unchanged. Header source master currently has no native effects; the shadow token also covers other existing consumers.

Typography caveat: approved Winnita-specific preview master uses existing text.md-strong (Akshar Regular17/24). Shared original Balance master retains text.md-stronger to preserve7slots font weight. This publication does not change global typography or promise that original shared master's Apply produces Regular. No new balance-specific typography path was authorized. Annotation70586:45102 records this explicitly.

Validation:1712 matching paths, JSON parse, all aliases exist and are acyclic;7slots deep-compare unchanged. Final Winnita login master screenshot verified. Interactive Tokens Studio refresh/Apply was not executed; existing instance overrides may require inspection after refresh. Preview and source-native preservation are separate checks.


### 2026-12-03 — Header Registration stale size/shadow overrides

User approved a Figma source correction affecting both brand outputs at this header location. Owning controls master47417:385844 contained Registration48957:125075 with native40px/DropShadow despite MD token metadata; Login60520:374163 was32px/no shadow. Shared Button masters27590:27153 and27592:31420 already have no effects. Removed stale parent-owned button effects; rebound both buttons height/horizontal padding/gap to existing current variables for button.height.md/button.padding-horizontal.md/button.gap.md. Kept text, types, colors, radii and content-driven width. No blanket reset or asset detachment. Current Figma variable values yield32px; repository theme values remain7slots36/8/0 versusWinnita32/16/4. The earlier statement that MD is32px in both sets was corrected before applying.

After master fix, three assembled Registration instances retained native overrides; corrected only their stale height/padding/gap/effects. All nine Button instances in source section70557:349882 now32px under current Figma values and no DropShadow. Winnita preview masters retained32px/16px/4px and no effects. Annotation70586:45102 extended. No token JSON values or paths changed; this documentation-only commit records a Figma fix, not a required new Tokens Studio pull.


### 2026-12-03 — Desktop Header existing icon roles

Approved Winnita preview70595:46682 based on source Header/current47417:390067. Source owning header master updated: four vector fill bindings (burger two vectors, Sport, Live) now use contextual.header.item.icon.default, replacing missing legacy icon.primary and sidebar menu-item.icon.default. Existing header/sidebar roles resolve identically for Sport/Live in each brand;7slots native fills snapshot-compared unchanged. Removed legacy shadow.button/radius.button assignments on the nested burger inside the owning header master, plus its stale native DropShadow. Parent Header item owns surface/radius; linked icon asset kept intact.

Burger60379:1535457 is a remote read-only component: direct master write was rejected, so all successful corrections were applied in the accessible owning Header master, not the external asset. No global asset/style reset. Six assignments changed, no write errors in completed owning-master operation. All V2 token JSON files remain unchanged. Documentation-only publication; preview typography/logo/theme changes remain preview-only, not claimed as source-variable changes.


### 2026-12-03 — Header cleanup and approved typography/padding comparison

Figma-only cleanup completed across desktop Header47417:390067/Header item52057:15880/controls34817:687688 (458nodes,40equal-value nativebinding migrations) and mobile Header60129:405616/controls34841:73000/Balance60217:47175/localLabel46854:7953 (607nodes,23direct+4numeric effectalias migrations). Existing59527currentcollection reused;noCore/tokenJSON/pathchanges. Remoteassets keptlinked. HiddenRegistration48957:125069 hadconfirmedstaleDropShadow despitecleanButtonmaster27590:27153;removedonlyeffect,geometry/visibilityunchanged. ThreeinheritedobsoleteTokensStudioassignments onremoteBurgerremainexplicitlydeferred;noassetsdetached.

User approved comparison70612:46909: sixLevel fontweight overrides old700→existingcurrenttext/stronger600, and twoRegistration textwrap paddings old8→existingcurrentbutton/text-padding-horizontal/lg4. Applied inowningmobilecontrolsmasters;originalLabelmasteralreadyusescurrentregularroleandwasnotgloballyreweighted. Sizes/colors/contentpreservedexceptexplicitlyapprovedweight/paddingdifference. No newannotationsforroutinecleanup. Documentation-onlypush;CoreandallV2JSONunchanged.


### 2026-12-04 — Winnita header special-menu radius

User approved publishing one existing radius alias: Winnita border-radius.header.desktop.special-menu-item core.200→core.100, resolving4→2px. Applies to every Winnita consumer of this existing header radius (including balance/profile controls); no new paths. Core primitives and all7slots JSON remain unchanged;7slots header radius still8px.

Figma preview70623:49506: related masters updated to2px and assembledBalance70623:49511 stale999radius override removed. Deposit remainsfull. Profile glyph inWinnita previewmaster70623:49466 usesexisting contextual.header.desktop.special-menu-item.current.icon→#525252; this is a Figma binding fix, not an icon-token JSON edit. Original7slots profilemaster65823:521891 remains unchanged. This publication does not port all preview typography/geometry into sharedoriginalmasters. Validated JSON/1712matchingpaths/allaliases/acyclicgraph/Coreand7slotsunchanged. No routineFigmaannotation added.


### 2026-12-04 — Pending Winnita unified primary content colour

User compared appliedcopy70640:305254 (not a source master) with productionreference70640:306092. Reference ordinaryicons and balance text are #192947 at80%; appliedtext was #192947100%, navicons#192947100%, arrowsrgba(20,33,58,.7), oneburgerincorrectlyusedlinkblue. User approved updating existing basic semantic roles and mapping controls to them, without newCore.

Four existing Winnita token objects changed: semantic.text.default.primary and semantic.icon.default.primary both referenceexistingcore.grey.600 with TokensStudio alpha modifier0.8/lch; contextual.navmenu.control.icon and contextual.input.icon.invert.secondary now aliassemantic.icon.default.primary. Existing Core/primitives/typography/brandcolours and all7slots JSON unchanged,1712matchingpaths/noaliasesmissing/no cycles. This is intentionally BRANDWIDE for every consumer of these existing roles, not justtheheader; captions/secondarytext/heading/link/buttonforegroundroleswere notchanged.

Sourceowningmobilecontrolsmaster46801:523775 burgerI46801:523778;46591:75390;9014:356 fillassignmentlink.default.default→contextual.navmenu.control.icon, nativepaintnotrecolouredglobally. Isolatednewpreview70647:45456 (cloneofuserappliedcopy) shows maintext andcontrolglyphs at#19294780%, including confirmedblueburgerroleoverride. Usercopy70640:305254 andproductionreference70640:306092 leftuntouched. Screenshotverified. Changes prepared but NOTyetcommitted/pushed; TokensStudioApplynotexecuted. Original7slotsJSON/nativepaintpreserved, but correctlyremappedburgerwillusewhitecontrolroleinsteadlinkblueonfuture7slotsApply.


### 2026-12-04 — Published unified Winnita primary content colour

Supersedes pending status above. User reported source34841:73000 stillappeared dark afterApply because approvedfourrolechanges hadnotbeenpublished. VerifiedmasterBalance60217:47182 usessemantic.text.default.primary andbothmasterburgersI47417:385843;46591:75390;9014:356 / I46801:523778;46591:75390;9014:356 usecontextual.navmenu.control.icon. Publishapproved4Winnitarolechanges now: primarytextandiconscore.grey.600alpha80%,navcontrolandinputinvertsecondaryaliasdefaulticon. Sourceandpreviewbindingsalreadycorrect;noadditionalinstancepasses. Primarycolournow#192947at.8 (#47546Conwhite). Core,radiusandtypographyunchanged;all7slotsJSONunchanged;1712matchingpathsandacyclicreferencesvalidated. Refresh/pullTokensStudiofrommainbeforeApply;thisisnotarecordedinteractiveApplycycle. Brandwideprimaryroleimpactwasexplicitlyapprovedpreviously.


### 2026-12-04 — Pending Winnita balance card visibility

User reported missing Email and nearly invisible balancecard surfaces onwhite dropdowns. Sourcecompactmenuwrap65858:297019 Email65802:288852 stillusedsemantic.text.banner-cart.primary;reboundONLYmasteremailfill→existingsemantic.text.default.primary. 7slotsvaluewhite100unchanged;WinnitaafterApplyusesprimary#19294780%. Otherexaminedtexts alreadyusecorrectdefaultroles;no blankettextrecolour.

OneexistingWinnitarolevalueprepared: contextual.balance.item.fill core.white.a10→semantic.background.slate-3→existingcore.grey.50#F0F2F5. Appliesbalancecardsviaexistingbindings;Core,all7slotsJSON,primarycoloursettings,radii,typographyunchanged. No pathsadded.1712matchingpaths/references/cyclesvalidated. Maincardicons/badgesretained.

Newisolatedpreview70669:27131 withdedicatedpreviewmasters70667:26914;menu/card/compactprofile renderedfromcurrentpreparedJSON,screenshotverified:Emailvisibleand3balancecardsdistinctonwhite. Originalcomponentgeometry/contentunchanged;onlymasterEmailbindingfixed.FigmaApplynotexecutedandGitpublicationPENDING. No newannotationforroutinefix.

2026-12-04 pendingreadabilitypackageaddition: userrequestedstandardWinnita2pxcardcorners. Existingborder-radius.balance.item previouslyaliasedblur.200(8px);Winnitaonlynowaliasesborder-radius.core.100(2px). Original7slotsaliasblur.200retainedunchanged. Applied2pxonlytopreviewcardmaster70667:26978 andthreeconfirmedpreviewcardoverridesinside70667:26915;sourcecardmasteralreadyusesexistingrole. Coreunchanged. Preparedpackagenow2Winnitatokenobjects(surface+radius),notpushed.

2026-12-04 PUBLICATION: userapprovedpushingthe2balancecardrolechanges(surface#F0F2F5/radius2px). This supersedesPENDINGstatusabove. AllCoreand7slotsJSONunchanged;1712matchingpaths,references/cyclesvalidated. RefreshTokensStudiofrommainthenApplyWinnita. EmailmasterbindingfixissavedinFigmaanddoesnotrequireanotherJSONchange.


### 2026-12-04 — Winnita Homepage Section title

User approved publication and deleted the separate desktop variant, choosing ONE shared component for all sizes. Do not restore the deleted desktop/set. Source had Desktop47142:100206 andMobile47212:226923;Winnita productionreference70645:387420 uses TekoRegular24/26uppercase andAksharRegularlink. Reused existing currentheading roles: retained heading.ml font/size/lineheight but addedtextCase→existingtext-case.uppercase inWinnita. This uppercase change affects allWinnita heading.ml consumers, matchingprevioususerrequirementforuppercaseheadings;notalinktextcasechange.

SecondexistingWinnitarole: contextual.game-counter.fill whitea8→semantic.background.slate-4(#EBF1FF) forvisiblecounterbackgroundonwhite. NoCore/newpaths/7slotsJSONchanges. SourceSection-title owningmastericonvectors contextual.menu-item.icon.default→existingcategoryrole contextual.menu-item.mob.icon.default, same7slotsgradient15/Winnitablue#0A5AC9;nativeoriginalpaintsunchanged. No globalasset/iconmasterrecolour.

Preview70674:169902 usesdedicatedclonedmasters70673:169889/169894. Atpreviewcreationdesktopsourceopacitywas20%;onlypreviewcopywasnormalizedto100% andoriginalopacitypreserved. Desktopsourcehasnowbeendeletedbyuser;thepreviewwasnotarequesttoreintroduceit. Capsdrivenbytypographytoken,characterstringspreserved;Seeallordinarycase.1712paths/referencegraph/Core/7slotsvalidated. RefreshGitTokensStudioandApplyWinnita;nointeractiveApplyrecorded.


### 2026-12-04 — Pending reused Winnita secondary text accent

User explicitly rejected adding a Winning-now amount token: reuse existing semantic.text.brand.secondary and aim to reduce, not grow token counts. Changed only Winnita existingsecondaryvalue core.brand-30.500→core.additionals.gold (#FFC13B, intentionallyexistinggoldratherthanexactreference#FCFF71). No newrole/Core primitive. Winningcardamount master47175:358115 alreadyusessemantic.text.brand.secondary;noFigmaassignmentrequiredforthiscolourchange.

Dependency audit foundtwoexistingcontextaliasesusingsecondary: contextual.ingame.mob.navmenu.item.active and contextual.lootboxes.label.vip.text. To preserve their existingblue#0A5AC9, remapped both toexisting semantic.text.brand.primary;no newtokens. OtherdirectFigma consumers ofsecondarywillinheritgoldafterpublication/Apply;thisisintendedsecondaryaccentsemantics. No fullfileFigmausageauditclaimed.

ThreeexistingWinnitatokenobjectsmodified,1712matchingpaths/countunchanged,allaliases/cycleschecked,Coreandall7slotsJSONunchanged. No separatecontextual.homepage.winning-now.item.text.amount added. ChangespreparedNOTcommitted/pushed. Winning-now backgrounds,whitecardtextandusername typography remain study/proposalonly,notimplementedbythispackage.

2026-12-04 PUBLICATION: userrequestedpushingtheprevioussecondaryaccentpackagebutexplicitlyDEFERREDremovalofallthreeon-brandroles. Published3existingWinnitarolechangesonly,goldsecondaryand2blue-preservingcontextualaliases.1712tokensretained,noon-brandchanges;Core/7slotsunchanged,aliases/cyclesvalidated. Winningblockbackground/whitecardtext/fontadaptationremainfuturework.


## 2026-12-04 — Winning-now Winnita (approved for publication)
Existing background aliases: block → semantic.background.slate-4; default card → core.brand-60.400; hover → core.brand-60.300. No Core changes or new token paths. Source card title and username fill remapped to semantic.text.banner-cart.primary, retaining white in 7slots; username connected to existing text.sm-strong (7slots Inter Medium 12/16). Winnita preview uses current shared typography; its username is 16/20, rather than legacy 13/16. Preview 70688:184518. 7slots JSON unchanged.

Winning-now radius follow-up: existing Winnita border-radius.homepage.winning-now.web → core.100 (2px). Figma source bindings use winning-now.web for slider, card.general for card/BG, thumb-games for nested cover. Source native16/12px preserved; no primitive changes. Preview updated to2px. User approved publication.


## 2026-12-04 — Button text aliases simplified (not pushed)
User requested no new intermediate tokens. In both 7slots and Winnita, contextual.button.primary.text.default and contextual.button.secondary.text.default now reference core.white.a100 directly; their text.disabled roles reference core.white.a50 directly. Existing hover/active aliases remain within contextual.button. Four existing values redirected per set, no paths added/deleted, every resolved token value unchanged, including 7slots. No Core, typography or Figma binding changes. The on-brand semantic roles remain for other consumers pending a separate usage audit.


## 2026-12-04 — Remaining on-brand contextual consumers simplified (not pushed)
Approved existing contextual roles now reference core.white.a100 directly. Both sets: contextual.datepicker.item.text.selected and contextual.deals.timer.text.date. 7slots only: contextual.thumb-games.show-more.content. Winnita only: contextual.header.notification.text. Three existing aliases per set, no paths added/deleted, all resolved token values verified unchanged. Core and typography unchanged. Three semantic.text.brand.on-brand* roles retained pending reliable Figma direct-binding audit.


## 2026-12-04 — Approved removal of three unused brand text roles
Deleted semantic.text.brand.on-brand, on-brand-secondary and on-brand-tertiary from both V2 sets after all repository consumers were redirected to existing contextual/Core roles. Removed corresponding V2/$themes.json export mapping keys. 1709 matching paths per set remain; references/cycles and unchanged resolved values checked. Core, radius primitives and typography unchanged. Figma direct-binding audit is incomplete (page queries returned no text); do not claim these roles have no direct Figma consumers or that Figma cleanup is complete. Native Figma variables/styles were not deleted. User authorized repository cleanup and push.


## 2026-12-04 — Popup tab typography consolidation (not pushed)
User approved removing tabs.pop-up.item.text in favor of existing text.md. Deleted definition from both sets and export map. No JSON consumers required remapping. 1708 matching paths remain. 7slots old style equals text.md (Inter Regular14/20); Winnita text.md is Akshar Light17/24, approved as shared style. game-label.text and Core untouched. Figma local style S:46d889a918e5859c1672a7c4535d555b045ac26c, exists; no exact-style consumers returned by document query, no direct token consumers found on inspected Tabs/Popup pages. Native style retained; no component reassignment claimed without a found consumer.


## 2026-12-04 — Banner accent green in both brands (not pushed)
User explicitly superseded yellow7slots/greenWinnita requirement: banner accent must now be green in both brands. Existing semantic.text.banner-cart.accent now references core.brand-10.500 in both sets (7slots#39C270, Winnita#39CC59). No Core primitive edits/new tokens. Source amount60225:571114 already uses this semantic role; update native source/preview paint accordingly. Winning-now gold/secondary role unaffected.


## 2026-12-04 — Superseding banner accent proposal: reuse brand.primary (not pushed)
User rejected extra banner accent role for this purpose. Reverted preceding unpushed semantic.text.banner-cart.accent changes in both sets to HEAD. Existing Winnita semantic.text.brand.primary → core.brand-10.500 (#39CC59). 7slots remains unchanged at core.brand-10.400 (#2DD890). Existing 28 Winnita contextual blue consumers redirected to semantic.text.static.accent (text) or semantic.icon.static.accent (icon), preserving resolved blue values. Source banner amount and preview use semantic.text.brand.primary. No added/deleted tokens, no Core/typography edits. Existing banner-cart.accent retained; broader direct-binding audit deferred.

2026-12-04 PUBLICATION APPROVED: Winnita brand.primary green and28 blue-preserving contextual aliases; banner master uses brand.primary. No added/deleted tokens;1708 per set. Core and7slots JSON unchanged.


## 2026-12-04 — Restore approved7slots typography baseline (not pushed)
User approved restoring scale-6 from20px to24px and line-height lg from24px to28px in7slots only. heading.lg-stronger remains accent/text.stronger/scale-6/lg and resolves Inter Semi Bold60024/28. Existing consumers: heading.lg-strong24/28, text.lg/text.lg-stronger/wheel.sector.lg keep their sizes with28px line-height. No new tokens, no typography path changes, Winnita unchanged. This explicitly authorized baseline restoration supersedes prior freeze for these two primitive values only.


## 2026-12-04 — Winnita lemon secondary brand accent (not pushed)
User confirmed lemon amount reference#FCFF71. Existing core.additionals.accent-secondary restored fromgreen#3BEA62 to#FCFF71; semantic.text.brand.secondary redirected fromgold tothisCoretoken. This explicitly authorized existingCorevaluechange introduces no tokens. DirectCoreconsumers: contextual.shop.cost-indicator.text&icon, contextual.lootboxes.label.vip.fill, contextual.wheel.sector.fill.active-vip gradient, semantic.text.banner-cart.accent; they also resolve lemon. Gold/purple and7slots unchanged.1708matchingpaths, references valid. Figma amount bindings tobrand.secondary inherit afterPull/Apply; no blanket repaint.


## 2026-12-05 — Remove radius core.150 (not pushed)
User explicitly requested reducing tokens: border-radius.homepage.section-item.nav-arrow now aliases existing core.200 in both sets (7slots8px, Winnita4px); removed core.150 (previously6/3px) from both sets and any export maps. No new tokens. Figma source arrow wrapper roles remain nav-arrow; native visuals should reflect8/4px.


## 2026-12-07 — Rename shared social radius (not pushed)
User approved rename border-radius.header.desktop.special-menu-item → border-radius.social-icon in both sets andexport mappings, same token count. 7slots existingcore.200=8px retained; Winnita existingcore.full. Source Social icon uses renamed role; profile andWelcome bonus use existingbutton.md (7slots8/Winnitafull). Core unchanged; assetslinked.


## 2026-12-07 — Explicitly approved Winning-now amount contextual role (not pushed)
User explicitly approved ONE new matching path in both brands: contextual.homepage.winning-now.item.text.amount. 7slots→semantic.text.brand.secondary (lemon#FCFF71); Winnita→semantic.text.brand.primary (green#39CC59). Winnita semantic.text.brand.secondary now→existingcore.brand-30.500 (#0A5AC9). Core primitives unchanged. Source amount47175:358115 rebound. Prior preview70688:184518 has no active parent and yielded no text targets; preview was not updated and is not claimed complete.1708 matching paths per set; no other new paths.

2026-12-07 PUBLICATION APPROVED: Winnita secondary text accentblueCore; one approved matching Winning-now amount role inbothsets (7slots lemonsecondary/Winnita greenprimary). Source masterbinding updated.1708paths,Core unchanged,aliasesvalidated.


## 2026-12-07 — Betting alias preparation (local; not pushed)

- Preserved all 41 existing Betting token names/types, including legacy token-plus-child paths. No new tokens.
- Updated 22 aliases to existing semantic roles that ultimately resolve to Core: primary content -> semantic.text.default.heading/primary; dark/light surfaces -> semantic.background.slate-2/page; accent palette and alpha variants -> semantic.icon.static.accent.
- Brand sets and Core unchanged. Recursively compared all 41 resolved Betting values/modifier chains on 7slots against HEAD: zero changes. All aliases resolve in both brands.
- Existing notification.notificationError literal #B62D3E deliberately retained pending exact-match mapping; do not claim all values are Core-backed yet.
- User requires preview blue card surface in Winnita. Existing semantic.background.slate-2 resolves white in Winnita, so final secondary.colorsSecondary1 mapping is pending explicit approval for one common brand role. No new role created.
- Source masters not changed in this preparation. Preview state edits remain illustrative; actual Tokens Studio Apply cycle not yet verified.

### Approved background role completion

User explicitly approved one matching role per brand: contextual.betting.background. 7slots -> core.brand-60.800 (#111A32), Winnita -> core.brand-30.50 (#EBF1FF). Existing Betting secondary.colorsSecondary1 and -a80 now reference this role. Both brand schemas gain exactly one path; all pre-existing brand/Core tokens unchanged. All41 Betting names retained and aliases resolve in both brands; recursive7slots values/modifier-chain comparison against HEAD passes with zero differences. Local, not pushed. Figma master/sync verification remains outstanding.

### Figma Betting implementation — 2026-12-07

- Added source component set70820:32171 Betting / Odds button, variants Default70820:32172, Hover70820:32175, Selected70820:32178. Existing Betting fill roles secondary.colorsSecondary3-a15/-a30 and accent.colorsAccent1-15; selected stroke/accent text use accent.colorsAccent1. No new token names. Outcome/Odd exposed as TEXT properties.
- Replaced six inline frames in source event masters68441:387207/387243 with instances70820:48857/48860/48863 and48866/48869/48872. Source values1/X/2,1.26/6.90/9.82 retained. Desktop124x50 Inter14/16; mobile126.667x36 Inter12/16 preserved. Assembled widgets remain1212x296 and896x270.
- Source arrow frames68441:387173/387176 fill+border -> existing secondary.colorsSecondary3-a15; glyph68441:387175/387178 -> primary.colorsPrimary1. Native paints/effects retained on7slots. Background Blur4px applied only to Winnita preview arrows70788:31500/31503, not claimed as theme-switch fix.
- Active category masters68441:387074/387084 border -> existing semantic.border.default.active: transparent7slots and blueWinnita. Inside1px avoids layout shifts. Existing fills preserved.
- Source team logo backplates white10% retained: no existing role found that preserves7slots and becomes transparentWinnita. Transparent backplates remain preview-only.
- Both comparison previews refreshed after replacing inline frames; explicit state variants used for first event+mobile. Winnita preview typography restored after inherited child replacement. Source typography unchanged.
- Full Tokens Studio Apply cycle NOT executed. JSON aliases checked independently; preview remains illustrative, including sourceCore-versus-prod neutral shade differences. Existing notificationError#B62D3E still literal; exactCore mapping pending. No commit/push.

### Publication approval — 2026-12-07

User approved GitHub publication of the prepared Betting package after final read-only verification.41 names/types retained;22 existing aliases updated; one explicitly approved contextual.betting.background role added per brand. Core and all pre-existing brand values unchanged;7slots resolved Betting values/modifier chains match baseline. Full TokensStudioApply verification delegated to user after pull, enabling brand+Betting. Preview-only blur/team transparency and legacy literal error exception remain documented above.


## 2026-12-07 — Remaining Betting source bindings (local, not pushed)

- Preserved all41 production-named Betting paths/types; both brand JSON files and Core untouched relative to e178aa3.
- User explicitly approved existing semantic routing for secondary text. Updated only text.textSecondary/-a30/-a40 -> semantic.text.default.secondary.7slots secondary text now white70 (previous grey100), Winnita darkgrey400; alpha variants retain their own30/40% modifiers. This intentionally supersedes earlier exact7slots resolved-value preservation for these text roles.
- text.textButton -> accent.colorsAccent1 keeps the production name and uses the existing Betting accent (green7slots, blueWinnita), replacing the casino Primary-button fill dependency.7slots previously inherited a button gradient; now a plain accent as in the widget UI. No typography change.
- Bound17 previously unbound source labels in Sections-content68506:71341 to text.textSecondary;88 source digit/text layers in Crypto68510:45526 to text.textPrimary. Kept native paints/fonts/sizes/layout on source while adding metadata; actual Apply verification still pending.
- Bound4 UI fills:68506:70433 -> accent.colorsAccent1-10;68506:70578 -> secondary.colorsSecondary3-a30;68510:45306 -> secondary.colorsSecondary3-a15;68510:45318 -> accent.colorsAccent1. Other asset graphics/image fills preserved.
- Replaced source color-overlay fade68506:70798 with a theme-independent alpha mask (328x61.5, last40px fade, first sibling in68506:70477). No new token/gradient primitive. This removes the dark stripe on Winnita while fading into the underlying background on both themes.
- Paired review board70827:28873 contains source instances for both brands; right-side colors illustrate current Betting values. Source geometry360x1078.5 and322x228 and Inter typography preserved. No token name additions, no commit/push.

- Selected Prematch label68506:70472 uses existing contextual.button.primary.text.default (white in both brands); preserves7slots and keeps the Winnita blue selected background readable. No new role.

### Remaining Betting corner-radius bindings — 2026-12-07

Bound29source containers in HOT BUNDLES,Link,Link:margin,Sections-content,Crypto to existing border-radius.card.general(7slots12/Winnita2),input.md(8/2),tag(4/2). Header top-only corners use per-corner aliases with core.0 bottom corners. Native7slots radii preserved; image assets,roundBitcoinicon/progress and decorativeblur shape excluded.32UI containers in Winnita review rendered with2px corners. Two6pxsource controls68506:70466/70474 remain unchanged pending user approval to align7slots to8 andWinnita2 using existinginput.md; no6pxCore step or newtoken created. No push.

### Approved 6px control radius alignment

User approved aligning two source controls68506:70466 (Live/Prematch background) and68506:70474(search) from6px to existing border-radius.input.md:7slots8px/Winnita2px. Source native radius set8; previewWinnita2 retained. This supersedes pending approval above. No newtokens orCore/brandJSON changes; Figma-only geometry/binding change, not pushed.

### Crypto timer foreground correction

The88previouslyunbound Crypto texts all belong to red timer68510:45340. Corrected their fill binding from theme-switching text.textPrimary to existing fixed-light semantic.text.banner-cart.primary (white both brands). This supersedes the earlier blanket digit-text mapping. Native7slots white retained;Winnita review timer now white and readable. No token JSON/Core changes/newtokens;Figma-only,not pushed.

### Original production-role preservation correction

User clarified: retain an existing production-named token assignment on each element; only its internal aliases may change. Restored sourcePrematch68506:70472 to original text.textPrimary, reverting the later contextual.button.primary.text.default assignment. Both source and right preview inherit original token name; no source font/nativepaint reset. Previous note prescribing button.text.default is superseded. Current live Winnita /it/betting has revised sports navigation and no directly matching legacyPrematch toggle in the inspected UI; exact role for that legacycontrol cannot be asserted from currentprod. White-on-solidblue appearance therefore is not considered resolved under the strict original-assignment rule. No newtokens/Corechanges/push.

### Publication approval — remaining Betting cleanup

User approved push on2026-12-07. Publication contains4existing Betting alias changes(textButton and3secondarytextroles) plus documentation of Figma source bindings/radius/alpha-mask changes. Production names and both brand/Core JSONs unchanged. Prematch retains original text.textPrimary; contrast remains explicitly deferred.6-to8/2controlradius alignment explicitly approved. Figma changes already saved in file; user Apply verification follows sync.

## 2026-12-08 — Winnita Banner tab text on tournament/lottery headers

Changed four existing contextual.tabs.item.banner.text aliases: default → semantic.text.banner-cart.secondary (white85), active/hover → semantic.text.banner-cart.primary (white100), disabled → semantic.text.disabled.on-brand (white50). Existing master bindings retained; audited 28 Banner Tab instances in Header_tornments 49088:166138, no stale fill-token overrides found. All Banner tabs using these shared roles are intentionally affected; Normal/Section tabs unchanged. Header card.general already resolves 12px in 7slots / 2px in Winnita. Core, paths/types, typography and 7slots token file unchanged. Figma native source active styling retained for 7slots; Winnita visual checked separately. Prepared locally, not pushed.

## 2026-12-08 — Winnita XL heading weights

User requested weight reduction by 100 for only heading.xl, heading.xl-strong and heading.xl-stronger: 400→300, 500→400, 600→500. Reused existing font-weight aliases; no changes to shared weight primitives, sizes, line heights, fonts, Core, paths/types or 7slots. Prepared locally, not pushed.

## 2026-12-08 — Winnita leader/prize radii

Existing border-radius.lottery-tournament.players-place now aliases core.100 (2px), formerly core.200 (4px). 7slots remains core.200 (8px). No Core/path/type changes. Two old library bullet masters 51871:114366/114368 are remote/read-only. Replaced their three instances 51871:114427/114437/114449 inside local row masters 51871:114425/114435/114447 with existing local bullets 30276:434399/434401. Preserved text 4 and 16×16 dimensions. Local bullet bindings remain border-radius.bullet (4px 7slots / 2px Winnita); no new masters or tokens. Prepared locally, not pushed.

## 2026-12-08 — Approved Winnita tournament/lottery cards and tickets

Five existing Winnita token values updated: contextual.lottery-tournament.cart.fill → semantic.background.slate-4; tabs.fill → contextual.tabs.item.section.fill.active (same backdrop as selected tab); tiket.background.fill → semantic.background.slate-2; tiket.background.border → core.grey.300 (more visible existing dashed border). contextual.tabs.typography now uses existing heading.ml font/weight/scale/line-height aliases in a composite with text-case.none, so shared heading.ml remains uppercase and unchanged. This typography role affects all Winnita tabs consuming it; 7slots unchanged.

Figma source masters only: bound radii on 8 card shells, 6 prize/time blocks, 6 ticket Boolean backgrounds and 6 inner ticket rectangles. Root card and ticket rectangle radii reuse existing border-radius.homepage.winning-now.web for exact 16px 7slots / 2px Winnita; this intentionally shares that existing role across card surfaces without new tokens. Boolean ticket radius uses border-radius.bullet (4/2); 8px blocks use lottery-tournament.players-place (8/2). Bound 23 table/game/Section-tab containers using card.general (12/2), players-place (8/2) and core.0 for square corners; 18 nested card/banner corner bindings also audited. Native 7slots paints and geometry retained. No image/icon assets detached. Existing native dash pattern retained to preserve 7slots, contrast changes through Winnita border alias.

Prices: Git already resolves both md prices to scale-3 (7slots14 / Winnita17); preview bug had left new price at14, now corrected in preview only. Existing lottery-tournament.tiket.old-price and text.md-stronger token values and master typography bindings are unchanged. Paths/types and both Core objects unchanged; 7slots JSON bytewise unchanged.

## 2026-12-08 — Approved Winnita empty states, brand dashed border

Existing contextual.lottery-tournament.tabs.state-2.fill in Winnita → semantic.background.slate-4 (light blue). This shared backdrop also affects the manual-ticket purchase wrapper that already uses the role. Existing state-2.border now points to core.brand-10.500 in Winnita (primary green #39CC59); in 7slots it points to core.brand-10.200 (#6CCC9C) to preserve the original source-master border appearance. The 7slots alias changes, but Core and its visible empty-state styling do not. User chose branded green over the initially proposed grey.

Figma masters 47502:135888 / 47502:135896 / 51164:110056: replaced direct core.brand-10.200 border binding with the existing contextual state-2.border role; added existing border-radius.homepage.winning-now.web for exact 16px 7slots / 2px Winnita. Existing stroke1 and dash4/4 retained, images/gradient decorative assets and text bindings unchanged. No new tokens or masters. Preview IDs from the earlier approval were no longer present when finalizing; source masters and JSON are the deliverables. Text keeps existing text.ml-strong (Winnita20/20) rather than the preview-only20/24 override.


## 2026-12-08 — Remove obsolete Winnita draft descriptions

Removed 180 template descriptions beginning `Winnita V2 light draft:` from `V2/Winnita new.json` at user request. Token paths, types, values, aliases and remaining meaningful descriptions are unchanged. 7slots and Core values are unchanged. JSON parsed and compared against HEAD after removing only these descriptions. Local change; not pushed.


## 2026-12-08 — Align Winnita LG headings

User approved heading.lg-strong = Teko Regular400 and heading.lg-stronger = Teko Medium500. Both reuse scale-6 (24px), lg line-height (24px), and text-case.uppercase. Only these two existing typography composites changed; no new tokens, Core or 7slots changes. Applies to all existing consumers after Tokens Studio sync/apply.


## 2026-12-08 — Provider tile roles

Provider masters 47530:476028 / 47530:515570 now bind existing contextual.gamehall.thumb-providers.background.fill and border-radius.gamehall.thumb-providers. Winnita fill aliases core.brand-60.600 (#243464), radius core100 (2px). 7slots provider fill aliases core.brand-60.500 (#293C6A), preserving native source tile appearance after migration from thumb-games.empty.fill; radius unchanged12px. Game placeholders, Core and logo assets unchanged. No new tokens. One existing provider fill role covers both states; lighter hover remains preview-only.


## 2026-12-08 — Restore 7slots provider role

Reverted the unapproved 7slots contextual.gamehall.thumb-providers.background.fill change to semantic.gradients.8. Entire 7slots JSON matches commit3212613. Winnita provider changes retained. Do not change any 7slots token values without separate explicit approval. Figma master binding remains provider-specific; no claim of preserved appearance on reapply until reviewed.


## 2026-12-08 — Blue Winnita tournament/lottery cards

Approved blue direction uses existing Core shades: cart.fill→brand60.500, tabs.fill and active tab→brand60.400, ticket.fill→brand60.600, ticket border→brand60.100. Existing tournament tab text and ticket text roles use white / white70. Scoped master text bindings use existing banner light roles; amount reuses existing winning-now amount role (7slots lemon, Winnita green). Outline buttons use existing white banner role. Lock icon uses banner icon primary and input.md radius binding. No new tokens, Core edits or 7slots JSON edits. Native source paints retained except lock radius8; brand application comes from Tokens Studio. Global ordinary Section tabs unchanged.


## 2026-12-08 — Soften Winnita ticket dashed border

Existing contextual.lottery-tournament.tiket.background.border keeps core.brand-60.100, with Tokens Studio alpha modifier0.5. No color, width, Core or 7slots changes. Approved for publication by user.


## 2026-12-08 — Remove tab typography intermediate role

User approved replacing contextual.tabs.typography with text.md-stronger. Rebound12 source tab labels across Normal/Banner/Section states on Tabs page. Removed the existing intermediate token from both brand sets; all other token data unchanged, including Core and text.md-stronger. No new tokens. Also migrated14 stale nested bindings on Tabs page; Tournament page audit found no remaining old bindings. Figma native typography not overridden; Tokens Studio Apply updates Winnita to shared AksharMedium17/24 instead of former TekoRegular22/24. User approved publication.


## 2026-12-08 — Soften Winnita Default scrollbar

User explicitly requested no 7slots visual/value changes and no variant swap. Existing Winnita contextual.scroll.fill.default now aliases core.white.a15 (was core.grey.200). Default master binding retained; transperrent variant and external pagination unchanged. Affects all Winnita consumers of Default scrollbar, not only tournament/lottery. No Core/new token/7slots changes. Approved for publication.


## 2026-12-08 — Soften Winnita inactive carousel dots

Existing contextual.slider.carousel.dots aliases core.white.a20 instead of core.grey.200, matching7slots inactive-dot logic. Source Carousel slider dots master46860:605422 already has correct binding. Active dot and7slots/Core unchanged. Approved for publication together with preceding Default scrollbar white15% change.


## 2026-12-08 — Correct carousel background versus inactive dots

User clarified container background must be transparent. Winnita contextual.slider.carousel.dots restored to core.white.a0. Actual inactive dots bind contextual.progress-bar.normal.primary.container; changed existing Winnita alias from brand30.100 to white.a20, matching7slots logic. Shared Primary progress container also affected. Active track, scrollbar, Core and7slots unchanged. Source master bindings already correct; no Figma changes. Local pending publication.


## 2026-12-09 — Winnita Quick-pay light theme

Approved preview70947:15792. Updated4 existing Winnita roles: contextual.menu.quick-pay.fill-v2 and item.indicator.progress→semantic.background.slate-4; item.indicator.success/error→existing validation success/danger500 with contextual alpha0.1. Source radius bindings60339:247819,68462:445445/446/447 now border-radius.input.md; root Default60339:247835 already bound. Native source geometry/paints/effects retained; Glass untouched. No new tokens, Core or7slots JSON changes. Apply Winnita to see light backgrounds,10% status fills and2px corners. Publication approved.

## 2026-12-18 — Remove unused Casino.sport
- Audited all 72 Figma pages; Homepage checked in smaller sections after full-page timeout. No Casino.sport bindings found. No aliases reference it in either V2 brand set.
- Removed Casino.sport and its empty Casino group from both brand sets at user request. No Core changes.
- semantic.gradients.16 remains in use via contextual.bonuses.sport.active on two Bonuses masters and 14 instances in Profile/Ingame. Reference 71005:192714 has three gradient stops, unlike the current two-stop token; user confirmed changing only 7slots. Updated semantic.gradients.16 to the reference three-stop structure: core.brand-10.500 at 0%, sampled #1F904C at 52.88461446762085%, core.brand-10.700 at 100%, 225deg. Existing master bindings remain unchanged. Winnita gradient and both Core sets remain unchanged.

## 2026-12-18 — Consolidate XL timer typography
- User approved assigning heading.xl-stronger directly. Replaced contextual.timer.typography.xl on source text 48738:2098745 in component 48738:2098744, plus eight nested bindings on Timer page. Native 7slots Inter Semi Bold 26/32 retained.
- Removed contextual.timer.typography.xl from both brand sets. Winnita now uses Teko Medium500 28/32 via direct heading.xl-stronger after Apply (previously Teko400). No Core or shared heading definition changes; no new tokens. Other-page instance overrides were not audited in this step.

## 2026-12-18 — Consolidate Tooltip typography
- User approved direct text.sm for both brands; removed contextual.tooltip.typography.label from both sets. No new tokens or Core/text.sm definition changes. 7slots remains Inter400 12/16; Winnita becomes Akshar300 16/20, tracking -0.2px, after Apply (was Akshar400).
- Assigned text.sm on five source labels: 27894:323536, 27894:323542, 27903:546305 within component 27894:323553; 32634:38697 and 32634:38702 within component 32634:38707. Migrated old nested bindings on Tooltip page. Native styling preserved. Other-page overrides not audited. Not pushed.

## 2026-12-18 — Consolidate Demo link typography
- User approved direct text.md-strong and publication. btn-link set 46536:453369 already uses text.md-strong in all four text variants; left its masters unchanged.
- Replaced contextual.thumb-games.typography.demo on nested btn-link text I49132:221283;46536:453372 in Game overlay source component 46586:522455, and one nested instance on Thumb page. No remaining old typography bindings on that page. Native appearance retained; no assets or other link overrides changed.
- Removed contextual.thumb-games.typography.demo from both brand sets. 7slots remains Inter500 14/20. Winnita resolves Akshar400 17/24 instead of Akshar300 after Apply. Core and shared typography definitions unchanged. Other-page instance overrides not audited.

## 2026-12-18 — Consolidate Tab bar typography
- User approved direct text.xs-strong for default and text.xs-stronger for active. Removed contextual.tab-bar.typography.default and .active from both brand sets. Core and shared text definitions unchanged. 7slots unchanged visually; Winnita default becomes Akshar400 13/16 instead of300, tracking remains -0.2px. Active appearance unchanged.
- Updated four source text layers (60129:440831,46941:862099,46941:862113,70537:32635) in Tab bar item set46941:862128, and ten nested bindings in owning tab-bar assemblies on Menu/Header page. No remaining old typography bindings on that page. Native paints/fonts/layout retained. Other-page overrides not audited. Not pushed.

## 2026-12-18 — Remove unused font size primitives
- User approved removing font-size.15px and font-size.17px from both brand sets. Full Figma audit covered all72 pages and73273 text layers; no fontSize/typography bindings found. No repository aliases reference either token. Removed empty font-size group. No existing typography values or Core changed. Not pushed.

## 2026-12-18 — Remove unused line height primitive
- User approved removing line-height.15px from both brand sets. Full Figma audit covered all72 pages and73272 text layers; no lineHeight/typography bindings found. No repository aliases reference it. Removed empty line-height group. Existing typography and Core unchanged. Not pushed.

## 2026-12-18 — Inline typography tracking values
- User approved removing added tracking intermediates while retaining appearance. Full Figma audit:72 pages,73556 text nodes, no direct letterSpacing/typography bindings to letter-spacing.0px, .0-2px, .0-5px, .minus-0-2px.
- Replaced seven Winnita typography aliases with their identical literal tracking values (0px,0.2px,0.5px,-0.2px) and removed the four primitives from both sets. Original letter-spacing.2 retained. All resolved typography values verified identical before/after; 7slots remaining tokens unchanged. Core unchanged. No Figma binding changes required. Not pushed.

## 2026-12-18 — Consolidate button sizing into standard scale
- User approved Winnita standard scale: button.height.sm and button.icon-only-type.size.sm -> size.300 (24); button.height.md and button.icon-only-type.size.md/lg -> size.400 (36). Retained button.height.lg=40 and size.200=16, including internal icon sizes.
- Removed size.20px, size.22px, size.32px from both sets. Verified 7slots size scale, button.height and button.icon-only-type.size exactly match initial6f28fed baseline. No other 7slots values, Core, or Figma master bindings changed.
- Direct sizing/width/height Figma audit covered all72 pages; Homepage split into15 blocks after full-page timeout. No references to removed size paths. Repo references migrated. Preview comparisons remain isolated and were not applied to source. Existing source icon-only bindings to button.height.* retained to preserve7slots; especially LG icon-only may still use Winnita height.lg=40 instead of new icon-only.size.lg=36 until a separately reviewed master-binding fix. Not pushed.

## 2026-12-18 — Button size consolidation rejected after preview
- User rejected SM24/MD36/LG40 and equal MD/LG icon-only36. Reverted the preceding unpushed size-token deletions and five Winnita alias changes to HEAD. Three size.*px tokens remain in both sets while a revised Winnita scale is reviewed. 7slots unchanged.
- Candidate for discussion only: Winnita size.40036->32; text and icon-only SM24/MD32/LG40 through size.300/400/500. Additional repository consumers of size.400: icon.size.ml and datepicker.date.size. No revised scale change applied.

## 2026-12-18 — Restore Winnita standard size.400 to32
- User approved restoring only Winnita size.400 from36 to32; removed obsolete old32 description. Current repository consumers: icon.size.ml and datepicker.date.size. button.height.md still aliases size.32px at32; icon-only size roles still use existing size.*px pending consolidation. No 7slots, Core, other scale or source-master binding changes. Not pushed.

## 2026-12-18 — Final standard button size consolidation
- User reiterated removing all three added size primitives and using existing scale only. Removed size.20px, size.22px, size.32px from both sets after prior full72-page direct-binding audit found no consumers.
- Winnita text-button height SM/MD/LG now24/32/40 through size.300/400/500; icon-only size SM/MD/LG also24/32/40 through same standard tokens. size.200 remains16; internal icon roles unchanged. Includes preceding approved Winnita size.40036->32 change.
- 7slots: only three added unused primitives removed; standard size scale and all button height/icon-only size roles verified equal to original6f28fed baseline. Core unchanged. Existing source bindings to button.height.* now yield same Winnita24/32/40, so no master-binding migration required for this decision. Supersedes prior proposed24/36/40 and equal icon-only MD/LG36. Not pushed.

## 2026-12-18 — Bind remaining SM icon-button geometry
- User approved existing-token solution for12 Tertiary/Static/Ghost SM icon-only variants. Audited2532 component masters across72 pages: no existing bindings of button.icon-only-type.padding.sm found; Buttons page full-node audit also found none. Other-page nested override bindings not separately audited.
- Winnita button.icon-only-type.padding.sm -> existing spacing.100 (4), previously spacing.50 (2). No new paths, no 7slots JSON changes.
- Working source set27590:27154:12 masters now Hug/Hug with horizontalPadding/verticalPadding -> button.icon-only-type.padding.sm; native padding8 retains32x32 in7slots. Matching12 masters in user-applied Winnita set71060:639784 use native padding4 giving24x24.
- Bound icons in all20 SM icon-only variants in each source set to icon.size.sm (16 both brands), preserving linked assets and geometry. No use of incompatible7slots button.icon.size.sm=36.
- Verified standalone source dimensions and six temporary source instances (removed after validation); Winnita source visual screenshot checked. No source paints, typography, component content or assets changed. Not pushed.

## 2026-12-18 — Remove unused vertical button padding roles
- User approved removing button.padding-vertical.sm/md/lg from both V2 brand sets. Repository aliases: none. Full Figma audit across72 pages,276252 frames/components/instances found no verticalPadding/paddingTop/paddingBottom bindings to these paths. Buttons page all-token-key audit also found no consumers.
- Removed empty button.padding-vertical group only. All other token definitions retained exactly, including working button.icon-only-type.padding.sm and button.height.*. Core, geometry, typography and native/source-master values unchanged. No Figma edits necessary. Not pushed.

## 2026-12-18 — Remove unused MD/LG icon-button padding roles
- User approved removing button.icon-only-type.padding.md/lg from both brand sets. Repository aliases: none. Full Figma audit across72 pages and276252 frames/components/instances found no horizontalPadding/verticalPadding/paddingTop/paddingRight/paddingBottom/paddingLeft bindings. Buttons page all-token-key audit also found no consumers.
- Only these two definitions removed per set. Working padding.sm and all other tokens retained exactly; no Core, geometry, typography or source-master changes. Not pushed.


## 2026-12-18 · Basari V2 draft — third brand set

Added `V2/Basari new.json` after Winnita in tokenSetOrder. Same 1687 token paths/types as 7slots and Winnita; no new roles. Draft based on published 7slots db98d6c: graphite surfaces, red primary, gold secondary, Fester, pill buttons. Supporting shades and font weights require desktop preview review. No Figma theme activation or mobile application. Existing production Basari/mobile and both existing V2 brand values unchanged. Shared architecture changes must be checked across all three sets; brand-specific edits remain scoped. Outstanding local Winnita SM padding work is excluded from this publication.


## 2026-12-21 · Basari uppercase navigation/buttons + red selection (publication approved)

Audited Nav-menu master46776:140484 and Menu item46603:508949 on page28031:66761: category labels and sidebar Dropdown items use text.md-strong; category cards60407:10516 and Header item52057:15880 also use it. Basari text.md-strong and three button text composites now uppercase. Existing header.desctop.menu-items role expands heading.ml composite with uppercase, leaving heading.ml itself unchanged. Active/hover Header item icon/text and Menu item active icon now use core.brand-10.400 (#FB3C3C), replacing inherited green gradient14 only for these consumers. 12 existing token values changed,1687 paths/types preserved, no new roles. Generic text.md-strong consumers across Basari also inherit uppercase; text.md normal/input values remain unchanged. No Figma native casing/master changes: existing bindings consume brand tokens. Existing green gradient14 kept for unrelated consumers. No 7slots/Winnita or production set changes; publication approved; visual Apply verification pending.


## 2026-12-21 · Basari font scale trial (publication approved)

User approved Basari-only trial: scale-1 10→12px, scale-2 12→14px, scale-3 14→16px, scale-4 16→18px. Existing references inherit increases; no new paths, no changes to scale-5…8, line heights or component dimensions. 7slots/Winnita file hashes unchanged by this task. Figma preview blocked before any canvas mutation because Fester is unavailable to the tool. User approved publication to apply locally; visual overflow verification pending.


## 2026-12-21 · Basari tournament burgundy gradient11 (publication approved)

User approved reuse of existing semantic.gradients.11 rather than gradient1. All three V2 JSONs have zero pre-existing aliases to gradient11; 7slots/Winnita values and files preserved. Basari11 now matches approved mobile-reference preview (#771F1E0%, #521A1940%, #31090B78–100%,176deg). cart.fill and cart.top.fill point to11. tabs.fill already points to tabs.item.fill.active (grey900 alpha40), matching approved preview. Gradient1 unchanged. 1687 paths/types unchanged. Direct on-canvas whole-file assignment audit did not finish and was stopped; direct Figma usage remains unverified; user explicitly approved publication after this limitation was disclosed. Preview71156:100524 is native-only; no source master/Figma token-store mutation made here.


## 2026-12-21 · Basari mobile category/control palette (publication approved)

Approved eight existing-value edits: menu-item-mob radius→core.full; three menu-item.mob fill states→white.a20; default/active-logout icons→white.a100; active-login icon→semantic.icon.brand.primary; navmenu.control.fill.default→white.a20. Logged-out active white text/border and logged-in red accent preserved. No new tokens/Core/page background/7slots/Winnita changes. Shared navmenu.control fill may also affect desktop provider/search controls; source consumer audit pending. Provider/search mobile radius and border bindings need master verification; do not change generic Input or desktop radius. Figma write tool previously unavailable; no native/master application claimed.

Source verification completed: Providers master60306:628126 / Text input60306:628102 and mobile nav owning master60294:183088 / search frameI60306:628184;60288:384582 already bind radius→menu-item-mob, fill→navmenu.control.fill.default, border→semantic.border.static.default. Both have native1px white10% strokes. No master edits or generic Input radius edits needed; existing Basari role edits supply pill/circle shapes and neutral fills after Apply. Repository alias validation passed; visual Apply review pending.


## 2026-12-21 · Basari header fade production trial (publication approved)

User approved trying production black fade in existing contextual.header.background.fill-current, replacing inherited blue literals. Verified live --header-bg-main/--header-bg-sticky: black alpha80/67/52/22/6/0% at0/28.65/53.65/76.04/89.06/100%,180deg. Standard rgba syntax used. No new paths, no Core/7slots/Winnita changes. JSON preparation only; Figma Apply visual verification pending.


### 2026-12-21 · Basari ticket old-price contrast
- Basari only: `contextual.lottery-tournament.tiket.text.secondary` now aliases `{core.white.a70}` instead of `{semantic.text.static.tertiary}`. Existing old-price typography and strike-through stay unchanged.
- No new tokens, Core edits, or 7slots/Winnita edits. JSON parsed; diff checked. Prepared for push.


### 2026-12-21 · Basari bottom tab bar approved preview
- Basari only: `contextual.tab-bar.fill` → `rgba(98, 90, 90, 0.40)`; text/icon default → `{core.white.a60}`, active → `{core.white.a100}`; `border-radius.tab-bar.top` → `24`.
- Source master `46941:882008` already binds fill and both upper corners to these roles. Red central action, lower corners, assets, other brands and Core unchanged. No new tokens.
- JSON parsed; diff checked. Canvas application remains through Tokens Studio sync/apply; prepared for push.


### 2026-12-22 · Basari ticket background from approved preview
- `contextual.lottery-tournament.tiket.background.fill`: `{core.brand-60.500}` → `#5B3034`, matching the approved warm burgundy preview. Existing token name/bindings retained.
- Basari only; border and old-price token unchanged. No Core or other brand changes. JSON parsed and diff checked.


### 2026-12-22 · Basari ticket surface uses existing Core only
- Replace direct `#5B3034` in `contextual.lottery-tournament.tiket.background.fill` with `{core.white.a15}`. Translucent white inherits the burgundy underlay; appearance varies with the underlay instead of reproducing the exact flat preview color.
- No Core additions, other brand changes or token additions. JSON parsed; diff checked. Prepared for push.


### 2026-12-22 · Brand-resolved Betting accent
- Add `contextual.betting.accent` in each new brand: 7slots → `{core.brand-10.400}`, Winnita → `{core.brand-30.500}`, Basari → `{core.additionals.accent-secondary}`. All references use existing Core.
- Redirect all eight `accent.colorsAccent*` entries in shared Betting to this role; names and alpha modifiers unchanged. Result: 7slots #2DD890, Winnita #0A5AC9, Basari #FFC02E.
- Verified existing brand tokens/Core unchanged; all shared Betting resolved values preserved in 7slots/Winnita; no missing aliases or cycles on resolved paths. One new role per brand, no new Betting paths. Prepared for push; Tokens Studio Apply remains manual.


### 2026-12-22 · Publish approved Betting backgrounds for 7slots and Basari
- 7slots `contextual.betting.background` → `{core.grey.500}` (#1E2B52).
- Basari `contextual.betting.background` → `{core.brand-60.600}` (#2D2D2D).
- Only existing aliases changed. Core, shared Betting names, accents and Winnita unchanged. Full-layout 7slots previews audited; Basari desktop/mobile preview approved. JSON parsed; diff checked.


### 2026-12-23 · Basari welcome bonus card colors only
- Approved Basari-only set adaptation: welcome-bonus-card background active/inactive use `linear-gradient(180deg, {core.brand-30.900} 0%, {core.grey.900} 100%)`; active card border → `{core.brand-30.200}`; active tab border → `{core.additionals.accent-secondary}`. All references existing Core.
- Exactly four value leaves changed; no new paths, Core edits, global gradient edits, 7slots/Winnita edits, or master binding edits. JSON parsed; references verified; other brand file hashes unchanged.
- Radius 10px adjustment remains preview-only: actual bonus-tab masters still reference button radius / legacy radius.button / core200. User explicitly restricted this change to Basari set, so shared bindings untouched. Cannot reproduce standard segment radius from set values alone without altering shared button radius. Typography already uses shared roles resolving to Basari Fester, not visually verifiable with current tool font availability.
- Prepared for push; Tokens Studio Apply remains manual.


### 2026-12-23 · Exact Basari welcome/provider surface without new tokens
- User explicitly chose direct color inside existing `semantic.gradients.8`, matching original reference card: `rgba(35, 24, 21, 0.90)` (solid translucent paint, not a fabricated gradient).
- Restore welcome-bonus-card background active/inactive → `{semantic.gradients.8}`. Provider background already consumes the same role and receives the approved fill.
- No new paths or Core edits; 7slots/Winnita hashes unchanged. Three existing value changes only. Radii, typography, sum and progress bindings unchanged. JSON parsed; diff checked.


### 2026-12-23 · Publish welcome accent and semantic border updates
- Basari progress active / steps.steps.fill / steps.steps.icon now use `{core.additionals.accent-secondary}` (#FFC02E).
- Basari welcome-bonus-card.border.active again references `{semantic.border.active.element}`; original semantic gold gradient retained unchanged.
- Winnita `semantic.text.banner-cart.accent` → `{core.brand-10.500}` (#39CC59), required for the approved green banner/welcome amount. Existing 7slots lemon and Basari yellow banner accent values unchanged. Unrelated local Winnita button padding excluded.
- Figma source amount nodes 62141:248380 and 62140:242024 bind to semantic.text.banner-cart.accent; heading typography unchanged. Assembled binding verified; existing native fill awaits Apply.
- JSON parsed, staged changes checked. No Core edits/new tokens.


### 2026-12-23 · Muted empty welcome border across three brands
- Add approved `contextual.welcome-bonus.empty.border`: 7slots `{core.brand-10.400}`, Winnita `{core.brand-30.500}`, Basari `{core.brand-30.500}`; each alpha 0.4 via Tokens Studio modifier. Existing Core only; one new matching role per brand.
- Source masters desktop 54604:104512 / mobile 54618:178527 bind borderColor to this role, replacing hardcoded #27FFA4. Native source baseline uses 7slots Core green at 40%. Stroke width 1 and dash pattern [4,4] preserved. No typography, assets or radius edits.
- JSON parsed, aliases checked and binding inheritance inspected. Prepared for push; Apply remains manual.


### Basari · Rounded Chips matching buttons
- Basari only: `border-radius.chips` → `{border-radius.core.full}` (9999), previously `{border-radius.core.200}` (8). Same existing Core radius used by Basari buttons.
- Source Chips component set 46859:45827 has 15 variants already bound to this token; shared master bindings unchanged. No new tokens, Core edits or 7slots/Winnita edits.
- JSON parsed, exactly one changed leaf verified; other brand file hashes unchanged. Prepared for push; Tokens Studio Apply remains manual.

### Basari · Rounded Tags matching buttons
- Basari only: `border-radius.tag` → `{border-radius.core.full}` (9999), previously `{border-radius.core.100}` (4).
- Source Tag set 42238:3739 has Default/Hover/Disabled variants already bound to this token; shared master bindings unchanged. No new tokens, Core edits or 7slots/Winnita edits.
- JSON parsed, one changed leaf verified; other brand file hashes unchanged. Prepared for push alongside rounded Chips; Apply remains manual.

### Basari — input hover/active secondary accent
- Changed only V2/Basari new.json semantic.border.static.hover and semantic.border.static.active from core.brand-10.500 to core.brand-30.500 (#FFC02E).
- Existing contextual.input.border-color hover/active aliases and source master bindings retained; audited JSON consumers: only contextual.input.border-color.hover/active.
- Verified default Input V.2 and Phone V.2 hover/active/error master bindings in Figma. Validation remains core.validation.danger.500.
- No new tokens; 7slots, Winnita, Core primitives and old themes unchanged. Requires token sync and Apply to render brand colors.

### Basari — neutral input state borders
- Replaced yellow input hover/active borders with existing Core whites: semantic.border.static.hover -> core.white.a40; semantic.border.static.active -> core.white.a80.
- Core alpha modifiers verified as 0.4 and 0.8. Existing contextual.input aliases and master bindings retained; validation remains red.
- Only these two Basari leaves changed; no new tokens, no changes to 7slots/Winnita or old themes. Token sync and Apply required to render the updated borders.

### Basari — neutral Tag borders and hover fill
- contextual.tag.border.default -> core.white.a40; contextual.tag.border.hover -> core.white.a80; contextual.tag.fill.hover -> core.white.a10. Replaced red borders and red-tinted hover fill using existing Core whites.
- Verified Default/Hover/Disabled Tag source masters 27827:43520, 42238:3740, 46900:421042 already use contextual.tag bindings; no master changes needed.
- Text, icon, disabled, radius and other brands unchanged; no new tokens. Three Basari leaves changed, JSON parsed and diff checked. Token sync and Apply required.

### Basari — secondary yellow Selection-block and radio states
- Supersedes the unpublished white-radio proposal after comparison of red/yellow purchase options. Input white borders and neutral Tags remain unchanged.
- Selection-block active border -> core.brand-30.500; hover -> core.brand-30.300.
- Shared radio selected/unselected default borders and selected bullet -> core.brand-30.500 (#FFC02E); hover -> core.brand-30.300 (#FFC94D). Selected/unselected fills default and hover -> existing core.brand-30.500a10.
- Existing master bindings retained. Disabled, validation, checkbox, toggle and other brands untouched; no new tokens. Exactly 12 Basari leaves differ from HEAD. Token sync and Apply required.

### Basari — consistent yellow checkbox and selected toggle states
- Checkbox unselected border and selected fill: default -> core.brand-30.500, hover -> core.brand-30.300; unselected default/hover fill -> core.brand-30.500a10. Selected check -> core.brand-60.700 (#131313) for contrast.
- Toggle selected fill: default -> core.brand-30.500, hover -> core.brand-30.300; selected bullet -> core.brand-60.700. Applies to existing Default and Small variants.
- Audited original Toggles component set 46815:86704: all 12 applicable Default/Hover checkbox and toggle masters already use the correct contextual roles. No master rebinding required.
- 12 Basari leaves changed; selected borders, disabled/validation, unselected toggles, white input borders, radios, other brands and Core definitions preserved. No new tokens. Token sync and Apply required.

### Basari — white selected toggle bullet, dark checkbox check retained
- contextual.selection-controls.controls.toggle.bullet.selected.default and .hover -> core.white.a100, replacing core.brand-60.700. Existing role covers Default and Small toggle sizes.
- Checkbox check remains dark; yellow fills, radio states, disabled and other brands untouched. Only two Basari leaves changed. Token sync and Apply required.
