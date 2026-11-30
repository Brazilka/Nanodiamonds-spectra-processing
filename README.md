# Hydrogenation of nanodiamonds

This repository contains `spectra_plots.ipynb`, which plots and analyzes the 18 nm and 50 nm nanodiamond measurements: cuvette PL, H3 PL, sp3 Raman, T1 relaxometry, and NV PL. The rendered figures are embedded in the notebook.

## Repository contents

Only the README and notebook are committed here; raw measurement data and the other local project files remain in the source workspace.

```text
Hydrogenation-of-nanodiamonds/
|-- README.md
`-- spectra_plots.ipynb
```

## Source workspace structure

The following is the complete folder and file tree of the local workspace used by the notebook. Preserve these relative paths when restoring the data beside `spectra_plots.ipynb` to rerun the analysis.

```text
261116 hydrogenation H vs FG/
|-- _18 nm/
|   |-- _charge measurements/
|   |   `-- hydrogenation 18nm thin layer.xls
|   |-- Cuvette PL spectra/
|   |   |-- 01 Lens 2 mW 18-I-Ar-O-NH 200acc 0.2s.png
|   |   |-- 01 Lens 2 mW 18-I-Ar-O-NH 200acc 0.2s.txt
|   |   |-- 02 Lens 2 mW 18-I-Ar-O 200acc 0.2s.png
|   |   |-- 02 Lens 2 mW 18-I-Ar-O 200acc 0.2s.txt
|   |   |-- 03 Lens 2 mW 18-I-Ar-OH 200 acc 0.2s.png
|   |   |-- 03 Lens 2 mW 18-I-Ar-OH 200acc 0.2s.txt
|   |   |-- 04 1x 8 mW 18-I-Ar-O 200acc 0.2s.png
|   |   |-- 04 1x 8 mW 18-I-Ar-O 200acc 0.2s.txt
|   |   |-- 05 1x 8 mW 18-I-Ar-O-HN 200 acc 0.2s.png
|   |   |-- 05 1x 8 mW 18-I-Ar-O-HN 200acc 0.2s.txt
|   |   `-- 06 1x 8 mW 18-I-Ar-O-H 200 acc 0.2s.png
|   |-- H3 PL 355 nm/
|   |   |-- H/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   `-- 6.txt
|   |   |-- NH/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   `-- 7.txt
|   |   `-- O/
|   |       |-- 1.png
|   |       |-- 1.txt
|   |       |-- 2.png
|   |       |-- 2.txt
|   |       |-- 3.png
|   |       |-- 3.txt
|   |       |-- 4.png
|   |       |-- 4.txt
|   |       |-- 5.png
|   |       |-- 5.txt
|   |       |-- 6.png
|   |       `-- 6.txt
|   |-- NV PL 532 nm/
|   |   |-- H/
|   |   |   |-- 01.png
|   |   |   |-- 01.txt
|   |   |   |-- 02.png
|   |   |   |-- 02.txt
|   |   |   |-- 03.png
|   |   |   |-- 03.txt
|   |   |   |-- 04.png
|   |   |   |-- 04.txt
|   |   |   |-- 05.png
|   |   |   |-- 05.txt
|   |   |   |-- 06.png
|   |   |   |-- 06.txt
|   |   |   |-- 07.png
|   |   |   |-- 07.txt
|   |   |   |-- 08.png
|   |   |   `-- 08.txt
|   |   |-- NH/
|   |   |   |-- 01.png
|   |   |   |-- 01.txt
|   |   |   |-- 02.png
|   |   |   |-- 02.txt
|   |   |   |-- 03.png
|   |   |   |-- 03.txt
|   |   |   |-- 04.png
|   |   |   |-- 04.txt
|   |   |   |-- 05.png
|   |   |   |-- 05.txt
|   |   |   |-- 06.png
|   |   |   |-- 06.txt
|   |   |   |-- 07.png
|   |   |   |-- 07.txt
|   |   |   |-- 08.png
|   |   |   `-- 08.txt
|   |   `-- O/
|   |       |-- 01.png
|   |       |-- 01.txt
|   |       |-- 02.png
|   |       |-- 02.txt
|   |       |-- 03.png
|   |       |-- 03.txt
|   |       |-- 04.png
|   |       |-- 04.txt
|   |       |-- 05.png
|   |       |-- 05.txt
|   |       |-- 06.png
|   |       |-- 06.txt
|   |       |-- 07.png
|   |       |-- 07.txt
|   |       |-- 08.png
|   |       `-- 08.txt
|   |-- sp3 Raman 355 nm/
|   |   |-- H/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 11.png
|   |   |   |-- 11.txt
|   |   |   |-- 12.png
|   |   |   |-- 12.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   |-- 9.txt
|   |   |   `-- map.png
|   |   |-- NH/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 11.png
|   |   |   |-- 11.txt
|   |   |   |-- 12.png
|   |   |   |-- 12.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   |-- 9.txt
|   |   |   `-- map.png
|   |   `-- O/
|   |       |-- 1.png
|   |       |-- 1.txt
|   |       |-- 10.png
|   |       |-- 10.txt
|   |       |-- 11.png
|   |       |-- 11.txt
|   |       |-- 12.png
|   |       |-- 12.txt
|   |       |-- 13.png
|   |       |-- 13.txt
|   |       |-- 14.png
|   |       |-- 14.txt
|   |       |-- 15.png
|   |       |-- 15.txt
|   |       |-- 16.png
|   |       |-- 16.txt
|   |       |-- 17.png
|   |       |-- 17.txt
|   |       |-- 2.png
|   |       |-- 2.txt
|   |       |-- 3.png
|   |       |-- 3.txt
|   |       |-- 4.png
|   |       |-- 4.txt
|   |       |-- 5.png
|   |       |-- 5.txt
|   |       |-- 6.png
|   |       |-- 6.txt
|   |       |-- 7.png
|   |       |-- 7.txt
|   |       |-- 8.png
|   |       |-- 8.txt
|   |       |-- 9.png
|   |       |-- 9.txt
|   |       `-- map.png
|   |-- T1/
|   |   |-- 261118_1451_SETTINGS_18-I-Ar-O Lens 2mW #03.txt
|   |   |-- 261118_1451_T1graph_18-I-Ar-O Lens #03.txt
|   |   |-- 261118_1451_T1graph_18-I-Ar-O Lens 2mW #03.jpg
|   |   |-- 261118_1451_T1hist_18-I-Ar-O Lens 2mW #03.jpg
|   |   |-- 261118_1451_T1hist_18-I-Ar-O Lens 2mW #03.txt
|   |   |-- 261118_1703_SETTINGS_18-I-Ar-O-NH Lens 2 mW #06.txt
|   |   |-- 261118_1703_T1graph_18-I-Ar-O-NH Lens 2 mW #06.jpg
|   |   |-- 261118_1703_T1graph_18-I-Ar-O-NH Lens 2 mW #06.txt
|   |   |-- 261118_1703_T1hist_18-I-Ar-O-NH Lens 2 mW #06.jpg
|   |   |-- 261118_1703_T1hist_18-I-Ar-O-NH Lens 2 mW #06.txt
|   |   |-- 261118_1755_SETTINGS_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |   |-- 261118_1755_T1graph_50-I-Ar-O-OH Lens 2 mW #08.jpg
|   |   |-- 261118_1755_T1graph_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |   |-- 261118_1755_T1hist_50-I-Ar-O-OH Lens 2 mW #08.jpg
|   |   |-- 261118_1755_T1hist_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |   |-- 261118_1817_SETTINGS_18-I-Ar-O 1x 8 mW #09.txt
|   |   |-- 261118_1817_T1graph_18-I-Ar-O 1x 8 mW #09.jpg
|   |   |-- 261118_1817_T1graph_18-I-Ar-O 1x 8 mW #09.txt
|   |   |-- 261118_1817_T1hist_18-I-Ar-O 1x 8 mW #09.jpg
|   |   |-- 261118_1817_T1hist_18-I-Ar-O 1x 8 mW #09.txt
|   |   |-- 261118_1835_SETTINGS_18-I-Ar-O-NH 1x 8 mW #10.txt
|   |   |-- 261118_1835_T1graph_18-I-Ar-O-NH 1x 8 mW #10.jpg
|   |   |-- 261118_1835_T1graph_18-I-Ar-O-NH 1x 8 mW #10.txt
|   |   |-- 261118_1835_T1hist_18-I-Ar-O-NH 1x 8 mW #10.jpg
|   |   |-- 261118_1835_T1hist_18-I-Ar-O-NH 1x 8 mW #10.txt
|   |   |-- 261118_1903_SETTINGS_18-I-Ar-O-H 1x 8 mW #11.txt
|   |   |-- 261118_1903_T1graph_18-I-Ar-O-H 1x 8 mW #11.jpg
|   |   |-- 261118_1903_T1graph_18-I-Ar-O-H 1x 8 mW #11.txt
|   |   |-- 261118_1903_T1hist_18-I-Ar-O-H 1x 8 mW #11.jpg
|   |   `-- 261118_1903_T1hist_18-I-Ar-O-H 1x 8 mW #11.txt
|   |-- H.png
|   |-- hydrogenation H vs FG 50 nm.wip
|   |-- NH.png
|   `-- O.png
|-- _50 nm/
|   |-- Cuvette PL spectra/
|   |   |-- 01 1X 8.6mW 50-I-Ar-O 200acc 0.2s.png
|   |   |-- 01 1X 8.6mW 50-I-Ar-O 200acc 0.2s.txt
|   |   |-- 02 lens 8.6mW 50-I-Ar-O 200acc 0.2s 2.png
|   |   |-- 02 lens 8.6mW 50-I-Ar-O 200acc 0.2s 2.txt
|   |   |-- 03 lens 8.6mW 50-I-Ar-O-H 200acc 0.2s.png
|   |   |-- 03 lens 8.6mW 50-I-Ar-O-H 200acc 0.2s.txt
|   |   |-- 04 1X 8.6mW 50-I-Ar-O-H 200 acc 0.5s.txt
|   |   |-- 04 1x 8.6mW 50-I-Ar-O-H 200acc 0.5s.png
|   |   |-- 05 1X 8.6mW 50-I-Ar-N-H 200 acc 0.2s.txt
|   |   |-- 05 1x 8.6mW 50-I-Ar-N-H 200acc 0.2s.png
|   |   |-- 06 Lens 2 mW 50-I-Ar-N-H 200acc 0.2s.png
|   |   `-- 06 Lens 2mW 50-I-Ar-N-H 200 acc 0.2s.txt
|   |-- H3 PL 355 nm/
|   |   |-- H/
|   |   |   |-- 01.png
|   |   |   |-- 01.txt
|   |   |   |-- 02.png
|   |   |   |-- 02.txt
|   |   |   |-- 03.png
|   |   |   |-- 03.txt
|   |   |   |-- 04.png
|   |   |   `-- 04.txt
|   |   |-- NH/
|   |   |   |-- 01.png
|   |   |   |-- 01.txt
|   |   |   |-- 02.png
|   |   |   |-- 02.txt
|   |   |   |-- 03.png
|   |   |   |-- 03.txt
|   |   |   |-- 04.png
|   |   |   `-- 04.txt
|   |   `-- Ox/
|   |       |-- 01.png
|   |       |-- 01.txt
|   |       |-- 02.png
|   |       |-- 02.txt
|   |       |-- 03.png
|   |       |-- 03.txt
|   |       |-- 04.png
|   |       `-- 04.txt
|   |-- NV PL 532 nm/
|   |   |-- H/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   |-- 9.txt
|   |   |   `-- h.png
|   |   |-- NH/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   |-- 9.txt
|   |   |   `-- nh.png
|   |   `-- O/
|   |       |-- 1.png
|   |       |-- 1.txt
|   |       |-- 10.png
|   |       |-- 10.txt
|   |       |-- 2.png
|   |       |-- 2.txt
|   |       |-- 3.png
|   |       |-- 3.txt
|   |       |-- 4.png
|   |       |-- 4.txt
|   |       |-- 5.png
|   |       |-- 5.txt
|   |       |-- 6.png
|   |       |-- 6.txt
|   |       |-- 7.png
|   |       |-- 7.txt
|   |       |-- 8.png
|   |       |-- 8.txt
|   |       |-- 9.png
|   |       |-- 9.txt
|   |       `-- o.png
|   |-- sp3 Raman 355 nm/
|   |   |-- H/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 11.png
|   |   |   |-- 11.txt
|   |   |   |-- 12.png
|   |   |   |-- 12.txt
|   |   |   |-- 13.png
|   |   |   |-- 13.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   |-- 9.txt
|   |   |   `-- H.png
|   |   |-- NH/
|   |   |   |-- 1.png
|   |   |   |-- 1.txt
|   |   |   |-- 10.png
|   |   |   |-- 10.txt
|   |   |   |-- 2.png
|   |   |   |-- 2.txt
|   |   |   |-- 3.png
|   |   |   |-- 3.txt
|   |   |   |-- 4.png
|   |   |   |-- 4.txt
|   |   |   |-- 5.png
|   |   |   |-- 5.txt
|   |   |   |-- 6.png
|   |   |   |-- 6.txt
|   |   |   |-- 7.png
|   |   |   |-- 7.txt
|   |   |   |-- 8.png
|   |   |   |-- 8.txt
|   |   |   |-- 9.png
|   |   |   `-- 9.txt
|   |   `-- O/
|   |       |-- 1.png
|   |       |-- 1.txt
|   |       |-- 10.png
|   |       |-- 10.txt
|   |       |-- 2.png
|   |       |-- 2.txt
|   |       |-- 3.png
|   |       |-- 3.txt
|   |       |-- 4.png
|   |       |-- 4.txt
|   |       |-- 5.png
|   |       |-- 5.txt
|   |       |-- 6.png
|   |       |-- 6.txt
|   |       |-- 7.png
|   |       |-- 7.txt
|   |       |-- 8.png
|   |       |-- 8.txt
|   |       |-- 9.png
|   |       `-- 9.txt
|   |-- T1/
|   |   |-- 261116_1241_SETTINGS_50-I-Ar-O 1X #01.txt
|   |   |-- 261116_1241_T1graph_50-I-Ar-O 1X #01.jpg
|   |   |-- 261116_1241_T1graph_50-I-Ar-O 1X #01.txt
|   |   |-- 261116_1241_T1hist_50-I-Ar-O 1X #01.jpg
|   |   |-- 261116_1241_T1hist_50-I-Ar-O 1X #01.txt
|   |   |-- 261116_1322_SETTINGS_50-I-Ar-O lens #02.txt
|   |   |-- 261116_1322_T1graph_50-I-Ar-O lens #02.jpg
|   |   |-- 261116_1322_T1graph_50-I-Ar-O lens #02.txt
|   |   |-- 261116_1322_T1hist_50-I-Ar-O lens #02.jpg
|   |   |-- 261116_1322_T1hist_50-I-Ar-O lens #02.txt
|   |   |-- 261116_1742_SETTINGS_50-I-Ar-O-H lens #03.txt
|   |   |-- 261116_1742_T1graph_50-I-Ar-O-H lens #03.jpg
|   |   |-- 261116_1742_T1graph_50-I-Ar-O-H lens #03.txt
|   |   |-- 261116_1742_T1hist_50-I-Ar-O-H lens #03.jpg
|   |   |-- 261116_1742_T1hist_50-I-Ar-O-H lens #03.txt
|   |   |-- 261116_1758_SETTINGS_50-I-Ar-O-H lens #04.txt
|   |   |-- 261116_1758_T1graph_50-I-Ar-O-H lens #04.jpg
|   |   |-- 261116_1758_T1graph_50-I-Ar-O-H lens #04.txt
|   |   |-- 261116_1758_T1hist_50-I-Ar-O-H lens #04.jpg
|   |   |-- 261116_1758_T1hist_50-I-Ar-O-H lens #04.txt
|   |   |-- 261116_1945_SETTINGS_50-I-Ar-O-H 1x #05.txt
|   |   |-- 261116_1945_T1graph_50-I-Ar-O-H 1x #05.jpg
|   |   |-- 261116_1945_T1graph_50-I-Ar-O-H 1x #05.txt
|   |   |-- 261116_1945_T1hist_50-I-Ar-O-H 1x #05.jpg
|   |   |-- 261116_1945_T1hist_50-I-Ar-O-H 1x #05.txt
|   |   |-- 261117_1002_SETTINGS_50-I-Ar-N-H 1x #06.txt
|   |   |-- 261117_1002_T1graph_50-I-Ar-N-H 1x #06.jpg
|   |   |-- 261117_1002_T1graph_50-I-Ar-N-H 1x #06.txt
|   |   |-- 261117_1002_T1hist_50-I-Ar-N-H 1x #06.jpg
|   |   |-- 261117_1002_T1hist_50-I-Ar-N-H 1x #06.txt
|   |   |-- 261117_1025_SETTINGS_50-I-Ar-N-H Lens #07.txt
|   |   |-- 261117_1025_T1graph_50-I-Ar-N-H Lens #07.jpg
|   |   |-- 261117_1025_T1graph_50-I-Ar-N-H Lens #07.txt
|   |   |-- 261117_1025_T1hist_50-I-Ar-N-H Lens #07.jpg
|   |   |-- 261117_1025_T1hist_50-I-Ar-N-H Lens #07.txt
|   |   |-- 261118_1755_SETTINGS_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |   |-- 261118_1755_T1graph_50-I-Ar-O-OH Lens 2 mW #08.jpg
|   |   |-- 261118_1755_T1graph_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |   |-- 261118_1755_T1hist_50-I-Ar-O-OH Lens 2 mW #08.jpg
|   |   `-- 261118_1755_T1hist_50-I-Ar-O-OH Lens 2 mW #08.txt
|   |-- H.png
|   |-- NH.png
|   `-- ox.png
|-- research_notes/
|   `-- Nanodiamond spectra and surface termination/
|       |-- nv_pl_532nm.md
|       |-- nv_t1_relaxometry.md
|       |-- surface_termination_charge_state.md
|       |-- uv_pl_h3_n3.md
|       `-- uv_raman_nd.md
|-- H3 PL.png
|-- hydrogenation 18nm 1 mgml 14ul .xls
|-- hydrogenation H vs FG 50nm 1 mgml 14ul.xls
|-- NV PL.png
|-- readme.txt
|-- sp3 Raman.png
|-- spectra_plots.ipynb
|-- T1 cuvette column.png
|-- T1 cuvette.png
|-- water-Lens.txt
`-- Your paragraph text(1).png
```

The notebook reads `.txt` spectra from the measurement subfolders, T1 graph files from each `T1/` directory, and `water-Lens.txt`. It uses Python with NumPy, Matplotlib, pandas, and SciPy.
