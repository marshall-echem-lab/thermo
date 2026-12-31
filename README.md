# Thermo

Energy balances teaching materials (ENCH291), University of Canterbury. One set of source files builds an online book and a set of Reveal.js slide decks.

- **Slides:** https://marshall-echem-lab.github.io/thermo/energybalance-slides/
- **Book:** https://marshall-echem-lab.github.io/thermo/energybalance-book/

## Layout

| Path | Contents |
|---|---|
| `energybalance-book/` | Book chapters, `NN-topic.qmd` |
| `energybalance-slides/` | Slide decks, `NN-topic.qmd` |
| `examples/` | Worked examples, `exampleN-M.qmd` |
| `problems/` | Problems, `problemN-M-topic.qmd`. Exam problems are `problem-EN-topic.qmd` |
| `figures/` | SVG figures, and `steam-tables.pdf` (steam tables and Mollier diagram, linked from Lecture 9) |
| `scripts/` | Generators for the key terms and solutions chapters |
| `energy-balance-problem-solving-guide.md` | Working draft of the general problem-solving method |

Examples, problems and figures are shared. Edit them only in the root folders: the build copies them into the book and slides. Refer to them without `../`, for example `figures/heat_exchanger.svg`.

Two chapters are generated on each build, so do not edit them: `key-terms.qmd` and `problems-solutions.qmd`.

## Adding content

| To add | Do this |
|---|---|
| Slide deck | Create it in `energybalance-slides/`, then add it to `_quarto.yml` and `index.qmd` in that folder |
| Book chapter | Create it in `energybalance-book/`, then add it to `chapters:` in that folder's `_quarto.yml` |
| Example | Create it in `examples/`, then include it in a deck or chapter |
| Problem | Create it in `problems/`. It joins the solutions chapter automatically. Include it in a deck or chapter if wanted |
| Exam problem | As for a problem, and also include it in `energybalance-book/03-exam-practice.qmd` |

To include a shared file, leave a blank line either side:

```markdown
{{< include examples/example4-1.qmd >}}
```

Filenames are case-sensitive once deployed.

## Authoring patterns

### Slides

```markdown
---
title: "Summary 4: Sensible Heat and Temperature Changes"
format: revealjs
---

## Slide title
Lead sentence.

. . .

::: {.incremental}
- Appears on the first click
- Appears on the next click
:::
```

Each `##` starts a new slide and `. . .` adds a pause. Wrap a block in `::: {.fragment}` to reveal it as one piece.

### Figures

```markdown
::: {style="text-align:center;"}
![A heat exchanger](figures/heat_exchanger.svg){width=70% #fig-heat_exchanger}
:::
```

Refer to the figure as `@fig-heat_exchanger`. Export from draw.io as SVG with Appearance set to Light and a transparent background. Slides invert figures automatically in dark mode.

### Key terms

```markdown
::: {.callout-note icon=false}
## Key Terms
**Enthalpy** ($H$) — a thermodynamic state function defined as $H = U + PV$.

**System** — the region of space or matter under consideration.
:::
```

The glossary script needs the `## Key Term` or `## Key Terms` heading, the em-dash, and each definition on one line. The symbol is optional. It reads only the `.qmd` files directly inside `energybalance-book/`, so terms defined only in slides, examples or problems are not collected.

### Examples

The solution is hidden on slides and collapsible in the book.

```markdown
## Example 4.1: Heating milk for pasteurisation {.unnumbered .scrollable}

Question.

::: {.content-visible unless-format="revealjs"}

::: {.callout-note icon=false collapse="true" title="Solution"}

Working.

:::

:::
```

For book-only content use `unless-format="revealjs"`. `when-format="html"` matches the slides as well.

### Problems

The solution appears only on pages with `show-solutions: true` in the front matter.

```markdown
## Problem E9: Discharging a Battery Pack {.unnumbered}

Question.

{{< pagebreak >}}

::: {.content-visible when-meta="show-solutions"}

::: {.callout-note icon=false collapse="true" title="Solution"}

Working.

:::

:::
```

### Maths and units

- Use LaTeX for superscripts, subscripts and degrees: `kg s$^{-1}$`, `25 $^\circ$C`. Unicode versions break PDF output.
- Write `\text{wt}\%`, not `\%` inside `\text{}`.
- `\hb{}` gives bold maths in table headers. It is defined for the book only, so avoid it in files included in slides.
- $\dot{Q}$ and $\dot{W}$ are positive into the system.

### Python

Code cells run during the build. Use `#| echo: false` to hide the code and `#| output: false` to hide the result. Add any new package to `py_requirements.txt`.

## Deployment

Commit and push to `main`. `publish.yml` then:

1. Installs Quarto and the Python packages
2. Copies `figures/`, `examples/` and `problems/` into the book and slides folders
3. Generates the key terms and solutions chapters
4. Renders the book and slides, and deploys them to GitHub Pages

The generated chapters have their own step because Quarto checks that every chapter exists before it runs `pre-render` scripts.

Check the live site afterwards. A green tick shows that the build ran, not that every link and figure works.
