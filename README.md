# CuPDLPx.jl

[![version](https://juliahub.com/docs/General/CuPDLPx/stable/version.svg)](https://juliahub.com/ui/Packages/General/CuPDLPx)

[CuPDLPx.jl](https://github.com/MIT-Lu-Lab/CuPDLPx.jl) is a wrapper for the
[cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx) solver.

It has two components:

 - a thin wrapper around the complete C API
 - an interface to [MathOptInterface](https://github.com/jump-dev/MathOptInterface.jl)

## Getting help

If you need help, please ask a question on the [JuMP community forum](https://jump.dev/forum).

If you have a reproducible example of a bug, please [open a GitHub issue](https://github.com/MIT-Lu-Lab/CuPDLPx.jl/issues/new).

## License

`CuPDLPx.jl` is licensed under the [Apache 2.0 license](https://github.com/MIT-Lu-Lab/CuPDLPx.jl/blob/main/LICENSE).

The underlying solver, [MIT-Lu-Lab/cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx), is
licensed under the [Apache 2.0 license](https://github.com/MIT-Lu-Lab/cuPDLPx/blob/main/LICENSE).

## Installation

Install CuPDLPx as follows:
```julia
import Pkg
Pkg.add("CuPDLPx")
```

In addition to installing the CuPDLPx.jl package, this will also download and
install the cuPDLPx binaries. You do not need to install cuPDLPx separately.

## Use with JuMP

To use CuPDLPx with JuMP, use `CuPDLPx.Optimizer`:

```julia
using JuMP, CuPDLPx
model = Model(CuPDLPx.Optimizer)
set_attribute(model, "verbose", true)
set_attribute(model, "l_inf_ruiz_iterations", 0)
set_attribute(model, "iteration_limit", 200)
```

## Supported parameters

All of the following attributes are supported.

### 1. Termination criteria

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `eps_optimal_relative` | `Float64` | `1e-4` | Relative tolerance for optimality gap. |
| `eps_feasible_relative` | `Float64` | `1e-4` | Relative tolerance for primal and dual feasibility. |
| `eps_feas_polish_relative` | `Float64` | `1e-6` | Relative tolerance used during the polishing phase. |
| `time_sec_limit` | `Float64` | `3600.0` | Maximum runtime allowed in seconds. |
| `iteration_limit` | `Int32` | `2147483647` | Maximum number of iterations. |
| `optimality_norm` | `norm_type_t` | `NORM_TYPE_L2` | Norm used to measure residuals: `NORM_TYPE_L2` (0) or `NORM_TYPE_L_INF` (1). |
| `termination_evaluation_frequency` | `Int` | `200` | Frequency (in iterations) at which to check termination criteria. |

### 2. Algorithm and Preconditioning

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `presolve` | `Bool` | `true` | Whether to enable the PSLP presolver. |
| `matrix_zero_tol` | `Float64` | `1e-9` | Entries of $A$ with absolute value at or below this threshold are removed. |
| `infinite_bound` | `Float64` | `1e20` | Bounds at or beyond $\pm$ this threshold are treated as infinite. |
| `geometric_mean_iterations` | `Int` | `12` | Number of geometric mean scaling passes; `0` disables this stage. |
| `l_inf_ruiz_iterations` | `Int` | `10` | Number of Ruiz rescaling iterations. |
| `has_pock_chambolle_alpha` | `Bool` | `true` | Whether to use Pock-Chambolle rescaling. |
| `pock_chambolle_alpha` | `Float64` | `1.0` | $\alpha$ used in Pock-Chambolle rescaling. |
| `bound_objective_rescaling` | `Bool` | `true` | Whether to use objective and bound rescaling. |
| `reflection_coefficient` | `Float64` | `1.0` | Reflection coefficient (typically in $[0, 1]$). |
| `feasibility_polishing` | `Bool` | `false` | Whether to perform post-solve feasibility polishing. |
| `sv_max_iter` | `Int` | `5000` | Maximum iterations for singular value estimation. |
| `sv_tol` | `Float64` | `1e-4` | Tolerance for singular value estimation. |
| `verbose` | `Bool` | `true` | Whether to enable console output and progress logging. |
| `debug` | `Bool` | `false` | Whether to print developer diagnostics: restart reasons, active-set step size boost events, and a primal-weight log column. |

### 3. Adaptive Restart and Primal Weight

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `artificial_restart_threshold` | `Float64` | `0.36` | Threshold for triggering a forced "artificial" restart (based on iterations). |
| `sufficient_reduction_for_restart` | `Float64` | `0.2` | Threshold for sufficient decay in fixed-point error to trigger a restart. |
| `necessary_reduction_for_restart` | `Float64` | `0.5` | Threshold for necessary decay in fixed-point error to trigger a restart. |
| `k_p` | `Float64` | `0.99` | Proportional gain for the primal weight (PID) controller. |
| `k_i` | `Float64` | `0.01` | Integral gain for the primal weight (PID) controller. |
| `k_d` | `Float64` | `0.0` | Derivative gain for the primal weight (PID) controller. |
| `i_smooth` | `Float64` | `0.3` | Smoothing factor for the integral component of the controller. |

### 4. Infeasibility detection

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `infeasibility_detection` | `Bool` | `true` | Whether to look for primal and dual infeasibility certificates. |
| `eps_infeasible_relative` | `Float64` | `1e-8` | Largest relative constraint residual of an accepted ray certificate, relative to the activity $\lvert A\rvert\,\lvert x\rvert$ of the ray; `0` disables infeasibility detection. |
| `infeasible_ray_objective_margin` | `Float64` | `1e-8` | Smallest relative objective margin of an accepted ray certificate: $-c^\top d \ge \delta\,\lvert c\rvert^\top\lvert d\rvert$ for a primal ray $d$ with margin $\delta$, and likewise for the dual objective term of a dual ray; `0` reduces it to a sign test. |

### 5. Active-set step size boost

| Name | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `active_set_boost` | `Bool` | `true` | Whether to enable the active-set step size boost (ASB). |
| `asb_activation_tol` | `Float64` | `1e-4` | ASB activates once the maximum of the relative primal residual, dual residual, and primal-dual gap falls below this threshold. |
| `asb_window_iter` | `Int` | `10000` | Length of the trailing window, in iterations. |
| `asb_variable_tol` | `Float64` | `1e-8` | Dual-slack tolerance for identifying a variable at a bound. |
| `asb_constraint_tol` | `Float64` | `1e-8` | Margin for identifying an inactive constraint. |
| `asb_reestimate_change_ratio` | `Float64` | `0.01` | Accumulated additions and removals, as a fraction of the current active-set size, that trigger re-estimating the matrix norm. |
| `asb_safety_factor` | `Float64` | `0.9` | Safety factor $\alpha$ in the target step $\alpha/\hat\sigma$. |
| `asb_min_raise_ratio` | `Float64` | `1.1` | Minimum ratio of the target step to the current step for a step-size increase. |
| `asb_divergence_margin` | `Float64` | `0.05` | Allowed relative increase in fixed-point error within an epoch before rollback. |
| `asb_divergence_ceiling_ratio` | `Float64` | `0.7` | Limit on later step-size increases, as a fraction of the rejected step size; the step never falls below its initial value. |
| `asb_max_reverts` | `Int` | `2` | Number of rollbacks before ASB is disabled. |
