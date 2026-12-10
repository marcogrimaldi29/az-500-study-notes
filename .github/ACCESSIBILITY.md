# Accessibility

I want everyone using these notes to be able to read and get around them, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. I've checked the site against it myself, as described under [Latest Check](#-latest-check). It hasn't been audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a visible focus indicator, including the search field. A **Skip to main content** link comes first on every page. The menu button on small screens says whether the menu is open, and **Esc** closes search. Wide tables and code blocks that scroll sideways can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** type in the search field, then use the arrow keys to move through the results. The selected result is outlined, and each result is an ordinary link.
- **Screen readers:** each page declares its language and uses landmarks for the header, main navigation, search, main content and footer. Headings follow in order without skipping levels. Wide tables and code blocks are named regions, the empty corner cells of comparison tables have hidden text, and the boxes in the final checklist are labelled with their item.
- **Diagrams:** every diagram has a name a screen reader announces, taken from the title written into the diagram or from the heading that introduces it. The text around each diagram explains what it shows.
- **Colour and contrast:** all text, including code highlighting, search results and the labels inside diagrams, meets the WCAG AA contrast ratio of 4.5:1, and icons and focus outlines meet 3:1. The site has one colour scheme. Links in running text are underlined, and callouts start with an emoji and a title as well as a colour, so colour is never the only signal.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways. On small screens the sidebar becomes a menu.

## 🔍 Latest Check

**10 December 2026.** I checked all seven pages (Home and pages 00 to 05) with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules. I loaded each page fresh at desktop width (1,280 pixels) and at 320 pixels, and waited for every diagram to finish drawing before each scan. I also ran it with the navigation menu open, with search showing results and a result selected with the arrow keys, with each page's table of contents open and folded, and with focus on the copy-code buttons.

axe can't measure some text, and it marks some results as "needs review" rather than passing them. So I measured every piece of visible text separately, including generated text such as callout titles and list numbers, both ends of the gradients behind buttons and the active sidebar link, and the labels inside every diagram against the shape behind them. By hand, I also checked:

- tab order, and tabbing backwards from the top of a page
- that nothing invisible can take focus
- the focus indicator on the search field
- keyboard scrolling of wide tables
- the page width at 320 pixels
- headings, landmarks, and table and diagram markup

The first pass, on the live site, found these WCAG failures:

- **Contrast (1.4.3):**
  - sidebar and mobile-menu links, and the sidebar footer text
  - the search field's text and placeholder, and the search results
  - the "Retired Exam" callout title and the numbers in numbered lists
  - code-block text and syntax highlighting
  - the labels on one branch of the mind-map diagrams on pages 01 to 04
- **Non-text contrast (1.4.11):** the menu icon, the search icon, and the copy-code button's icon and focus outline
- **Keyboard (2.1.1):** wide tables that scroll sideways on small screens couldn't take focus
- **Focus visible (2.4.7):** the search result selected with the arrow keys looked the same as the others
- **Name, role and value (4.1.2):** the final checklist's checkboxes had no labels, and no diagram had an accessible name

It also found empty table-header cells and unnamed code regions, which are best-practice issues.

All of them were fixed. A re-check of the same pages, widths and states found no violations, and every measured text now reaches at least 4.5:1, or 3:1 for large text.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name and the explanation in the text around it, but it may not be able to follow the diagram box by box.
- **Diagrams shrink to fit small screens,** so their labels can get very small on a phone. Zooming in on the diagram helps.
- **Wide tables scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-500-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-500 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-500-study-notes/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: 10 December 2026.*
