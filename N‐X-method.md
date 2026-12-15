<html><head></head><body><h1>Systematic uncertainty breakdown on the extracted cross section (N−X method)</h1>
<p>This test breaks down the fractional uncertainty on the extracted
dσ/dp&lt;sub&gt;μ&lt;/sub&gt; (ICARUS NuMI 1μ1π, signal + 2 sidebands) into its individual
sources: data statistics, MC statistics, flux, cross-section model (GENIE),
detector and G4 reinteractions.</p>
<h2>Method</h2>
<p>The cross section is extracted with GUNDAM from a simultaneous fit of the signal
and sideband samples, with no background subtraction. Because of this, the
reco-space event-rate uncertainties do not map directly onto the uncertainty of
the extracted cross section.</p>
<p>Following the ICARUS CCQE-like NuMI measurement
(<a href="https://arxiv.org/abs/2604.24925">arXiv:2604.24925</a>), the contribution of each
systematic category is estimated by <strong>removing one category at a time from an
Asimov fit</strong> (N−X). The contribution of category X in each true-p&lt;sub&gt;μ&lt;/sub&gt; bin is</p>
<p>$$<br>\sigma_X = \sqrt{\sigma_\text{tot}^2 - \sigma_{N-X}^2}<br>$$</p>
<p>where σ&lt;sub&gt;tot&lt;/sub&gt; is the fractional uncertainty from the full Asimov fit and
σ&lt;sub&gt;N−X&lt;/sub&gt; is the same fit with category X removed. Each N−X variation is a
full re-fit followed by a new CalcXsec run, since removing a category changes the
post-fit constraints on the remaining parameters.</p>
<h2>Categories</h2>

Category | How it is obtained
-- | --
Total | Full Asimov fit (all parameter sets, both normalization uncertainties, MC statistics on)
Flux | N−X: FLUX parameter set and the integrated-flux normalization uncertainty removed
XSec | N−X: GENIE parameter set removed
Detector | N−X: Detector parameter set removed
G4 | N−X: G4 proton, π⁺ and π⁻ reinteraction parameter sets removed
MC stat | N−X: MC statistical uncertainty removed (see below)
Stat | Directly from a stat-only fit, not a subtraction (see below)


<p>The likelihood type is set in <strong>both</strong> configs because the CalcXsec config
overrides the fitter configuration stored in the fit output file. If only one is
changed, the fit and CalcXsec would use different likelihoods.</p>
<p>All other runs (Total and the Flux, XSec, Detector and G4 N−X runs) keep the
nominal settings (<code>BarlowLLH</code>, <code>enableEventMcThrow: true</code>).</p>
<p><code>xsecCalcConfig/enableStatThrowInToys</code> is kept at its nominal value (<code>true</code>) in
<strong>every</strong> run, so it can't be the source of a difference between runs.</p>
<h3>Alternative: one combined statistics line</h3>
<p>If data and MC statistics are to be shown as a single "Stat" line instead, the
stat-only run keeps <code>BarlowLLH</code> and <code>enableEventMcThrow: true</code>, and the
N−MCstat run is dropped. The two conventions must not be mixed.</p>
<h2>Flux normalization</h2>
<p>The Flux category combines two pieces:</p>
<ul>
<li><strong>FLUX parameter set:</strong> applied to both the reco samples and the truth sample.
In cross-section space it contributes mainly through shape, efficiency and
background effects, since a pure rate change is largely absorbed by the
template parameters.</li>
<li><strong>Integrated-flux uncertainty:</strong> <code>"Constant flux"</code> in
<code>Configs_FitSampleSet/fitSamples_TrueMuonP.yaml</code>, a flat, fully correlated 8.5%.</li>
</ul>
<p>In the N−Flux run both are removed: the FLUX set is commented out of
<code>parameterSetList_MuonP.yaml</code>, and <code>"Constant flux"</code> gets <code>stdDev: 0.0</code> (keeping
<code>isEnabled: true</code>). The 8.5% is a flat placeholder for now. It should eventually
be derived from the same flux variations as the FLUX parameter set.</p>
<p>The number-of-targets uncertainty (0.2%, flat) is negligible and is not shown as
a separate category.</p>
<h2>Interpretation notes</h2>
<ul>
<li><strong>The components do not add up to the total in quadrature.</strong> The constrained parameters
are correlated after the fit, so the Total line is always the full fit, never the
quadrature sum of the pieces.</li>
<li><strong>Toy noise sets a resolution floor.</strong> The CalcXsec covariance is built from toys, so
small components can't be resolved by subtraction. With 10⁵ toys and a ~33% total, the
floor is roughly 2.5% (about 5% with 10⁴ toys). Differences that come out negative are
set to zero, and components below the floor (MC stat and G4 may be among them) are
quoted as negligible.</li>
</ul></body></html># Systematic uncertainty breakdown on the extracted cross section (N−X method)

This test breaks down the fractional uncertainty on the extracted
dσ/dp<sub>μ</sub> (ICARUS NuMI 1μ1π, signal + 2 sidebands) into its individual
sources: data statistics, MC statistics, flux, cross-section model (GENIE),
detector and G4 reinteractions.

## Method

The cross section is extracted with GUNDAM from a simultaneous fit of the signal
and sideband samples, with no background subtraction. Because of this, the
reco-space event-rate uncertainties do not map directly onto the uncertainty of
the extracted cross section.

Following the ICARUS CCQE-like NuMI measurement
([[arXiv:2604.24925](https://arxiv.org/abs/2604.24925)](https://arxiv.org/abs/2604.24925)), the contribution of each
systematic category is estimated by **removing one category at a time from an
Asimov fit** (N−X). The contribution of category X in each true-p<sub>μ</sub> bin is

$$
\sigma_X = \sqrt{\sigma_\text{tot}^2 - \sigma_{N-X}^2}
$$

where σ<sub>tot</sub> is the fractional uncertainty from the full Asimov fit and
σ<sub>N−X</sub> is the same fit with category X removed. Each N−X variation is a
full re-fit followed by a new CalcXsec run, since removing a category changes the
post-fit constraints on the remaining parameters.

## Categories

| Category | How it is obtained |
|---|---|
| Total | Full Asimov fit (all parameter sets, both normalization uncertainties, MC statistics on) |
| Flux | N−X: FLUX parameter set and the integrated-flux normalization uncertainty removed |
| XSec | N−X: GENIE parameter set removed |
| Detector | N−X: Detector parameter set removed |
| G4 | N−X: G4 proton, π⁺ and π⁻ reinteraction parameter sets removed |
| MC stat | N−X: MC statistical uncertainty removed (see below) |
| Stat | Directly from a stat-only fit, not a subtraction (see below) |

## Statistical uncertainties: data statistics and MC statistics

Two separate statistical effects enter the extracted cross section, and they are
shown as two separate lines.

### Data statistics ("Stat")

This is the Poisson uncertainty of the (Asimov) data in each reconstructed bin,
propagated through the fit to the template parameters and then to the cross
section. It is always present in any fit, so it can't be obtained by N−X.
Instead it is taken **directly from a stat-only run**, in which everything except
data statistics is switched off:

| What | Where | Setting in the stat-only run |
|---|---|---|
| Systematic parameter sets | `Configs_ParameterSetList/parameterSetList_MuonP.yaml` | only `TemplateParameters/parameterSet_TrueMuonP.yaml` kept; GENIE, FLUX, Detector and the three G4 sets commented out |
| Integrated-flux uncertainty | `Configs_FitSampleSet/fitSamples_TrueMuonP.yaml`, `"Constant flux"` | `stdDev: 0.0` (nominal `1.36e+10`, 8.5%) |
| Number-of-targets uncertainty | `Configs_FitSampleSet/fitSamples_TrueMuonP.yaml`, `"Number of targets"` | `stdDev: 0.0` (nominal `9.426e+27`, 0.2%) |
| MC statistics in the fit | `jointProbabilityConfig/type` in `config_Fitter_FakeData_MuonP.yaml` and `config_CalcXSec_FakeData_MuonP.yaml` | `"PoissonLLH"` (nominal `"BarlowLLH"`) |
| MC statistics in the toys | `xsecCalcConfig/enableEventMcThrow` in `config_CalcXSec_FakeData_MuonP.yaml` | `false` (nominal `true`) |

In both normalization entries keep `isEnabled: true`. Only the uncertainty is
removed; disabling the entry would remove the flux/target normalization itself
and give a result in the wrong units.

The MC statistics are switched off here **on purpose**. If they were left on, the
stat-only run would contain data + MC statistics, and MC statistics would then be
counted twice in the breakdown: once inside "Stat" and once in the separate
"MC stat" line.

### MC statistics ("MC stat")

This is the uncertainty from the finite size of the simulated sample used to
build the prediction and the efficiency. In this setup it enters in two places:

1. **In the fit.** `BarlowLLH` (Barlow–Beeston likelihood) treats the MC
   prediction in each bin as uncertain, based on the MC statistics in that bin.
   This widens the post-fit uncertainty of the template and nuisance
   parameters. `PoissonLLH` treats the MC prediction as exact.
2. **In CalcXsec.** With `enableEventMcThrow: true`, the MC event weights are
   varied in each toy, so the limited MC statistics also propagate into the
   cross-section covariance.

MC stat is obtained by N−X: σ<sub>MCstat</sub> = √(σ²<sub>tot</sub> − σ²<sub>N−MCstat</sub>),
where the N−MCstat run is the full configuration with **both** effects switched off:

| What | Where | Nominal | N−MCstat run |
|---|---|---|---|
| Likelihood | `jointProbabilityConfig/type` in `config_Fitter_FakeData_MuonP.yaml` | `"BarlowLLH"` | `"PoissonLLH"` |
| Likelihood | `jointProbabilityConfig/type` in `config_CalcXSec_FakeData_MuonP.yaml` | `"BarlowLLH"` | `"PoissonLLH"` |
| MC throws in toys | `xsecCalcConfig/enableEventMcThrow` in `config_CalcXSec_FakeData_MuonP.yaml` | `true` | `false` |

The likelihood type is set in **both** configs because the CalcXsec config
overrides the fitter configuration stored in the fit output file. If only one is
changed, the fit and CalcXsec would use different likelihoods.

All other runs (Total and the Flux, XSec, Detector and G4 N−X runs) keep the
nominal settings (`BarlowLLH`, `enableEventMcThrow: true`).

`xsecCalcConfig/enableStatThrowInToys` is kept at its nominal value (`true`) in
**every** run, so it can't be the source of a difference between runs.

### Alternative: one combined statistics line

If data and MC statistics are to be shown as a single "Stat" line instead, the
stat-only run keeps `BarlowLLH` and `enableEventMcThrow: true`, and the
N−MCstat run is dropped. The two conventions must not be mixed.

## Flux normalization

The Flux category combines two pieces:

- **FLUX parameter set:** applied to both the reco samples and the truth sample.
  In cross-section space it contributes mainly through shape, efficiency and
  background effects, since a pure rate change is largely absorbed by the
  template parameters.
- **Integrated-flux uncertainty:** `"Constant flux"` in
  `Configs_FitSampleSet/fitSamples_TrueMuonP.yaml`, a flat, fully correlated 8.5%.

In the N−Flux run both are removed: the FLUX set is commented out of
`parameterSetList_MuonP.yaml`, and `"Constant flux"` gets `stdDev: 0.0` (keeping
`isEnabled: true`). The 8.5% is a flat placeholder for now. It should eventually
be derived from the same flux variations as the FLUX parameter set.

The number-of-targets uncertainty (0.2%, flat) is negligible and is not shown as
a separate category.

## Interpretation notes

- **The components do not add up to the total in quadrature.** The constrained parameters
  are correlated after the fit, so the Total line is always the full fit, never the
  quadrature sum of the pieces.
- **Toy noise sets a resolution floor.** The CalcXsec covariance is built from toys, so
  small components can't be resolved by subtraction. With 10⁵ toys and a ~33% total, the
  floor is roughly 2.5% (about 5% with 10⁴ toys). Differences that come out negative are
  set to zero, and components below the floor (MC stat and G4 may be among them) are
  quoted as negligible.