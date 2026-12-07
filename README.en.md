# Semiconductor Quantum-Dot Spin-Qubit Model (Loss–DiVincenzo Proposal)

- Date: 2026-12-07 18:10 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

One core question of solid-state quantum computing is how to find a qubit that can be manufactured with semiconductor-industry processes while offering long coherence, addressability, coupling and readout. In 1997, Daniel Loss (University of Basel, Switzerland) and David P. DiVincenzo (then at IBM Research; now director of the Institute of Theoretical Nanoelectronics at the Peter Grünberg Institute, Forschungszentrum Jülich, and professor at the Institute for Quantum Information, RWTH Aachen University) proposed the Loss–DiVincenzo scheme: encode a qubit in the spin-up/spin-down state of a single excess electron confined in a semiconductor single-electron quantum dot, and implement two-qubit gates by purely electrical gating of the exchange interaction through the tunneling barrier between neighboring dots. The scheme circulated as preprint cond-mat/9701055 in 1997 and was formally published in Physical Review A 57:120–126 in 1998.

Around the same time, in The Physical Implementation of Quantum Computation (Fortschritte der Physik 48:771–783, 2000), DiVincenzo formulated the DiVincenzo criteria that the quantum-information field has since adopted: a scalable physical system with well characterized qubits; initialization to a fiducial state; long relevant decoherence times much longer than gate operation times; a universal set of quantum gates; qubit-specific measurement; plus two communication requirements (interconversion of stationary and flying qubits, and faithful transmission of flying qubits).

On the experimental side, in 2005 Petta, Johnson, Taylor, Laird, Yacoby, Lukin, Marcus, Hanson and Gossard demonstrated coherent manipulation of the two-electron singlet–triplet spin state in a GaAs double quantum dot (Science 309:2180–2184): state preparation, coherent control and projective readout were achieved; T2* was about 10 nanoseconds, limited by hyperfine interactions with the GaAs host nuclei; using spin-echo pulses to suppress hyperfine dephasing, a two-spin coherence time T2 above 1 microsecond was observed, along with a roughly 180-picosecond √SWAP operation. Silicon-based (Si/SiGe, Si-MOS) and isotopically purified silicon devices have since become the main directions for this route, in order to reduce the nuclear-spin bath noise.

Recognition: Loss and DiVincenzo were named 2025 Clarivate Citation Laureates in Physics for proposing the Loss-DiVincenzo model for quantum computing, using electron spins in quantum dots as qubits. Loss additionally received the 2005 Humboldt Research Prize, the 2010 Marcel Benoist Prize, the 2014 Blaise Pascal Medal in Physics from the European Academy of Sciences, the 2017 King Faisal International Prize in Science (shared with Laurens Molenkamp), and the 2024 E-MRS Czochralski Gold Medal; DiVincenzo held an Alexander von Humboldt Professorship in 2011. As of this repository creation, neither has received the Nobel Prize in Physics.

## Proposition

This repository registers the direction as an open proposition and claims no completed theorem proof: in semiconductor quantum dots, can single-electron (or two-electron singlet–triplet) spin encoding yield high-fidelity, error-correctable, scalable spin-qubit arrays that satisfy the DiVincenzo criteria (scalable, initializable, decoherence times far longer than gate times, universal gate set, measurable). The formal target is left as an open placeholder in Topic.lean (candidateStatement : Prop := True, theorem candidate closed by sorry).

## Expected Contribution

If the route continues to be verified experimentally and in engineering: solid-state quantum processors could be built with mature semiconductor nanofabrication and gate-control processes; silicon spin qubits offer prospects for nuclear-spin noise control and integration density; the electrically gated exchange interaction provides a local, independently switchable coupling mechanism for two-qubit gates. Theoretically, the scheme together with the DiVincenzo criteria serves as a benchmark for evaluating other solid-state qubit routes.

## Applications and Manufacturing (brief)

- Substrates: GaAs/AlGaAs heterostructure two-dimensional electron gases were the early demonstration platform; the current mainstream push is toward Si/SiGe and Si-MOS quantum dots, with isotopically purified silicon in some studies to reduce the nuclear-spin bath.
- Fabrication: split-gate or planar gate structures confine a single electron in the two-dimensional electron gas; micromagnets enable all-electrical addressable spin control; the exchange barrier is modulated by gate voltages.
- Applications: scalable solid-state quantum processors, spin-charge readout and coupling, spin-qubit arrays aimed at fault-tolerant quantum computing; competing in parallel with superconducting transmon and neutral-atom-array routes.

## Limits and Risks

- The 2025 Nobel Prize in Physics was awarded to the superconducting quantum circuit hardware route (John Clarke, Michel H. Devoret, John M. Martinis). This topic concerns the theoretical scheme and criteria framework for semiconductor quantum-dot spin qubits, a different physical route, and should not be conflated with the superconducting route.
- Spin qubits remain limited by nuclear-spin bath, charge noise and micromagnet stray fields; the qubit count, gate fidelity and error-correction break-even point needed for scaling have not yet been fully achieved on this route.
- Nobel-worthy status is a selection judgment based on public research heat, citation impact and existing milestones; it is not a prize prediction, and this repository does not claim original scientific results.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; lake build is not guaranteed to pass, and the sorry in Topic.lean does not represent a completed proof.

## References

1. Loss, D.; DiVincenzo, D. P. Quantum computation with quantum dots. Phys. Rev. A 57(1), 120–126 (1998). Preprint: https://arxiv.org/abs/cond-mat/9701055 ; DOI: https://doi.org/10.1103/PhysRevA.57.120
2. DiVincenzo, D. P. The Physical Implementation of Quantum Computation. Fortschritte der Physik 48(9–11), 771–783 (2000). arXiv: https://arxiv.org/abs/quant-ph/0002077 ; DOI: https://onlinelibrary.wiley.com/doi/10.1002/1521-3978(200009)48:9/11%3C771::AID-PROP771%3E3.0.CO;2-E
3. Petta, J. R. et al. Coherent Manipulation of Coupled Electron Spins in Semiconductor Quantum Dots. Science 309(5744), 2180–2184 (2005). https://www.science.org/doi/abs/10.1126/science.1116955
4. Clarivate. Clarivate Unveils Citation Laureates 2025 (Physics). https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
5. University of Basel, Department of Physics — Daniel Loss profile. https://physik.unibas.ch/en/persons/daniel-loss/
6. University of Basel, Quantum Condensed Matter Theory and Quantum Computing group — Loss CV. https://www.quantumtheory.physik.unibas.ch/people/loss/

## Repository Structure

- README.md: the Chinese summary.
- README.en.md: the English version aligned section by section with the Chinese text.
- Topic.lean: Lean 4 open-proposition stub (namespace NobelDaily).
- lakefile.toml: Lean project configuration; default target and library name NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores build artifacts.
- CHANGELOG.md: release notes (bilingual).

## License

Code and text in this repository are released under the Apache-2.0 license; facts and referenced literature remain the copyright of their original authors and publishers.

## Honesty Note

This repository is a candidate-topic survey and formal placeholder; it stores or submits no credentials (token, password). The Nobel-worthy label is only a public-heat and impact judgment; the cloud has no Lean toolchain or Mathlib cache, so compilation is not guaranteed; sorry marks an open goal, not a completed proof.
