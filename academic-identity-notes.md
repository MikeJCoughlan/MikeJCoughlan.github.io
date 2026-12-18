# Academic identity notes

Working notes on how to describe my academic specialty, what the evidence says I am expert in, what I would need to become a world expert in dynamics on networks, and which jobs outside academia fit. Revised after a critical review against the website, the December 2026 CV, and my own preferences (what I enjoyed and what I have ruled out).

---

## 1. Profile: what the evidence supports

There are two honest labels, at two levels.

**Career level: industrial applied mathematics.** This is the strongest thread across the CV: MSc in Industrial Applied Mathematics (Manchester), industrial research at MACSI, six ESGI study groups (queueing, car-crash reconstruction, crowd counting, contact-lens curing, failing trading strategies, food-surplus forecasting), then Kerno and Daisy. It is a recognised discipline with its own institutions (MACSI, OCIAM, Smith Institute, ESGI), and it covers everything without stretching.

**Research level: spatial networks and dynamics on networks.** This is the work I enjoyed most:

- **Melt ponds (PhD)** — meltwater fills and spills between hollows on the ice surface, modelled as a dynamical network; anomalous percolation in the pond network.
- **Neom, commuting and the shape of cities (solo, in preparation)** — expected distance in the plane; how city shape sets expected commute distance, under Euclidean and Manhattan metrics.

The shared theme is **how geometry and connectivity shape flows in space**.

### What does not fit the network story

Earlier drafts claimed every piece of work was dynamics on a network. That was stretched:

- **Antarctic meteorites** is a continuum heat-transfer / free-boundary (Stefan) problem.
- **Animal tracks and the Wageningen work** are trajectory analysis and neural-network models of learning.
- **Daisy** is supply-and-demand forecasting.
- **Kerno** was graph analytics and root-cause analysis for microservices, plus agent benchmarking.

These are evidence of breadth as an industrial applied mathematician, not of a single network specialism. A secondary, long-running thread is **forecasting** (food surpluses 2020, the ESGI on trading strategies, Daisy).

### Suggested phrasings

1. **Short:** "Physics-trained applied mathematician working on spatial networks and dynamics on networks."
2. **Research-facing:** "Applied mathematician working on spatial networks and dynamics on networks: how geometry and connectivity shape flows, from meltwater on sea ice to commuters in cities."
3. **Industry-facing:** "Physics-trained industrial applied mathematician. I build mechanistic and statistical models of real-world systems — sea ice, animal learning, software systems, commodity markets — and currently lead forecasting as Chief Scientist at Daisy."

For academic audiences, lead with the method. For industry audiences, lead with the problems solved and their outcomes; hiring matches on those, not on methods.

---

## 2. Applied mathematics or physics?

**Physics-trained, now an applied mathematician.** This is a matter of record:

- BSc Physics, University College Cork (2013)
- MSc Industrial Applied Mathematics, University of Manchester (2014)
- DPhil Applied Mathematics, University of Oxford (2021)

The physics shows in the working style: minimal mechanistic models, physical problems (sea ice, ice ablation, glacial debris), polar fieldwork aboard the USCGC Healy, and talks such as "Neural networks as minimal models for brains and consciousness". The credentials, teaching (Networks, Mathematical Geoscience at the Oxford Mathematical Institute) and methods are applied mathematics.

### Framing by audience

- **Maths audience:** "applied mathematician working on spatial networks and dynamics on networks".
- **Physics or geoscience audience:** "physics-trained applied mathematician working on network models of geophysical flows".
- **Industry or general audience:** "I use applied mathematics and a physicist's approach to model real-world systems".

---

## 3. What would I need to be a world expert in dynamics on networks?

### Where I stand

The peer-reviewed record is thin: Nature Communications (2016, second author) and one Mathematics in Industry report. Six papers are in preparation, including both melt-pond network papers, the cities paper, and both neural-network papers. **Finishing and publishing the melt-pond and cities papers is the highest-leverage step**, more than any reading. The gaps listed below are typical-profile guesses, to be confirmed by self-audit.

### Non-negotiable foundations

- **Graph theory** — spectral and algebraic graph theory (graph Laplacians, Cheeger inequalities, expander graphs, eigenvalue bounds on dynamics)
- **Linear algebra at depth** — Perron–Frobenius, non-normal matrices (directed graphs), perturbation theory, pseudospectra
- **Dynamical systems** — ODE theory, stability, bifurcations, normal forms, invariant manifolds, chaos
- **Probability & stochastic processes** — Markov chains on graphs, martingales, branching processes, SDEs, large deviations
- **Statistical mechanics** — phase transitions, mean-field theory, Ising/Potts, percolation (critical exponents, scaling), non-equilibrium stat mech (master equations, Fokker–Planck, fluctuation theorems)
- **PDEs & continuum limits** — reaction-diffusion, hydrodynamic limits of particle systems on graphs
- **Geometric probability and spatial statistics** — expected distances, random geometric graphs, point processes (directly relevant to the cities paper)

### Core methodological toolkit

- **Random graph models** — Erdős–Rényi, configuration model, stochastic block models, exponential random graphs, random geometric and hyperbolic graphs
- **Spatial networks** — networks embedded in space, cost of distance, planar graphs, road and river networks, fill-and-spill on topography
- **Mean-field hierarchies on networks** — degree-based MF, heterogeneous MF, pair approximations, moment closure, approximate master equations
- **Spectral methods for dynamics** — synchronisation via Laplacian spectra (Master Stability Function), spectral community detection, graph signal processing
- **Canonical dynamical models** — Kuramoto synchronisation, SIR/SIS epidemics, voter/opinion dynamics, Hopfield/attractor networks, evolutionary games on graphs
- **Percolation & critical phenomena on graphs** — bond/site, k-core, explosive, anomalous, interdependent-network cascades
- **Random walks & diffusion on graphs** — hitting times, mixing times, PageRank, Laplacian dynamics
- **Numerics & simulation** — Gillespie / tau-leaping, large-scale network simulation, stiff ODE solvers, agent-based frameworks
- **Statistical inference on networks** — likelihood-based model fitting, Bayesian inference for SBM, network reconstruction from time series

### Modern frontiers

- **Temporal networks** — event-based representations, time-respecting paths, burstiness, memory (Holme, Saramäki, Masuda)
- **Multilayer / multiplex networks** — supra-Laplacian, interdependent dynamics (Mucha, Porter, De Domenico, Boccaletti)
- **Higher-order networks** — simplicial complexes, hypergraphs, dynamics beyond pairwise interactions (Bianconi, Battiston, Lambiotte); currently the field's biggest growth area
- **Adaptive / coevolving networks** — topology and state evolve together (Gross, Blasius)
- **Network control theory** — structural controllability, observability (Barabási/Liu, Motter)
- **Topological and geometric data analysis for dynamics** — persistent homology on time series, distance transforms, Mapper
- **Koopman / transfer operator methods** — linear representations of nonlinear dynamics; DMD on networks
- **Graph machine learning** — GNNs, neural ODEs on graphs, graph signal processing
- **Statistical physics of inference** — belief propagation, replica methods, message-passing algorithms (Mézard, Zdeborová)

### Self-audit

For each area ask:

1. Can I derive the central result from scratch?
2. Can I name the two or three canonical models and solve one of them?
3. Do I know who the current leading groups are and what they published this year?

If yes-yes-yes, I own it. If yes-yes-no, I have the maths but am out of touch. If no on (1), it's a hole.

### Likely gaps to probe first (guesses, not findings)

- **Rigorous probability and large deviations**
- **Non-equilibrium statistical mechanics** at the level of renormalisation, scaling theory, dynamical critical phenomena
- **Spatial networks literature** (Barthélemy and the urban-science community), given the cities paper
- **Higher-order networks**
- **Statistical physics of inference**
- **Network control theory**

---

## 4. Reading list

This list builds academic depth. It is worth doing if the research-institute or hybrid path is chosen; it does little for an industry job search on its own.

### Foundational texts

- **Newman, M. E. J.** — *Networks* (2nd ed., OUP, 2018). The field's standard reference.
- **Barrat, Barthélemy, Vespignani** — *Dynamical Processes on Complex Networks* (CUP, 2008). The canonical textbook on dynamics *on* networks.
- **Porter, M. A., & Gleeson, J. P.** — *Dynamical Systems on Networks: A Tutorial* (Springer, 2016). Short, focused, methodological.
- **Strogatz, S. H.** — *Nonlinear Dynamics and Chaos* (2nd ed., Westview, 2014).
- **Dorogovtsev, Goltsev, Mendes** — *Critical phenomena in complex networks* (Rev. Mod. Phys., 2008).

### Spatial networks and urban science

- **Barthélemy, M.** — *Spatial Networks* (Phys. Rep., 2011), and the later book *Spatial Networks: A Complete Introduction* (Springer). The bridge between the melt-pond and cities work.
- **Barthélemy, M.** — *The Structure and Dynamics of Cities* (CUP, 2016).
- **Batty, M.** — *The New Science of Cities* (MIT Press, 2013).

### Rigorous probability and large deviations

- **Durrett, R.** — *Probability: Theory and Examples* (5th ed., CUP, 2019).
- **Dembo, A., & Zeitouni, O.** — *Large Deviations Techniques and Applications* (Springer, 2010).
- **Touchette, H.** — *The large deviation approach to statistical mechanics* (Phys. Rep., 2009). The physicist's way in.
- **van der Hofstad, R.** — *Random Graphs and Complex Networks* (CUP, Vols. 1 & 2, 2017/2024).

### Non-equilibrium statistical mechanics

- **Henkel, Hinrichsen, Lübeck** — *Non-Equilibrium Phase Transitions, Vol. 1* (Springer, 2008); **Henkel & Pleimling** — *Vol. 2* (Springer, 2010).
- **Täuber, U. C.** — *Critical Dynamics* (CUP, 2014).
- **Sethna, J. P.** — *Statistical Mechanics: Entropy, Order Parameters, and Complexity* (2nd ed., OUP, 2021). Free online.
- **Seifert, U.** — *Stochastic thermodynamics, fluctuation theorems and molecular machines* (Rep. Prog. Phys., 2012).

### Higher-order networks

- **Battiston et al.** — *Networks beyond pairwise interactions: Structure and dynamics* (Phys. Rep., 2020).
- **Bianconi, G.** — *Higher-Order Networks* (CUP Elements, 2021).
- **Torres et al.** — *The why, how, and when of representations for complex systems* (SIAM Review, 2021).

### Statistical physics of inference

- **Mézard, M., & Montanari, A.** — *Information, Physics, and Computation* (OUP, 2009).
- **Zdeborová, L., & Krzakala, F.** — *Statistical physics of inference: thresholds and algorithms* (Adv. Phys., 2016).
- **Peixoto, T. P.** — *Bayesian stochastic blockmodeling* (in *Advances in Network Clustering and Blockmodeling*, Wiley, 2019).

### Network control theory

- **Liu, Y.-Y., & Barabási, A.-L.** — *Control principles of complex systems* (Rev. Mod. Phys., 2016).
- **Liu, Slotine, Barabási** — *Controllability of complex networks* (Nature, 2011).

### Graph machine learning

- **Hamilton, W. L.** — *Graph Representation Learning* (Morgan & Claypool, 2020). Free PDF.
- **Bronstein, Bruna, Cohen, Veličković** — *Geometric Deep Learning* (2021 proto-book, free online).
- **Chamberlain et al.** — *GRAND: Graph Neural Diffusion* (ICML 2021). Neural ODE view of GNNs.

### Frontiers to keep in peripheral view

- **Temporal networks**: Holme & Saramäki, *Temporal networks* (Phys. Rep., 2012).
- **Multilayer networks**: Kivelä et al., *Multilayer networks* (J. Complex Netw., 2014).
- **Koopman / DMD**: Brunton & Kutz, *Data-Driven Science and Engineering* (CUP, 2019).
- **TDA for dynamics**: Perea, *Topological time series analysis* (Notices AMS, 2019).

### Suggested order

1. Barthélemy, *Spatial Networks* review — directly feeds the cities and melt-pond papers.
2. Rigorous probability (van der Hofstad Vol. 1 + Touchette).
3. Non-equilibrium stat mech (Sethna, then Täuber selectively) — feeds the anomalous percolation paper.
4. Mézard & Montanari.
5. Battiston review on higher-order networks.
6. Graph ML and control, for literacy.

---

## 5. Jobs outside academia

### Constraints and preferences

- **Not a software engineer.** Code is a modelling tool, not the deliverable.
- **Ruled out: AI evaluation and agent benchmarking** — did not enjoy the Kerno benchmarking work. Present Kerno around graph analytics and root-cause analysis.
- **Ruled out: agri-food and dairy sector roles.** Daisy can still be presented as commodity supply-and-demand forecasting.
- **Enjoyed: the PhD and dynamics on networks**, plus spatial problems (the cities paper).
- **Seniority:** currently Chief Scientist, so pitch at head-of / principal level.
- **Location:** based in Co. Cork, Ireland, with links to the Netherlands (Wageningen) and the UK (Oxford, Manchester).

### Best fits: spatial or network modelling as the core deliverable

1. **Flood and surface-water modelling** — the strongest match. Fill-and-spill between depressions in melt-pond networks is essentially the same problem as surface-water flood modelling, so the PhD is a direct qualification. Fathom, JBA, HR Wallingford, Deltares; Ireland: OPW (flood risk), Uisce Éireann, Met Éireann; reinsurers' flood catastrophe teams.
2. **Infrastructure network modelling** — power, water and gas networks are dynamics on spatial networks. EirGrid, ESB Networks, NESO, TenneT; water-utility network modelling teams.
3. **Transport and urban modelling** — where the cities paper leads. National Transport Authority (Ireland); transport-modelling teams at Arup, Jacobs, WSP, AECOM; urban analytics at the Alan Turing Institute.
4. **Climate, weather and catastrophe modelling** — sea ice, glaciology and polar fieldwork count directly. Swiss Re, Munich Re, Verisk, Moody's RMS; Met Éireann, Met Office, ECMWF, KNMI, Marine Institute; climate-risk firms such as Fathom and Jupiter.

### Other plausible fits

- **Energy and commodity forecasting** — the Daisy and food-surplus experience transfers. Grid operators, utilities, energy traders.
- **Applied research institutes and industrial-maths consultancies** — the ESGI-generalist path. Smith Institute, Deltares, TNO, Cambridge Consultants, MACSI-linked industry work.
- **Complexity research institutes** — Complexity Science Hub Vienna, CENTAI, ISI Foundation, Santa Fe Institute. Closest to the PhD experience.
- **Epidemiological modelling** — methods overlap, domain would be new. HSE, UKHSA, ECDC.

### Weaker fits, with caveats

- **Quantitative finance** — methodologically close, but quant research is code-heavy and mid-career entry without finance experience is hard.
- **AI research labs** — the neural-network work is unpublished, so this only becomes credible once "Multi-task learning in sparse neural networks" or "Neurogenesis stabilises learning" is out.

### Role titles that fit

- **Senior / Principal / Lead Modeller** (flood, catastrophe, climate, energy, transport)
- **Hydraulic / Hydrological Modeller**, **Flood Risk Scientist**
- **Network Modeller** / **Power Systems Analyst** / **Grid Modeller**
- **Transport Modeller** / **Urban Analytics Scientist**
- **Catastrophe Modeller**
- **Forecasting Scientist** / **Head of Forecasting**
- **Senior / Principal Research Scientist** (research institutes)
- **Senior Consultant, Applied Mathematics**
- **Head of Research** / **Chief Scientist** (where the problem fits)

### Titles to filter out (SWE-shaped)

- **Machine Learning Engineer** / **MLOps Engineer**
- **Research Engineer** where the JD mentions infrastructure or production pipelines
- **Data Engineer** / **Analytics Engineer**
- **Quant Developer**
- **Software Engineer, AI** / **Member of Technical Staff**

### JD-screening heuristic

- **Skip** if the requirements lead with "strong software engineering skills", "production systems", "CI/CD", "system design".
- **Apply** if they lead with "PhD in a quantitative discipline", "mathematical modelling", "domain knowledge in X", "develop and validate models".

Deliverable word to look for: **"model"** or **"analysis"**, not **"service"** or **"system"**.

---

## 6. The tension and the plan

The enjoyable work is curiosity-driven research, which industry rarely pays for directly. Three ways to handle it:

- **A research-institute role** (Deltares, TNO, complexity institutes) where publishing is part of the job.
- **An industry role where spatial or network modelling is the core work** (flood, infrastructure, transport).
- **A hybrid:** a stable modelling job while continuing to publish — effectively the current situation, with six papers in preparation.

Whichever path, **finish the two melt-pond network papers and the cities paper**. They are the evidence for the identity wanted, and currently exist only as titles on a CV.

**Starting point:** flood modelling, where the PhD is a direct qualification rather than a transferable skill, with employers in Ireland, the UK and the Netherlands.

---

## 7. Fixes before applying

- **Kerno title** differs across CV ("Senior Data Scientist"), home page ("founding data scientist") and industry page ("head of research", present tense).
- **Daisy title** differs: CV "Chief Scientist" vs website "founding applied scientist"; the website link is broken (`htps://daisy.inc`).
- **"Software engineering"** under Areas of specialization contradicts the intended profile; keep the tools, drop the label.
- **CV PDF metadata** reads `pdftitle={Albert Einstein - vita}`.
- **Melt-pond TDA preprint**: the website title ("Topological Data Analysis Detects…") differs from the CV ("Signed Euclidean distance transform…", Offord first author).
- **Areas of specialization** is a long skills list; replace with a one-line profile.
- **CV typo**: one publication year reads "202" instead of "202-".
- For industry applications, a two-page outcomes-led résumé will work better than the academic CV.
