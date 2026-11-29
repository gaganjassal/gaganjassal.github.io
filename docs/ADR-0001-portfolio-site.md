# ADR-0001: Portfolio site — decisions, current state and how to continue

- **Status:** Accepted, in progress
- **Last updated:** 2026-11-17
- **Repo:** `gaganjassal/gaganjassal.github.io` (GitHub Pages, branch `main`)
- **Live site:** https://gaganjassal.github.io

> **For the next Claude Code session:** read this file first, then follow
> "Working rules" before you change anything. It replaces the earlier
> conversation history. Everything here was agreed with the owner.

---

## 1. Context

Gagan Jassal is a Cloud and DevOps engineer in Toronto. The site is aimed at
recruiters. The next role is **AI Solution Architect** or **Forward Deployed
Engineer** (always written in capital case). The site comes from the resume PDF
and was built over many rounds of feedback.

The visitor should:
1. See current cloud, DevOps and AI work first. The .NET past is told second.
2. See real proof: numbers, certifications and case studies with diagrams.
3. Find it easy to make contact by email, LinkedIn or GitHub, or by downloading the resume.

## 2. Decisions

| # | Decision | Why |
|---|----------|-----|
| D1 | Plain HTML, CSS and JS with no build step, hosted on GitHub Pages | Free, simple, and easy to edit by hand |
| D2 | "Classic spine" vertical timeline with `<details>` cards | The owner picked it over the changelog and release layouts |
| D3 | Expanded by default: everything except Upskilling and certification, and .NET and web developer | Recent work first, older work one click away |
| D4 | Three Accenture roles grouped in one `li.tl-bundle`, each in its own card. Tenure is worked out in JS from `data-start="2025-04"` | Shows how long the owner has been there without editing the page by hand |
| D5 | Light and dark theme through `data-theme` and CSS variables, saved in `localStorage` | Readability |
| D6 | Fonts: Instrument Sans and IBM Plex Mono | Chosen design |
| D7 | Content width is about 984px, which is 20% wider than the first version | The owner asked for it on desktop |
| D8 | Case studies carousel above Experience: 10 slides, arrows, dots, arrow keys and swipe | Shows the projects. Placeholders hold the spaces for projects still in progress |
| D9 | "Read case study" goes to the project's **GitHub repo** (new tab), not to a page on this site | The repo README is the case study |
| D10 | Slide cover is the full architecture diagram. Click to enlarge opens a `<dialog id="lightbox">` with fit and zoom (phones open zoomed) | A simplified cover was tried and rolled back. The owner prefers the full diagram |
| D11 | Each slide has a facts panel: 5 stat tiles, then horizontal bars for Difficulty, Depth and Maturity. The Maturity scale is Idea, Demo, Pilot, Production | Visual and compact. The "Built with" row and the "Case study N of 10" label were removed |
| D12 | Keep 10 slides in total. When a real project is added, drop the last placeholder and renumber | Steady layout |
| D13 | Numbers must be honest: 14+ years (Jan 2011 to Jun 2023, then Apr 2025 to now) and "over six years" of .NET in the intro | The owner checked the numbers |
| D14 | Hero facts: 14+ yrs, 6+ yrs, 8 certifications, "Secret clearance, Canadian citizen" | Clearance and status go in the hero facts row only, not in the page title or meta tags |
| D15 | Privacy: no phone number. Jenkins is removed everywhere (site and PDF). Client names are masked ("Public Sector"). AI Refinery is plain text with no link. Nothing says "looking for a permanent role" | Owner's requests |
| D16 | The 10-month gap shows as "Personal time off", followed by Upskilling at K21 Academy | Owner's requests |
| D17 | Commit author is `gaganjassal <gdsjassal.er@live.com>`. History was rewritten to remove the work email and has been force-pushed | Keep the work email out of the public repo |

## 3. Current state (as of the date above)

**Commits on `main`, newest first:** `b17c9c6` (Add CrownAuto Insurance AI as first case study), then 26d2fb3, 707479d, 02028ce, 104c212, 5e52ec3, 6ca9d94, 9ffc404, 7bd63c0. The remote matches local. Branches `master` and `project-case-studies` exist only on this machine and are not on GitHub.

### Files
```
index.html        single page: nav, hero, results and badge strips, "What I can do for you",
                  #case-studies carousel, #experience timeline, #projects, #skills,
                  #certifications, contact, footer, <dialog id="lightbox">
style.css         theme variables, timeline, carousel, facts panel, lightbox, mobile rules
                  (several override blocks have been appended at the end)
script.js         separate self-running functions: theme and year, copy email, Accenture tenure,
                  carousel, lightbox
assets/           Gagan_Jassal_Resume.pdf (phone and Jenkins redacted), favicon.svg,
                  badges (ms-expert, ms-associate, ms-fundamentals .svg; cka, ckad,
                  aws-ai-practitioner .png), photo-placeholder.svg (not used)
assets/projects/  crownauto-agent-flow.svg (960x790), ticket-switchboard-architecture.svg (1500x1074)
projects/         project-3.html to project-10.html (placeholder pages, noindex)
.gitignore        Resume_ov8_*.pdf, .claude/
```

### Carousel order
1. **CrownAuto Insurance AI**: https://github.com/JassalCorp-AI-Lab/CrownAuto-Insurance-AI
   - Tiles: 4 agents, 7 tools, 50 tests, <$0.10 target cost per chat (not yet measured), ~1 min to set up
   - Difficulty: Intermediate, 3/5 · Depth: Moderate, 3/5 · Maturity: Prototype (Demo position)
   - Tech: LangGraph, OpenAI, ChromaDB, FastAPI, Python, Server-Sent Events
2. **Ticket Switchboard**: https://github.com/JassalCorp-AI-Lab/Ticket-Switchboard
   - Tiles: 9 AWS services, 2 Lambdas, ~56 resources, <$0.50 total cost, ~8 min to deploy
   - Difficulty: Intermediate, 3/5 · Depth: Broad, shallow 2/5 · Maturity: Dev / demo
3–10. Placeholders "Project 3" to "Project 10", linking to `projects/project-N.html`

### Other content to keep
- **Certifications (2 per row, in this order):** CKA, CKAD, Azure Solutions Architect Expert, DevOps Engineer Expert, Azure Administrator Associate, Azure AI Fundamentals, AWS Certified AI Practitioner, Azure Fundamentals.
- **Top skills (years):** Azure 6, AWS 2, AWS (EKS, Bedrock) 1, CI/CD 6, Terraform 4, Docker and Kubernetes 4, Helm 2, PowerShell 4, C# and ASP.NET 8, SQL Server 8.
- **Contact:** `mailto:gdsjassal.er@live.com?subject=Role%20enquiry%20from%20your%20portfolio`, the copy email button, LinkedIn `in/gaganjassal`, GitHub `gaganjassal`, and the resume PDF.

## 4. How to add the next case study
1. Copy the cover SVG from the project repo into `assets/projects/<name>.svg`.
2. In `index.html`, copy an existing real slide (for example the CrownAuto `<article class="slide">`) and update the title, summary, tech line, the repo link on the button, the img `src`, `alt`, `width` and `height`, the 5 tiles, and the 3 meters. Each meter's width is its score out of 5 × 20%. Maturity uses 36% for Demo.
3. Put it in place, delete the last placeholder, renumber the placeholders and the `aria-label="N of 10"` values, and delete the placeholder page that is no longer used. Remove the "previous" link on the first placeholder page that remains.
4. Take facts only from the repo README. Mark any number that hasn't been measured (for example "target").

## 5. Working rules for the assistant
- **Never ask or offer to commit.** Commit only when told, and push only when told.
- Show a sample of wording changes before rewriting large blocks of text.
- Keep the brand `gaganjassal` in lowercase.
- Check the work in a browser preview at desktop and phone widths. `.claude/launch.json` serves the folder with `python -m http.server 8080`. It is gitignored, so create it again on a new machine.
- Don't put secrets or the work email anywhere in the repo.

## 6. Open items
- [ ] Rotate the GitHub personal access token that was embedded in the old git remote URL. On the new machine, sign in with `gh auth login` or Git Credential Manager instead.
- [ ] Optional: ask GitHub Support to purge the cached old commits that contained the work email.
- [ ] Check the model name `gpt-6-luna` in the CrownAuto README.
- [ ] Use the same Maturity wording in both READMEs ("Prototype" and "Dev / demo").
- [ ] Replace the placeholders as projects 3 to 10 are finished.
- [ ] Certification dates are not shown yet.
- [ ] Test the copy email "Copied" state in a real browser.
- [ ] Decide whether to delete the local `master` and `project-case-studies` branches.

## 7. Setting up on a new machine
```bash
git clone https://github.com/gaganjassal/gaganjassal.github.io.git portfolio
cd portfolio
python -m http.server 8080   # then open http://localhost:8080
```
Then start Claude Code in that folder and say: *"Read docs/ADR-0001-portfolio-site.md and continue."*
