### Yanis

Engineering student at ENSEEIHT, Toulouse. I build machine learning systems at
both ends of the size scale: models small enough for a microcontroller, and LLM
agents connected to the tools a business already uses.

Most of the code I write now goes through Claude Code. Commits co-authored by
Claude in these repositories come from that workflow: I set the scope, review
the diffs, and keep what the tests and benchmarks back up.

#### Projects

| | | |
| --- | --- | --- |
| [meanshift-image-segmentation](https://github.com/KrdiFF/meanshift-image-segmentation) | Mean shift segmentation, rewritten from a course assignment into a library with a CLI, tests, CI and a benchmark on scenes with exact ground truth. Dice 0.99 at a noise level where plain pixel clustering falls to 0.55. | C++17 · OpenCV · OpenMP · CMake |
| [3d-medial-axis-superpixels](https://github.com/KrdiFF/3d-medial-axis-superpixels) | From 36 calibrated photos to a surface mesh: SLIC written from scratch, 2D medial axis, visual-hull carving of a Delaunay tetrahedralisation. | MATLAB |
| Sales prospecting automation *(client project, under NDA, code not public)* | Automated prospecting for a client's sales teams: n8n workflows, PostgreSQL database, Pipedrive CRM integration, AI agents, Docker deployment. | n8n · PostgreSQL · Pipedrive · Docker |

Course projects not published yet: keyword spotting on a microcontroller
(1D-CNN, quantised, TensorFlow Speech Commands), real-time vision on an OpenMV
H7 Plus with Edge Impulse, land-cover classification of irregular Sentinel-2
time series with a Transformer (PyTorch), image mosaicking by feature matching
and homography (MATLAB).

#### Tools

Python, C++, MATLAB · PyTorch, TensorFlow Lite, XGBoost, OpenCV · n8n,
PostgreSQL, Docker · Claude Code
