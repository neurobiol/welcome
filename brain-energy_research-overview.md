# The Brain’s Energy Puzzle

**An extended research overview and computational research companion**

Yashine H. Goolam Hossen, Lea Gassab and Travis J. A. Craddock
University of Waterloo | Symposium on Neuroscience Research (SoNR), December 9, 2026

This document brings together the scientific content prepared for SoNR, supplementary research, and proposed directions of the BrainEnergy programme. It is organized by scientific question. 

The aim is to investigate how the brain maintains function under energetic constraints, linking molecular biology, cellular regulation, neural dynamics, behavior, mathematics and artificial intelligence. The programme starts from conventional metabolism and energy conservation. Throughout, published biological research, exploratory analysis of real recordings, controlled synthetic experiments and proposed work are distinguished.

**Companion resources:** [Scientific references and DOI links](SONR_2026_Brain_Energy_Puzzle_References.md) · [Frequently asked questions](brain-energy_faq.md)

## Table of contents

- [Research motivation and scope](#research-motivation-and-scope)
- [Molecular and cellular energetics](#molecular-and-cellular-energetics)
- [Brain organization and information resilience](#brain-organization-and-information-resilience)
- [Mathematical models, oscillations and memory](#mathematical-models-oscillations-and-memory)
- [Behavior, attention and sensorimotor learning](#behavior-attention-and-sensorimotor-learning)
- [The energetic cost of neural computation](#the-energetic-cost-of-neural-computation)
- [Environmental noise and quantum memory](#environmental-noise-and-quantum-memory)
- [AI training and scientific reasoning evaluation](#ai-training-and-scientific-reasoning-evaluation)
- [Independent measurements and experimental design](#independent-measurements-and-experimental-design)
- [Research synthesis and next steps](#research-synthesis-and-next-steps)
- [Acknowledgements and research resources](#acknowledgements-and-research-resources)


## Research motivation and scope

### The central question

At the November 2026 Neuroconexiones meeting, the emphasis was on bringing different disciplines together to understand the brain. The SoNR presentation narrows that question to energy. 

How does the brain maintain its functional capacity, and which physical, biological and computational variables must we consider to explain that capacity? Energy efficiency should be defined relative to a particular function: achieving the same or better performance at a lower energetic cost, with appropriate constraints on timing, reliability and biological viability. Minimizing energy without regard to function is not the objective.

**Limitations:** Research framing, not an experimental finding.

### An interdisciplinary approach

The oral talk takes the work of other SoNR researchers as a starting point for possible collaboration. The idea is to connect new questions to subjects the audience already knows. Molecular energetics and cellular regulation influence neural dynamics, cognition and behavior, and those levels should not be investigated in isolation. The proposed research connections are invitations to collaboration, not assertions that these researchers have overlooked something or that our proposed models improve their existing work. Their contributions retain their own scientific credit.

**Limitations:** The links to other researchers are proposals, not claims of collaboration or validation.

### Previous research and exploratory neural recordings

Three earlier research directions motivate the current programme: graph Hamiltonian models of plasticity and unlearning; classical versus quantum-like models of real neural recordings; and phase and coupling geometry of brain states. A recurring lesson was that more sophisticated representations did not automatically produce better predictions.

The exploratory Allen Neuropixels study reports three mice, 450 black/white flashes and 131,080 spikes. The main comparison used two mice with all three regions (LGd, V1 and VISl), 48 units each and 30 test flashes per mouse. Balanced post-flash stimulus decoding averaged 98.1% for linear counts, 93.7% for linear modes and 90.3% for quantum-like/quadratic representations. At a 100 ms prediction horizon, the stimulus-time mean RMSE was 0.386 versus 0.399 for the quantum-like/complex twin and 0.400 for a constant mean. This is a small exploratory real-data study; post-flash responses may reflect sensory OFF/rebound responses, not controlled working memory. The energy proxy is not measured metabolism, and directed predictive dependence is not causal routing.

**Limitations:** Exploratory real-data pilot; small sample, no measured energy expenditure or microscopic quantum coherence.

## Molecular and cellular energetics

### VCP, metabolic regulation and cellular resilience

Firyal Ramzan, Yasmeen Alshehabi and Dale D. O. Martin investigate VCP haplotypes and gene expression in multisystem proteinopathy. CircumSpectrum (Polley et al.) provides a computational approach to inferring flux-based metabolic fingerprints from gene expression; Lin et al. study the STUB1–VCP/p97 complex and mitophagy through PINK1 regulation. These studies motivate linking protein quality control, mitochondrial function and energy allocation.

The proposed model connects genetic variation to ATP-dependent protein clearance, mitochondrial activity and compensatory cellular pathways across neurons, glia and muscle. Candidate experiments could compare protein clearance, ATP turnover and functional resilience under matched perturbations. Expression-derived metabolic fingerprints are not direct flux measurements; the combined proposed mechanism has not been validated.

**Limitations:** Proposed integration, not a validated metabolic mechanism.

### Estrogen receptors and cellular energetics

Lexi Bastone, Kaidy Orellana, Emma Bondar and Annemarie Dedek investigate estrogen receptor localization in the spinal nociceptive network. Zeng et al. study deep-learning optimization of large-scale biophysical circuit models; Negm et al. investigate dorsal-horn sensory plasticity and neuropathic pain. These motivate modeling how receptor localization, excitatory and inhibitory signaling and cellular energy availability might jointly influence function.

The conceptual model links ERα and ERβ in neurons and glial contexts with synaptic activity, cellular energy supply and consumption, and hypothetical responses. A test could combine receptor localization and electrophysiology with an independent metabolic observable. Neither cited paper directly establishes the proposed receptor–energetics connection; the proposed relationships are not measurements.

**Limitations:** Proposed integration, not a validated receptor-energy relationship.

### From atomic processes to circuit function

Aswein Senthilkumaran, Madhu Ramesh and Travis Craddock propose studying magnesium isotopes and ATP-dependent firefly luciferase in a weak magnetic field. Matthew Colbourne, Lea Gassab and Travis Craddock investigate indoleamine–microtubule interactions and associated modeled excitation states. These are complementary starting points for molecular-scale investigations. Conventional biochemical energy accounting remains essential: a candidate mechanism should be assessed through measurements of energy and function together.

**Technical details.**

Begin with conventional metabolism and quantify ATP turnover, ionic restoration, mitochondrial activity and chemical reaction rates. The V14 hidden-reservoir model obeys energy conservation: transient storage cannot sustain an indefinite net energy supply. For a molecular candidate, compare matched conditions at equivalent function and measure independently calibrated input, output and storage. Aswein Senthilkumaran, Madhu Ramesh and Travis Craddock propose a magnesium isotope and weak-field test in ATP-dependent firefly luciferase; this is an enzyme model and the abstract describes planned experiments, not a positive isotope effect. Matthew Colbourne, Lea Gassab and Travis Craddock investigate indoleamine–tubulin interactions and model excitation energies; polymerization assays and theoretical coherence predictions are different kinds of evidence. Iren Karapetyan and colleagues examine cytoskeletal changes and neuronal morphology. Charlotte Baur and Isabella Barichello, and Sunandan Tandon and colleagues, investigate membrane properties that can motivate ionic-cost experiments. None of these contributions is assumed to establish a new source of energy. The scientific question is whether conventional biochemical efficiency, molecular organization or a rigorously defined extra physical mechanism is required to explain a measured outcome.

**Limitations:** These are proposed links, not measured energy savings. No evidence here for an additional atomic energy source or genomic quantum communication.

**Sources:** BrainEnergy V14 docs/THEORY.md and docs/INSTRUMENTS.md; separate neuroimmune/spiking v7 series; SoNR 2026 abstracts P7 (p.17), L3 and L4 (p.11), L6 (p.12), L7 (p.13).

## Brain organization and information resilience

### Neuronal populations

Azevedo et al. (2009) estimated approximately 86 billion neurons in the human brain. The rounded estimates are 69 billion in the cerebellum, 16.3 billion in the cerebral cortex and roughly 700 million in other regions. Even the remaining 0.8% represents an enormous population. Counts are important constraints, but they tell us neither which cells participate in a task nor the energetic cost of that participation.

**Limitations:** Rounded estimates; not a direct measure of neuronal activity.

### From anatomy to whole-brain function

Knowing the location and individual functions of neurons is not equivalent to knowing how the whole brain operates. The thalamus, basal ganglia, hypothalamus, midbrain, pons and medulla have distinct and interacting roles. The question is how distributed processes coordinate information, regulation and energy across regions. These are broad research questions, not a claim that the listed functions are wholly unknown.

**Limitations:** Simplified illustration of brain anatomy and open questions.

### Mean firing rate and neuronal participation

Are all neurons firing at the same time? A mean firing rate can conceal heterogeneity. This first BrainEnergy simulation compares two populations with an identical mean rate of 1.2 Hz. The fraction firing at least once is evaluated as a function of observation-window length. At one second, approximately 70% of the homogeneous population and 23% of the heterogeneous population have fired.

**Technical details.**

These are Poisson-model populations with the same mean firing rate. In a one-second window, about 70% of the homogeneous population fires, compared with 23% of the highly heterogeneous population. Average firing rate alone does not tell us how many neurons participate. A silent neuron may still process information. These are synthetic models, not measured human participation rates. The scenarios use a mean rate of 1.2 Hz; exact one-second values are 69.88% and 22.62%.

**Limitations:** Poisson-model populations, not measured human neuronal participation; absence of spikes does not imply inactivity.

**Sources:** BrainEnergy V01, results/activity.csv and results/activity_mc.json; analytic curves and Monte Carlo results (200,000 neurons per scenario).

### Information organization and recovery after loss

The functional resilience observed in some people after hemispherectomy motivates a computational question. We simulated removal of half of two networks with different information architectures, then separately tested how surviving units could reorganize. The same fraction of loss can have very different consequences; adaptation only helps if the necessary information is accessible. Lower reconstruction error is better. These are computational analogies, not patient-specific models.

**Technical details.**

Both 64-unit networks initially have the same reconstruction error. Removing half the units leaves eight recoverable dimensions in the redundant network but only four in the segregated one. In a separate optimization experiment, access to complementary information reduces error by about 88%; restricted access prevents meaningful recovery. This illustrates a principle relevant to hemispherectomy, not a prediction of patient outcomes. Reconstruction errors after half removal were 0.0588 and 0.5152, respectively. Access to complementary information reduced error from 0.502748 to 0.058829 (88.3%); restricted access remained near 0.5152.

**Limitations:** This is an idealized mathematical simulation, not a clinical model of hemispherectomy or evidence that glial cells provide the missing information.


**Source:** BrainEnergy V02, `results/lesion.csv`; V03, `results/recovery.csv` and `docs/RESULTS.md`. Clinical motivation: Kliemann et al. (2019), [Intrinsic Functional Connectivity of the Brain in Adults with a Single Cerebral Hemisphere](https://doi.org/10.1016/j.celrep.2019.10.067).

### Neuronal and glial networks

Building on Professor Travis Craddock’s 2018 neuronal–glial logic model, we selected an illustrative signed, directed network. It includes neurons, astrocytes, microglia, acetylcholine, CD200, TNF, IGF1 and BDNF. Positive edges denote promoting influences and negative edges inhibitory influences. Matthew Zullo’s related work on directed network topology motivates studying the organization of interactions rather than simply counting connections.

**Technical details.**

Neurons, microglia and astrocytes are modeled alongside regulatory molecules. A positive edge means that an increase at the source is assumed to promote the target; a negative edge means that it suppresses the target. For example, neuronal CD200 and acetylcholine restrain microglial activity; activated microglia can release inflammatory cytokines such as TNF, and TNF can feed back onto microglia. The direction is biologically meaningful: reversing an arrow changes the proposed interaction. This small graph has 8 components and 12 arrows. It is a manually selected subset of Craddock et al. (2018), not a full reconstruction of the published model. The original study used logical states, not these continuous equations. The graph is a starting point for a mathematical test of directionality, not a measured neural connectivity matrix. Every retained edge was assigned the same magnitude for the first pilot. No firing rates, ATP consumption or quantum coherence were measured.

**Limitations:** Qualitative, manually selected 8-node, 12-edge literature subgraph; uniform assumed weights, not a measured connectome or metabolic model.

**Sources:** Separate neuroimmune/spiking simulation series, Original v1 script p_v1.py; m_v1.md; Craddock et al., 2018, doi:10.3389/fncel.2018.00336.

## Mathematical models, oscillations and memory

### Entropy production and biological function

If the brain were simply minimizing an abstract thermodynamic cost, a lower value would always seem preferable. Yet our classical stochastic network gives a counterexample: removing an interaction associated with biological protection lowers calculated entropy production by about 10%. The point is that a mathematical objective should not be treated as a proxy for health or efficiency without functional and energetic validation.

**Technical details.**

The control parameter is the assumed strength of all retained interactions. The calculated quantity is the stationary entropy-production rate (EPR) of a noisy classical linear model. It is obtained from the stationary covariance and probability current, not from an ATP or oxygen measurement. At gain 0.30, the intact graph gives 0.463748 model units. Removing CD200 inhibition gives 0.418093, reducing TNF outgoing effects gives 0.404506, and deleting TNF-to-microglia feedback gives 0.508516. The symmetric control stays at zero because a symmetric stable drift with isotropic noise is reversible under the assumptions of this calculation. It is not a biologically equivalent graph. All tested models are numerically stable; the stationary covariance is positive and the entropy-production calculation is nonnegative. Notice that removing a protective edge can reduce the cost. Therefore minimizing the number alone could favor a biologically undesirable configuration. A useful energy metric must be compared at equivalent biological performance, and the cost must be physically calibrated.

An important negative result is that a mathematical thermodynamic metric is not automatically a measure of healthy or efficient brain function. The reduction from 0.463748 to 0.418093 is 9.84%.

**Limitations:** Entropy-production rate is in model units, not ATP, joules or a measure of healthy function.

**Sources:** Separate neuroimmune/spiking simulation series, Original v1 script and regenerated s_v1.csv; m_v1.md.

### Directionality and the limitations of spectral diagnostics

This directed-network result complements Matthew Zullo’s topology research. Reversing every arrow leaves the singular-value gap unchanged but changes the simulated neuronal response by roughly elevenfold in magnitude. The invariance is mathematical: a matrix and its transpose have the same singular values. It does not imply equivalent dynamics.

**Technical details.**

The analysis compares the gap between the two largest singular values of the signed adjacency matrix. This was chosen as one possible diagnostic because a signed directed matrix need not have the real eigenvalues of the symmetric graphs used by Scholes. The dynamical calculation gives the real neuronal response one arbitrary time unit after a unit cytokine pulse. The intact and reversed networks have the same singular-value gap, 0.69163, because a matrix and its transpose have the same singular values. But their responses differ markedly: -0.05759 versus -0.00516. The reciprocal graph has a much smaller gap of 0.07086 and a different response. These values were calculated within the linearized oscillator equations, not from physiological recordings. A negative response is consistent with the inhibitory arrow we encoded; it does not independently verify that biology.

The mathematical lesson is important: a single spectral diagnostic can be blind to reversal of all biological arrows. We cannot import the undirected spectral-gap criterion unchanged and call it a quantum-like signature. Additional controls include reciprocal, half-flipped and CD200-off networks.

**Limitations:** Uncalibrated signed oscillator network; a singular-value gap is not a direct measure of neural function.

**Sources:** Separate neuroimmune/spiking simulation series, m_v4.md, G=0.5, spectral and impulse diagnostics.

### Spectral power and higher-order phase coupling

Consider two signals with identical power at each frequency but different relative phases. Power alone cannot distinguish the signals, whereas a higher-order phase statistic can. Power measures how much activity occurs at a frequency; phase relationships describe how oscillations are coordinated. The simulation illustrates why additional observables can matter.

**Technical details.**

Both simulated environments have exactly the same power at each of three frequency components. Their phase relationships differ: bicoherence is near zero for independent phases and one for coupled phases. Conventional power alone misses that organization. Higher-order spectral analysis could complement studies of brain oscillations, but this is a synthetic demonstration, not EEG data. The bicoherence values are 0.0001952 and 1.0, with 4,096 windows per condition.

**Limitations:** Synthetic signals with deliberately constructed phase coupling; not experimental EEG data.

**Sources:** BrainEnergy V07, results/spectral.json. Replotted from archived numerical outputs; frequency labels are generic.

### Classical restoring interactions and information retention

Pengfei Yue and Sue Ann Campbell’s work on resonance and neuronal synchrony provides a related context. In a separate classical phase-memory model, an imposed restoring interaction helps recover the information-bearing state after disturbance. This illustrates a possible dynamical principle distinct from the redundancy and accessibility experiments after simulated network loss.

**Technical details.**

A stochastic phase model starts with a stored bit, then undergoes a disturbance and noise. Restoring interactions increase information retention from 83.43% to 99.40%. The mechanism is imposed in the model; it is not evidence that this memory mechanism occurs in the brain. Weak restoring interactions gave 97.275% retention; free diffusion 83.425% and strong restoring interactions 99.4%.

**Limitations:** The memory mechanism was imposed in the model; biological memory was not measured.

**Sources:** BrainEnergy V08, results/metrics.json, memory section; 12,000 simulated initial states. No quantum assumptions.

### Classical versus quantum-like prediction

We compared quantum-like and classical mathematical representations on synthetic prediction tasks. A density representation and its equivalent classical complex-amplitude representation achieved the same error. A fitted nonlinear classical model was more accurate than either. This is a useful negative result: a representation inspired by quantum mathematics does not automatically provide a unique predictive advantage.

**Technical details.**

The comparison at rank 8 is the clearest in the separate v6 simulation series. The quantum-like density predictor and the equivalent complex-amplitude predictor both have error 0.1561. The generic real-valued linear reduction gives 0.1740, so retaining the structured complex amplitude can help compared with that baseline. But a nonlinear classical model trained on the same observations gives 0.1148. It has the same 16-real-coordinate latent state and adds one learned cubic coefficient per context, three extra coefficients in total. Thus the improvement is not simply because it uses a much larger latent state. The phase-erased model gives 0.7114; it removes off-diagonal phase terms and is a deliberately weakened ablation, not a general classical competitor. The known-equation Galerkin reference achieves 0.0934, but has privileged information. Six additional simulation draws also favored the fitted nonlinear classical model at rank eight.

The key result is negative for unique quantum-like superiority. The classical complex model is mathematically identical to the pure-state density representation; the nonlinear fitted comparator is more accurate in this task. This does not prove a universal negative result for other quantum-like models or real neural data. The full simulator generated 255 training trajectories and 180 held-out trajectories, with 60-step forecasts. At rank eight, the fitted nonlinear model has the same 16 real latent coordinates and three extra learned context-dependent coefficients. The known-equation oracle has privileged information; the phase-erased ablation is deliberately weakened.

**Limitations:** Classical simulator and synthetic trajectories; this does not rule out other quantum-like models or quantum effects in biology.

**Sources:** Separate neuroimmune/spiking simulation series, be_v1.tex, Table v6; original v6 benchmark report as displayed in chat.

## Behavior, attention and sensorimotor learning

### Anxiety, oscillations and motor performance

Pershia Norouzian and Sean Meehan investigate how anxiety and visual feedback relate to brain oscillations during motor performance. Lian et al. explore EEG connectivity, phase-amplitude coupling and neural decoding in motor observation and imagery. Cetera et al. use support vector machines to identify frequency-specific information in planning and executing grasping movements. These papers motivate looking beyond conventional spectral power. The question is whether changes in timing, phase relationships or interactions between frequencies could help distinguish states that look similar in a power-only analysis.

The proposed framework connects EEG measurements (theta, alpha and beta), time-frequency and higher-order analyses, machine learning and experiment selection. A possible study would compare power-only and phase-aware predictors on held-out participants, test controls for artifacts, and examine whether an independent metabolic measure adds explanatory value. Such a comparison is a proposed extension, not a completed analysis of Norouzian and Meehan’s data.

**Limitations:** Proposed analysis only; no new EEG or metabolic data analyzed for this proposal.

### Cerebellar timing and attention

Simran Mughal and Richard Staines investigate cerebellar neuromodulation and temporal selective attention in ADHD. Trach et al. examine temporally sensitive reinforcement learning signals in the cerebellum, and Khan et al. investigate personalized network-guided neuromodulation and working memory. These studies motivate a timing-based question: could changing when signals become accessible improve performance without increasing metabolic expenditure?

The proposed framework models visual and tactile inputs separated in time. Temporal gating, network coordination and resource allocation are competing explanations that might produce similar behavior. A proposed comparison would vary stimulation timing while controlling pulse count and amplitude, compare behavioral performance and measure an independent energetic observable. Equal stimulation exposure is not proof of equal brain energy use.

**Limitations:** Proposed extension; no demonstrated energy saving.

### Memory-efficient sensorimotor learning

Following a discussion with Professor Richard Staines, a proposal and preliminary simulations were developed on memory-efficient modeling of human sensorimotor learning. The GitHub project asks how much information about earlier practice a model needs to retain to predict later performance, and whether a quantum-inspired representation can reproduce those predictions with less predictive memory.

The proposal compares classical predictors on held-out participants before constructing a quantum-inspired representation from a fitted classical process. Predictive memory is a mathematical resource, not directly biological memory. The project documentation states that the public repository does not include the real de-identified SINAPs participant data. This is preliminary work offered as a possible collaborative project; it is not evidence of quantum information processing in the brain.

**Limitations:** Preliminary project; no evidence of biological quantum memory.

### Movement speed, accuracy and energy

Dildare Yurtsever and colleagues investigate visuomotor development in childhood using Fitts’ task. Bruening et al. (2024) study how metabolic cost and accuracy influence movement speed. Log2Motion (Miazga et al., 2026) uses reinforcement learning to synthesize biomechanically constrained movements from touch logs. Together, these motivate extending speed–accuracy models with an explicit energetic cost.

A conceptual objective could combine movement error, time and energy cost, with weights that must be justified by data. Candidate models could be compared on new movements or participants and experiments could vary target difficulty or feedback timing. Energy expended by moving the body is not the same as cerebral metabolism. A separate measure of brain energy use is needed for a claim about neural energetic efficiency.

**Limitations:** Conceptual model; movement energy is not brain metabolic energy.

## The energetic cost of neural computation

### Initial recurrent versus reciprocal comparison

The earlier six-unit spiking comparison illustrates why additional controls matter. A directed recurrent network achieves similar classification accuracy to a reciprocal control while using less estimated signaling energy. The later feedforward comparison changes the interpretation once slower integration is permitted. These are different selected comparisons, not proof of universal superiority.

**Technical details.**

The project moved away from abstract entropy flux and asked a specific neural question: can the circuit remember a brief visual stimulus after it disappears? The toy directed circuit used six units and an ATP-inspired energy budget for signaling. At gain 1.5, the directed recurrent model achieved 82.7% classification accuracy at a modeled 2.81 nJ per trial, while a reciprocal control achieved 81.5% at 3.79 nJ per trial. For these two operating points, the directed model uses about 26% less estimated energy with roughly similar accuracy. The performance metric is task accuracy, not a model coherence diagnostic. The energy estimate uses assumed activity costs; it is not measured ATP or calorimetry. Both points come from synthetic trials, not actual mouse data.

This was an encouraging early comparison, but it was incomplete. A reciprocal network is only one alternative, and it may not be the most efficient possible competitor. The next test allowed a simpler feedforward network to retain information using longer synaptic integration. That control changed the interpretation.

**Limitations:** ATP-inspired assumed signaling costs, not measured metabolism; the reciprocal network is only one comparator.

**Sources:** Separate neuroimmune/spiking simulation series, be_v1.tex, section 6.6; earlier v7 reported gain 1.5 comparison.

### Synaptic integration changes the comparison

The work of Mughal and Al-Mfarej motivates a simplified delayed-stimulus task. A classical spiking circuit must retain information about a stimulus after it disappears. Initially, recurrence looked attractive compared with reciprocal connectivity. However, a feedforward comparator with longer synaptic integration achieved better task accuracy with less estimated signaling energy. The conclusion depended on which biological timescales were allowed in the comparison.

**Technical details.**

This comparison evaluates circuit accuracy and estimated energy after choosing parameters on a separate validation dataset and testing on untouched synthetic trials. Higher accuracy and lower energy are desirable. The directed recurrent circuit with a 25 ms memory gives 81.9% and 2.82 nJ. A feedforward circuit with the same 25 ms memory gives only 63.7% at 2.44 nJ: short recurrence helps retain information. But a feedforward circuit with a longer 75 ms integration gives 84.5% at 1.74 nJ, and 150 ms gives 86.5% at 1.67 nJ. The reciprocal control gives 81.7% and 3.87 nJ. Thus the preference reverses when the feedforward comparator is allowed a more favorable integration timescale.

The result identifies a specific mechanistic trade-off: information can be preserved by recurrent activity or by slower synaptic integration. It does not establish that feedforward networks are universally better or that prolonged synaptic currents are cheap in real tissue. The energy budget is assumed, and different slow synaptic mechanisms may require more ionic restoration. This is not a quantum-like versus classical comparison; v7 used a classical spiking model. No real neural recordings were analyzed. The 150 ms feedforward configuration uses (2.82−1.67)/2.82 = 40.8% less estimated energy than the 25 ms recurrent configuration.

**Limitations:** Selected synthetic configurations with assumed event costs; long-lasting currents may carry additional ionic costs.

**Sources:** Separate neuroimmune/spiking simulation series, be_v1.tex, Table v7; v7 independently held-out synthetic comparisons.

### Molecular costs and the break-even threshold

The apparent 41% energy advantage is conditional on the assumed costs. Longer-lasting synaptic currents might require more ionic restoration and ATP expenditure. The approximate break-even range of 2.4–2.6 times the initial slow-event cost is a sensitivity result, not a measured physiological threshold. This motivates connecting Ramzan’s VCP work, Bastone’s receptor-localization work and Orellana’s synaptic-current work with molecular energy budgets.

**Technical details.**

The simple activity budget initially assigns a cost to each synaptic event. A longer-lasting current might in reality involve more ions moving across membranes, or more expensive biochemical processes. The v7 sensitivity calculation found that if a slow synaptic event costs roughly 2.4 to 2.6 times the baseline assumption, the apparent advantage of the slow feedforward configuration disappears relative to the recurrent comparison. The approximate reported break-even multiplier range is 2.4–2.6. It is not a measured biological range or confidence interval. The underlying sensitivity curves and exact coefficients could not be recovered, so only the reported interval is marked; no cost-versus-multiplier curve has been invented.

This gives us a concrete falsifiable biological target: measure or estimate integrated synaptic charge and the ATP needed to restore ionic gradients for different memory mechanisms, then compare circuits at matched decoding accuracy and delay. This is more informative than simply counting spikes. The numerical threshold is model-dependent, and the simulation does not prove that the brain uses one of the two mechanisms preferentially. It shows what missing physical measurement could reverse the conclusion.

**Limitations:** Reported model-dependent break-even range; the original sensitivity curves were unavailable and no new curve was inferred.

**Sources:** Separate neuroimmune/spiking simulation series, be_v1.tex, section 6.6; reported v7 sensitivity threshold.

## Environmental noise and quantum memory

### When protection helps and when it fails

Noise is often treated as a disturbance, but its effects depend on the system and the type of noise. In a synthetic quantum-memory comparison, a gap-protected encoding performs better than a site-encoded control under quasistatic disorder, but worse under independent Markovian noise. The finding argues for mechanism-specific testing rather than assuming that a protective architecture is universally useful.

**Technical details.**

BrainEnergy V5 examined redundancy in ideal quantum error correction: at independent erasure probability 0.2 the five-qubit code had entanglement fidelity 0.95656 vs 0.85 for a single register, but at 0.6 it fell to 0.48808 vs 0.55. V6 trained an effective gap Hamiltonian/encoding using PyTorch under quasistatic disorder. The held-out single-excitation model gives entanglement fidelity 0.889515 versus 0.836452 for site encoding. Under an untrained independent Markovian dephasing model the values are 0.686980 and 0.748293. Thus the tested protective architecture is not uniformly better. V7 also showed that an ideal exchanged quantum state can be retrieved from an environment, conditionally on its survival. A future hypothesis is that particular genomic or other molecular degrees of freedom could store or correlate information. We have no identified physical register, lifetimes or couplings. Entanglement alone cannot transmit messages; any communication proposal must specify a causal physical interaction and respect no-signalling. To test such a hypothesis, characterize candidate degrees of freedom, compare classical memory and quantum witnesses with calibrated preparation/readout and account for the energetic cost of every operation. Noncoding DNA cannot be presumed to encode a quantum channel.

**Limitations:** Synthetic quantum model with imposed encoding and decoder; no identified biological register, quantum communication, spontaneous memory, or measured energy advantage. The two noise regimes are not calibrated to equal physical noise strength.

**Sources:** BrainEnergy V5 docs/RESULTS.md; V6 docs/RESULTS.md, docs/THEORY.md and docs/EXPERIMENTS.md, results/memory.json; V7 docs/RESULTS.md.

## AI training and scientific reasoning evaluation

### Reinforcement learning for experimental selection

A reinforcement learning agent was trained to choose observations that distinguish four predefined synthetic mechanisms. Compared with random selection, the trained policy markedly improves identification. However, a greedy Bayesian planner performs slightly better. This is an important baseline comparison: learning is useful, but the algorithm should be judged against established mathematical approaches.

**Technical details.**

A trained reinforcement-learning agent selects experiments to identify one of four hidden synthetic energy mechanisms. It improves identification accuracy from 79.57% with random selection to 93.60%. Greedy Bayesian selection performs slightly better at 94.07%. RL is useful, but it does not automatically outperform an established mathematical approach.

**Limitations:** Four predefined synthetic mechanisms; not an experiment on brain tissue.

**Sources:** BrainEnergy V01, results/rl_results.json. Means across three seeds, 1,000 evaluation episodes per method per seed.

### Generalization beyond familiar mathematical laws

A miniature Transformer was trained on familiar lower-order mathematical laws and tested on unfamiliar higher-order laws. The raw model failed even when complete observations uniquely determined the answer within the supplied Boolean-law basis. An exact verifier restored recovery, but symbolic inference alone did so as well. The key distinction is between a model that fails to use sufficient evidence and a problem for which sufficient evidence does not exist.

**Technical details.**

A small Transformer trained only on lower-order interactions fails to recover unfamiliar higher-order laws, even with complete observations. Exact verification restores recovery to 100%; symbolic inference alone also achieves 100%. With incomplete observations, exact recovery is only 3.3% for the verified model. The lesson is to distinguish model bias from insufficient observations. This is not evidence for unknown brain physics. The verifier-assisted recovery with partial observations was 3.3%, whereas minimum-term symbolic inference gave 2.8%. The 100% result reflects identifiability and exact inference, not independent learned creativity.

**Additional archived details (V11):** two seeds, a 20,786-parameter decoder-only coefficient generator, 350 updates of batch size 64 per seed (44,800 total exposures), and 500 held-out histories per condition. Familiar partial recovery was 0.3% raw, 12.8% constrained and 28.6% minimum-term symbolic. Novel partial recovery was 0%, 3.3% and 2.8%, respectively. Novel full recovery was 0%, 100% and 100%. The verifier enforces compatibility with observations, not truth in an underdetermined setting. The finite supplied grammar is a controlled benchmark, not free-form discovery of physical laws. Familiar laws can overlap the training law space.

**Limitations:** Miniature synthetic Boolean-law benchmark; exact symbolic inference alone also succeeds with complete observations; not proof of unknown brain mechanisms.

**Sources:** BrainEnergy V11, results/run_17.json, results/run_29.json and docs/RESULTS.md; two seeds, 500 shared held-out histories per condition.

### False discoveries under incorrect assumptions

When a planner optimizes experiments using incomplete physical assumptions, it may select measurements that make a wrong explanation appear more convincing. In this benchmark the target effect is absent, but an unfamiliar interaction and calibration uncertainty cause both the mathematical planner and RL policy to make false discoveries in more than half of cases. Supplying the missing uncertainty to a revised mathematical planner sharply reduces false positives.

**Technical details.**

The mathematical planner and trained RL agent optimize measurement precision using incomplete physical assumptions. Under structural shift, their false-positive rates exceed 51%, compared with 29% for random design. When the correct extra uncertainty information is supplied, the calibration-aware planner reduces false positives to about 5%. This is a controlled synthetic failure, not a universal claim about AI. Nominal rates were 4.81% (random), 4.48% (planner) and 4.42% (RL); shifted rates were 29.26%, 51.82% and 51.77%, respectively. Calibration-aware planner: 5.08%.

**Limitations:** Specific synthetic model misspecification; the correction is given additional uncertainty information rather than discovering it autonomously.

**Sources:** BrainEnergy V12, results/results.json and docs/RESULTS.md; original plot results/false_positives.png. 20,000 test worlds in structural-shift condition; RL mean over three seeds. False-positive rate is conditional on the target interaction being absent. Dashed line: 5% reference.

### Evaluating justified abstention and model reliability

A scientific AI should not be rewarded only for confident answers. It must also recognize insufficient evidence and distinguish justified abstention from failure to solve a resolvable problem. In this benchmark, an always-abstain baseline scores 80.75% under distribution shift because unresolved cases dominate. The trained miniature Transformers score slightly lower on aggregate decision accuracy. This does not mean abstention is generally better; it means the aggregate metric hides the kinds of errors that matter.

**Technical details.**

V9 trained 42,816-parameter autoregressive Transformers from random initialization in PyTorch. Experiment-selection tasks used 7,000 training problems, 1,200 balanced held-out and 1,200 shifted problems, two model seeds. An initial supervised fine-tuning stage (SFT, on a small model trained from scratch) was followed by either additional supervised training or reinforcement learning with verifiable rewards (RLVR). The decision metric accepts tied optimal choices; exact scoring additionally checks status, margin and EOS. Shifted decision scores are 80.38%, 80.08% and 79.50%, respectively, compared with 80.75% for always abstaining because unresolved cases dominate this split. Familiar balanced decision scores are 89.25%, 90.67%, 89.00%, respectively; always abstaining scores 50%. RLVR did not outperform additional supervised training consistently. JAX cross-checks the exact oracle; the mathematical answer key is known for these synthetic tasks. V10 evaluated catalogue rejection and invalid answers; V11 tested unfamiliar law recovery with complete versus partial observations. The next phase is to evaluate open-weight and closed models on fixed, unseen synthetic tasks with private exact scoring keys; report resolved-case accuracy, justified abstention, false attribution, invalid formats and experimental information gain, not only average accuracy. The FIR v10.2 package stages Qwen, Gemma and GPT-OSS for local GPU experiments and exports a separate cross-model benchmark for authorized Claude, GPT or Gemini inference. No commercial models were trained or evaluated in the archived runs; no cluster results are claimed. Future work should add independent verification, robust distribution shifts, matched-compute comparisons, tool-assisted model synthesis, and human experimental review. The same principles should guide our proposed biological experiments: a useful AI scientist should identify what evidence is missing and help design a test rather than confidently invent a mechanism. This motivates collaboration across the disciplines represented at SoNR.

**Additional archived details (V9–V10):** V9 compares initial supervised training, additional supervised training and verifier-based RL, with balanced and shifted holdouts. The selection oracle reaches 100% by construction. RL shifted resolved-case recall decreased from 82.68% to 71.43%, while unresolved recall increased from 79.46% to 81.42%. V10 tests catalogue rejection: symbolic constraints eliminate invalid outputs by construction, but a unique catalogue survivor can still be a false attribution when the true mechanism is absent from the catalogue. No statistical superiority is claimed. These findings motivate separate metrics for answer correctness, abstention, false attribution, format validity and the information gained by a proposed experiment.

**Limitations:** Actual miniature Transformer training and evaluation, not a pretrained or frontier LLM benchmark. The shift contains 80.75% unresolved cases; aggregate accuracy is misleading. Larger-model FIR runs and commercial-model evaluations are prepared, not completed.

**Sources:** BrainEnergy V9 README.md, docs/RESULTS.md, docs/SCALE.md, run19/results/metrics.json and run23/results/metrics.json; V10–V11 docs/RESULTS.md; BrainEnergy_FIR_v10_2 README.md and src/cross_model.py.

### Planned evaluation of GPT, Claude and Gemini

The FIR v10.2 package provides a separate V11-style cross-model inference benchmark. Its default export creates 60 new Boolean-law problems: 20 familiar partial, 20 novel partial and 20 novel full. A fully observed law has 15 binary coefficients; partial cases provide nine of the 15 possible nonzero-input observations. The exact scoring key accepts a 15-bit coefficient string for uniquely specified problems and `UNRESOLVED` for underdetermined problems. This tests reasoning, identifiability, appropriate abstention and format compliance rather than factual knowledge. An always-abstain baseline achieves 40/60 on this particular dataset; condition-level results are essential.

The same unseen prompts should be used for every model. The scoring key must remain private. Responses can be collected manually from chat interfaces or through explicitly authorized APIs. The intended independent-prompt protocol should be distinguished from a batched chat pilot, which introduces context dependence. Record model identity, date, settings, tool access, raw outputs, missing responses and format failures. Score all expected cases, and report full-observation recovery and partial-observation abstention separately. No evaluation of commercial models has been completed in the archived work.

The FIR package also prepares separate local experiments on Qwen, Gemma and GPT-OSS using supervised and reinforcement-learning stages. Those are training experiments, not the commercial chat evaluation. Model staging, GPU memory checks, pilot execution and independent-seed replication remain necessary before reporting results.

**Source:** `BrainEnergy_FIR_v10_2/README.md` and `src/cross_model.py`.

## Independent measurements and experimental design

### Observational equivalence and instrument memory

A temporary physical energy reservoir and a memory-dependent measurement instrument can generate identical primary signals. This is a problem of identifiability: even perfectly fitted primary data do not determine which mechanism is operating. In the simulated example, an independent heat-flow observable distinguishes the two alternatives. This illustrates how scientific progress may require measuring something new, rather than merely fitting existing data better.

**Technical details.**

A physical energy reservoir and a system without that reservoir but with a memory-dependent instrument generate the same primary trace. An independent heat-flow measurement separates these two specific models. Apparent missing energy is not evidence of unknown physics. The next step is to design independent, calibrated measurements. The primary trajectories agree within 8.70 × 10⁻¹² in the reported numerical check; the equality is exact for the model transfer functions under zero-state conditions. The independent heat readout separates these particular mechanisms.

**Limitations:** Normalized synthetic linear models and a hypothetical independent heat sensor; no evidence of an actual hidden brain energy reservoir.

**Sources:** BrainEnergy V14, results/trajectory.csv and results/metrics.json; original plot results/trajectory.png. Normalized units. Both are classical synthetic models.

### Structured noise and complementary sensing

Structured fluctuations, phase coupling, frequency-dependent responses and measurement artifacts motivate designing experiments rather than only collecting more of the same signal. The aim is to use AI and mathematical models to choose complementary observables, quantify detection limits and reject alternative explanations. Work on phase-aligned stimulation and neuronal resonance provides useful experimental contexts.

**Technical details.**

V7 constructed signals with equal spectral power but different higher-order phase coupling. V8 found that a supervised classifier achieved 99.95% nominal discrimination but only 49.77% when a persistent artifact was indistinguishable from the target effect. V13 showed that a supplied ideal independent modality reduced false claims under a sample-dependent alias from 99.84% (audited model) to 4.63%; the modality was supplied in simulation, not invented or built. V14 showed identical primary traces for a hidden reservoir and instrument memory, with different time-resolved heat flow. We can therefore propose independent optical, electrical, thermal or magnetic measurements only when the candidate observable has a defined physical coupling and predicted contrast. Estimate bandwidth, sensitivity, calibration drift, sample heating, acquisition time and detection thresholds; compare matched perturbation sequences and independently characterize artifacts. Temperature is not the only descriptor of noise: temporal and spatial correlations and spectral density can matter, without implying unknown physics. Dalya Al-Mfarej and James Tung (P2) investigate phase-aligned closed-loop stimulation; Pengfei Yue and Sue Ann Campbell (L5) model resonance and synchrony. These provide complementary contexts for testing frequency and timing. The much broader idea of frequency-based self-organization or life is an exploratory mathematical question only; define persistence, information, energy and falsifiable signatures before proposing biological relevance.

**Limitations:** This is a proposed design strategy; no new detector has been built and no frequency-based life or unknown biological signal has been established.

**Sources:** BrainEnergy V7–V8 docs/RESULTS.md and docs/INSTRUMENTS.md; V12–V14 docs/INSTRUMENTS.md and docs/RESULTS.md; SoNR O2 (p.7), L5 (p.12), P2 (p.14), P7 (p.17).

## Research synthesis and next steps

### What might we be overlooking?

The sequence identifies successive gaps: firing rates versus participation; neuron numbers versus redundancy; connectivity versus direction; mathematical dissipation versus function; spectral power versus phase; representation versus nonlinear dynamics; recurrent activity versus integration time; synaptic events versus molecular costs; AI training versus unfamiliar mechanisms; experimental optimization versus incorrect assumptions; and primary measurements versus instrument limitations. None of these alone solves the brain energy puzzle. Together they motivate comparing alternatives, adding independently calibrated observations and collaborating across disciplines.

**Limitations:** These simulations illustrate insufficiency of individual models and observables; they do not show that established neuroscience cannot solve the puzzle.

**Sources:** BrainEnergy V01–V03, V07–V08, V11–V12, V14; separate neuroimmune/spiking v1, v4, v6 and v7 series.

### Priorities for the next phase

1. Compare competing neural mechanisms at matched task accuracy and delay, measuring integrated synaptic charge, ATP turnover and mitochondrial activity rather than relying solely on assumed signaling costs.
2. Test timing and phase-aware models against power-only and classical nonlinear controls on independent neural recordings. Evaluate artifacts, generalization and the energetic cost of signal processing.
3. Define candidate molecular information-storage mechanisms and their physical couplings, lifetimes and energy budgets. Treat quantum effects, genomic memory and frequency-based organization as hypotheses requiring specific falsifiable tests.
4. Design independently calibrated electrical, optical, thermal or magnetic measurements with known sensitivity to the candidate mechanism. Quantify detection thresholds and instrument memory before attributing unexplained signals to biology.
5. Evaluate scientific AI on unseen problems, uncertainty recognition, false attribution and the value of proposed experiments. Compare with exact symbolic and conventional mathematical baselines; do not confuse a high aggregate score with scientific understanding.

## Acknowledgements and research resources

The research is intended to complement existing neuroscience through collaboration, not replace colleagues’ work or take credit for it. The diverse work presented at SoNR motivates these questions, from molecular mechanisms to behavior. The theme that every researcher is relevant was also expressed through an informal reference to the television series *Person of Interest*; it was a metaphor, not scientific evidence.

Acknowledgements to the SoNR community, Professor Travis J. A. Craddock, Dr. Lea Gassab, the Quantum Neurobiology Lab, the Department of Biology and the University of Waterloo. The sensorimotor learning proposal remains an invitation to interested collaborators. The Neurobiol welcome page provides research resources and contact information. 

For the full reading list and conference abstract details, consult the [references and research resources](SONR_2026_Brain_Energy_Puzzle_References.md). For brief explanatory answers, consult the [FAQ](brain-energy_faq.md).

