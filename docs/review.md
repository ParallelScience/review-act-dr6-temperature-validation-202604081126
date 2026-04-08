# **_Skepthical_** review: *Validation of Released ACT DR6 Temperature Products with Beam-Aware Split-Cross Pseudo-$C_{-ell}$ Tests*

## Summary

The manuscript presents a released-product validation study of publicly available ACT DR6.02 temperature maps using beam-aware, flat-sky pseudo-$C_\ell$ split-cross power spectra constructed entirely from public products. Focusing primarily on AA-region nighttime data, the authors form cross-spectra from four-way splits of five main detector arrays (two at 90 GHz and three at 150 GHz), explicitly harmonize maps to a common beam in harmonic space, and highlight a key practical pitfall: an incorrect alm-indexing convention that can corrupt common-beam handling. The paper is carefully positioned as an audit/diagnostic for external users rather than a reproduction of ACT’s official DR6 spectrum/likelihood pipelines, and it uses empirical split-cross scatter over conservative multipole ranges as a lightweight uncertainty proxy.

Within this framework, the paper reports a clear hierarchy of internal consistency: within-channel split-cross TT stability at the ~1–3% level (over stated bands such as 500$\le\ell\le$2500), tighter same-band cross-array agreement at 90 GHz (~2%) than at 150 GHz (~7–9%), and larger cross-frequency (90×150) residuals at the few-to-10% level. Ancillary tests (day/night, beam-split benchmarks, and qualitative discussion of source-free vs standard maps) aim to contextualize these residuals with expectation envelopes derived from released beam-split, leakage, and passband products. However, several core methodological definitions and implementation details (estimator, masking, binning, beam harmonization, residual definitions, covariance proxy, and envelope construction) are currently underspecified for strict reproducibility and for robust statistical interpretation at the percent level; one advertised axis (source-free vs standard) is also not yet quantitatively delivered. With targeted clarifications, a minimal robustness/sanity test, and completion of a few missing/ambiguous items (notably definitions, Table II, and source-free results), the note would become a more portable and reliably interpretable validation reference for the community.

## Strengths

- Clear and appropriate framing as a released-product validation/audit (Sec. I, Sec. II, Sec. VI), explicitly distinguished from the official ACT DR6 power-spectrum and likelihood pipelines.
- Uses only public DR6.02 products (maps/splits, nominal “jitter_cmb” beams, passbands, auxiliary maps) in a deliberately simple split-cross pseudo-$C_\ell$ framework that avoids noise bias and is accessible to external users (Sec. II–III).
- Correctly emphasizes the practical importance of beam harmonization and identifies a concrete implementation pitfall (alm-indexing convention) that could mislead downstream users (Sec. III.C, Sec. VI).
- Well-structured hierarchy of internal checks (within-channel, same-band cross-array, cross-frequency, day/night, beam-split contextualization) that produces an interpretable picture of relative consistency (Sec. IV.A–E; Fig. 1–6).
- Conservative and non-overstated interpretation of results, repeatedly acknowledging estimator limitations (flat-sky pseudo-$C_\ell$, approximate normalization, no full mode-coupling/transfer-function corrections, heuristic covariance proxy) (Sec. III.D, Sec. V–VI).
- Figures are generally readable and help convey the multipole dependence of differences, with sensible use of split-cross combinations and reference lines to communicate percent-level effects.
- Internal combinatorics and beam-to-power scaling statements are broadly consistent (e.g., cross-pair counts; $\Delta(B^2)/B^2\simeq 2\,\Delta B/B$ for small signals).

## Major issues

1.  **Reproducibility of the end-to-end pseudo-$C_\ell$ pipeline is not yet at a ‘recipe-grade’ level.** In Sec. II and Sec. III.A–B, key implementation details are missing or only qualitative: exact AA patch boundaries/coordinates, projection/pixelization and resolution, cropping from full-sky products, FFT details/edge handling, treatment of mean/gradient removal (monopole/dipole) on patches, multipole binning (edges/widths/weights), and how the four-way split cross-spectra are combined into the displayed bandpowers. At the 1–10% level, these choices can materially change ratios/residuals (Sec. IV.A–C, Fig. 1–3, Fig. 6).
    
    *Recommendation:* Expand Sec. II and Sec. III.A–B with a compact, concrete pipeline specification (ideally also as a short pseudocode block): (i) define AA patch geometry (explicit RA/Dec bounds or a precise citation to an ACT region definition) and whether the same patch is used for all arrays/frequencies/tests; (ii) specify projection (e.g., CAR/TAN), pixel size, and map resolution used for FFTs; (iii) state any patch-level preprocessing (monopole/dipole removal, edge padding); (iv) list the $\ell$-bin edges (or width and starting edge) and within-bin weighting; (v) state the exact combination rule for the 6 split-cross spectra (within-channel) and 12 cross-array spectra (cross-channel), e.g., unweighted average over $i<j$ or another scheme. This should be sufficient for an independent reader to replicate the plots and summary metrics without guessing.

2.  **Core comparison quantities are not defined mathematically: the manuscript does not give explicit formulas for (a) the plotted ‘fractional difference/residual’ curves in Fig.** 1–2 (and associated tables), (b) the within-channel ‘split scatter’ metric (Fig. 3), and (c) the ‘peak residual’ and $\chi^2$/dof statistics (Sec. IV.D; Fig. 4). It is ambiguous whether $\Delta C/C$ uses an asymmetric denominator (e.g., $C^B$), a symmetric denominator (e.g., $(A-B)/((A+B)/2)$), or ‘ratio minus one’, and whether quantities are per-$\ell$ or binned bandpowers. These convention choices matter at the few-percent level and affect interpretability across comparisons with different masks and beams (Sec. III.D, Sec. IV.A–D).
    
    *Recommendation:* In Sec. III.D (and referenced in each relevant figure caption), define: (i) the bandpower estimator $\hat C_b$ used, (ii) the exact fractional-difference definition (including which spectrum is the denominator and whether it is symmetric), (iii) how ‘mean absolute fractional difference’ and ‘rms fractional difference’ are computed across bins (including bin weighting), and (iv) the precise definition of ‘peak residual’ in Fig. 4. Use consistent notation for binned quantities (e.g., $C_b$, $\Delta_b$) and state explicitly whether plotted quantities are pre/post common-beam filtering.

3.  **Beam harmonization (‘common-beam handling’) is a central technical point, but the current description is not sufficiently specific for unambiguous reproduction.** It is unclear whether beam harmonization is applied to maps (via harmonic-space filtering) prior to masking/FFT, or applied as a correction at the spectrum level; what target beam is used; how/if pixel-window or projection effects are handled; whether the ‘jitter_cmb’ beams are renormalized at low $\ell$; what $\ell_{\max}$ and tapering (if any) is used to avoid noise amplification when taking beam ratios; and what exactly the prior alm-indexing mistake was and how it affected results (Sec. III.C, Sec. VI).
    
    *Recommendation:* Upgrade Sec. III.C to a reproducibility-grade specification: (i) state explicitly whether filtering is performed on harmonic coefficients of the *maps* before pseudo-$C_\ell$ estimation, and the ordering relative to masking; (ii) define the target beam $B_\ell^{\rm target}$ (e.g., the broader of the two beams, or a fixed reference beam) and write the exact filter used; (iii) specify the harmonic transform conventions, $\ell_{\max}$, and any taper/smoothing used in the ratio $B_\ell^{\rm target}/B_\ell^{\rm in}$; (iv) state whether pixel window / projection transfer is included or neglected; and (v) briefly describe the earlier indexing bug (what was mis-indexed) and give a minimal before/after demonstration for one comparison (plot or single-number summary) so readers understand the magnitude/type of failure mode.

4.  **Mask construction and patch geometry are under-specified, and the sensitivity of the headline percent-level results to mask/apodization choices is not demonstrated.** The manuscript describes intersections of acceptable regions with apodization (Sec. II, Sec. III.B, Sec. V), but omits quantitative thresholds on inverse-variance/cross-linking maps, apodization functional form and scale, the resulting effective $f_{\rm sky}$/area for each comparison type, and robustness checks. Given the use of pseudo-$C_\ell$ without full mode-coupling corrections, mask differences can introduce scale-dependent artifacts that mimic few-percent residuals (Sec. IV; Fig. 1–2).
    
    *Recommendation:* In Sec. III.B and Sec. V, provide: (i) numerical threshold values used on inverse-variance and cross-linking (per array/frequency if different); (ii) explicit logic for intersection across arrays/frequencies; (iii) apodization type (e.g., cosine/Gaussian) and width; and (iv) resulting effective $f_{\rm sky}$ (or deg$^2$ area) for each major comparison (within-channel, same-band cross-array, cross-frequency, day/night). Add at least one robustness check (main text or appendix): vary apodization width (e.g., ×0.5 and ×2) and/or modestly expand/contract the patch boundaries and report how key summaries (e.g., 90 GHz ~2%, 150 GHz ~7–9%) change over the stated $\ell$ ranges.

5.  **Pseudo-$C_\ell$ normalization, mode-coupling, and transfer-function approximations are acknowledged but not justified as harmless for the *ratios/residuals* being interpreted.** Without a short argument or sanity test, it remains plausible that part of the scale dependence in cross-array/cross-frequency ratios arises from differential coupling due to masking/apodization/weighting rather than map-level inconsistencies (Sec. III.D, Sec. IV.A–C, Sec. V).
    
    *Recommendation:* Add a minimal validation that pseudo-$C_\ell$ artifacts are subdominant in the quoted bands: e.g., (i) a simple Gaussian CMB simulation passed through the same masking/apodization pipeline showing recovered ratios consistent with unity within the stated 1–3% scatter; or (ii) a data-internal null where the same map is processed through two slightly different mask/apodization settings to bound induced ratio biases; or (iii) a demonstration that the main results are stable under modest mask/patch changes (can be combined with the robustness check requested above). Also, in Sec. V, briefly justify the chosen multipole ranges (500–1600, 500–2500, 600–2800) as regimes where these approximations are expected to be relatively benign.

6.  **Uncertainty quantification and statistical interpretation via ‘empirical split-cross scatter’ are not defined precisely enough to support reported significance and $\chi^2$/dof statements (Sec.** III.D, Sec. IV.D; Fig. 4). It is unclear how the variance is estimated from the split-cross ensemble, whether bin-to-bin correlations are neglected, how dof is computed after bin selection, and (importantly) how non-independence of the six (or twelve) cross-spectra—due to reuse of splits—is handled. This can lead to underestimated uncertainties and overconfident ‘insignificant’ conclusions.
    
    *Recommendation:* In Sec. III.D and Sec. IV.D, define the variance/covariance estimator used per bandpower, state whether the covariance is taken as diagonal, and write the explicit $\chi^2$ formula and dof. Include a short note quantifying/acknowledging non-independence among split-cross combinations and the likely direction of its impact (typically reduced effective $N$). Where feasible, add a small cross-check (analytic or simulation-based) that the empirical scatter yields uncertainty scales consistent with expectations for the adopted $\ell$ range and mask.

7.  **The source-free versus standard map comparison is presented as one of the central validation axes (Abstract; Sec.** I), but Sec. IV.F remains largely conceptual: no quantitative spectra/residual curves, no summary numbers, and no multipole-dependent results are provided. This creates a mismatch between stated goals and delivered analysis (Sec. IV.F, Sec. V, Sec. VI).
    
    *Recommendation:* Either (a) perform and report the source-free vs standard comparison within the same pipeline for at least one representative array at each frequency (e.g., pa5_f090 and pa5_f150), including one figure and a small table of mean |$\Delta C/C$| and rms over clearly specified low-$\ell$ and high-$\ell$ ranges; or (b) if not yet completed, revise the Abstract, Sec. I, Sec. IV.F, and Sec. VI to frame this as future work and explicitly state that no quantitative source-free vs standard results are included.

8.  **Interpretation of the larger 150 GHz cross-array discrepancies (~7–9%) and cross-frequency residuals (few-to-10%) is currently mostly qualitative, relying on expectation envelopes from beam/leakage/passband products whose construction is not fully specified (Sec.** III.D, Sec. IV.B–E; Fig. 2, Fig. 4–5). Given the paper’s ‘validation’ aim, readers need sharper framing of whether these levels are broadly expected from effective-frequency/foreground-color differences, beam uncertainties, or could indicate additional systematics—especially since 150 GHz same-band discrepancies are much larger than within-channel split stability (Sec. IV.C vs Sec. IV.A).
    
    *Recommendation:* Strengthen Sec. III.D and Sec. IV.B–E by adding: (i) an order-of-magnitude estimate of expected cross-frequency residuals from the effective-frequency differences in Table I for simple foreground components (e.g., dust and synchrotron with representative spectral indices), explicitly noting maps are in $K_{\rm CMB}$ and whether any color correction is applied (likely not); (ii) a translation of beam-split $\Delta B_\ell/B_\ell$ into expected power residuals as a function of $\ell$ over the stated analysis ranges (not just a single high-$\ell$ reference point); and (iii) a precise recipe for the plotted/quoted expectation envelopes (linear vs quadrature combination; evaluation at bandpower centers; any safety factor). If full modeling is out of scope, clearly state what portion of the observed 150 GHz and 90×150 discrepancies is plausibly explained by these ingredients and what remains unexplained within this simplified framework.

9.  **Figure captions and several plots do not yet provide self-contained definitions of plotted quantities, uncertainty representations, and envelope construction; this can mislead readers (e.g., residuals exceeding an envelope without clarifying the statistical test) and hinders reuse of the results (Fig.** 1–6; Sec. IV). There is also at least one internal inconsistency where a caption describes a two-panel figure but only one panel is shown (Fig. 1, as described in the structured report).
    
    *Recommendation:* Revise captions for Fig. 1–6 to define: (i) the exact $\Delta C/C$ (or ratio-1) convention and sign; (ii) whether curves are binned bandpowers and what binning is used; (iii) what error bars/bands represent (std dev of split-cross ensemble per bin vs standard error, etc.); and (iv) how expectation envelopes are constructed and intended to be interpreted. Fix the Fig. 1 panel/caption mismatch by adding the missing panel or adjusting the caption, and ensure all pairings are explicitly labeled.

10.  **Operational guidance for downstream users is still somewhat implicit.** Given the headline hierarchy (1–3% within-channel; ~2% 90 GHz cross-array; ~7–9% 150 GHz; few-to-10% cross-frequency), readers could over-interpret these numbers as calibration-grade statements or under-interpret them as mere plotting artifacts. Clearer guidance on intended/unsupported uses would improve the paper’s ‘bigger picture’ value (Sec. V–VI).
    
    *Recommendation:* Add 1–2 focused paragraphs in Sec. V and/or Sec. VI stating explicitly: (i) what these diagnostics are appropriate for (e.g., integrity checks on public maps; pipeline development; relative consistency checks), and (ii) what they are not designed to support (e.g., precision absolute calibration; high-$\ell$ cosmology without full transfer/covariance modeling). Where possible, contextualize the observed residual magnitudes against typical calibration/beam uncertainties quoted in official DR6 analyses (citing Ref. [2] or the relevant DR6 papers).

## Minor issues

1.  The inventory of public DR6.02 inputs (exact map products, split identifiers, beam/passband files, auxiliary maps) is not listed explicitly, and it is not always clear which tests use night-only vs day maps (Sec. II; day/night test in Sec. IV.D–E).
    
    *Recommendation:* In Sec. II, add a concise table or bullet list of the exact DR6.02 products used (filenames or dataset IDs) for each array/split: standard vs source-free; night vs day; associated jitter_cmb beams; passbands; inverse-variance and cross-linking maps. Explicitly state which main results are night-AA only and precisely which products enter the day/night comparison (and whether masks/patches are matched).

2.  Table II appears incomplete/unclear (missing rms entries and/or formatting artifacts), which undermines its role as a quantitative summary (Table II; Sec. III.D; Sec. IV.B).
    
    *Recommendation:* Fix Table II layout in the source: ensure columns are correctly labeled and populated; either provide rms values or remove the rms column and state what summary is reported. Use explicit placeholders (e.g., “–”) only when justified, and ensure consistency with Fig. 2 and the text.

3.  The multipole ranges used for different tests (e.g., 500–1600, 500–2500, 600–2800) appear in multiple places without a single consolidated rationale and mapping to figures/tests (Sec. III.D; Sec. IV).
    
    *Recommendation:* Add a short summary (end of Sec. III.D or start of Sec. IV) listing each test, its adopted $\ell$ range, and the motivation (mask scale, estimator stability, beam-harmonization limits), so readers can quickly see which numerical conclusions apply to which $\ell$ interval.

4.  Effective frequencies ($\nu_{\rm eff}$) are used in the interpretation, but the definition/weighting used to compute them from passbands is not stated (Sec. II; Table I; Sec. IV.B).
    
    *Recommendation:* Briefly state how $\nu_{\rm eff}$ is defined (e.g., CMB-derivative weighting, source-spectrum weighting, or as provided by ACT), or cite the release documentation where this is defined, and clarify that any foreground-based back-of-the-envelope estimates depend on that convention.

5.  It is unclear whether detailed beam-split benchmarking (elevation/PWV/time/in-out detectors) was performed for all arrays used in the main comparisons or only a subset (Sec. II; Sec. IV.E).
    
    *Recommendation:* State explicitly which arrays (pa5_f090, pa6_f090, pa4_f150, pa5_f150, pa6_f150) were examined with beam-split products and summarize (even briefly) whether conclusions differ by array.

6.  Some figures (e.g., Fig. 3, Fig. 5, Fig. 6 as noted in the structured report) lack explicit uncertainty depiction or percentile ranges, making it harder to visually assess significance and compare to the narrative about empirical scatter (Sec. IV; Fig. 3, Fig. 5–6).
    
    *Recommendation:* Where applicable, add uncertainty bars/bands (e.g., per-bin scatter across split-cross combinations, or percentile envelopes) or clearly state in captions why uncertainties are omitted and how the reader should interpret the displayed curves/bars.

7.  The narrative sometimes relies heavily on the figures for multipole-dependent trends, with relatively few textual min/max or ‘shape’ descriptions (Sec. IV.A–C).
    
    *Recommendation:* Add brief textual descriptions of key $\ell$-dependent behavior for representative cases (e.g., whether residuals grow at high $\ell$, show oscillatory structure suggestive of beam mismatch, or are flat), including approximate ranges across the main analysis band.

## Very minor issues

1.  Typographical and formatting inconsistencies are present (e.g., residual HTML entities like “&lt;” instead of “<”, inconsistent hyphenation such as “sameband” vs “same-band”, and inconsistent unit/range formatting) (Sec. III–V).
    
    *Recommendation:* Proofread to remove HTML artifacts, standardize hyphenation (“same-band”, “cross-frequency”), and unify numeric/range formatting (e.g., en-dashes, consistent percent spacing, consistent GHz formatting).

2.  Heading/citation style is mildly inconsistent (capitalization/hierarchy in section headings; mixing “Ref. [x]” and author-name citations) (Sec. I–VI; References).
    
    *Recommendation:* Standardize headings and citation style to the target venue’s conventions; ensure reference entries are free of line-break artifacts.

3.  Visual/accessibility polish: some plots rely heavily on color, some legends/annotations risk overlap, and panel labels (a/b) are not consistently used (Fig. 1–6).
    
    *Recommendation:* Adopt a colorblind-safe palette with secondary encodings (markers/linestyles), add explicit panel labels, and adjust legend placement/font sizes for print readability; export figures in vector format where possible.

4.  Notation is occasionally informal (switching between $C_\ell$, ‘TT spectra’, and ‘fractional residual’ without consistently indicating binned vs unbinned quantities) (Sec. III.D; Sec. IV).
    
    *Recommendation:* Add a brief notation paragraph (e.g., in Sec. III.D) defining $C_\ell$ vs $C_b$ and the symbols used for residuals/ratios, then use them consistently throughout text and captions.


## Key statements and references

- • **The official ACT DR6 maps and beams are described by Naess et al., the DR6 power spectra and cosmological constraints by Louis et al., extended cosmological models by Calabrese et al., and component-separated products by Coulton et al., while CMB lensing analyses based on DR6 are presented by Qu et al. and Madhavacheril et al.; the present work explicitly does not reproduce these analyses but instead performs independent validation using only the public products they describe.**
  - _Reference(s):_ [1], [2], [3]

- • **The ACT DR6.02 public release provides standard temperature maps, beams (including nominal nighttime jitter_cmb main-beam transfer functions and beam-split products for elevation, precipitable water vapor, time, and in/out detector subsets), null products, component-separated maps, and passband information, which together enable reproducible split-cross pseudo-
$C_\ell$ validation tests using only publicly available data.**
  - _Reference(s):_ [1], [2], [4]

- • **Released beam-split products for the pa5_f150 array show that elevation and PWV splits produce beam variations below approximately 0.2–0.3% in $B_\ell$ for $\ell<4000$ (subpercent in power), time-split beam differences reach about 1.83% in $B_\ell$ (≈3.67% in power) by $\ell=4000$, and in/out detector splits reach about 3.95% in $B_\ell$ (≈7.91% in power) by $\ell=4000$, implying that realistic beam variations from the released products can contribute at the few-percent level in power at high multipoles but are insufficient alone to explain all residuals seen in simplified public-map comparisons.**
  - _Reference(s):_ [1]


## Mathematical consistency audit

This section audits **symbolic/analytic** mathematical consistency (algebra, derivations, dimensional/unit checks, definition consistency).

**Maths relevance:** light

The paper is primarily methodological/diagnostic and contains very limited explicit mathematics. The only numbered equation is a beam-ratio filter F_ℓ = B^target_ℓ / B^source_ℓ used for common-beam harmonization. Other quantitative statements are mostly definitional (counts of cross-spectra) or summary statistics (mean absolute fractional differences, rms differences, peak significances, χ^2/dof) that are described in words but not fully specified as formulas, limiting purely analytic verification.

### Checked items

1.  ✔ **Split-cross count within a channel** (Sec. III.A, p.2 (text: 'six independent within-channel split-cross spectra ... i<j'))
    
    - **Claim:** With four splits, the number of independent within-channel cross-spectra set_i × set_j with i<j is six.
    - **Checks:** combinatorics, definition consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** There are exactly 4 splits per channel., Cross-spectra are formed for unordered pairs of distinct splits.
    - **Notes:** For n=4 splits, the number of unordered pairs is C(4,2)=6, matching the text.

2.  ✔ **Split-cross count across two channels when excluding i=j** (Sec. III.A, p.2 (text: 'yielding twelve cross-spectra per channel pair'))
    
    - **Claim:** For a pair of channels each with four splits, forming cross-spectra with i≠j yields twelve spectra.
    - **Checks:** combinatorics, definition consistency
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** Each channel has splits indexed 1..4., All 4×4 pairings are possible, but the i=j subset (4 of them) is excluded.
    - **Notes:** There are 16 total pairings; excluding the 4 i=j cases leaves 12. (Whether excluding i=j is necessary depends on the noise-correlation model, but the counting is internally consistent.)

3.  ✔ **Beam-ratio common-beam filter** (Eq. (1), Sec. III.C, p.2)
    
    - **Claim:** A common-beam operation can be implemented by filtering harmonic coefficients with F_ℓ = B^target_ℓ / B^source_ℓ.
    - **Checks:** algebra, dimensional analysis, symbol consistency
    - **Verdict:** PASS; confidence: high; impact: moderate
    - **Assumptions/inputs:** B_ℓ are dimensionless beam transfer functions in harmonic space., The map harmonic coefficients a_ℓm are multiplied by F_ℓ to change the effective beam from B^source_ℓ to B^target_ℓ., B^source_ℓ is nonzero over the ℓ-range of application.
    - **Notes:** If observed a^obs_ℓm = B^source_ℓ a^true_ℓm, then applying F_ℓ yields a^new_ℓm = (B^target_ℓ/B^source_ℓ) a^obs_ℓm = B^target_ℓ a^true_ℓm, which is consistent. The paper does not specify regularization at ℓ where B^source_ℓ is small, but no contradiction is visible.

4.  ✔ **Beam-to-power fractional translation** (Sec. IV.E, p.3 and Fig. 5 caption, p.7)
    
    - **Claim:** A fractional beam change of ~1.83% corresponds to ~3.67% in power; ~3.95% in beam corresponds to ~7.91% in power.
    - **Checks:** algebra, sanity check (limiting/approximation)
    - **Verdict:** PASS; confidence: high; impact: minor
    - **Assumptions/inputs:** Power spectra scale as B_ℓ^2 for beam effects (i.e., multiplicative window function)., Quoted values use the small-fraction approximation Δ(B^2)/B^2 ≈ 2ΔB/B.
    - **Notes:** Using 2×1.83% = 3.66% and 2×3.95% = 7.90%, consistent with the quoted 3.67% and 7.91% (rounding). The 'subpercent power-level effects' statement for 0.2–0.3% beam variations is also consistent (≈0.4–0.6%).

5.  ✔ **Peak significance calculation (residual vs empirical scatter)** (Sec. IV.D, p.3 (text) and Fig. 4, p.7)
    
    - **Claim:** A peak residual of −0.382 with empirical split-cross scatter 0.557 corresponds to a peak significance of ~0.69σ.
    - **Checks:** algebra, definition consistency
    - **Verdict:** PASS; confidence: medium; impact: minor
    - **Assumptions/inputs:** Peak significance is computed as |residual| / (empirical scatter)., Residual and scatter are expressed in the same fractional units.
    - **Notes:** 0.382/0.557 ≈ 0.686, matching 0.69σ after rounding. However, the paper also quotes an 'expectation envelope' (0.055) that is not used in this significance; the intended definition is inferred from the numbers rather than explicitly stated.

6.  ⚠ **Definition of fractional difference/residual ΔCℓ/Cℓ** (Sec. III.D, p.2; Sec. IV and Figs. 1–4, pp.4–7)
    
    - **Claim:** The paper uses ΔCℓ/Cℓ as the main comparison statistic for ratio/residual curves and summary averages.
    - **Checks:** notation consistency, definition completeness
    - **Verdict:** UNCERTAIN; confidence: medium; impact: critical
    - **Assumptions/inputs:** ΔCℓ represents a difference between two (binned) split-cross pseudo-Cℓ estimates., Cℓ in the denominator is some reference spectrum.
    - **Notes:** The paper does not specify what Cℓ is in the denominator (e.g., first channel, second channel, average of the two, or a model), nor whether ΔCℓ/Cℓ is computed from beam-harmonized maps/spectra or includes any (approximate) mask normalization. Without these definitions, internal analytic checks of the residual algebra (e.g., symmetry under swapping channels, expected zero baselines) cannot be performed.

7.  ⚠ **χ^2/dof summaries** (Sec. IV.D, p.3; Fig. 4, p.7)
    
    - **Claim:** Reported χ^2/dof values (e.g., 0.7/5 and 0.1/5) summarize the consistency of residual curves relative to uncertainties.
    - **Checks:** definition completeness, notation consistency
    - **Verdict:** UNCERTAIN; confidence: medium; impact: moderate
    - **Assumptions/inputs:** Residual vector is binned over some bins within 600 ≤ ℓ ≤ 2800., Uncertainties come from empirical split-cross scatter, possibly treated as diagonal covariance.
    - **Notes:** No explicit χ^2 definition is provided (data vector, covariance, bin count after cuts). 'dof=5' suggests 5 bins, but binning and covariance assumptions are not stated mathematically, preventing analytic verification of internal consistency.

### Limitations

- The document contains very limited explicit mathematical content (only one numbered equation), so the audit focuses on definitional/notation consistency and small algebraic sanity checks.
- Several central quantities (pseudo-Cℓ estimator normalization, exact definition of ΔCℓ/Cℓ, χ^2 definition) are described narratively rather than as equations; where necessary, verification is marked UNCERTAIN rather than inferred.
- No checks were performed on numerical values, plots, simulations, or empirical results beyond simple algebraic consistency of stated relationships (e.g., beam-to-power scaling).


## Numerical results audit

This section audits **numerical/empirical** consistency: reported metrics, experimental design, baseline comparisons, statistical evidence, leakage risks, and reproducibility.

Executed 16 numeric audits: 15 PASS and 1 UNCERTAIN. Passed checks confirm (i) effective-frequency extrema and equality, (ii) split-spectrum combinatorics, (iii) reported extrema of cross-frequency fractional differences, (iv) rms ≥ mean-absolute sanity across comparisons, (v) within-channel scatter values lying in the claimed 1–3% band, (vi) derived peak significance for one case, (vii) χ²/dof divisions, (viii) beam-to-power small-difference consistency (≈2×), (ix) subpercent implication from beam bounds, and (x) rounding consistency between earlier values and Fig. 6 summary labels. One significance claim remains unverified due to a missing scatter input in the checked statement.

### Checked items

1.  ✔ **C1** (Page 2, Table I)
    
    - **Claim:** Effective CMB frequencies listed for the main detector arrays: pa5 f090 95.00 GHz, pa6 f090 93.42 GHz, pa4 f150 145.53 GHz, pa5 f150 147.04 GHz, pa6 f150 145.38 GHz.
    - **Checks:** range_and_extrema_check
    - **Verdict:** PASS
    - **Notes:** Checked min/max for 150 GHz subset and equality for two 90 GHz values; diff_abs is max absolute deviation.

2.  ✔ **C2** (Page 2, Section III.A (Pseudo-Cℓ Estimator))
    
    - **Claim:** For a single channel with four-way splits, the paper states there are six independent within-channel split-cross spectra of the form set_i × set_j with i < j.
    - **Checks:** combinatorics_check
    - **Verdict:** PASS
    - **Notes:** Computed comb(n,2).

3.  ✔ **C3** (Page 2, Section III.A (Pseudo-Cℓ Estimator))
    
    - **Claim:** For cross-array or cross-frequency comparisons, the paper states: 'yielding twelve cross-spectra per channel pair.'
    - **Checks:** combinatorics_check
    - **Verdict:** PASS
    - **Notes:** Computed a*b - (number of excluded i=j pairs).

4.  ✔ **C4** (Page 3, Table II)
    
    - **Claim:** Cross-frequency fractional differences table lists mean absolute fractional differences [%]: 6.80, 3.84, 5.59, 9.47 for four channel pairs.
    - **Checks:** min_max_range_check
    - **Verdict:** PASS
    - **Notes:** Checked extrema of four values; diff_abs is worst absolute deviation.

5.  ✔ **C5** (Page 3, Section IV.A)
    
    - **Claim:** Same-band cross-array agreement at 90 GHz: mean absolute fractional difference 1.94% and rms fractional difference 2.24%.
    - **Checks:** ordering_sanity_check
    - **Verdict:** PASS
    - **Notes:** Verified rms is not less than mean absolute (nonnegative deviations).

6.  ✔ **C6** (Page 3, Section IV.A)
    
    - **Claim:** 150 GHz comparison pa4 f150 vs pa5 f150: mean absolute 7.28% and rms 9.14%.
    - **Checks:** ordering_sanity_check
    - **Verdict:** PASS
    - **Notes:** Verified rms is not less than mean absolute (nonnegative deviations).

7.  ✔ **C7** (Page 3, Section IV.A)
    
    - **Claim:** 150 GHz comparison pa4 f150 vs pa6 f150: mean absolute 7.49% and rms 9.17%.
    - **Checks:** ordering_sanity_check
    - **Verdict:** PASS
    - **Notes:** Verified rms is not less than mean absolute (nonnegative deviations).

8.  ✔ **C8** (Page 3, Section IV.C; Page 6, Fig. 3 labels)
    
    - **Claim:** Within-channel split-cross TT scatter over 500 ≤ ℓ ≤ 2500: pa5 f090 1.17%, pa6 f090 1.64%, pa4 f150 2.26%, pa5 f150 2.53%, pa6 f150 1.89%. The paper summarizes this as '1–3% level'.
    - **Checks:** range_membership_check
    - **Verdict:** PASS
    - **Notes:** Checked inclusive membership within claimed bounds; diff_abs is worst bound violation (0 if within).

9.  ✔ **C9** (Page 3, Section IV.D)
    
    - **Claim:** pa5 f150 day vs night: peak fractional residual −0.382; expectation envelope 0.055; empirical split-cross scatter 0.557; resulting peak significance 0.69σ.
    - **Checks:** derived_significance_check
    - **Verdict:** PASS
    - **Notes:** Computed |peak_residual|/empirical_scatter.

10.  ⚠ **C10** (Page 3, Section IV.D)
    
    - **Claim:** pa5 f090 vs pa6 f090: peak residual −0.134; resulting peak significance 0.21σ.
    - **Checks:** derived_significance_check
    - **Verdict:** UNCERTAIN
    - **Notes:** Empirical scatter not provided; computed implied_scatter = |peak|/stated_significance.

11.  ✔ **C11** (Page 3, Section IV.D)
    
    - **Claim:** pa5 f150 day vs night: χ²/dof = 0.7/5.
    - **Checks:** ratio_computation_check
    - **Verdict:** PASS
    - **Notes:** Computed chi2/dof.

12.  ✔ **C12** (Page 3, Section IV.D)
    
    - **Claim:** pa5 f090 vs pa6 f090: χ²/dof = 0.1/5.
    - **Checks:** ratio_computation_check
    - **Verdict:** PASS
    - **Notes:** Computed chi2/dof.

13.  ✔ **C13** (Page 3, Section IV.E)
    
    - **Claim:** Time-split beam shape differences reach ∼1.83% in beam (∼3.67% in power) by ℓ = 4000.
    - **Checks:** power_vs_beam_quadratic_approx_check
    - **Verdict:** PASS
    - **Notes:** Used small-difference approximation: percent power diff ≈ 2 * percent beam diff.

14.  ✔ **C14** (Page 3, Section IV.E)
    
    - **Claim:** In/out detector beam shape differences reach ∼3.95% in Bℓ (∼7.91% in power) by ℓ = 4000.
    - **Checks:** power_vs_beam_quadratic_approx_check
    - **Verdict:** PASS
    - **Notes:** Used small-difference approximation: percent power diff ≈ 2 * percent beam diff.

15.  ✔ **C15** (Page 3, Section IV.E)
    
    - **Claim:** Elevation and PWV split-beam variations remain below ∼0.2%–0.3% in Bℓ for ℓ < 4000, corresponding to subpercent power-level effects.
    - **Checks:** implication_bound_check
    - **Verdict:** PASS
    - **Notes:** Checked that implied power-level effect upper bound is subpercent (<1%).

16.  ✔ **C16** (Page 8, Fig. 6 summary labels)
    
    - **Claim:** Fig. 6 summary labels list: within-channel 1.2%, 1.6%, 2.3%, 2.5%, 1.9%; 90 GHz cross-array 1.9%; 150 GHz cross-array 7.3% and 7.5%; cross-freq best 3.8%; cross-freq worst 9.5%. These should correspond (by rounding) to earlier reported values (1.17, 1.64, 2.26, 2.53, 1.89; 1.94; 7.28, 7.49; 3.84; 9.47).
    - **Checks:** rounding_consistency_check
    - **Verdict:** PASS
    - **Notes:** Compared each fig value to round(text_value, 1); diff_abs is worst absolute mismatch.

### Limitations

- Only the provided PDF text was available; underlying spectra, bandpowers, beam curves, and per-bin residual data were not included, preventing recomputation of most reported statistics.
- Figure graphics were not used to extract numeric values (no pixel/plot digitization), per instructions; only numbers explicitly appearing in text/tables/captions were used.
- Several checks rely on assumed conventions (e.g., power difference ≈ 2× beam difference for small fractional changes); these are approximate internal-consistency audits, not full physical validations.
- One derived-significance claim (pa5 f090 vs pa6 f090: 0.21σ) could not be directly recomputed because the required empirical scatter value was not present in the checked statement, leaving that item uncertain.
