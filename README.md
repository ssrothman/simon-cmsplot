# simon-cmsplot

CMS-style histogram plotting on top of [mplhep](https://github.com/scikit-hep/mplhep) and
[hist](https://github.com/scikit-hep/hist), with uncertainties propagated through every operation. Import name:
`cmsplot`.

```
pip install "simon-cmsplot @ git+https://github.com/ssrothman/simon-cmsplot@v0.1.0"
# development, e.g. as a git submodule of an analysis repository:
pip install --no-deps -e path/to/simon-cmsplot
```

## Contents
| Call | Does |
|---|---|
| `style()` | `hep.style.use('CMS')` |
| `label(ax, data=False, lumi=None, com=13.6, text='Work in progress')` | CMS label; "Simulation" unless `data`; moves inside the frame when it would collide with the lumi text |
| `figure(ratio=True)` | `(fig, ax, rax)`, 3:1 main/ratio pads sharing x |
| `legend(ax, top=None)` | after `label`: upper-right legend below the CMS label if they collide, with y headroom so neither covers data |
| `figureLabel(fig, topRowAxes, ...)`, `figureLegend(fig, ax, ncol, y)` | one label above and one legend below a grid of panels |
| `transform(h, area=False, width='none'\|'linear'\|'log', total=None)` | unit-area and/or per-bin-width histogram; the area normalisation keeps the bin–total correlation |
| `ratio(num, den, mode)` | `(values, errors)`; `uncorrelated` (independent), `split` (numerator errors only, draw the denominator as a band), `subset` (numerator ⊂ denominator: efficiencies) |
| `band`, `ratioPoints`, `ratioLimits` | uncertainty band, ratio points, ratio-pad y range |
| `Registry(path)` | the project's process registry (below) |
| `stack(ax, procs, area, width)`, `signalOverBackground(rax, procs)` | filled stack with a total stat. band; S/B ratio pad |
| `save(fig, base)` | `base.pdf` and `base.png` |

Histograms must have Weight storage (`storage='weight'`): `transform` and `ratio` refuse to guess variances.

## Process registry
Each project keeps its own YAML file and passes it as `Registry(path)`, or names it in `$CMSPLOT_REGISTRY`; without
either, `Registry()` raises. Format (full example: `tests/fixtures/processes.yaml`):
```yaml
processes:            # name: label (legend), color, signal (bool), samples (sample-name prefixes), optional tag
  DY: {label: 'Drell–Yan', color: '#3f90da', samples: [DYto2L]}
  ZZ: {label: 'ZZ', signal: true, color: '#832db6', samples: [ZZto2L2Q]}
groupings:            # order: stack bottom -> top; other: folded into a gray 'Other'; colors: per-grouping overrides
  default: {order: [ZZ, DY]}
```
Loading checks each grouping: known processes, none listed twice, no signal in `other`, at most 10 colours (the
Petroff 10 set) and unique ones. `Registry.group({sample or (sample, tag): hist}, grouping)` returns the processes
bottom first; a sample must match exactly one process of the grouping.

## Tests
`python3 -m unittest discover -s tests` (uncertainty formulas checked against Poisson toys).
