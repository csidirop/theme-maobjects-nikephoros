# Nikephoros roadmap

Findings from the public-site review on 2026-12-22. The five issues below
also reproduce on production sites and predate the MAObjects 3.2 merge.

## Mobile layout

- [x] **Make the keyword filter usable on narrow screens.**
  - Affected: Nikephoros and Cynisca, `/items/tags`.
  - At a 390px viewport, the filter input shrinks to 34px and the status text
    extends beyond the screen. Filtering and clearing with Escape still work.
  - Review the fixed `16rem` gap and flex sizing in
    `css/sass/_maobjects.scss`; allow the input and status to stack on mobile.
  - Acceptance: the field has enough room to read and edit a query, the status
    remains visible, and the filter causes no horizontal overflow. Preserve filtering,
    translated status messages, and Escape-to-clear behavior.
  - Completed 2026-12-22: replaced the fixed gap with a wrapping layout and
    stacked the controls at mobile widths. Rebuilt CSS and verified filtering,
    empty results, Escape, and long status messages at 320, 360, 390, 640, 768,
    1024, and 1280px, including a browser-only stylesheet preview on Cynisca.
    The separate footer overflow at 320px is tracked below.

- [x] **Give the results-page search field enough space on mobile.**
  - Affected: Nikephoros, `/find`.
  - At a 390px viewport, the search input shrinks to about 29px because it
    shares a row with the submit button and Advanced Search link.
  - Review the AvantSearch simple-search markup and theme overrides; wrap or
    stack the controls when necessary.
  - Acceptance: visitors can read and edit search terms, and both the submit
    button and Advanced Search link remain usable without horizontal scrolling.
  - Completed 2026-12-22: added a scoped grid layout for the results-page
    controls, moving Advanced Search below the input and submit button at
    mobile widths. At 390px, the input now measures 228px instead of about 29px.
    Rebuilt CSS and checked unfiltered, filtered, and empty results at 320, 360,
    390, 640, 768, 1024, and 1280px, including longer link text. Verified keyboard
    order, Enter and pointer submission, retained condition/tag/year filters,
    and keyboard activation of the Advanced Search link.

- [x] **Keep Advanced Search within the mobile viewport.**
  - Affected: Nikephoros, `/find/advanced`.
  - At a 390px viewport, the form extends to approximately 416px, clipping
    controls. Labels and radio options also become crowded.
  - Review the flex rules in `css/sass/_avantsearch.scss` together with
    AvantSearch's label and option column widths.
  - Acceptance: fields, labels, radio options, and the Search button fit at
    narrow widths without overlap or horizontal scrolling. Preserve the desktop
    layout and check Cynisca's form for compatibility.
  - Completed 2026-12-22: stacked the form and search tips at widths up to
    896px, placed labels above their fields, and allowed radio options to wrap.
    Field selectors and year inputs now fit the available space. Rebuilt CSS
    and checked ten widths from 320 to 1280px, including added search rows,
    longer translated labels on narrow screens, and a browser-only stylesheet
    preview on Cynisca. Verified keyboard add/remove controls, radio selection,
    and submission of keywords, metadata criteria, condition, years, and tags.
    Desktop panel positions and widths remain unchanged at 1024 and 1280px.

## Search behavior and accessibility

- [ ] **Preserve the current query when opening Advanced Search.**
  - Affected: Nikephoros, the Advanced Search link on `/find`.
  - Reproduce: search for `sport`, then follow Advanced Search. The destination
    is `/find/advanced` without the query, so the keywords field opens empty.
  - Update the AvantSearch link generation to carry supported search parameters
    into the advanced form, with appropriate URL encoding and output escaping.
  - Acceptance: the current keywords remain populated when refining a search;
    verify that other supported filters are retained as well.

- [ ] **Give the results-page search button a meaningful accessible name.**
  - Affected: Nikephoros, `/find`.
  - The AvantSearch simple-search submit button has an icon but no text or
    `aria-label`. The adjacent search input also lacks an explicit label.
  - Add a translated accessible name to the button and a label to the input.
  - Acceptance: assistive technology announces meaningful names for both
    controls, and keyboard submission continues to work.

## Additional layout follow-up

- [ ] **Wrap footer social icons at very narrow widths.**
  - With six social links, the footer icon row can extend beyond a 320px
    viewport, independently of the tag filter layout.
  - Acceptance: all icons remain visible and keyboard-accessible within the
    footer, without causing horizontal page scrolling.

## Verification when implementing fixes

- Check desktop and mobile layouts, including a 390px viewport and narrower
  supported widths, with keyboard navigation.
- Rebuild and include compiled CSS when changing Sass sources.
- Verify search submission, empty results, query refinement, and tag filtering.
- Coordinate changes to shared AvantSearch templates with the plugin repository;
  keep Nikephoros-specific presentation changes in the theme overrides.
