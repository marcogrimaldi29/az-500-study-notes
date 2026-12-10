# Security Policy

AZ-500 Study Notes is a static site built with Jekyll and the Just the Docs theme, and published to GitHub Pages. It has no accounts and no sign-in. Search runs entirely in your browser, against a search index the site serves itself, and diagrams are drawn in your browser by Mermaid, which loads from the jsDelivr CDN. The site doesn't store anything in your browser: there are no theme, sidebar or other preferences to save. Analytics on the live site are cookieless, through [Umami](https://umami.is/). The attack surface is small, but security reports are still welcome, and I'd rather hear about a problem privately before it's public.

Dependabot alerts and Dependabot security updates are turned on for all my repositories, and that includes this one: both are enabled for **az-500-study-notes**, watching the Ruby gems in the `Gemfile` and the GitHub Actions in the deployment workflow. Known vulnerabilities in those dependencies are usually picked up and patched without a report.

---

## 🛡️ Supported Versions

There are no releases. Only what's live is maintained.

| Version | Supported |
| --- | --- |
| The live site at [marcogrimaldi29.com/az-500-study-notes](https://marcogrimaldi29.com/az-500-study-notes/) and the `main` branch | ✅ |
| Older commits, forks and copies hosted elsewhere | ❌ |

## 📮 Reporting a Vulnerability

**Please don't open a public issue or comment.** Instead, report it privately through GitHub: open the repo's **Security** tab and choose **Report a vulnerability**, or go straight to the [private report form](https://github.com/marcogrimaldi29/az-500-study-notes/security/advisories/new). Only you and I can see the report, and we can discuss and fix the problem there before anything is made public.

It helps to include:

- The affected URL or file in this repo
- What the problem is and what someone could do with it
- The steps to reproduce it, or a short proof of concept

Please don't include real secrets, credentials or anyone else's personal data in the report, and don't test against anything that isn't yours.

If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Security: AZ-500 Study Notes"** so it's easy to spot.

## 🎯 Scope

**In scope:**

- The published site, including its pages, scripts, styles and assets
- This repository's source and its GitHub Actions workflow
- A dependency version used here that has a known vulnerability

**Out of scope:**

- **Microsoft Azure, Microsoft Entra, Defender for Cloud, Microsoft Sentinel or any other Microsoft product.** Report these to the [Microsoft Security Response Center](https://msrc.microsoft.com/create-report).
- **A vulnerability in Jekyll, Just the Docs, Mermaid, Lunr or another dependency itself.** Report it to that project. If this repo uses an affected version, let me know as well.
- **HTTP response headers set by GitHub Pages.** The repo can't change them.
- **Automated scanner output** with no demonstrated impact on this site.
- **An insecure pattern in the notes**, such as a configuration sample that leaves public network access enabled where a private endpoint would be safer. That's a content issue, so it's welcome as a public issue. See the [contributing guide](https://github.com/marcogrimaldi29/az-500-study-notes/blob/main/.github/CONTRIBUTING.md).

## ⏱️ What to Expect

I maintain this repo on my own, so responses are best effort. I'll confirm I've received your report, keep you posted in the private report while I look into it, and let you know when it's fixed. If you'd like to be credited, say so and I'll credit you in the security advisory or the fix.
