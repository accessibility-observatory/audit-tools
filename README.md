# Audit Tools Benchmark

**Live pages:**

- Français: https://accessibility-observatory.github.io/audit-tools/fr/
- English: https://accessibility-observatory.github.io/audit-tools/en/
- Português (Brasil): https://accessibility-observatory.github.io/audit-tools/pt/

The address https://accessibility-observatory.github.io/audit-tools/ redirects to the English version (/en/). If the redirect does not work, the page shows a link to /en/. You can switch language on every page with the language switcher.

## What is this?

This project is an open overview of the tools that people use to audit digital accessibility (WCAG, RGAA, EN 301 549). It is available in three languages: French, English and Brazilian Portuguese. It describes what each tool does, which steps of an audit it covers, and what the tools do not cover.

Today the database has 179 entries. 147 of them are checked and published on the live pages. The other 32 are not confirmed yet, so they are not published.

## Files

| File | What it is |
|---|---|
| `index.html` | The root page. It redirects to `/en/` and has a link to `/en/`. |
| `fr/index.html`, `en/index.html`, `pt/index.html` | The live pages in French, English and Brazilian Portuguese. |
| `data/benchmark.fr.json`, `data/benchmark.en.json`, `data/benchmark.pt.json` | The data in JSON, one file per language, for reuse. |
| `benchmark-public.json` | The French data in JSON. It is the same as `data/benchmark.fr.json`. It stays at this address so that old links keep working. |
| `METHODOLOGY.md` | The method in English. |
| `LICENSE` | The CC BY 4.0 license text. |

## Method in short

- Every entry has a source link and a date of last check.
- Facts (from sources) and analysis (our reading of the facts) are kept separate.
- Tools are described, not scored or ranked.
- Prices that we could not find on a source are shown as "Non relevé" in French, "Not recorded" in English and "Não informado" in Portuguese.
- Overlays (widgets that promise to fix accessibility automatically) are out of scope.
- The data is updated regularly by an automated watch.

Read more in [METHODOLOGY.md](METHODOLOGY.md).

## Languages

The site and the data are available in French, English and Brazilian Portuguese. The three languages have the same content. Tool names, prices, dates, versions and links are the same in all three.

In the English and Portuguese JSON files, two fields from the Includdy dataset (`prix_note` and `limites`) are quoted as published in the Includdy dataset.

## We do not measure detection engines

This benchmark does **not** score or measure how well detection engines find accessibility problems.

If you want to compare detection accuracy, see the reproducible benchmark by Accessibility.build (November 2026): https://accessibility.build/research/accessibility-testing-tools-benchmark

In that test, one page had 30 WCAG defects added on purpose. IBM Equal Access found 19, axe-core found 16, Lighthouse found 15 and HTML_CodeSniffer found 12. Five defects were found by none of the four tools. The test page and the raw results are published, so anyone can repeat the test.

## Conflict of interest

The maintainer of this repository, **Ubirajara Lucena**, also builds **InspectA11y**, a commercial tool for accessibility audits, which is **under development**. InspectA11y is **not evaluated** in this benchmark. The benchmark describes tools; it does not score them or rank them. The same statement is on the three live pages, in the method section ("Méthode et sources", "Method and sources", "Método e fontes").

## Suggest a correction

If something is wrong, for example a mistake or a missing tool, please [open an issue](https://github.com/accessibility-observatory/audit-tools/issues) and add a **link to a source** that shows the correct information.

## License

The data and text in this repository are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**: https://creativecommons.org/licenses/by/4.0/. See [LICENSE](LICENSE).

Part of the data comes from the Includdy dataset on data.gouv.fr, reused under the French Open Licence 2.0 (Licence Ouverte 2.0). Includdy is named as the source on the live pages.

## How to cite

> Lucena, U. (2026). *Audit Tools Benchmark*. Accessibility Observatory. https://accessibility-observatory.github.io/audit-tools/

## Accessibility of the pages

The pages are checked with automatic tools (W3C Nu HTML checker, html-validate, axe-core, Pa11y) and with checks of structure, keyboard use and reflow at 320 px. No test with a real screen reader has been done yet. Automatic tools cover only part of the accessibility criteria.
