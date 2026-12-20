<!-- Icons: Lucide via Iconify (accent #8957e5) · banners: assets/*.png · renders on GitHub -->

<p align="center">
  <img src="assets/header.png" alt="Nina Mir — software engineer // web / data" width="100%" />
</p>

<p align="center">
  <a href="#open-source"><img src="https://img.shields.io/badge/%E2%86%93-Open_source-e7eaee?style=for-the-badge&labelColor=8957e5" alt="Jump to open source" /></a>
  <a href="#projects"><img src="https://img.shields.io/badge/%E2%86%93-Projects-e7eaee?style=for-the-badge&labelColor=8957e5" alt="Jump to projects" /></a>
</p>

<a name="open-source"></a>

## <img align="top" width="24" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;July-Dec 2026

<img src="assets/section-open-source.png" alt="Open-source contributions" width="100%" />


| Repository | Contribution |
| :--- | :--- |
| **`Root0ne/gguf-radar`**<br>[0.2.6 changelog](https://github.com/Root0ne/gguf-radar/blob/9c43b830047e8eeaf31d4f37811acabab03af89d/CHANGELOG.md)<br>![security report · fixed](https://img.shields.io/badge/security_report-fixed-8250df?style=flat-square) | **Found that a scanner for malicious LLM chat templates missed attacker text prefilled into the model's reply.**<br>gguf-radar inspects the Jinja chat templates inside GGUF model files for hidden instructions. While building a benchmark of malicious and harmless templates (to be published January 2027), I found that a template writing fixed prose after the assistant role header, so the model starts its answer mid-attack, scanned as CLEAN. Reported it privately with a minimal proof of concept. Release 0.2.6 adds a HIGH finding, `prefilled_response`, for this case, while generation prompts holding only the role header or an empty think block stay clean; the changelog credits the report to me.<br><br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jinja](https://img.shields.io/badge/Jinja-B41717?style=flat-square&logo=jinja&logoColor=white) ![LLM security](https://img.shields.io/badge/LLM_security-6e7781?style=flat-square) |
| **`browser-use/browser-use`**<br>[#5672](https://github.com/browser-use/browser-use/pull/5672)<br>![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) | **Stopped two LLM provider adapters from authenticating third-party endpoints with the user's OpenAI key.**<br>`ChatDeepSeek` and `ChatCerebras` passed `api_key=None` into an `AsyncOpenAI` client pointed at `api.deepseek.com` and `api.cerebras.ai`, so the SDK fell back to `OPENAI_API_KEY` — sending it to a different vendor. The env vars the docs promised were never read. Audited all nine adapters to derive the discriminator (an OpenAI-SDK client at a non-OpenAI `base_url`), which found exactly these two and cleared the rest; reported the negative results alongside the fix.<br><br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI_SDK-412991?style=flat-square&logo=openai&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **`docling-project/docling`**<br>2 PRs<br>![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) | [#4129](https://github.com/docling-project/docling/pull/4129) · **Root-caused why an entire class of Word document converted with no headings at all — open since April, six comments, no diagnosis.**<br>Docling read `w:outlineLvl` only from a paragraph's *style*; 3GPP specification documents set it as direct formatting with no `w:pStyle`, so the style resolves to Normal, which carries no level ([issue #3312](https://github.com/docling-project/docling/issues/3312)). Every heading fell through to body text — and became a list item, since the same paragraphs carry outline numbering. Resolving the paragraph before the style, per OOXML precedence, took the reported document from 0 markdown headings to 6 at correct depth. On rebase, review caught that my regression test used an unnumbered paragraph and so never reached the list branch; I added one that does and proved it fails with the fix disabled.<br><br>[#4457](https://github.com/docling-project/docling/pull/4457) · **Found and fixed a bug nobody had reported: numbering inside a Word text box leaked onto the paragraph holding it.**<br>A floating text box is stored *inside* an anchor paragraph, but docling resolved list numbering with a descendant search (`.//w:numPr`) that reached into the box, so plain body text came out as a list item ([issue #4456](https://github.com/docling-project/docling/issues/4456), which I filed). OOXML permits `w:numPr` only under `w:pPr`, so the search could only ever find another paragraph's numbering. Proved causality by diffing a full conversion with the lookup narrowed: exactly one line of the document changed. A maintainer re-verified against the source document.<br><br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OOXML](https://img.shields.io/badge/OOXML-2B579A?style=flat-square&logo=microsoftword&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **`jupyterlab/jupyterlab`**<br>2 PRs<br>![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) | [#19257](https://github.com/jupyterlab/jupyterlab/pull/19257) ![4.6.x](https://img.shields.io/badge/milestone_4.6.x-informational?style=flat-square) · **A contrast failure reported in one panel turned out to be breaking syntax highlighting across both dark themes.**<br>A debugger label borrowed `--jp-mirror-editor-attribute-color`, a CodeMirror syntax token, and measured 2.43:1 — under the 3:1 large-text floor, never mind AA ([issue #14256](https://github.com/jupyterlab/jupyterlab/issues/14256), open since 2023). I opened it as a one-line fix to that label; two maintainers objected that it changed the light theme, which already passed. Measuring the token's *primary* use settled the direction instead of the argument: HTML attribute names in the editor sit at 4.1:1, so the token was below AA wherever it appeared. Brightening it in the two dark themes fixed the editor and the panel at once and left light untouched.<br><br>[#19303](https://github.com/jupyterlab/jupyterlab/pull/19303) ![4.7.0](https://img.shields.io/badge/milestone_4.7.0-informational?style=flat-square) · **A keyboard shortcut dead since 2018, and a question that became its own design issue.**<br>`application:close` (Alt+W) was scoped to `.jp-Activity`, so it never fired unless focus was already in the main editing area, while File ▸ Close Tab worked from anywhere ([issue #4530](https://github.com/jupyterlab/jupyterlab/issues/4530), zero comments in eight years). Widened the repro past the original report, and verified against `main` that the two alarming-looking behaviours — modal bypass, and a focused terminal swallowing the key — were both pre-existing. Narrowed from `body` to `.jp-LabShell` on review, which also removed a side effect `body` had, since dialogs attach outside the shell. The migration question it surfaced — the fix can't reach users who customized the shortcut without silently widening a second one — became [issue #20446](https://github.com/jupyterlab/jupyterlab/issues/20446).<br><br>![JupyterLab](https://img.shields.io/badge/JupyterLab-F37626?style=flat-square&logo=jupyter&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![WCAG 2.1](https://img.shields.io/badge/WCAG_2.1-005A9C?style=flat-square&logo=w3c&logoColor=white) |
| **`python-visualization/folium`**<br>3 PRs<br>![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) | [#2263](https://github.com/python-visualization/folium/pull/2263) · **Root-caused a bug open since 2021: GeoJSON tooltips came up empty on multi-geometry features.**<br>The `feature` never reached the child layers Leaflet wraps in a `FeatureGroup` ([issue #1520](https://github.com/python-visualization/folium/issues/1520)). Fix verified against all eight geometry types plus nested `GeometryCollection`s, with a Selenium regression test.<br><br>[#2274](https://github.com/python-visualization/folium/pull/2274) · **Upgraded Leaflet 1.9.3 → 1.9.4 at a maintainer’s request, repairing a notebook test red on `main`.**<br>Leaflet 1.9.3 calls `layer.getElement()` unguarded and throws on nested `FeatureGroup`s; because the failing test skipped `verify_js_logs()`, the uncaught error lingered in the session-scoped driver log and surfaced in whichever later test read it first — not the page CI blamed.<br><br>[#2282](https://github.com/python-visualization/folium/pull/2282) · **Retired a documented "limitation" that two merged fixes had already made false.**<br>Both GeoJSON guide pages still told users `GeoJsonTooltip` and `GeoJsonPopup` couldn't handle MultiPoint and sent them to hand-written JavaScript instead. Traced that claim to its origin — an outside contributor's docs addition, waved through in review, never a maintainer ruling — then verified both interaction paths rather than assuming the popup behaved like the tooltip already tested: hover and click, across all eight geometry types including a nested `GeometryCollection`.<br><br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white) |

<details>
<summary><b>4 more PRs</b></summary>
<br>

| Repository | Pull requests |
| :--- | :--- |
| **`browser-use/browser-use`** | [#5673](https://github.com/browser-use/browser-use/pull/5673) ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) Repaired a model shortcut that had been returning an API error since Mistral retired the model behind it. |
| **`Comfy-Org/ComfyUI_frontend`** | [#20394](https://github.com/Comfy-Org/ComfyUI_frontend/pull/20394) ![in review](https://img.shields.io/badge/in_review-6e7781?style=flat-square) Made ComfyUI's icons visible again in Windows High Contrast mode — invisible across the whole UI since they were introduced. |
| **`mdn/browser-compat-data`** | [#30171](https://github.com/mdn/browser-compat-data/pull/30171) ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) Corrected Firefox compat data for `FontFaceSet` iteration methods. |
| **`traceroot-ai/traceroot`** | [#1968](https://github.com/traceroot-ai/traceroot/pull/1968) ![in review](https://img.shields.io/badge/in_review-6e7781?style=flat-square) Rewrote the Vercel AI integration docs after proving the documented telemetry hook emits nothing on SDK v7. |

</details>

Full write-ups for all 12 PRs → [CONTRIBUTIONS.md](CONTRIBUTIONS.md)


<details>
<summary><b>Also:</b></summary>
<br>

- Filed [`adobe/react-spectrum` #10411](https://github.com/adobe/react-spectrum/issues/10411) with a live reproduction — the S2 docs playground was emitting Tooltip code samples that didn't typecheck; a maintainer shipped the fix the next day.
- Posted browser-tested findings on [`react-spectrum` #8027](https://github.com/adobe/react-spectrum/issues/8027) and [`mdn/content` #45005](https://github.com/mdn/content/pull/45005), including the negative results.

</details>

---

<a name="projects"></a>

## <img align="top" width="24" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;July 2026

### <img align="top" width="20" src="https://api.iconify.design/lucide/puzzle.svg?color=%238957e5" /> &nbsp;Save Image 'n Context — Manifest V3 Chrome extension

A research tool: right-click any web image to download it **and** log a local citation record of its source — page URL/title, canonical URL, Open Graph metadata, alt text, figure caption, plus the nearest heading/paragraph/link via deterministic DOM heuristics.

- **Privacy-first architecture** — a service worker paired with an on-demand content script using `activeTab` + `scripting` permissions; zero background access to browsing data.
- **Handles real-world messiness** — lazy-loaded image attributes, duplicate-capture detection, retry logic, graceful fallbacks on restricted pages.
- **Local & exportable** — up to 5,000 records live entirely in `chrome.storage.local`, reviewable on an options page and exportable as JSON/CSV (CSV hardened against spreadsheet formula injection).

![Chrome Extension](https://img.shields.io/badge/Chrome_Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white) ![Manifest V3](https://img.shields.io/badge/Manifest_V3-4285F4?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[![Get it on the Chrome Web Store](https://img.shields.io/badge/Get_it_on_the_Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/save-image-n-context/ikfnmdlkdmmjfoinfgmkccloejgmhmil) &nbsp; [![Source](https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nina-mir/save-image-n-context)

---

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;June 2026 — Snarp Profanity Index</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/chart-column.svg?color=%238957e5" /> &nbsp;Snarp Profanity Index — interactive dashboard

Visualizes how often different categories of profanity appear across 52 college-sports YouTube videos by a popular creator — to find out which collegiate rivalries are the most controversial *linguistically*.

- **The workflow** — scrape audio via the YouTube API ➜ transcribe with the Whisper neural network on Hugging Face ➜ analyze transcripts to categorize terms.
- **Interactive** — charts built with SVG & D3.js, plus full-text search across all transcripts.

![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white) ![YouTube API](https://img.shields.io/badge/YouTube_API-FF0000?style=flat-square&logo=youtube&logoColor=white) ![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white)

[![Live demo](https://img.shields.io/badge/Live_demo-2ea44f?style=for-the-badge)](https://nina-mir.github.io/snarp-analysis/) &nbsp; [![Source](https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nina-mir/snarp-analysis)

</details>

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;Spring 2026 — Kopani</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/library-big.svg?color=%238957e5" /> &nbsp;Kopani — discovery infrastructure for independent literature

An MVP platform that indexes literary and art pieces published by independent journals *without republishing copyrighted material*.

- **Data pipeline** — scraping, ingestion & metadata-modeling workflows normalize journal content into structured, searchable records: titles, journals, authors, translators, visual artists, genres, keywords & reading time (Gemini AI / Colab notebook).
- **Discovery experience** — helps readers browse real pieces, return to the original journal sources, and (future) explore a contributor graph linking writers, artists, institutions, journals & publications.

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

> [!TIP]
> Presented at the Perplexity AI *Billion Dollar Pitch* competition.

[![Live demo](https://img.shields.io/badge/Live_demo-2ea44f?style=for-the-badge)](https://kopani.netlify.app/)

</details>

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;October 2025 — SF Film Locations RAG</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/clapperboard.svg?color=%238957e5" /> &nbsp;NLP-to-GeoPandas RAG pipeline

A full-stack RAG pipeline to chat with the [Film Locations in San Francisco dataset](https://data.sfgov.org/Culture-and-Recreation/Film-Locations-in-San-Francisco/yitu-d5am/about_data). Completed during a DigitalOcean / Auth0 hackathon in San Francisco on Oct 18, 2025.

![Gemini](https://img.shields.io/badge/Gemini_Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Folium](https://img.shields.io/badge/Folium_%28Leaflet%29-199900?style=flat-square&logo=leaflet&logoColor=white)

[![Live demo](https://img.shields.io/badge/Live_demo-2ea44f?style=for-the-badge)](https://film-hackathon-app-68quvgslnrkvpxtxasnq7c.streamlit.app/) &nbsp; [![Source](https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nina-mir/DigitalOcean-hackathon-FILM-2025)

</details>

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;2025 — WindBorne constellation data pipeline</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/radio-tower.svg?color=%238957e5" /> &nbsp;Live constellation visualizations

A full-stack project ingesting data from WindBorne Systems' live constellation API, feeding two D3.js plots:

- A **world map** displaying each flight trajectory over a 24-hour interval.
- A **Sankey chart** showing the start/end region of each trajectory (via geonames.org and nominatim.openstreetmap.org APIs).

The project runs an automated pipeline that fetches and processes new data hourly on an Ubuntu cloud server, and uses Cloudflare Workers to edge-cache the data files.

![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

[![Live demo](https://img.shields.io/badge/Live_demo-2ea44f?style=for-the-badge)](https://nina-mir.github.io/windborne-job-application/)

</details>

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;Summer 2025 — Taschen-Dolmetcher.Revisited</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/gamepad-2.svg?color=%238957e5" /> &nbsp;Multilingual language-learning web game

A web game for people learning Russian / English / German. Inspired by real events on the Eastern Front from 1941–1945, it educates users about Holocaust history through historical materials and witnesses' artworks.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white)

[![Play it](https://img.shields.io/badge/Play_it-2ea44f?style=for-the-badge)](https://nina-mir.github.io/taschen-dolmetcher/)

> [!NOTE]
> Suggestions welcome — [open an issue](https://github.com/nina-mir/taschen-dolmetcher) or email **[nina@sfsu.edu](mailto:nina@sfsu.edu)**.

</details>

<details>
<summary><h2><img align="top" width="22" src="https://api.iconify.design/lucide/calendar-days.svg?color=%238957e5" /> &nbsp;Spring 2025 — The Hell of Treblinka</h2></summary>
<br>

### <img align="top" width="20" src="https://api.iconify.design/lucide/book-open-text.svg?color=%238957e5" /> &nbsp;Modern responsive typesetting

Typeset an important essay by Vasily Grossman — *"The Hell of Treblinka"* — so readers could have a modern, responsive reading experience.

[![Read it](https://img.shields.io/badge/Read_it-2ea44f?style=for-the-badge)](https://nina-mir.github.io/the-treblinka-hell/)

</details>
