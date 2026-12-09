# Heterocyclic organic chemistry skill

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25005018.svg)](https://doi.org/10.5281/zenodo.25005018)

An agent skill (a folder with a `SKILL.md`) for AI assistants such as Claude. It guides work on N-, S- and O-heterocycles:

- synthesis planning, mechanisms and troubleshooting (isatin, Schiff base, hydrazone and thiosemicarbazone chemistry, named ring syntheses);
- NMR, FT-IR, MS and elemental-analysis interpretation, with assignment tables and a rule against assigning quaternary carbons by region alone;
- antioxidant (DPPH, reducing power, FRAP) and antibacterial (agar diffusion, MIC, MBC) assay interpretation, with wording that does not overstate screening results;
- manuscript, thesis and reviewer-response writing, with a reference-checking procedure.

The skill follows one integrity rule above all: it never invents data, spectra, yields, MIC values, authors or DOIs.

## Install

**Claude Code or another tool that reads `SKILL.md` folders**

Copy the inner folder `heterocyclic-organic-chemistry/` into your skills directory, for example `~/.claude/skills/` (all projects) or `.claude/skills/` inside one project. Restart the session.

**Claude.ai**

Zip the folder `heterocyclic-organic-chemistry/` (the zip must contain that folder at its top level) and upload it under Settings, Capabilities, Skills.

## Layout

```
heterocyclic-organic-chemistry/
  SKILL.md                              workflow and rules
  references/
    synthesis-and-mechanisms.md
    spectra-heterocycles.md
    bioassay-interpretation.md
    manuscript-and-citations.md
    author-works.md                     the author's own publications (see below)
```

The assistant reads `SKILL.md` first and opens a reference file only when the task needs it.

## Transparency about citations

The author's published work on isatin and thiosemicarbazone chemistry is listed in `references/author-works.md`. The skill tells the assistant that this is a conflict of interest and to cite those papers only when they directly bear on the question, as one source among others, with a plain statement that they are by the skill's author, and never as padding. If you do not want that behaviour, delete `references/author-works.md` and section 7 of `SKILL.md`; the rest of the skill works without them.

## Limits

This is guidance for an assistant, not a substitute for the primary literature, a spectrometer or a risk assessment. Chemical shifts and ranges are typical values for orientation, and conditions are starting points to optimize. Check anything that matters against a primary source.

## How to cite

If the skill helps your work, please cite it. GitHub shows a "Cite this repository" button from `CITATION.cff`. The DOI below always resolves to the latest release.

> Misbah, A. (2026). *Heterocyclic organic chemistry: an agent skill for synthesis, spectra, bioassay interpretation and manuscript writing* (Version 0.1.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25005018

## Contributing

Corrections to chemistry are welcome as issues or pull requests, with a primary-literature source for any new value or procedure.

## License

MIT, see `LICENSE`.
