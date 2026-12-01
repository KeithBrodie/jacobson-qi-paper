# Quantized Inertia as a Boundary Correction to Jacobson's Thermodynamic Spacetime

**Author:** Keith Brodie (2026), with AI assistance (Claude/Anthropic, Grok/xAI, Gemini 4 Neon/Google)

[DOI: 10.5281/zenodo.18664800](https://doi.org/10.5281/zenodo.18664800)

> **Status Update (2026-12-01 — v5): Theoretical mechanism retired; preserved as historical record.**
>
> Subsequent empirical and theoretical auditing established that Paper 1's specific derivation and interpolating function do not survive:
> - **Saturn / Cassini falsification:** The 1/a tail of f(a) = a/(a + a₀) produces a 1.67 ppm anomaly at Saturn (Δa = a₀ ≈ 1.09 × 10⁻¹⁰ m/s², ~288 km perihelion shift over 10 yr vs. ~20 m Cassini ranging). Follow-up testing confirms *no* smooth single-variable μ(g/a₀) clears both SPARC and Cassini's Milky Way EFE quadrupole bound Q₂ = (1.6 ± 1.8) × 10⁻²⁷ s⁻² simultaneously (Desmond, Hees & Famaey 2024; Park et al. 2026).
> - **Metric locus vs. modified inertia:** Geodesic free fall and galaxy-galaxy weak lensing (Φ = Ψ, Mistele et al. 2024) rule out literal modified inertia m_i(a); f(a)a = a_N is at best weak-field spherical shorthand for a modified metric.
> - **Jacobson (1995) derivation blockers:** Boost-scaling invariance, horizon-area cancellation on both sides of δQ = T dS, and the unproved 1/6 linear-sharing ansatz block the derivation (plus v4 printed errata: T_H printed with an extra factor of c, and Eötvös composition tests misapplied to a universal shift).
> - **What survives:** The empirical scale match a₀ = cH₀/6 ≈ 1.09 × 10⁻¹⁰ m/s² (within 9% of Milgrom's 1.2 × 10⁻¹⁰ m/s² for Planck H₀; 1.5% for SH0ES) fits the 2,693-point SPARC RAR at σ = 0.1329 dex with zero fitted parameters.
>
> See `Draft-v5.md` for the full Author's Status & Self-Correction Note; the original v4 text is preserved verbatim for transparency.

## Historical Summary (Draft v4, February 2026)

Jacobson (1995) showed that the Einstein equations emerge from horizon thermodynamics, assuming all vacuum entanglement is available to the local Rindler horizon. Draft v4 proposed that this assumption fails when the Hubble horizon competes for the same entanglement, yielding the sharing function:

```math
f(a) = \frac{a}{a + cH_0/6}
```

with critical acceleration scale:

```math
a_0 = \frac{cH_0}{6} = 1.09 \times 10^{-10} \text{ m/s}^2
```

which lies within **9%** of Milgrom's empirical MOND constant (1.2 × 10⁻¹⁰ m/s²) with **zero free parameters** and matches the full SPARC radial acceleration relation (2,693 data points, 153 galaxies, σ = 0.133 dex; [Paper 4](https://doi.org/10.5281/zenodo.18677307)). As detailed in the Status Update above, the theoretical derivation and 1/a interpolating form are now retired, while the empirical a₀ ≈ cH₀/6 scale match remains open for future metric-based work.

## Files

- `Draft-v5.md` — Latest version (v5 Status & Self-Correction Note + preserved v4 text, GitHub-rendered Markdown)
- `Draft-v4.md` — Historical v4 text (2026-02-19)
- `Draft-v3.md` — Historical v3 text (2026-02-18)
- `figure1.py` — Figure generation script
- `Figure1.png` — Entanglement sharing function f(a) = a/(a + a₀)
- `LiteratureSearch.md` — Background literature survey
- `LICENSE` — CC BY 4.0

## Running the Code

```bash
pip install numpy matplotlib
python figure1.py
```

## Related Papers

1. **Paper 2:** K. Brodie, "Karlsson's Redshift Periodicity as an Efimov Spectrum" (2026). [DOI: 10.5281/zenodo.18664931](https://doi.org/10.5281/zenodo.18664931)

2. **Paper 3:** K. Brodie, "Accelerated Structure Formation from Horizon Thermodynamics" (2026). [DOI: 10.5281/zenodo.18665076](https://doi.org/10.5281/zenodo.18665076)

3. **Paper 4:** K. Brodie, "The Radial Acceleration Relation from Two-Horizon Entropy Sharing with Zero Free Parameters" (2026). [DOI: 10.5281/zenodo.18677307](https://doi.org/10.5281/zenodo.18677307)

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
