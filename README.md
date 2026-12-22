### Hi, I'm Abhishek 👋

MSc **Computational Mechanics** student at **TU Munich**, working where **machine learning meets simulation**: graph neural networks and agents that reason about CAD geometry, physics-informed networks and neural operators for PDEs, and the FEM/CFD solvers underneath them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abhishek%20Tripathi-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishek-tripathi-86867515a/)

**Now:** master thesis on **agentic, physics-checked CAD defeaturing**: | Segmenting 3D point clouds into CAD surface types and rebuilding solids, deployed in C++ / ONNX | DGCNN **0.827 mIoU** on 2,000 test parts (4 networks benchmarked); 90.6 % valid CAD solids; INT8 C++ model ≈ 1 MiB, 50 ms per cloud on CPU |

---

#### 🔬 Featured work

| Project | What it is | Highlights |
|---|---|---|
| [**Physics-checked CAD defeaturing**](https://github.com/abhiabhi454/physics-checked-cad-defeaturing) | Master thesis: GNN proposer + FE referee that removes small CAD features without changing stiffness or stresses | Unsafe simplifications 76.0 % → **0.74 %** on 235 unseen parts, 52.5 % of features removed; GNN AUC 0.98 |
| [**Point-cloud scan-to-CAD**](https://github.com/abhiabhi454/pointcloud-scan-to-cad) | Segmenting 3D point clouds into CAD surface types and rebuilding solids, deployed in C++ / ONNX | DGCNN **0.827 mIoU** on 2,000 test parts (4 networks benchmarked); 90.6 % valid CAD solids; INT8 C++ model ≈ 1 MiB, 50 ms per cloud on CPU |
| [**Deep learning for PDEs**](https://github.com/abhiabhi454/Deep-Learning-for-PDEs-in-Engineering-Physics) | Inverse and forward PINNs, a Fourier Neural Operator and a CNN surrogate, written from scratch in PyTorch | FNO: 0.63 % relative L² test error, 1.19 M parameters |
| [**CFD solvers in MATLAB**](https://github.com/abhiabhi454/Computational-Fluid-Dynamics) | From 1D convection–diffusion to 2D incompressible Navier–Stokes with a projection method | Channel flow matches Poiseuille to 5·10⁻⁶ |
| [**Constructive solid geometry (C++)**](https://github.com/abhiabhi454/Constructive-Solid-Geometry-using-CMAKE-Cpp-) | C++17 implicit-geometry library, composite pattern, CMake, Catch2, CI | 66 unit-test assertions, Linux + Windows CI |
| [**Façade image stitching**](https://github.com/abhiabhi454/WINDOWS-FUSION-4BPS) | OpenCV ORB/SIFT + RANSAC homographies for window fusion into 3D building models (team project) | Feature-based and manual control-point stitching |

---

#### 🧰 Toolbox

**ML / AI:** Python · PyTorch · graph neural networks · LightGBM · scikit-learn · ONNX Runtime · Streamlit
**Simulation:** FEM · CFD · OpenCASCADE · gmsh · MATLAB
**Software:** C++17 · CMake · Git · GitHub Actions · Docker · Hugging Face Spaces

---

<sub>Code for the two thesis projects is private while the thesis is in progress; happy to walk through it in an interview.</sub>
