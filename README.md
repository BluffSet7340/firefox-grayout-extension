# GrayOut

This Firefox extension applies the B&W filter (or grayscale) to either explicitly defined websites or globally to all websites. Use this to make browsing less addictive!!!

## Technologies

This extension uses the Firefox WebExtensions API and Manifest V2. The browser apis are commonly used in this extension.

## Features

- Apply grayscale globally or override the setting for individual sites.
- Apply changes instantly across open tabs—no page reload required.
- Light and dark popup themes, with the choice remembered.
- Settings persist locally across browser restarts.
- Accessible, keyboard-friendly controls with clear On/Off states.
- Fully offline: bundled assets and no network requests.

## The Process

This extension is my attempt as the no-code approach to programming applications. I created the requirements, had them validated by Claude, and combined with an openly available design system. Claude created the requirements and design system documents, which were then uploaded to Google Stitch for generation of the Pop-Up UI. I then created a project folder and gave it access to ChatGPT's Codex, using 5.6 Terra at medium effort.

To validate the extension created by Codex, I created 7 test cases to verify the functionality of the extension. Refer to this [document](./no-code-tests.md) for more details.

## What I Learned

- Requirements must be clearly defined using easy, accessible language to avoid misinterprations.

- Use Claude to draft the requirements document as well as the design system document to avoid missing details.

- Supply Google Stitch with well-defined design system - typography, colors, and fonts to keep generated designs visually consistent with each other.

- Learning that Google requires all applications to have adaptive icons so that the app icon can be modified by different devices, such as having rounded corners or changing the color of the icon to match any custom user themes.

- Focus on thoroughly testing all features of the application to ensure any unexpected behaviors are rooted out before deployment.

- 5.6 Terra at medium effort was suitable for creating the extension based on the requirements, requiring minimal changes to the initial implementation. One such example is a website requiring a reload after clicking on the button to make it Black and White. However, I would not use this for heavier, complex projects since this extension was enough to exhaust my limits.

## Future Work (Improvements)

- **YouTube-specific Features**: I might add some more features to enhance the YouTube experience.

- **Using local models**: I have installed some models of interest via Hermes agent, will add more features through it.

## Video Demo

Refer to the [test cases](./no-code-tests.md) document.

## Designs by Google Stitch

| State | Light | Dark |
|---|---|---|
| Site Off | ![Site Off (Light)](./stitch/s1_site_off_light/screen.png) | ![Site Off (Dark)](./stitch/s1_site_off_dark/screen.png) |
| Site On (Override) | ![Site On Override (Light)](./stitch/s2_site_on_override_light/screen.png) | ![Site On Override (Dark)](./stitch/s2_site_on_override_dark/screen.png) |
| Site On (Global) | ![Site On Global (Light)](./stitch/s3_site_on_global_light/screen.png) | ![Site On Global (Dark)](./stitch/s3_site_on_global_dark/screen.png) |
| Restricted Page | ![Restricted Page (Light)](./stitch/s4_restricted_page_light/screen.png) | ![Restricted Page (Dark)](./stitch/s4_restricted_page_dark/screen.png) |