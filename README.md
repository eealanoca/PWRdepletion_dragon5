# PWR Fuel Depletion with DRAGON5

A reproducible lattice-physics study of a reflective 17 × 17 pressurized water reactor fuel assembly. The calculations use DRAGON5 5.1.0 and the 99-group ENDF/B-VIII.1 APOLIB DRAGLIB. The study covers 22 nominal burnup states from fresh fuel to 30 GWd/tHM, independent perturbations at 15 GWd/tHM, and inventory-based estimates of U-235 and Pu-239 fissions.

**Author:** Elmer E. Alanoca C. · Universidad Mayor de San Andrés, La Paz, Bolivia · [eealanoca1@umsa.edu](mailto:eealanoca1@umsa.edu)

## Preprint and results

The [preprint PDF](preprint.pdf) contains the transport and depletion equations, the numerical calculations, the complete CLE-2000 decks, and paired 3D bar plots and 2D heat maps for the transverse pin fields.

| Quantity | DRAGON5 result |
| --- | ---: |
| Fresh infinite multiplication factor | 1.3282760 |
| Infinite multiplication factor at 15 GWd/tHM | 1.0914200 |
| Infinite multiplication factor at 30 GWd/tHM | 0.9626331 |
| Moderator temperature coefficient at 15 GWd/tHM | −40.0078 pcm/K |
| Fuel temperature coefficient at 15 GWd/tHM | −2.1580 pcm/K |
| Absorber insertion worth at 15 GWd/tHM | −11,234.426 pcm |
| Estimated cumulative U-235 fissions per 100 initial U-235 and U-238 atoms | 1.88084 |
| Estimated cumulative Pu-239 fissions per 100 initial U-235 and U-238 atoms | 1.10309 |

## Repository contents

| Path | Contents |
| --- | --- |
| [`preprint.tex`](preprint.tex) | Main LaTeX source |
| [`discussion.tex`](discussion.tex), [`appendices.tex`](appendices.tex) | Physical interpretation and calculation details |
| [`figures.tex`](figures.tex), [`pin_fields.tex`](pin_fields.tex), [`results.tex`](results.tex) | Vector figures, pin data, and tabulated results |
| [`inputs/`](inputs/) | Six CLE-2000 input decks |
| [`outputs/`](outputs/) | Native DRAGON5 run listings and the compressed irradiation restart history |

## Build the preprint

From the repository root, use `latexmk` with a TeX distribution that provides `elsarticle`, TikZ/PGFPlots, and `listings`.

~~~sh
mkdir -p build
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build preprint.tex
~~~

The resulting document is `build/preprint.pdf`.

## Run the nominal irradiation case

Set `DRAGON_BIN` and `DRAGLIB_GZ` to the absolute paths of the DRAGON5 executable and the installed `draglibendfb8r1Apolib99_v5p1.gz` library. The [DRAGON5 project page](https://merlin.polymtl.ca/version5.htm) describes installation. The library is available from the [DRAGON data repository](https://git.oecd-nea.org/dragon/libraries).

~~~sh
project="$(pwd)"
work="$(mktemp -d)"
gzip -dc "$DRAGLIB_GZ" > "$work/DRGLIB"
(
  cd "$work"
  OMP_NUM_THREADS=12 "$DRAGON_BIN" < "$project/inputs/irradiation.x2m" \
    > irradiation.result 2>&1
)
printf 'Run listing and restart history are in %s\n' "$work"
~~~

The irradiation run produces `history.xsm`. To rerun a branch at 15 GWd/tHM, place `DRGLIB` and `history.xsm` in its working directory and use the desired deck in [`inputs/`](inputs/). You can also recover `history.xsm` from the published [`outputs/history.xsm.gz`](outputs/history.xsm.gz).
