# Working on RolePlayingTech / Zasady pracy przy repo

This repository is public and deploys a **personal, bilingual static site** to GitHub Pages.

## Read first / Czytaj najpierw

1. [Public English README](README.md)
2. [Current, public factual reference](docs/07_AKTUALNY_KONTEKST_PUBLICZNY.md)
3. [Author context for decisions](docs/09_KONTEKST_AUTORA.md) — background on how he thinks and works. Not copy for the website. If it conflicts with `07`, `07` wins.
4. [Editorial & data-journalism working note](docs/10_PUBLICYSTYKA.md) — open note on combining reporting with interactive tools and datasets.
5. [Documentation index](docs/README.md)

## Non-negotiables / Zasady

- Preserve the personal, modest voice: **no agency marketing, AI guru claims, invented references or fictional interfaces**.
- Accurately describe **Mumro as independently developed with extensive AI assistance**, **Crewly as co-created**, **Świadek Dziejów as a history/media ecosystem**, and **MFC as technical work supporting someone else's research**.
- Current contact: **stuczynski.g@gmail.com**. Do not invent a Discord invite link, client list, financial results or member counts.
- Maintain **PL and EN** when changing public-facing content.
- Site source: `/pl/`, `/en/`, corresponding `about/`, `education/`, `lab/` and `work/` directories; active stylesheet `assets/minimal.css`; real supplied visuals in `assets/`.
- Static HTML/CSS served from `main` via GitHub Pages. Leave `CNAME`, `.nojekyll`, domain settings and unrelated DNS untouched.
- This public repository is **not** permission to copy private service credentials, infrastructure notes or code from any other repository.
- Older strategy documents in `docs/` are background, not an instruction to return to rejected marketing copy.

**PL:** Celem jest autentyczna, minimalistyczna prezentacja autora i jego realnych projektów oraz dyskretna możliwość współpracy — nie agresywna sprzedaż.

## Engineering judgment and diminishing returns

- Start from the actual requirement, defect or evidenced risk. Prefer the simplest reliable solution and existing patterns. Treat working alternatives and stylistic preferences as optional, not defects.
- Before a nontrivial refactor, abstraction, dependency, fallback or extra safeguard, identify its concrete benefit, a simpler alternative (including no change), and its maintenance/regression cost. Do not reverse a previous agent's sound decision without new evidence.
- During audits/reviews, separate blocking defects and material risks from optional ideas. Fix or prioritize the former; do not manufacture findings or automatically implement every suggestion. Prefer focused, behavior-preserving changes and risk-proportionate tests.
- Stop when acceptance criteria and applicable quality gates are met and no material improvement remains. In the existing PR/handoff, briefly state why further work is unnecessary or defer justified follow-ups. A no-change review is a valid outcome.
- This is not permission to skip required tests, security, correctness, accessibility, data integrity, agreed architecture/debt work or approval gates. Autonomy includes deciding what not to change.
- Preserve factual accuracy, bilingual parity and the established editorial voice; do not add decorative components or marketing claims merely to make a review produce changes.
