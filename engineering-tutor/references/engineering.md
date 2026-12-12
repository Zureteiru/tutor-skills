# Engineering reference for the tutor

Use the textbook folder's chapter order and notation when it exists. These lists are defaults.

## Concept seeds

### Dynamics (Hibbeler order)
- **Particle kinematics**: rectilinear motion, curvilinear (x-y, n-t, r-θ), projectile, dependent motion (pulleys), relative motion of particles.
- **Particle kinetics**: Newton's 2nd law in x-y / n-t / r-θ; work-energy*; conservation of energy; power/efficiency; linear impulse-momentum*; impact (coefficient of restitution); angular momentum.
- **Rigid-body planar kinematics**: translation; rotation about a fixed axis; absolute (dependent) motion analysis; relative velocity `v_B = v_A + ω × r_B/A`*; instantaneous center of zero velocity*; relative acceleration `a_B = a_A + α × r_B/A − ω² r_B/A`*; rolling without slip (`v_G = ωr`, `a_G = αr`, contact point acceleration ≠ 0); rotating axes (Coriolis `2Ω × v_rel`)*.
- **Rigid-body planar kinetics**: mass moment of inertia, parallel-axis; equations of motion (translation, fixed-axis rotation, general plane motion)*; work-energy for rigid bodies*; impulse-momentum for rigid bodies*; eccentric impact.
- **Vibrations**: undamped free (`ω_n = √(k/m)`), energy method, forced undamped, viscous damped free (ζ, under/over/critical), forced damped (magnification factor, phase).

### Heat transfer (Çengel order)
- **Basics**: modes, Fourier/Newton/Stefan-Boltzmann, energy balance on a surface and on a control volume.
- **Conduction equation**: general heat equation, boundary conditions, generation.
- **Steady conduction**: plane wall, cylinder, sphere; thermal resistance networks*; contact resistance; critical insulation radius; fins (efficiency, effectiveness, tip conditions, mL)*.
- **Transient conduction**: lumped capacitance (Bi < 0.1)*; one-term approximate solutions (Heisler)*; semi-infinite solids; product solutions.
- **Numerical**: finite-difference steady conduction (nodal energy balance)*; explicit/implicit transient, stability criterion (Fourier number limit)*.
- **Convection**: boundary layers, Re/Pr/Nu; external flow (flat plate, cylinder, sphere correlations)*; internal flow (entry length, constant q̇ vs constant Ts, LMTD in tubes)*; natural convection (Ra, Gr)*.
- **Radiation**: blackbody, emissivity, view factors, radiation networks*.
- **Heat exchangers**: overall U, fouling, LMTD method*, ε-NTU method*.

`*` = introduces a solution method → worked-example protocol.

## Assumption bank (what it needs → when it breaks)

| Assumption | Breaks when |
|---|---|
| Rigid body | Deformation comparable to motion (flexible beams, belts, springs as bodies) |
| Planar motion | Out-of-plane rotation, gyroscopic effects, 3-D linkages |
| Rolling without slip | μ too small for the required friction (check `F ≤ μ_s N`) |
| Massless link / pulley | Link mass comparable to attached masses |
| Inextensible cable | Elastic cables, sudden loading (impact) |
| Frictionless / conservative forces | Friction or damping present → work-energy needs non-conservative work |
| Constant g, no air drag | High speeds, long falls, light objects |
| Steady state | Start-up, cycling loads, time constant comparable to the timescale of interest |
| 1-D conduction | Edges, corners, thick fins, non-uniform BCs |
| Constant properties | Large ΔT (k, cp, μ vary with T) |
| Bi < 0.1 (lumped) | Large bodies, low k, high h |
| Negligible radiation | High surface temperatures, natural convection with low h |
| Fully developed flow | Short tubes (L < entry length) |
| Adiabatic fin tip | Short, thick fins; use corrected length `L_c = L + t/2` or convective tip |
| Uniform h | Varies along a plate/cylinder; average-h correlations hide it |
| Diffuse-gray surfaces | Strong wavelength dependence (glass, selective coatings) |

## Common misconceptions (seed list)

- ω differs from point to point on a rigid body (it is one value for the body).
- The IC of zero velocity also has zero acceleration.
- Contact point of a rolling wheel has zero acceleration (it has `ω² r` toward the center).
- `a = αr` for any point (forgetting the normal term `ω² r`).
- Work-energy gives time or direction of motion.
- The normal force always equals mg.
- Heat flux is constant in a cylinder wall (q̇ varies as 1/r; Q is constant).
- More insulation always reduces heat loss (critical radius).
- A fin always helps (effectiveness < 1 possible).
- Mixing up Bi and Nu: Bi = hL/k uses k of the **solid**; Nu = hL/k uses k of the **fluid**.
- Using L_c = radius instead of V/A_s for lumped capacitance.
- LMTD uses arithmetic mean temperature difference.

## Verification template (`checks/{problem-id}.py`)

```python
import pint
u = pint.UnitRegistry()
Q_ = u.Quantity

# --- givens (from the problem statement) ---
omega = Q_(4, "rad/s")
alpha = Q_(2, "rad/s**2")
r_BA  = Q_(0.5, "m")

# --- solution ---
a_n = (omega**2 * r_BA).to("m/s**2")
a_t = (alpha * r_BA).to("m/s**2")
a   = (a_n**2 + a_t**2) ** 0.5
print(f"a_n = {a_n:.4g~}, a_t = {a_t:.4g~}, |a| = {a:.4g~}")
```

Rules: run with `python -X utf8` on Windows (the console is cp932, so `~P` unit symbols like ² crash without it); pint units on every input; `.to()` at the end; vectors as numpy arrays with a unit (`Q_(np.array([...]), "m/s")`) and `np.cross` on magnitudes in consistent units. For a correlation, add `assert` checks on Re / Pr / geometry range and print the equation source.

Interpolation from a textbook table: type the bracketing rows into the script with their table number, then `np.interp`.

## Sim templates (`sims/{name}.py`)

All sims: parameters at the top, `matplotlib.use("Agg")`, `savefig`, no `plt.show()`.

### Damped free vibration vs ζ
```python
import matplotlib; matplotlib.use("Agg")
import numpy as np, matplotlib.pyplot as plt
# ---- parameters: change these ----
WN = 2*np.pi*1.0          # natural frequency, rad/s
ZETAS = [0.05, 0.2, 0.5, 1.0, 2.0]
X0, V0, T_END = 1.0, 0.0, 5.0
OUT = "sims/damped_vibration.png"
# -----------------------------------
from scipy.integrate import solve_ivp
t = np.linspace(0, T_END, 1000)
for z in ZETAS:
    s = solve_ivp(lambda t, y: [y[1], -2*z*WN*y[1] - WN**2*y[0]], (0, T_END), [X0, V0], t_eval=t)
    plt.plot(t, s.y[0], label=f"ζ={z}")
plt.xlabel("t [s]"); plt.ylabel("x"); plt.legend(); plt.grid(alpha=.3)
plt.savefig(OUT, dpi=120, bbox_inches="tight"); print("saved", OUT)
```

### Fin temperature profile vs mL (convective tip)
```python
import matplotlib; matplotlib.use("Agg")
import numpy as np, matplotlib.pyplot as plt
# ---- parameters ----
H, K, D = 25.0, 200.0, 0.005       # W/m²K, W/mK, m (pin fin)
LENGTHS = [0.02, 0.05, 0.1, 0.2]   # m
OUT = "sims/fin_profile.png"
# --------------------
m = np.sqrt(H*np.pi*D/(K*np.pi*D**2/4))
for L in LENGTHS:
    x = np.linspace(0, L, 200)
    hmk = H/(m*K)
    th = (np.cosh(m*(L-x)) + hmk*np.sinh(m*(L-x))) / (np.cosh(m*L) + hmk*np.sinh(m*L))
    plt.plot(x/L, th, label=f"L={L} m, mL={m*L:.2f}")
plt.xlabel("x/L"); plt.ylabel("θ/θ_b"); plt.legend(); plt.grid(alpha=.3)
plt.savefig(OUT, dpi=120, bbox_inches="tight"); print("saved", OUT)
```

### Transient cooling: lumped vs exact, by Biot number
Plane wall, one-term vs full series solution; the lumped curve departs from the centre/surface curves as Bi grows.
```python
import matplotlib; matplotlib.use("Agg")
import numpy as np, matplotlib.pyplot as plt
from scipy.optimize import brentq
# ---- parameters ----
BIS = [0.01, 0.1, 1.0, 10.0]
FO_END, N_TERMS = 2.0, 30
OUT = "sims/biot_transient.png"
# --------------------
def roots(bi, n):  # λ tan λ = Bi
    return [brentq(lambda l: l*np.tan(l) - bi, i*np.pi + 1e-9, i*np.pi + np.pi/2 - 1e-9) for i in range(n)]
fo = np.linspace(1e-3, FO_END, 400)
fig, axes = plt.subplots(1, len(BIS), figsize=(4*len(BIS), 3.5), sharey=True)
for ax, bi in zip(axes, BIS):
    lam = np.array(roots(bi, N_TERMS)); C = 4*np.sin(lam)/(2*lam + np.sin(2*lam))
    centre = (C[:, None]*np.exp(-lam[:, None]**2*fo)).sum(0)
    surf = (C[:, None]*np.exp(-lam[:, None]**2*fo)*np.cos(lam)[:, None]).sum(0)
    ax.plot(fo, centre, label="centre"); ax.plot(fo, surf, label="surface")
    ax.plot(fo, np.exp(-bi*fo), "k--", label="lumped")
    ax.set_title(f"Bi={bi}"); ax.set_xlabel("Fo"); ax.grid(alpha=.3)
axes[0].set_ylabel("θ/θ_i"); axes[0].legend()
plt.savefig(OUT, dpi=120, bbox_inches="tight"); print("saved", OUT)
```
(Lumped uses `L_c = L` for a plane wall of half-thickness L, so `θ/θ_i = exp(−Bi·Fo)`.)
