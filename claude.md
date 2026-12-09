# Project Context: 7Slots Design Tokens

This repository acts as the central source of truth for **design tokens** used across the 7Slots stack of web applications. It contains configuration files exported from/used by the **Token Studio** Figma plugin, which frontend developers consume to generate brand-specific style assets.

---

## 🚀 Key Context
1. **Pure Token Repository**: There is **no web application code** in this repository. It is exclusively populated with Token Studio plugin JSON files containing design values (colors, typography, spacing, shadows, etc.).
2. **Multi-Tenant Stack**: The system supports several sites under different themes (brands), sharing similar component architectures but varying in design tokens.
3. **Design System V2 (Work In Progress)**: There is a dedicated `V2/` directory containing the ongoing redesign and new design system tokens.

---

## 📋 Change Log & Notes Index

Detailed logs of changes, brand palette analyses, alias strategies, and token alignment records are maintained in dedicated notes files split by stream:

* **Production Themes (`/themes/`) Notes**: [`notes-7sl-old.md`](file:///c:/Work/7slots/notes-7sl-old.md)
  * *2026-10-09*: Replace Abebet font `Fester` with `"Roboto Condensed"`.
  * *2026-09-23*: Migrate 43 Referral Program tokens from `refferal-program` branch across all production themes and add `scripts/sync-referral-tokens.js` tool.
  * *2026-09-23*: Update `bg.card.bg.2` (`--bg-card-bg-2`) provider card background gradient for `masalbet`.
  * *2026-08-03*: Full token set alignment of `masalbet` (`7slots.masalbet.json`) to `7slots.default.json` baseline using `basari` alias patterns. Pre-update snapshot preserved in `7slots.masalbet-old.json`.
* **V2 Redesign (`/V2/`) Notes**: [`notes-7sl-v2.md`](file:///c:/Work/7slots/notes-7sl-v2.md)
  * *2026-11-27*: Winnita light semantic draft; GitHub write access verified for publication; mapping (96 semantic and 125 contextual objects), isolated Figma preview, full-screen audit pending.
  * *2026-11-27*: Winnita V2 core draft with 144 unchanged paths, production color anchors and proposed supporting shades. Light semantic mapping is recorded in the following draft entry.
  * Detailed logs and updates for the V2 design system stream.

---

## 📂 Repository Structure

### 🎨 Production Themes (`/themes`)
This folder contains the active design tokens for the production websites.
* **`$metadata.json`**: Controls the ordering and loading priority of token sets in Token Studio (e.g., `7slots.default`, followed by individual theme files).
* **`$themes.json`**: Configures how token sets map to Figma style references and themes (e.g., matching Token Studio tokens to style IDs).
* **Theme-Specific Tokens**:
  * `7slots.default.json` (Base / Default styles)
  * `7slots.abebet.json` (Abebet brand theme)
  * `7slots.basari.json` (Basari brand theme)
  * `7slots.masalbet.json` (Masalbet brand theme - updated)
  * `7slots.masalbet-old.json` (Masalbet pre-update snapshot for change tracking)
  * `7slots.winnita.json` (Winnita brand theme)

### 🧪 Work in Progress / Redesign (`/V2`)
This folder hosts the new design system tokens under development.
* **`$metadata.json`**: Defines the V2 token set order (e.g., containing `7sb.7slot_new`).
* **`$themes.json`**: Themes and Figma style mappings for the V2 redesign.
* **`7sb.7slot_new.json`**: The new design token set containing updated styling specs.

---

## 📝 Format of Tokens
The token files follow the W3C Design Tokens Community Group specification format used by Token Studio:
* **References/Aliases**: Tokens frequently reference base tokens using the `{category.name}` syntax (e.g., `"{font-family.main}"`).
* **Composite Tokens**: Typography and shadows are represented as objects detailing multiple sub-properties (e.g., `fontSize`, `lineHeight`, `fontWeight`, `fontFamily`).
* **Color & Gradient Format Rule (`rgba` only)**:
  * **Always use standard `rgba(r, g, b, a)` format** for any color with opacity / alpha transparency (e.g., `rgba(78, 73, 62, 0.60)`).
  * In gradients (`linear-gradient`, `radial-gradient`), all color stops with transparency **must** use `rgba(r, g, b, a)` format.
  * **Never use modern CSS Color Module 4 slash syntax** (such as `rgb(r g b / a)` or `hsl(h s l / a)`). Always convert them to `rgba(r, g, b, a)`.

```json
"typography": {
  "caption-extrasmall": {
    "value": {
      "fontFamily": "{font-family.main}",
      "fontWeight": "{font-weight.0}",
      "lineHeight": "{line-height.sm}",
      "fontSize": "{font-size.2}",
      "letterSpacing": "-0.2px"
    },
    "type": "typography"
  }
}
```

---

## 🤖 Guide for LLMs / Coding Assistants
* **Pure Config Repository**: Do not attempt to run or compile a web application from this codebase.
* **Locating Tokens**:
  * Production themes baseline: `/themes/7slots.default.json`.
  * Production brand overrides: `/themes/7slots.<brand>.json`.
  * Pre-update masalbet snapshot: `/themes/7slots.masalbet-old.json`.
  * V2 redesign: `/V2/7sb.7slot_new.json`.
* **Token Studio "-copy" Artifacts**:
  * When a designer duplicates or copies a token to another set in the Figma Token Studio plugin, Token Studio automatically appends `-copy` to the token name (e.g., `card.bg-copy`, `nav-promo-copy`, `6-copy`).
  * These are unintentional naming artifacts.
  * When verifying/syncing themes, rename `-copy` tokens to their canonical names if missing, or delete them if the canonical token already exists.
* **Color Format Rule (Always Use `rgba`)**:
  * **MANDATORY**: Always use standard comma-separated `rgba(r, g, b, a)` format (with alpha between `0` and `1`, e.g., `rgba(78, 73, 62, 0.60)`) for any colors with transparency, including within linear or radial gradient color stops.
  * **NEVER** output or preserve modern CSS slash notation (`rgb(r g b / a)` or `hsl(h s l / a)`). If provided in user prompts or copied from Dev Mode/inspectors, immediately convert them to standard `rgba(...)`.
* **Logging Changes in Notes Files**:
  * **ALWAYS** record detailed change logs, palette analyses, alias strategies, and decision tables in the stream-specific note files:
    * Production Themes (`/themes/`) changes $\rightarrow$ write to [`notes-7sl-old.md`](file:///c:/Work/7slots/notes-7sl-old.md).
    * V2 Redesign (`/V2/`) changes $\rightarrow$ write to [`notes-7sl-v2.md`](file:///c:/Work/7slots/notes-7sl-v2.md).
  * Keep `claude.md` updated with high-level summaries and references to these detailed note files in the **Change Log & Notes Index** section.

---

## 🛠️ Verification & Synchronization Tools

* **`scripts/verify-sync.js`**: Quick synchronization verifier that compares theme token sets against the `7slots.default.json` baseline, reporting missing tokens, extra tokens, type mismatches, and Token Studio `-copy` artifacts.
  * Run all themes: `node scripts/verify-sync.js`
  * Summary table only: `node scripts/verify-sync.js -s`
  * Single theme details: `node scripts/verify-sync.js -t <theme>`
  * Filter by pattern (e.g. `ref`, `pregame`): `node scripts/verify-sync.js -f <pattern>`
  * Output as JSON: `node scripts/verify-sync.js --json`
* **`scripts/sync-referral-tokens.js`**: Migrates and verifies the 43 canonical Referral Program tokens across all theme sets from the `refferal-program` git branch.
  * Verify all themes: `node scripts/sync-referral-tokens.js --verify`
  * Apply migration: `node scripts/sync-referral-tokens.js --apply`
  * Dry-run simulation: `node scripts/sync-referral-tokens.js --dry-run`
  * Single theme: `node scripts/sync-referral-tokens.js -t <theme>`


* 2026-11-27: Winnita button sm/md/lg radii use core.full; all other styling and 7slots baseline preserved.

* 2026-11-27: Approved Winnita button matrix mapped through core → semantic → contextual: red Secondary, translucent Tertiary, outlined Static/Ghost; 1659 tokens including 4 Ghost text roles. 7slots baseline unchanged.

* 2026-11-27: Approved Winnita button typography: three button composites use Medium 500 and uppercase; sizes and 7slots baseline unchanged.

* 2026-11-27: Approved Winnita button dimensions and spacing exported; new 7slots/Winnita V2 token schemas aligned at 1674 paths/types. 7slots existing resolved values are preserved, with Ghost text aliases routed through semantic.

* 2026-11-30: Approved Winnita inputs mapped to 24 existing tokens (19 colors, 2 radii, active border width, text.sm/text.md). 1674 paths retained; new 7slots, buttons and Selection-block tokens unchanged.

* 2026-11-30: Approved Winnita Chips & Tags light palette exported to 21 existing contextual color tokens. 1674 paths retained; typography, geometry and 7slots unchanged.

* 2026-11-30: Approved Winnita Chips/Tag radii set to 2px like inputs. Existing Akshar Medium typography reused; Figma label bindings corrected without changing shared typography or 7slots.

* 2026-11-30: Approved Winnita Accordion/bullet exported through 3 existing tokens. Local component font/layout/binding instructions are in notes-7sl-v2.md; shared card radius, typography and 7slots unchanged.

* 2026-11-30: Winnita radius architecture corrected: core.100/200/300 = 2; original input/chips/tag/bullet aliases restored; card.general follows core.300. core.400/full and button pills preserved. Supersedes prior literal radius instructions; 7slots unchanged. Full consumer list in notes-7sl-v2.md.

* 2026-11-30: Approved Winnita graduated radius scale 0/2/4/8/16/full replaces the flattened scale. Input/chips/tag/bullet/card.general use core.100 (2); button pills and 7slots preserved. Consumer changes documented in notes-7sl-v2.md.

* 2026-11-30: Final Accordion Winnita preview 70082:78104 approved: arrows/Point use semantic.icon.default.primary; dropdown stays full radius; bullet/card stay 2. Existing JSON already matches colors/radii. Updated component instructions and documented local typography binding limitation; no token changes.

* 2026-11-30: Approved Winnita soft drop shadow scale (4–16% alpha), border-only Datepicker/dropdown shadow overrides, 2px Datepicker radius aliases and visible disabled date text. 11 existing tokens updated; 7slots unchanged. Component stroke instructions and consumer list in notes-7sl-v2.md.

* 2026-11-30: Approved dropdown hover via existing slate-4/core.brand-30.50 at 65% alpha and core-white dropdown fade; no new tokens or 7slots changes. See notes-7sl-v2.md.

* 2026-11-30: Prepared Winnita existing scale and text line-height alignment: xs13/16, sm16/20, md17/24; buttons size13/16/17 through scale. No new paths; weights/casing preserved; Figma helper remap and button line-height visual check pending. 7slots unchanged, not pushed.

* 2026-11-30: Approved final Winnita typography export, 19 existing tokens: new scale, base text size/line roles, button scale refs and line-height fixes for medium button/heading.ml/registration. Desktop menu inherits heading.ml. Schema1674 and 7slots preserved; Figma helper remapping outstanding. Supersedes local/not-pushed status above.

* 2026-11-30: Prepared Winnita ordinary text weights300/400/500, preserved button500 and Teko/special direct weights. Existing composite aliases inherit ordinary weights; see notes. No new paths/7slots changes; approved for GitHub export.

* 2026-11-30: Winnita dropdown-menu radius now aliases core.100 (2px); 7slots unchanged.

* 2026-11-30: Approved Filter & Sorting Winnita contextual palette and2px radius exported using existing core/semantic/dropdown aliases;1674paths and7slots preserved. Generic Chips remain unchanged.

* 2026-11-30: Prepared Winnita heading.ml Regular400 at22/24; includes desktop-menu inherited role. 7slots unchanged; not pushed.

* 2026-11-30: heading.ml Regular400 approved for GitHub export; previous local status superseded.

* 2026-11-30: Exported Winnita blue footer through7 existing contextual roles and core aliases; light footer links/text and SEO fade, no core/shared semantic/7slots changes. Language arrow remap saved in Figma. Branding placeholders remain.

* 2026-11-30: Explicitly approved local correction of3 7slots contextual.footer text aliases to existing semantic values, enabling uniform footer bindings while preserving original generic-text appearance. No core/buttons/inputs/Winnita changes. Not pushed.

* 2026-11-30: Approved3 7slots footer aliases for export; social/radius remaps live in Figma working copies. For future7slots adaptations, document before/after bindings and visual impact in a visible Figma annotation by the source component.

* 2026-12-01: Approved Winnita disabled checkbox/radio/toggle mapped to existing grey50/100/200 through14 contextual roles; core and7slots JSON unchanged. Figma-only checkbox hover binding fix and annotation documented in notes-7sl-v2.md.

* 2026-12-01: Documented completed92-instance Old→New list migration and deletion of4 unused Old variants. Latest Winnita bullet binding uses semantic.icon.default.primary (#525252). Figma-only assignments; no token JSON/core changes.

* 2026-12-01: Prepared Winnita contextual.loader.button → core.white.a100; default/dark loader roles unchanged. One existing token, no core/7slots changes; not pushed.

* 2026-12-01: White Winnita button loader approved for GitHub export.

* 2026-12-01: Approved Winnita Toast: white notification fill, neutral border, dark close icon and transparent notification shadow via4 existing tokens. Core/7slots/base shadow scale unchanged; no new paths.

* 2026-12-01: Restored Toast source and current Winnita copy border bindings: contextual.notifications.border + border-width.025 (Inside1px), all16 variants verified. 7slots outline remains transparent; Winnita #C6CCE0. Figma-only correction documented; no token JSON changes.

* 2026-12-01: Approved Winnita contextual.button.tertiary.fill.default → core.white.a0 (transparent). One existing token only; borders/text/geometry/other states/core/7slots unchanged. Blue Toast/Popover preview surfaces remain Figma-only.

* 2026-12-01: Approved light-blue Toast/Popover notification fill exported: contextual.notifications.fill → core.brand-30.50 (#EBF1FF). Supersedes Figma-only background status; one existing Winnita token, no core/7slots changes.

* 2026-12-01: Approved Winnita popover/toast&cookies radius aliases → core.100 (2px). Existing heading.ml title bindings and status-colored1px/6px-left borders saved in current Figma copies and documented; no new tokens/core/7slots changes.

* 2026-12-01: Reapplied existing heading.ml to all8 titles in replacement Winnita Toast70215:726791. Figma binding-only correction; GitHub heading values already correct, token JSON/7slots unchanged.

* 2026-12-01: Current Winnita Toast uses neutral contextual.notifications.border (#C6CCE0),1px Inside on all sides; supersedes Toast status borders/left stripes. Status icons preserved. Figma-only correction documented; token JSON and7slots unchanged.

* 2026-12-01: Approved Cookies Winnita Mobile/Desktop preview70226:16928 using existing notification fill/border/radius/shadow and text/button tokens. Added stroke assignments in Figma; no token JSON/core/7slots changes required.

* 2026-12-01: Approved Winnita Sticky notification: graphite default, pale error, existing pale success, white utility text/borders (disabled white50) through10 existing aliases. White badge rings saved in Figma. No core/new paths/7slots changes.

* 2026-12-01: Sticky badge outer ring corrected to contextual.sticky-notifications.fill.default, matching strip background around red dot. Supersedes white ring; Figma-only binding, no token JSON/7slots changes.

* 2026-12-01: Current Sticky copy70228:740848 bindings corrected: white strip text/envelope, badge ring and utility backdrop follow strip fill, dark status icons. Figma-only fixes documented; token JSON/core/7slots unchanged.

* 2026-12-02: Sticky copy70236:355 corrected in Figma: white strip text/envelope, grey semantic.icon.default.primary status icons, badge ring and utility backdrop follow strip fill.default. Documentation only; token JSON/core/7slots unchanged.

* 2026-12-02: Approved Sticky systemic fix:4 matching contextual text/icon paths in both sets, original/main-source bindings corrected, badge fill.default, solid Winnita danger.100 without outer lighten.1678matching paths; all old7slots values unchanged. Figma annotation70242:355. Real Tokens Studio theme-switch cycle pending sync; preview swatch is illustrative.

* 2026-12-02: Approved Winnita Scroll preview exported through4 existing context aliases: grey200/300 scrollbars, grey200 carousel dots, grey100 primary-progress container; blue active track preserved. No new paths/core/7slots changes.

* 2026-12-02: Approved Winnita Popup: bottom.fill core.brand-30.50, desktop/mobile-top radius roles core.100 (2), mobile bottoms0.7existing aliases; no core/7slots JSON changes. Source bottom radius/Clip content fix annotated70262:149; preview close/bottom/border bindings saved in Figma. Source desktop hardcoded24 vs token16 remains documented for review.

* 2026-12-02: Common heading.lg-stronger binding retained across brands. Winnita value now Teko Regular28/32 uppercase through existing core references; all304bound consumers affected on Winnita Apply.7slots/core/heading.xl unchanged; supersedes brand-specific Popup heading path proposals.

* 2026-12-02: Prepared common Popup source mappings and annotation70277:459.7slots bottom fill/transparent border/white85 close preserve prior source outputs; Winnita transparent bottom/grey border.5existing aliases, no new paths/core changes. Figma source+copy remapped; local token edits not pushed.

* 2026-12-02: Approved Links Winnita preview70281:323 (18variants) using existing semantic.link.*, text.sm/md stronger variants and link.plain decorations. Documentation-only export; no JSON/new paths/7slots changes.

* 2026-12-02: Links source/current Winnita copy legacy native fontFamily/fontWeight bindings removed to avoid conflict with Tokens Studio typography.18current variants verified Akshar and blue link colors; source Inter preserved. Figma-only correction, no JSON changes.

* 2026-12-02: Approved Progress Winnita soft core palette exported via11existing context aliases: blue300/100 primary, grey300/100 secondary/static, readable outline. No core/new paths/7slots edits; Links workaround excluded.

* 2026-12-02: Approved Statuses restoration:11matching context additions per brand, all existing core aliases;2Winnita transparent Default roles neutralized.1689matching paths.7slots historical colors intentionally follow current core on Apply; core and radii untouched. Links workaround excluded.

* 2026-12-02: Approved both-brand Statuses filled Success/Warning content→core.grey.600 for legibility;2existing aliases per set.7slots visual change explicitly approved and annotated; fills/radii/core unchanged.

* 2026-12-02: Approved Switcher Winnita4context colors: grey50 container, white Active, blue50 Hover, grey200 Active border. Text/radii/Segment Control/7slots unchanged. Obsolete local Links NONE workaround discarded unpushed.

* 2026-12-03: Approved Nav-menu pale-cyan core.brand-30.25 added to both sets; Winnita #E3F9FF, 7slots aliases existing shade. Four Winnita fills mapped; all existing 7slots values unchanged. Local only, publication pending; see V2 notes.

* 2026-12-03: Approved Winnita navigation package published: exact pale-cyan primitive, mobile blue/grey palette and full radii, negative xs-strong tracking.1701matching paths; all pre-existing7slots values and positive button tracking unchanged. Figma control assignments recorded in V2 notes; original-template cleanup remains deferred.

* 2026-12-03: Approved shared Winnita xs/xs-stronger tracking -0.2px via existing primitive; category labels use Light Default / Medium Active. No7slots changes; see V2 notes.

* 2026-12-03: Winnita nav desktop/control radii2px via existing core100; mobile category circles unchanged. Source control radius bindings separated with equal7slots12px aliases. No7slots value edits.

* 2026-12-03: Provider/search isolated from category colors via2matching contextual control roles (existing core only); mobile controlswhite/round, web provider icon repaired. Existing7slots values unchanged; source bindings corrected.

* 2026-12-03: Winnita Header item Hover uses existing blue10% core instead of green; one contextual alias changed,7slots untouched. Preview70520:24007.

* 2026-12-03: Categories item arrows readable in Winnita:2existing surface/border aliases updated,5source glyphs use existing control.icon;7slots unchanged. Preview70521:31848.

* 2026-12-03: Winnita Categories item Hover uses core.brand-30.100 lightblue; one existing alias changed,7slots untouched.

* 2026-12-03: Arrow radius token added with intermediate core150 to preserve7slots6px while Winnita uses existingcore1002px.5source bindings, no existing token value changes.

* 2026-12-03: Master-first Figma workflow is mandatory in AGENTS.md. Winnita Menu legacy button-shadow overrides removed inside owning menu masters; shared Button masters were already clean. No token JSON/7slots changes; see V2 notes.

* 2026-12-03: Published approved Tab-bar Winnita palette/flatpanel/Upbutton and GLOBAL orangeWarningBadge;7matching context/radius/shadow paths added,1712matching tokens. Existing7slots values unchanged. Sourcebindings andSpecialActive variant corrected, finalQA70570:44553; see V2 notes.

* 2026-12-03: Winnita Mobile Header existing-role publication: transparent balance, zero header shadow;11master color binding fixes, no new paths/7slots JSON changes. Preview70579:44795;annotation70586:45102. Shared balance typography retained;Regular only in approved Winnita preview. See V2 notes.

* 2026-12-03: Header Registration stale40px/shadow corrected in owningcontrols master47417:385844 +3assembled overrides;existingMD roles reused. Bothbrand outputs affected here by explicitapproval;tokenJSON unchanged. See V2 notes/annotation70586:45102.

* 2026-12-03: Desktop Header47417:390067 fouricon roles→existingheader.item.icon.default;burger legacyshadow/radius clearedinowningmaster. Remoteasset retained;7slotsnativefills unchanged,tokenJSON unchanged. Winnita preview70595:46682.

* 2026-12-03: Header cleanup documented;approved6Level700→600 +2Registrationpadding8→4 bindingchanges appliedinFigma. Existingvariablesonly,Core/V2JSONunchanged. RemoteBurger3inheritedassignmentsstilldeferred;comparison70612:46909.

* 2026-12-04: PublishedWinnita existingheader special-menu radiusalias→core.100(2px);Core/7slotsunchanged. Previewprofileicongraybinding recordedseparately;seeV2notes.

* 2026-12-04 PUBLISHED: Winnita primary text/icon semantics→existinggrey600alpha80%,2controlaliasesunified;4existingtokenobjectchanges,noCore/7slotschanges. Preview70647:45456,sourceburgerfixed. PublishedafteruserreportedoldApplycolour;seeV2notes.

* 2026-12-04 PUBLISHED: Winnita balancecardsurface→existingslate3grey50/radius→existingcore100(2px);compactmenuEmailmaster→defaultprimaryinFigma. Preview70669:27131,Core/7slotsunchanged;seeV2notes.

* 2026-12-04: PublishedWinnitaSection-title heading.mluppercase + game-counterlightbluesurface;existingcategoryiconroleassignedinmaster. Userremoveddesktopvariant,ONEsharedcomponentforall;doNOTrestore. Core/7slotsunchanged;seeV2notes.

* 2026-12-04 PUBLISHED: ReuseWinnitasemantic.text.brand.secondary→existinggoldFFC13B;Ingame/VIPcontextaliases→existingbrand.primarypreservingblue.Noamountroleadded;1712tokensunchanged,Core/7slotsunchanged.On-brandremovalexplicitlydeferred.

- 2026-12-04: Winning-now Winnita background and radius aliases approved for publication; see notes-7sl-v2.md.

- 2026-12-04: Primary/Secondary button text references simplified to existing Core whites in both sets; visual values unchanged, no new tokens, not pushed. See V2 notes.

- 2026-12-04: Calendar/timer and brand-specific Show More/notification contextual aliases now point directly to existing white Core; values preserved; publication approved. Three on-brand text roles removed from V2 sets/export mappings; Figma direct-binding audit remains incomplete.

- 2026-12-04: Removed duplicate tabs.pop-up.item.text from both sets/export map; use existing text.md. game-label unchanged. 1708 paths per set; not pushed. Figma old style retained pending any later consumer discovery.

- 2026-12-04: Superseded banner-specific accent change. Banner uses existing semantic.text.brand.primary; Winnita primary green, existing blue contextual consumers use static accent. 7slots/Core unchanged; not pushed.

- 2026-12-04: Approved7slots baseline restoration scale-6=24px, lg=28px; heading.lg-stronger24/28. Winnita unchanged; not pushed.

- 2026-12-04: Winnita secondary brand accent → existing accent-secondary Core restored#FCFF71; gold/purple and7slots unchanged.1708tokens; not pushed. See V2notes for affectedconsumers.

- 2026-12-05: Removed radius core.150; arrow role → existing core.200 in both sets (8px/4px), approved by user. No new tokens; not pushed.

- 2026-12-07: Social icon radius renamed to social-icon (8/full); profile/Welcome bonus → existingbutton.md. No token count increase/Core edits; not pushed.

- 2026-12-07: Explicit user approval for ONE Winning-now amount contextual role (secondary7slots/primaryWinnita); Winnita secondary text accent nowblueCore.1708paths; Coreunchanged; not pushed.

* 2026-12-07: Local Betting preparation preserves41names and7slots resolved outputs while routing22aliases through existing Core-backed semantic roles. Blue Winnita card mapping and literal error color remain pending; no push/master completion. See V2 notes.

* 2026-12-07: Explicitly approved contextual.betting.background added to both brands; common Betting card role preserves7slots dark and Winnita blue Core. No pre-existing brand/Core values changed; local/not pushed.

* 2026-12-07: Betting shared odds state master and6sourceinstances implemented; arrow color bindings and theme-safe category outline fixed. Source typography/Core unchanged. Team transparency and Winnita-onlyblur remain preview-only; TokensStudioApply verification pending. No push.

* 2026-12-07: User approved publication of prepared Betting package; final alias/Core/baseline checks passed. User will verify TokensStudioApply after sync with Betting enabled.

* 2026-12-07: Remaining Betting source cleanup binds105text colors and4UI fills; theme-independent alpha edge mask replaces dark overlay. Four existing text aliases updated with user-approved semantic routing;41names andbothCorefiles unchanged. Local/not pushed; see V2notes and review70827:28873.

* 2026-12-07: User approved publication of4existing Betting text alias changes and remaining source-cleanup notes.41productionnames andbrand/CoreJSONs unchanged;Prematch originalbinding restored,contrast deferred.

* 2026-12-08: Winnita Banner Tab text uses existing white banner/disabled aliases in four contextual roles; no new tokens, Core or 7slots changes. See notes-7sl-v2.md.

* 2026-12-08: Winnita heading.xl / xl-strong / xl-stronger weights reduced to 300 / 400 / 500 through existing aliases; 7slots unchanged. See V2 notes.

* 2026-12-08: Winnita existing lottery-tournament.players-place radius maps to core.100 (2px); shared bullet master bindings repaired, 7slots unchanged. See V2 notes.

* 2026-12-08: Approved Winnita tournament/lottery card and ticket palette, non-uppercase tab typography through five existing token values; source master radius bindings repaired. No new tokens, Core or 7slots value changes. See V2 notes.

* 2026-12-08: Winnita empty states use light shared backdrop and primary-green dashed border through existing state-2 roles. Three source masters bound to shared border/radius roles; 7slots prior green visual retained by one existing alias adjustment. Core unchanged. See V2 notes.

- 2026-12-08: Removed 180 obsolete `Winnita V2 light draft:` descriptions only; token data unchanged. See notes-7sl-v2.md.

- 2026-12-08: Winnita heading.lg-strong / lg-stronger unified at 24/24 uppercase, weights400/500; existing aliases only.

- 2026-12-08: Provider tile masters use existing provider-specific fill/radius roles; Winnita #243464/2px, 7slots native #293C6A/12px preserved.

- 2026-12-08: Restored 7slots provider fill alias; no 7slots value edits without separate explicit approval.

- 2026-12-08: Winnita blue tournament/lottery card roles use existing Core; scoped source bindings updated, no 7slots JSON changes.

- 2026-12-08: Winnita ticket dashed border opacity reduced to50% via existing token modifier; approved for publication.

- 2026-12-08: Tabs source labels migrated to text.md-stronger; contextual.tabs.typography removed from both brands; publication approved.

- 2026-12-08: Winnita Default scrollbar→white15%; existing binding/variant kept, 7slots unchanged. Approved for publication.

- 2026-12-08: Winnita inactive carousel dots→white20%; active dot unchanged. Approved for publication.

- 2026-12-08: Carousel correction: background white0, actual inactive-dot/Primary-progress container white20; Winnita only, local.

- 2026-12-09: Winnita Quick-pay light surfaces/status10%; source radius bindings unified to input.md. Core/7slots unchanged; publication approved.
