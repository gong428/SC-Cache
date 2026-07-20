# SC-Cache

Diffusion transformers (DiTs) produce high-fidelity images but suffer
from slow inference, as they remove noise progressively over dozens of
iterative denoising steps rather than in a single pass. Training-free
step-skip caching reduces this cost by reusing intermediate activations across consecutive steps, and FBCache adopts the first-block residual as a
lightweight cache-decision proxy. However, the raw residual distance
underestimates the full-forward output change at early, high-noise
timesteps, leading to incorrect skip decisions under aggressive cache
budgets. To address this issue, we propose \textit{SC-Cache}
(Scale-Calibrated Cache), a step-skip caching scheme that filters
the first-block residual with a timestep-matched Wiener-form spectral
filter before the cache-decision distance is computed. Empirically,
when applied to the first-block residual, this filtering aligns the
cache-decision distance more closely with the full-forward output
change, especially at early, high-noise steps. Experiments on
FLUX.1-Krea-dev show that \textit{SC-Cache} achieves the best
latency-quality trade-off among the evaluated methods across the
tested speedup range, on PSNR, FID, and LPIPS. Code is available at
\url{https://github.com/gong428/SC-Cache.git}.

