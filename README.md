# deck-lint

Local slide-layout checks. Works on any PDF deck, including Typst, PowerPoint, Marp and Beamer exports. It reports geometry and typography problems as text before a visual pass. It never edits a source deck.

![Contact sheet of a five-slide demo deck: slide 3 is outlined in red for text running off the page and a bullet wrapping to three lines, slides 5 and 6 are outlined together because one slide spilled onto a second page; below, the three matching deck-lint check findings](docs/img/readme-visual.png)

*`deck-lint check` on [a synthetic demo deck](docs/demo.typ) finds the broken slides as text (output abridged: bounding boxes and excerpts dropped); `deck-lint sheet` renders the contact sheet (red outlines added for this image).*

Why: coding agents now build slide decks (Typst, Marp, python-pptx), but they cannot see the rendered result. Text runs off the page, bullets wrap far past their line budget, labels collide, a slide spills onto a second page, and the agent reports success. deck-lint turns those layout problems into text findings an agent can read and fix, so the visual pass is only needed for what is flagged.

Example (excerpt) on the synthetic fixture `tests/fixtures/layout.typ`:

```text
$ deck-lint check --typ layout.typ
warning wrap.long p1 [50,126.18,546.37,340.16] 6 lines (limit 2) | • This bullet has a deliberately forced first line
warning wrap.runt p1 [50,77.87,93.47,107.51] Single-word final line | OFF
error text.off-page p2 [890,216.72,1224.41,242.72] Text crosses page bounds | Text crosses the page boundary
warning text.overlap p2 [180,66.72,266.48,92.72] Text runs intersect; inspect for a collision | Timeline label two / Timeline label one
error typst.spillover p3 [-] Slide occupies 2 pages; expected at most 1 | An overflowing final slide
```

## Install

The easiest way is to let your coding agent do it. Paste this:

```text
Read https://github.com/jas-ho/deck-lint and walk me through the setup. Check what I already have, ask how I build my slides and whether you should check them yourself from now on, and set it up for that. Show me any change to my settings or agent instructions before you make it, and finish with a small test on one of my decks, or on docs/demo.typ from the repo if I have Typst.
```

Or do it by hand.

Requirements: Python 3.11+ and [uv](https://docs.astral.sh/uv/). Typst 0.15.1+ on `PATH` only for `--typ` mode.

```sh
uv tool install git+https://github.com/jas-ho/deck-lint
# or from a local clone, with edits taking effect immediately:
git clone https://github.com/jas-ho/deck-lint && uv tool install --editable ./deck-lint
deck-lint --help
```

Agent skill (optional): `skills/deck-lint/SKILL.md` tells a coding agent when and how to run the CLI. Copy or symlink the `skills/deck-lint` folder into your agent's skills directory (for Claude Code: `~/.claude/skills/deck-lint`), and add a line to your agent instructions to lint after building slides.

## Usage

```sh
deck-lint check deck.pdf
deck-lint check deck.pdf --json
deck-lint check --typ deck.typ --input notes=false
deck-lint check deck.pdf --set min_font=16 --set max_pages=30
deck-lint check deck.pdf --config deck-lint.toml --disable wrap.long
deck-lint sheet deck.pdf --output sheet.png --replace
deck-lint snippet
```

Each finding is one line: severity, rule, page, position on the page and a short excerpt. No output means nothing was found. Exit code 0 means no findings, 1 findings, 2 a bad input or a tool failure; with `--fail-on error`, warnings no longer count as a failure. Findings are hints, so look at the flagged slides before changing them.

With `--typ`, deck-lint compiles the Typst source itself. `deck-lint snippet` prints a marker line: put it in your slide function, after the page break. Without it, deck-lint warns and cannot catch slides that spill onto a second page.

[docs/reference.md](docs/reference.md) has the full details: all rules and settings, JSON output, the Typst marker, limits and development.

## License

MIT, see [LICENSE](LICENSE).
