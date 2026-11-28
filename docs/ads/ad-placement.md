# Ad placement plan (for after AdSense approval)

Status: no ad units are on the site yet. The AdSense script loads on content pages, but no `<ins>` ad unit is in the markup, so no ad is shown. Nothing in this plan turns ads on. It describes where ads may go once approval and the owner's own ad units exist.

## Rules

1. **Never above the tool on phones.** The main control and the start of the output must be visible at 375 x 812 without scrolling. Check this at a 375 x 812 viewport after every change.
2. **Below the output, not inside it.** The first ad goes after the output panel and the status line, never inside the input or output boxes.
3. **Keep a gap from controls.** Leave at least 16px between any ad and a button, link or form field.
4. **Reserve the height.** Give the slot a fixed minimum height before the ad loads, so the page does not jump (layout shift target: CLS 0.1 or less).
5. **One slot per tool page** at first. Add more only after measuring CLS and checking that each slot is in a quiet part of the page.
6. **No placeholders.** An empty box with the word "Advertisement" is not shown. Slots appear only with a live ad unit.

## Slot sizes

| Slot | Phone (under 600px) | Desktop | Use |
| --- | --- | --- | --- |
| After tool output | 100px minimum height (320 x 100 or responsive) | 250px minimum height (336 x 280) | Main slot on tool pages |
| After the guide (before FAQ) | 250px minimum height | 250px minimum height | Hub and guide pages, optional |

The `.ad-reserved` class in `apps/web/src/styles/main.css` already reserves these heights. Use it only with a live ad unit.

## Hubs and home

The hub pages (`/generators`, `/formatters`, `/converters`, `/utilities`) and the home page have no tool output to sit under. They may carry one slot after the tool list, and it must not push the list or the search box down on a phone.

## Checks before switching on any slot

- Layout test at 375 x 812 passes (control and output visible).
- Lighthouse mobile run on one tool page shows CLS 0.1 or less with the slot in place.
- The slot does not cover, or sit within 16px of, any control.
- The page's privacy text still matches what loads (see `docs/ads/consent-steps.md`).
