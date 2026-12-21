# Von Kármán nose cone length optimization

**Leonardo Maddanu and Filippo Aprili** · Aurora Rocketry · ATLAS 2026–2027

[Research report (PDF)](docs/nosecone-optimization.pdf) · [Case data](data/cases.csv) · [Drag histories](data/drag-history.csv) · [OpenFOAM inputs](cases/) · [Reproduction guide](#reproduction-guide)

## Abstract

How much nose length is worth adding to a fixed cylindrical body? We compared five von Kármán profiles at three freestream Mach numbers using compressible, axisymmetric Reynolds-averaged Navier–Stokes simulations. The **60 cm nose** yielded the lowest equal-weight mean drag coefficient over the nose and cylinder, **0.198661**. This is 4.21% below the 30 cm reference, but only 0.085% below the 55 cm alternative. The two lower-speed conditions favor 55 cm over 60 cm. The advantage at Mach 0.9 reverses their combined ranking.

The data support taking **55 and 60 cm** into a mass and flight-performance comparison. The small separation between them, the sensitivity to the averaging window and the remaining numerical drift preclude a unique optimum.

![Combined nose and body drag at each Mach number and the equal-weight mean versus nose length](docs/figures/drag.svg)

*Figure 1. Each marker represents a sampled length. The open marker denotes a contributed summary. Lines connect samples for readability. The right panel uses an expanded vertical scale.*

## 1. Study design

The first sweep compared 30, 45 and 70 cm. We added 60 cm to probe the interval between the two longer designs, then 55 cm to test the lower side of the apparent minimum. All five lengths were evaluated at Mach 0.5, 0.7 and 0.9. This paired design allows a change in length to be compared at fixed Mach.

For axial coordinate $x$ measured from the tip, nose length $A$ and base radius $R=75$ mm, the von Kármán profile follows the Haack series with $C=0$.

$$
\theta=\cos^{-1}(1-2x/A),\qquad
r(x)=R\sqrt{\frac{\theta-\frac12\sin(2\theta)}{\pi}},\qquad 0\leq x\leq A
$$

The cylinder is 2.82 m long. Total length therefore ranges from 3.12 to 3.52 m. The model assumes zero incidence, a flat base and no fins. The base remains in the flow domain because its wake affects upstream pressure. We integrate axial force only on the **nosecone** and **body** patches. The result excludes direct base drag and cannot be used as whole-vehicle drag.

$$
C_{D,NB}=\frac{F_{x,N}+F_{x,B}}{\tfrac12\rho_\infty U_\infty^2 S_{\rm ref}},\qquad
J(A)=\frac{1}{3}\sum_{M\in\{0.5,0.7,0.9\}}\overline{C}_{D,NB}(A,M)
$$

The reference area is the wedge share of the frontal disk, $5.62444\times10^{-5}$ m². Using the full disk with sector forces would change the normalization. Equal weighting gives each speed the same influence on the score. Flight-integrated drag would also depend on dynamic pressure and time spent at each speed.

![Pressure coefficient around the nose, cylinder and flat base](docs/figures/pressure-coefficient.png)

*Figure 2. The pressure coefficient field shows a localized rise near the tip and a low-pressure region immediately behind the base. This view explains why we retain the wake in the computational domain.*

## 2. Numerical method

We used OpenCFD OpenFOAM v2606 with `rhoPimpleFoam`, compressible RANS and the k–ω SST closure. Local Euler stepping advances the flow toward a steady solution. Iteration numbers are pseudo-time indices. Oscillations in these histories cannot establish a physical shedding frequency.

| Freestream Mach | Speed (m/s) | Transonic pressure treatment | Recorded cases |
|---:|---:|:---:|---:|
| 0.5 | 170.14 | Off | 5 |
| 0.7 | 238.20 | Off | 5 |
| 0.9 | 306.26 | On | 5 |

The local inputs specify air at 101,325 Pa and 288.15 K, a perfect-gas equation of state, Sutherland viscosity and a reference density of 1.2248 kg/m³. The walls are adiabatic and no-slip. The turbulence treatment uses `nutUSpaldingWallFunction`. The table describes the campaign settings. The contributed case has no independent input audit.

### Grid and near-wall treatment

A single circumferential cell spans an approximately 1.146° wedge. The 27-block mesh wraps around the nose and continues into the wake, with 198,474 cells. The domain extends three total lengths upstream, five downstream and three radially. The [600 mm mesh dictionary](cases/mach-0.9/nose-600mm/system/blockMeshDict) defines the geometric parameter `A` in metres.

| Nose and tip | Cylindrical wall |
|:---:|:---:|
| ![Grid wrapping around the tip and following the curved nose](docs/figures/mesh-nosecone.png) | ![Wall-normal grading over the cylinder](docs/figures/mesh-body.png) |
| The grid turns around the tip and follows the varying surface slope. | Thin layers at the wall expand toward the outer flow. |

*Figure 3. Local mesh views. All 14 archived local mesh checks reported `Mesh OK`. This checks mesh quality, while discretization uncertainty remains unquantified.*

The startup stage uses upwind convection. The second stage switches velocity to `limitedLinearV 1` and enthalpy to `limitedLinear 1`. Kinetic energy, pressure convection and turbulence transport retain upwind discretization. Four MPI ranks use Scotch decomposition.

## 3. Flow comparison

| Mach 0.5 | Mach 0.7 | Mach 0.9 |
|:---:|:---:|:---:|
| ![Local Mach field at Mach 0.5](docs/figures/mach-05-paraview.png) | ![Local Mach field at Mach 0.7](docs/figures/mach-07-paraview.png) | ![Local Mach field at Mach 0.9](docs/figures/mach-09-paraview.png) |

*Figure 4. ParaView exports on a common local Mach scale from 0 to 1.2. The thin low-speed region follows the nose surface. The images do not identify a specific length or iteration, so we use them for qualitative comparison only.*

## 4. Results

| Nose (cm) | Mach 0.5 | Mach 0.7 | Mach 0.9 | Mean J | Change from 30 cm |
|---:|---:|---:|---:|---:|---:|
| 30 | 0.197707 | **0.177880** | 0.2466¹ | 0.207396 | 0.00% |
| 45 | **0.194299** | 0.189951 | 0.218825 | 0.201025 | −3.07% |
| 55 | 0.198460 | 0.187350 | 0.210680 | 0.198830 | −4.13% |
| **60** | 0.199745 | 0.188902 | 0.207336 | **0.198661** | **−4.21%** |
| 70 | 0.204679 | 0.191190 | **0.202905** | 0.199591 | −3.76% |

¹ Filippo Aprili supplied the 30 cm Mach 0.9 summary for iterations 5501–6000. The remaining 14 means use 6001–6500 inclusive. The baseline depends on this external value. The comparison between 55 and 60 cm uses only local histories.

**Mach 0.5.** The minimum occurs at 45 cm. Extending the nose from 45 to 70 cm raises the combined coefficient by 0.010380.

**Mach 0.7.** The nominal minimum at 30 cm needs particular scrutiny. Pressure control intervened in 158 of the final 500 iterations. The nose coefficient changed by 9.268% over the last 100 steps. Treat the apparent advantage as provisional.

**Mach 0.9.** Drag decreases across the sampled lengths. The 70 cm case has the lowest recorded mean but retains oscillations. At 60 cm the recorded peak local Mach reached about 1.048. A maximum temperature of 342.07 K exceeds the ideal freestream stagnation estimate of 334.8 K and warrants a local energy-balance check.

### Why 60 cm narrowly leads

Moving from 55 to 60 cm increases the coefficient by 0.001285 at Mach 0.5 and 0.001552 at Mach 0.7. The decrease of 0.003344 at Mach 0.9 offsets both penalties. Their net mean is −0.000169. A different flight weighting could reverse the decision.

| Iterations | J at 55 cm | J at 60 cm | Lower mean |
|---:|---:|---:|:---:|
| 3501–4000 | 0.201664 | 0.200180 | 60 cm |
| 4001–4500 | 0.197208 | 0.196726 | 60 cm |
| 4501–5000 | 0.197808 | 0.199111 | 55 cm |
| 5001–5500 | 0.203396 | 0.201443 | 60 cm |
| 5501–6000 | 0.200807 | 0.200037 | 60 cm |
| 6001–6500 | 0.198830 | 0.198661 | 60 cm |

The 60 cm profile leads in five of six windows. These windows belong to the same numerical runs and are correlated. They do not constitute six independent replications.

## 5. Numerical confidence and design implications

The project screen requires less than 0.5% change in each drag signal over 100 iterations, less than 0.1% net boundary mass imbalance relative to inlet flow, and no limiter interventions in the assessment window. For each coefficient we compute $100|C_n-C_{n-100}|/|C_{n-100}|$. This endpoint test can miss oscillations, so the data table also gives population standard deviations over the averaging window.

| 60 cm case | Nose change | Body change | Combined change | Mass error | Mean y⁺ nose / body |
|---:|---:|---:|---:|---:|---:|
| 0.5 | 8.571% | 0.025% | 1.315% | 0.03551% | 26.27 / 19.52 |
| 0.7 | 1.369% | 0.064% | 0.299% | 0.04779% | 35.50 / 25.71 |
| 0.9 | 0.151% | 0.056% | 0.001% | 0.00615% | 42.14 / 32.45 |

Only the 45 and 60 cm cases at Mach 0.9 meet the full numerical screen. At Mach 0.7 the combined value for 60 cm passes while the nose alone still drifts. The cylinder contributes enough drag to mask this effect. The y⁺ values describe a wall-function calculation and vary with speed.

**Design recommendation.** Carry 60 cm as the aerodynamic reference and 55 cm as the shorter alternative. A 62 cm nose is an interpolation candidate with no direct simulation. An extra 2 cm adds material at fixed wall thickness, and the present results cannot establish a compensating aerodynamic benefit. Before freezing the geometry, compare structural mass and flight-weighted drag, check tip and wake refinement, and assess sensitivity to the domain and wall treatment. The current model omits fins and incidence. No experimental validation or mesh-independence study is claimed.

## Reproduction guide

### Recalculate the published comparison

The [case register](data/cases.csv) reports 15 results. Blank fields indicate unavailable measurements. The [history file](data/drag-history.csv) contains 42,000 rows from 14 local runs, one per iteration from 3501 through 6500. It retains the separately integrated combined signal. The summary-only case has no local case directory, history, standard deviation or pressure-control count.

Run this Python 3 example from the repository root. It verifies all local means and standard deviations against the register, then calculates the score using the registered means at their published precision.

```bash
python3 - <<'PY'
import csv
from collections import defaultdict
from statistics import mean, pstdev

history = defaultdict(dict)
with open("data/drag-history.csv", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        run, i = row["case_id"], int(row["iteration"])
        assert i not in history[run]
        history[run][i] = row

scores = defaultdict(dict)
with open("data/cases.csv", encoding="utf-8") as f:
    for r in csv.DictReader(f):
        if r["source"] == "local":
            h = history[r["case_id"]]
            assert set(h) == set(range(3501, 6501))
            for part in ("nose", "body", "combined"):
                values = [float(h[i]["cd_"+part]) for i in range(6001, 6501)]
                for prefix, fn in (("cd_", mean), ("sd_", pstdev)):
                    assert abs(fn(values) - float(r[prefix+part])) < 5.01e-7
        scores[int(r["length_mm"])][r["mach"]] = float(r["cd_combined"])
assert len(history) == 14 and len(scores) == 5
for length, values in sorted(scores.items()):
    assert set(values) == {"0.5", "0.7", "0.9"}
    print(f"{length} mm  J = {mean(values.values()):.6f}")
PY
```

### Run a local case

Use a Bash shell with OpenFOAM v2606 and MPI loaded. Each directory under [Mach 0.5](cases/mach-0.5/), [Mach 0.7](cases/mach-0.7/) and [Mach 0.9](cases/mach-0.9/) contains the original initial fields, properties and final-stage dictionaries. The saved restart controls refer to generated fields excluded from this distribution. The following example starts a fresh 600 mm run at Mach 0.9. Choose a writable location with sufficient disk space.

**Stage A · Mesh and startup.** Run from the repository root. Stop if the mesh check fails or the expected fields are missing.

```bash
set -eo pipefail
repo="$PWD"
case_path="$repo/cases/mach-0.9/nose-600mm"
run=$(mktemp -d "$HOME/vk-run.XXXXXXXX")
echo "$run"
cp -R "$case_path"/{0,constant,system} "$run/"
cd "$run"
cp "$repo/cases/fvSchemes.stageA" system/fvSchemes
foamDictionary system/controlDict -entry startFrom -set startTime
foamDictionary system/controlDict -entry startTime -set 0
foamDictionary system/controlDict -entry endTime -set 2000
blockMesh 2>&1 | tee log.blockMesh
checkMesh -allTopology -allGeometry 2>&1 | tee log.checkMesh
grep -q 'Mesh OK' log.checkMesh
decomposePar -time 0
mpirun -np 4 rhoPimpleFoam -parallel 2>&1 | tee log.stageA
```

**Stage B · Limited convection.** Inspect the startup log and confirm a complete checkpoint on all four ranks. Continue in the same shell and working directory.

```bash
for rank in 0 1 2 3; do
    for field in U p T k omega; do
        test -s "processor$rank/2000/$field"
    done
done
cp "$case_path/system/fvSchemes" system/fvSchemes
foamDictionary system/controlDict -entry startTime -set 2000
foamDictionary system/controlDict -entry endTime -set 6500
mpirun -np 4 rhoPimpleFoam -parallel 2>&1 | tee log.stageB
```

Inspect the three `forceCoeffs*/<start>/coefficient.dat` files under `postProcessing`. Read the column headed `Cd`, check for missing or duplicate iteration indices across restarts and compare the final 500 samples with the register. Examine the mass-flow monitors, pressure controls, temperature and velocity limits and wall y⁺ before accepting the result. For visualization, reconstruct the saved final fields with `reconstructPar -time 6500` and open a `.foam` marker in ParaView.

The example follows the common two-stage protocol. Some original runs were extended at 5500. The Mach 0.7, 450 mm run has additional restart segments at 1500, 3000, 4500 and 5500. The archive supports direct verification of reported drag statistics, but a fresh run need not reproduce each intermediate iteration exactly.
