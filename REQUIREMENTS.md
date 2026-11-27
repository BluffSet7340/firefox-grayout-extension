# Requirements: Grayscale (working name)

A Firefox extension (Manifest V2, plain HTML/CSS/JS) that applies a black-and-white filter to web
pages, per site or everywhere, from a popup and a context menu.

---

## 1. Design brief (paste this into Google Stitch)

Design the popup UI for a Firefox browser extension that turns web pages black and white. The
popup is a single **340px-wide** column (height follows content, never more than 600px). Use the
attached DESIGN.md as the design system. Produce **light and dark** versions of each screen.

The popup has three parts, top to bottom:

1. **Header:** brand mark (`circle-half` icon) and the name "Grayscale" at the start; a circular
   **theme icon button** (`moon` in light mode, `sun` in dark mode) at the end.
2. **"This site" card:** a mono pill label "This site"; the current site's hostname in mono type
   with a `globe-simple` icon; a status row with the text "Black & white" and an On/Off pill; a
   full-width primary button ("Turn on for this site" or "Turn off for this site"); and a caption
   saying where the setting comes from, with an optional text link "Use all-sites setting".
3. **"All sites" card:** a mono pill label "All sites"; a row with the label "Black & white
   everywhere" and a **switch**; one caption: "Sites you've set individually keep their own setting."

Screens to generate (each in light and dark):

| # | State | Status pill | Button | Caption | Switch | Text link |
|---|-------|-------------|--------|---------|--------|-----------|
| S1 | Site off, following all-sites (off) | Off | Turn on for this site | Following the all-sites setting | Off | Hidden |
| S2 | Site on, set for this site only | On | Turn off for this site | Set for this site only | Off | "Use all-sites setting" |
| S3 | Site on, following all-sites (on) | On | Turn off for this site | Following the all-sites setting | On | Hidden |
| S4 | Page the extension cannot filter | none | none | none | Off (still usable) | none |

**S4 detail:** replace the "This site" card with a **callout card** containing a `prohibit` icon,
the headline "Can't filter this page", and one sentence: "Firefox doesn't let extensions change
this kind of page." The "All sites" card stays visible and usable.

Do not add extra sections, onboarding, illustrations, settings pages, or site lists.

---

## 2. Key terms

- **Site:** one hostname, exactly as in the address bar (`www.example.com` and `m.example.com` are
  different sites). Every page on that hostname belongs to the site.
- **All-sites setting:** one global on/off value, default Off.
- **Site override:** an explicit on/off value stored for one hostname.
- **Effective state:** the site's override if it has one; otherwise the all-sites setting.
- **Temporary state:** a per-page-view flip of the effective state. Stored nowhere.

## 3. Functional requirements

**FR-1: Filter application.** When a site's effective state is On, every page on that site renders
in black and white. When it is Off, pages render in color.

**FR-2: Two scopes with overrides.** The user can apply the filter to all sites, and can override
that for any individual site.

**FR-3: Popup site control.** The popup detects the active tab's hostname and shows it. A
primary button flips the site's effective state and stores the result as the site's override.

**FR-4: Popup all-sites control.** A switch sets the all-sites setting. Sites with an override are
unaffected.

**FR-5: Setting source.** The popup shows whether the site's state is "Set for this site only" or
"Following the all-sites setting". When an override exists, a text link "Use all-sites setting"
removes it.

**FR-6: Unfilterable pages.** On pages where extensions cannot run (such as `about:` pages and the
add-ons site), the popup shows the S4 callout instead of the site card. The all-sites switch still
works.

**FR-8: Context menu, permanent.** A page context-menu item "Toggle color for this site" does
exactly what the popup's site button does (FR-3). It uses the same logic.

## 4. Non-functional requirements

**NFR-1: Instant.** Applying or removing the filter takes effect immediately in every open tab of
the affected site, with no page reload and no animation on the page itself.

**NFR-2: Popup theme.** The user switches the popup between light and dark with the header icon
button. The first-run default follows the system preference. The choice persists.

**NFR-3: Persistence.** All-sites setting, site overrides and theme survive browser restarts.
Stored locally.

**NFR-4: Accessibility.** All text meets WCAG AA (4.5:1) in both themes. Every control has a
visible focus ring, is reachable by keyboard, and is at least 40px tall. State is never shown by
color alone.

**NFR-5: Offline and bundled.** Fonts (Plus Jakarta Sans, JetBrains Mono) and Phosphor icons are
shipped inside the extension. No network requests.

**NFR-6: Minimal permissions.** Request only what is needed. Verify whether the `tabs` permission is
required given the `<all_urls>` content-script match.

## 5. Out of scope

- Per-URL or per-path rules
- A list or manager of saved sites
- Syncing rules across devices
- Filter intensity, keyboard shortcuts, or schedules
- Temporary state that survives navigation or tab changes
- Filtering inside cross-origin iframes separately from the page

## 6. Technical approach (developer notes, not for design generation)

- **Content script** runs on all pages at `document_start`. It reads storage, evaluates the
  effective state for its own `location.hostname`, and toggles a grayscale filter on the `<html>`
  element. It listens to `storage.onChanged` and re-evaluates, which updates every open tab with no
  tab tracking.
- **Permanent changes** (popup, context menu item 2) write to `storage.local`. **Temporary
  changes** (context menu item 1) are a message to that one tab's content script.
- **Background script** only creates the context menu items and handles their clicks.
- **Data:** one key for rules (`{ global: boolean, sites: { [hostname]: boolean } }`) and one for theme.
- **Test early:** sticky or fixed-position elements under the filter, and the brief flash of color
  on page load caused by the async storage read.
