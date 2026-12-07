```text
_18 nm/
|-- Cuvette PL spectra/
|-- H3 PL 355 nm/
|   |-- H/
|   |-- NH/
|   `-- O/
|-- NV PL 532 nm/
|   |-- H/
|   |-- NH/
|   `-- O/
|-- sp3 Raman 355 nm/
|   |-- H/
|   |-- NH/
|   `-- O/
`-- T1/

_50 nm/
|-- Cuvette PL spectra/
|-- H3 PL 355 nm/
|   |-- H/
|   |-- NH/
|   `-- Ox/
|-- NV PL 532 nm/
|   |-- H/
|   |-- NH/
|   `-- O/
|-- sp3 Raman 355 nm/
|   |-- H/
|   |-- NH/
|   `-- O/
`-- T1/
```

## Data notes

### T1 run #08 was saved under the wrong ND size
- Run **#08** (H termination, Lens, 2 mW, measured 18 Nov 2026 at 17:55) was saved by the measurement software as `50-I-Ar-O-OH Lens 2 mW #08`. It is actually an **18 nm** sample. The `Sample name` line inside its SETTINGS file still says `50-I-Ar-O-OH`.
- In `_18 nm/T1/` its five files (SETTINGS, T1graph .txt/.jpg, T1hist .txt/.jpg) were renamed to `261118_1755_<type>_18-I-Ar-O-OH Lens 2 mW #08` (7 Dec 2026).
- An identical copy under the old name is still in `_50 nm/T1/`. It is not a 50 nm measurement, and `spectra_plots.ipynb` skips it.
- The 18 nm H Lens runs #07 (17:12 and 17:29) were deleted, so **18 nm H Lens = #08 only**.
- **50 nm H Lens = #03 and #04** (16 Nov 2026, 8.6 mW).

### Changes in `spectra_plots.ipynb`, section 5 (T1 relaxometry)
- `T1_SKIP = {"18 nm": [], "50 nm": ["#08"]}`: #08 is fitted and plotted as 18 nm H Lens in 5a (fits), 5b (T₁ columns) and 5c (contrast columns). The misplaced copy in `_50 nm/T1/` is skipped.
- 50 nm H Lens runs #03 and #04 are plotted again; before, they had been skipped because #08 was taken as the 50 nm run.
- The markdown of sections 5 and 5b now describes these assignments.
