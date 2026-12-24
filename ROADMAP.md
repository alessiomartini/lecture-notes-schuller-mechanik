# Roadmap

## Setup
- [x] Repo skeleton (preamble, build, transcripts tool, empty main.tex)
- [x] Download captions / audio, run `tools/transcripts.py`
- [x] Pilot: first chapter written and compiled

## Parte I: TP-1 Mechanik (ch. 1-23)
- [x] Ch01 L01 Bird's-eye view
- [x] Ch02 L02 Topological manifolds
- [x] Ch03 L03 Differentiable manifolds
- [x] Ch04 L04 Tangent spaces
- [x] Ch05 L05 Tensors and tensor fields
- [x] Ch06 L06 Connection fields (Zusammenhangsfelder)
- [x] Ch07 L07 The powdery, creased, smooth, round sphere
- [x] Ch08 L08 Newtonian kinematics
- [x] Ch09 L09 Absolute space: a very useful inertial-system fiction
- [x] Ch10 L10 Newtonian dynamics
- [x] Ch11 L11 Newtonian gravitational interaction
- [x] Ch12 L12 The two-body problem
- [x] Ch13 L13 Lagrangians and action functionals
- [x] Ch14 L14 Calculus of variations and the Lagrangian of a particle
- [x] Ch15 L15 Several particles
- [x] Ch16 L16 Constraints on configurations
- [x] Ch17 L17 Practical calculation of prototypical systems
- [x] Ch18 L18 Legendre transformation
- [x] Ch19 L19 Hamilton's equations
- [x] Ch20 L20 Flows in phase space
- [x] Ch21 L21 Symmetries and conserved quantities
- [x] Ch22 L22 General relativity: kinematics
- [x] Ch23 L23 General relativity: dynamics of matter and spacetime

## Parte II: Port-Hamiltonian systems (ch. 24-28)
- [x] Ch24 arXiv:2012.01818 Port-Hamiltonian modeling of ideal fluid flow I
- [x] Ch25 arXiv:2012.01827 Port-Hamiltonian modeling of ideal fluid flow II
- [x] Ch26 arXiv:2103.02277 Geometric and energy-aware decomposition of the Navier-Stokes equations
- [x] Ch27 arXiv:2111.08439 Energetic decomposition of distributed systems with moving material domains
- [x] Ch28 arXiv:2607.20740 High-resolution decomposition of canonical Hamiltonian systems (with Krhac)

## Idee
- [ ] HTML version of the notes with collapsible examples/proofs (not possible in a PDF)

## Decisioni e cose provate

## Content review (formulas recomputed, statements and references checked)
- Chapters reviewed so far: all (1-28), 2026-12-24. Slips of the lecturer or of the papers are corrected in square brackets, slips of the notes directly.

## Log
- 2026-12-24: content review started; cross-references to the other sets corrected.
- 2026-12-24: content review finished for all 28 chapters; every finding checked against the text (and the transcript where in doubt) before correcting.
- 2026-12-22: layout back to A4, one column: no right column, examples/proofs inline, course notes (grey) and history (brown) as real PDF comments (margin icon, text in popup); scroll build dropped; abstract says how the notes were made.
- 2026-12-13: full build (build.py all) of ch1-28 + appendix: main.log without Overfull, errors or undefined references (the Sources-table Overfull warnings reported earlier do not occur any more, nothing to fix); build/book.pdf has 47 long pages.
- 2026-12-12: chapter 28 written (arXiv:2607.20740, Krhac-Schuller: trivial port-Hamiltonian reformulation, splitting/merging maps along M=Q_1x...xQ_N, bundle sum with overlapping bases, high-resolution storages, Dirac structure D_N and maps mu_n/sigma_i, refinement into D_omega_n, D_i and D_int; added not in the paper and marked: proofs of the inverse/rank statements, energy property, N=2/N=3 example; paper slips flagged in course notes: sum range and variable names in D_int, r<=2, x_{i_r} typos, domain of the storage curves, condition (b) not operational).
- 2026-12-12: chapter 27 written (arXiv:2111.08439, moving material domains: Reynolds transport port, nested manifolds and partial trace, second representation of the moving port for no-slip, incompressible viscous fluid on a moving domain, rigid body on SE(3), FSI interconnection and wrench; paper slips flagged in course notes: valence convention, sign of the viscous term in (35), boundary pairings and sign in (38)-(39), f_d3 typo, torque formula).
- 2026-12-12: chapter 26 written (arXiv:2103.02277, port-Hamiltonian Navier-Stokes: tensor-valued stress, exterior covariant derivative, off-shell/on-shell balance, bulk and shear resistive ports, D_NS, Ricci Laplacian, thermodynamics appendix); paper slips flagged in course notes (Table 3, R_kappa vs nabla v, boundary rows of D_NS, Ricci identity needs div v=0, "closed implies Ric nonzero").
- 2026-12-12: chapter 25 written (arXiv:2012.01827, port-Hamiltonian ideal fluid flow II: isentropic and adiabatic compressible flow via internal-energy storage and the interconnection maps, incompressible flow with the pressure as Lagrange multiplier; paper slips flagged in course notes).
- 2026-12-12: chapter 24 written (arXiv:2012.01818, port-Hamiltonian ideal fluid flow I: forms, advected quantities, semi-direct product, Lie-Poisson and Stokes-Dirac structure of the kinetic energy); misprints of the paper flagged in course notes; background on differential forms added as a reminder (not in the paper).
- 2026-12-12: chapters 20-21 verified against the transcripts (no content missing; build clean).
- 2026-12-12: chapter 22 written (relativistic spacetime, signature, cones and time orientation, particles, black hole/wormhole/time machine, light clock and proper time); numbers of the twin ticks and some Hawking/Schwarzschild history marked not checked.
- 2026-12-12: chapter 23 written (observers and simultaneity, electromagnetic field strength, actions of particles and fields, Einstein-Hilbert action and Einstein equations, three tests, cosmology and Friedmann equations, Big Bang); metric form, Friedmann equations and Maxwell prefactor reconstructed from garbled captions and marked [?].
- 2026-11-29: tools/whisper*.py imports decode/transcribe from yt-transcripts/whisper_core.py; checked on a 30 s clip (distil-large-v3): output identical to the old script.
- 2026-11-29: raw captions/whisper output moved here from lecture-notes-schuller-courses/materials/raw (materials/transcripts/raw); transcripts.py reads only its own folder; outputs byte-identical.
- 2026-11-29: tools/transcripts.py imports the shared core from the private repo yt-transcripts (clone it next to this repo); regenerated transcripts and videos.tex byte-identical.
- 2026-11-22: chapters 18-19 written (Legendre transformation: envelope picture, three-step definition, involution theorem, several variables, Hamilton function in a chart; Hamilton's equations: cotangent bundle and its atlas, musical isomorphism, regular Lagrangians, Hamilton function, lift of curves, derivation of Hamilton's equations from Euler-Lagrange; the Legendre portrait anecdote is marked not checked; the converse of the theorem is noted as not discussed in class); chapters 16-17 written (constraints on configurations, push-forward, Lagrangian with constraints; five-step algorithm with pendulum and double pendulum, EL equations of the double pendulum recomputed and added as 'not said in class'); chapters 14-15 written (calculus of variations, Euler-Lagrange equations, Lagrangian of a particle; several particles, configuration space); fixed the mangled \frac in ch12 that broke the build; chapters 12-13 written (two-body problem; Lagrangians and action functionals); transcripts.py reads the shared captions (lecture-notes-schuller-courses, C4); chapters 1-11 written (Bird's-eye view, Topological manifolds, Differentiable manifolds, Tangent spaces, Tensors and tensor fields, Connection fields, The powdery/creased/smooth/round sphere, Newtonian kinematics, Absolute space, Newtonian dynamics, Newtonian gravitational interaction); ch01 history boxes reduced to "as said in class (not checked)" (written from the German captions, in English).
- 2026-11-21: repo creato
