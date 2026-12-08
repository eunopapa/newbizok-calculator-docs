# Newbizok Tools — Calculator Docs

Source of the documentation published at
**https://newbizok-calculator-docs.readthedocs.io/** — formulas, worked
examples and the published figures behind the free in-browser calculators at
[tools.newbizok.com](https://tools.newbizok.com/en/).

Built with Sphinx on Read the Docs (`.readthedocs.yaml` at the repository
root; sources in the same directory).

## Contents

- `index.rst` — overview and toctree
- `calculators.rst` — index of the calculators
- `hysa-vs-cd.rst` — savings account vs CD, worked example
- `retirement-401k-roth.rst` — 2027 limits, match, Roth phase-out, projection

## Local build

```
pip install sphinx
sphinx-build -b html . _build/html
```

The calculator library itself is at
[github.com/eunopapa/newbizok-calculators](https://github.com/eunopapa/newbizok-calculators) (MIT).
