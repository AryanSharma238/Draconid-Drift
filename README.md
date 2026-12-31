# Draconid Drift

Draconid Drift shows how a patch of sky has changed since 2000. Pick a star or draw a box on the sky map, and it plays NASA SPHEREx images of that spot next to an older image from 2MASS or WISE, so you can see what moved.

We built it for the "Planet X and SPHEREx" challenge at NASA Space Apps 2026.

![Barnard's Star in 2MASS and SPHEREx](docs/screenshot.png)

*Barnard's Star in 2000 (left) and in 2026 (right).*

## Features

- Sky map with search, zoom and box selection
- Playback of the SPHEREx frames in six wavelength bands from 0.75 to 5.0 µm
- Spectrum and brightness over time for the selected star
- Distance, temperature, motion and nearby objects from public catalogues
- 3D map of the stars and galaxies in the frame

## Setup

Python 3.10 or newer.

```
pip install -r requirements.txt
python stage_server.py
```

Then open http://localhost:8501.

Five targets are saved in the repo and load quickly: Barnard's Star, Epsilon Indi B, WISE 0855, RW Aurigae and R Draconis. Anywhere else is downloaded from the public SPHEREx archive, so it needs internet and takes longer.

To link straight to a position, add the coordinates to the address: `http://localhost:8501/?ra=269.45&dec=4.77`

## Tests

```
python -m pytest -q
```

## Files

| Folder | Purpose |
|---|---|
| `stage_server.py` | Web server for the app |
| `frontend/` | Svelte interface |
| `drift/` | Image cleaning, motion search, spectra and catalogue lookups |
| `backend/` | Separate API for streaming SPHEREx cutouts |
| `data/` | Saved results for the five targets |
| `scripts/` | Tools for building the data files |
| `tests/` | Unit tests |

## How motion is found

The frames are lined up on the same grid, then added together along many possible speeds and directions. A real moving object gets brighter when the frames are shifted along its path. The search is repeated on frames with shuffled dates to see how often noise alone looks this good.

## Limitations

- Stars with a known motion in the catalogues are labelled as moving from that motion, not from the SPHEREx search alone.
- The pass marks for the motion checks are rules of thumb.
- Very bright stars like Barnard's Star saturate the detector, so their brightness is less reliable.
- SPHEREx pixels are about 6 arcseconds wide, so slow motion is hard to see.

## Data

SPHEREx, 2MASS and WISE images from [IRSA](https://irsa.ipac.caltech.edu), and star data from Gaia and SIMBAD.

## Authors

Aryan Sharma and Sankalp Lanka

## License

[MIT](LICENSE)
