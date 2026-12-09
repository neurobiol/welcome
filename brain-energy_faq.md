# The Brain’s Energy Puzzle — Frequently Asked Questions

**Symposium on Neuroscience Research (SoNR 2026)**  
University of Waterloo | December 9, 2026

This FAQ accompanies the presentation *The Brain’s Energy Puzzle*. It distinguishes computational findings, existing biological knowledge and proposed future investigations.

## Contents

1. [General questions about the brain energy puzzle](#1-general-questions-about-the-brain-energy-puzzle)
2. [Neurons, hemispherectomy and biological networks](#2-neurons-hemispherectomy-and-biological-networks)
3. [Mathematics and brain oscillations](#3-mathematics-and-brain-oscillations)
4. [Quantum and quantum-like modelling](#4-quantum-and-quantum-like-modelling)
5. [Energy efficiency and synaptic integration](#5-energy-efficiency-and-synaptic-integration)
6. [AI, machine learning and reinforcement learning](#6-ai-machine-learning-and-reinforcement-learning)
7. [LLM training and evaluation](#7-llm-training-and-evaluation)
8. [Future experiments and measurement technologies](#8-future-experiments-and-measurement-technologies)
9. [Five key questions](#9-five-key-questions)

## 1. General questions about the brain energy puzzle

**What exactly is the brain energy puzzle?**  
How the brain maintains its remarkable functional capacity within a relatively limited energy budget.

**What is your main finding?**  
Our simulations show that overlooking even one biological variable can substantially change our conclusions.

**Are you suggesting that current neuroscience is wrong?**  
No, I am suggesting that existing approaches could be complemented by investigating additional variables.

**Are you proposing an alternative source of energy in the brain?**  
Not at this stage. We are investigating how known energy resources may be organized and utilized more efficiently.

**How do you define energy efficiency?**  
Achieving the same or better functional performance with less energy expenditure.

**Does the brain always minimize energy consumption?**  
Not necessarily. It must also maintain accuracy, adaptability, stability and survival.

**What is novel about your research?**  
We investigate how missing mechanisms and measurement limitations can change conclusions about biological efficiency.

**Is your work theoretical or experimental?**  
The results presented today are mainly computational, supported by existing biological literature and related exploratory analyses of neural recordings.

**Have you solved the brain energy puzzle?**  
No, but we have identified several specific questions that could help us address it experimentally.

## 2. Neurons, hemispherectomy and biological networks

**Are only 23% of our neurons active at any given time?**  
No, that percentage comes from a particular simulated population, not measurements of the human brain.

**Can neurons process information without firing?**  
Yes, subthreshold electrical activity and intracellular processes can also contribute to information processing.

**Why did you use 1.2 Hz?**  
It was an illustrative model parameter to compare populations with identical mean firing rates.

**Does your simulation explain hemispherectomy recovery?**  
No, it illustrates how information redundancy and accessibility could contribute to functional recovery.

**What does complementary information mean?**  
Information that the surviving units need to access to reconstruct what was previously available.

**What does the 88% reduction represent?**  
A reduction in reconstruction error in our computational model, not an improvement measured in patients.

**Is neuronal plasticity insufficient?**  
In our model, plasticity cannot reconstruct information that is completely inaccessible.

**Why did you include glial cells?**  
Because neurons depend on interactions with other cells for regulation, metabolism and normal functioning.

**How did you construct the neuronal-glial network?**  
We selected a subset of biological interactions from Professor Craddock's published model.

**Are the interaction strengths biologically realistic?**  
They are simplified assumptions at this stage and require experimental calibration.

## 3. Mathematics and brain oscillations

**What is entropy production?**  
It quantifies irreversibility in a physical or mathematical system.

**Why would lower entropy production not be better?**  
Because reducing a mathematical cost can also remove an interaction that serves an important biological function.

**Did you calculate actual thermodynamic energy consumption?**  
Not in that simulation. We calculated entropy production in model units.

**What do you mean by phase relationships?**  
How the timing of different oscillations relates to one another.

**How can two signals have the same power spectrum but contain different information?**  
They can have identical frequency amplitudes but different relationships between their phases.

**What is bicoherence?**  
A measure of phase coupling between frequency components.

**Is cross-frequency coupling already studied in neuroscience?**  
Yes. Our objective is to investigate its potential contribution to information processing and energy efficiency.

**Did you demonstrate this with real EEG recordings?**  
Not in this particular simulation. It illustrates what conventional power analysis can overlook.

**Can this help investigate anxiety?**  
Potentially, by identifying changes in phase relationships that conventional power measurements might miss.

## 4. Quantum and quantum-like modelling

**Are you suggesting that the brain is a quantum computer?**  
No. We are testing whether particular quantum or quantum-like mechanisms offer explanatory advantages.

**What is the difference between quantum and quantum-like?**  
Quantum-like mathematics can describe information processing without requiring physical quantum coherence.

**Why use quantum-like mathematics in neuroscience?**  
It provides alternative ways to represent correlations, memory, interactions and contextual dependence.

**Why did the classical model perform better?**  
Its nonlinear dynamics captured features that our tested quantum-like model did not.

**Does that invalidate quantum biology?**  
No. It only shows that this particular quantum-like model was not the best explanation for this task.

**Why present negative results?**  
They help us eliminate insufficient explanations and identify more promising directions.

**How can quantum coherence survive in the warm brain?**  
That remains a mechanism-specific experimental question involving interactions, timescales and environmental noise.

**Can the environment protect quantum information?**  
Under certain conditions, yes, but our simulations show that protection depends on the noise mechanism.

**Have you demonstrated quantum memory in biological tissue?**  
No. Our current results demonstrate possibilities within controlled mathematical models.

**Could DNA or RNA store quantum information?**  
It is an exploratory hypothesis, but we have not identified or experimentally validated such a mechanism.

**Can quantum entanglement transmit information between cells?**  
Entanglement alone cannot transmit messages; a physical communication mechanism would still be required.

## 5. Energy efficiency and synaptic integration

**How did you calculate the energy consumption of your networks?**  
We used assumed ATP-inspired costs associated with neuronal and synaptic signaling events.

**Did you actually measure ATP consumption?**  
No, the energy values presented are model-based estimates.

**What is a recurrent network?**  
A network in which information can circulate through feedback connections.

**What is a feedforward network?**  
A network in which information progresses through successive layers without recurrent feedback.

**What is synaptic integration time?**  
The timescale over which a synapse retains and integrates the effects of incoming signals.

**Why would longer synaptic integration save energy?**  
It could preserve information without requiring as much repeated neuronal signaling.

**What does the 41% energy reduction mean?**  
Our longer-integration feedforward model used 41% less estimated energy than the selected recurrent model.

**Does this mean feedforward networks are better?**  
No. Their relative efficiency depends on the task, timing and underlying biological costs.

**Where does the 2.5-times threshold come from?**  
It is the approximate model-dependent cost at which the predicted energetic advantage disappears.

**Is that threshold biologically realistic?**  
We do not know yet. That is precisely what we would like to investigate experimentally.

**How could you experimentally verify this?**  
Measure synaptic currents and their associated metabolic costs while comparing circuits at similar functional performance.

**Are you accounting for mitochondrial metabolism?**  
Not explicitly in these network simulations, but incorporating it is an important next step.

**Why investigate molecular processes?**  
Because the energetic cost of network activity ultimately depends on underlying cellular and molecular mechanisms.

## 6. AI, machine learning and reinforcement learning

**How exactly are you using AI?**  
To select informative experiments, compare competing mechanisms and evaluate whether available evidence supports a conclusion.

**Why use reinforcement learning?**  
It allows a model to learn which experimental decisions are most informative through feedback.

**What was the reward in your reinforcement learning model?**  
It rewarded successful identification of the underlying simulated mechanism.

**Why did Bayesian selection perform better?**  
The candidate mechanisms were predefined, making Bayesian inference particularly suitable for this task.

**If Bayesian inference works better, why continue developing AI?**  
We want to investigate problems where the mechanisms themselves are not fully known in advance.

**Did AI discover any new physical laws?**  
No. We tested whether it could recover unfamiliar mathematical laws from synthetic observations.

**Why did the Transformer fail completely?**  
Its training was restricted to simpler interactions, and it failed to generalize to unfamiliar higher-order interactions.

**How did mathematical verification achieve 100%?**  
The complete observations uniquely identified the correct law within the tested mathematical space.

**Why did verification fail with incomplete information?**  
Multiple explanations remained consistent with the available observations.

**What is the difference between prediction and understanding?**  
Different mechanisms can generate identical predictions, so predictive accuracy alone does not establish the underlying mechanism.

**Can AI generate genuinely new hypotheses?**  
Potentially, but those hypotheses must be independently verified and experimentally tested.

**Can AI replace experimental scientists?**  
No. It can help scientists decide which experiments are most informative.

## 7. LLM training and evaluation

**Did you train your own AI models?**  
Yes, we trained miniature Transformer models from scratch using PyTorch.

**How large were your models?**  
Our scientific reasoning experiments used models with approximately 21,000 to 43,000 parameters.

**Why use such small models?**  
They allow controlled and reproducible investigations of specific reasoning and generalization failures.

**Did you use JAX as well?**  
Yes, we used JAX to independently cross-check parts of the mathematical evaluation.

**What is reinforcement learning with verifiable rewards?**  
Training a model using rewards derived from answers that can be objectively verified.

**Did reinforcement learning improve the Transformer?**  
Not consistently compared with additional supervised training in our benchmark.

**What is distribution shift?**  
When the conditions encountered during testing differ from those encountered during training.

**Why did always abstaining outperform the trained models?**  
Most cases in that shifted test set were unresolved, making overall accuracy a misleading evaluation metric.

**How would you improve the evaluation?**  
Separately measure correct answers, justified abstention, false discoveries and experimental information gain.

**Have you tested Claude, GPT or Gemini?**  
Not yet within this formal benchmark. Cross-model evaluation is part of our planned next phase.

**Will these results apply to large language models?**  
That is an open question which we intend to investigate using larger models.

**How can we prevent AI hallucinations in science?**  
By combining independent verification, uncertainty assessment and experiments capable of disproving proposed explanations.

**What would an ideal AI scientist do?**  
Recognize what it does not know and identify the experiments needed to find out.

## 8. Future experiments and measurement technologies

**What experiment would you perform next?**  
Simultaneously measure neural performance, synaptic activity and metabolic expenditure under different integration timescales.

**Why introduce independent measurements?**  
Because different mechanisms can produce identical signals in a single measurement channel.

**What is instrument memory?**  
When previous inputs influence the instrument's current output, potentially creating a misleading signal.

**What does the heat-flow graph demonstrate?**  
Two mechanisms that appear identical under one measurement can become distinguishable under another.

**Have you discovered hidden energy storage in the brain?**  
No, the simulation demonstrates how such a hypothesis could be distinguished from an instrumental artifact.

**Does noise always destroy information?**  
No. Its effects depend on its structure, correlations and interactions with the system.

**What do you mean by structured noise?**  
Variability that has temporal, spatial or frequency-dependent correlations rather than being entirely independent.

**What new instruments would you develop?**  
Calibrated combinations of electrical, optical, thermal or magnetic measurements, depending on the mechanism being tested.

**Have you built these instruments?**  
Not yet. We are developing the theoretical requirements for informative measurements.

**How could my research contribute to yours?**  
Your experimental expertise could help us identify realistic mechanisms, constrain our models and validate their predictions.

## 9. Five key questions

**What is your actual contribution to neuroscience?**  
Identifying overlooked variables and developing computational approaches to determine which mechanisms and measurements deserve further investigation.

**Have you demonstrated that the brain uses quantum mechanisms?**  
No. We have identified conditions under which particular quantum models may or may not offer advantages.

**Are your energy savings experimentally measured?**  
No. They are model-based predictions that motivate specific experimental measurements.

**What makes your AI approach different?**  
We are not only evaluating whether AI can find correct answers, but whether it can recognize insufficient evidence and identify what needs to be investigated next.

**What is the most important message of your presentation?**  
Perhaps the answer is not simply in developing more sophisticated models, but in identifying what we have overlooked and learning how to measure it.
