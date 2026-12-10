### Yanis Cheikh

AI & Data consultant, Forward Deployed Engineer at Wavestone (Paris).
ENSEEIHT engineer. I put machine learning and LLM agents into production
inside the tools a business already runs: CRM, workflow engines, databases.

Most of the code I write now goes through Claude Code. Commits co-authored by
Claude in these repositories come from that workflow: I set the scope, review
the diffs, and keep what the tests and benchmarks back up.

#### Projects

| | | |
| --- | --- | --- |
| [AZARE](https://github.com/KrdiFF/AZARE) | Eye-tracking audit of road users' attention near school entrances, with a team of three: Neon glasses, object tracking, and per-object gaze indicators with angular tolerance and data-quality checks. 2nd prize at the 2026 road-safety innovation challenge run with the French Ministry of the Interior (Concours Innovation Sécurité Routière). Measurement chain tested on one bike ride; no school data yet. | Python · YOLOv8 · OpenCV · Pupil Labs Neon |
| AI lead generation for an industrial client *(N7 Consulting mission, under NDA, code private)* | n8n pipeline: Google Search sourcing with LLM-generated queries, PostgreSQL deduplication, a scoring agent that cites its sources (Tavily) followed by deterministic re-scoring, enrichment, and Pipedrive CRM integration. Streamlit front, Docker deployment. | n8n · OpenAI · PostgreSQL · Pipedrive · Docker |
| [football-match-prediction](https://github.com/KrdiFF/football-match-prediction) | Premier League 1X2 probabilities from an Elo system and rolling form, evaluated on three held-out seasons. Elo alone closes 93% of the gap to the best model; XGBoost does not beat a logistic regression. | Python · XGBoost · scikit-learn |
| [meanshift-image-segmentation](https://github.com/KrdiFF/meanshift-image-segmentation) | Mean shift segmentation, rewritten from a course assignment into a library with a CLI, tests, CI and a benchmark on scenes with exact ground truth. Dice 0.99 at a noise level where plain pixel clustering falls to 0.55. | C++17 · OpenCV · OpenMP · CMake |
| [3d-medial-axis-superpixels](https://github.com/KrdiFF/3d-medial-axis-superpixels) | From 36 calibrated photos to a surface mesh: SLIC written from scratch, 2D medial axis, visual-hull carving of a Delaunay tetrahedralisation. | MATLAB |

ENSEEIHT projects not published yet: keyword spotting on a microcontroller
(1D-CNN, quantised, TensorFlow Speech Commands), real-time vision on an OpenMV
H7 Plus with Edge Impulse, land-cover classification of irregular Sentinel-2
time series with a Transformer (PyTorch), image mosaicking by feature matching
and homography (MATLAB).

#### Background

- Wavestone: Analyst since September 2026, after a consulting internship from
  March 2026.
- N7 Consulting, ENSEEIHT's junior enterprise: president 2024-25, then member
  of the strategy committee.

#### Tools

Python, C++, MATLAB · PyTorch, TensorFlow Lite, XGBoost, scikit-learn, OpenCV ·
n8n, LLM agents, PostgreSQL, Docker, Streamlit · Claude Code
