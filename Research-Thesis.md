Evolving the processes that build and train computational systems

1. Motivation

Most machine learning research treats the methods used to construct and train a system as predefined choices.

Researchers select an architecture, choose an optimizer, define an objective, configure the training procedure, and evaluate the resulting model. Improvements usually come from changing individual components or adjusting their parameters.

This leaves a broader question largely unexplored in conventional workflows.

Can the methods used to construct and train computational systems themselves be subject to evolution?

brut investigates this question through evolutionary computation.

Rather than limiting the search to model parameters, the project explores how mutation, selection, and recombination can be applied to architectures, learning procedures, system configurations, and computational structures.

2. Central hypothesis

The central hypothesis is that evolutionary search can discover useful configurations, structures, and procedures that are difficult to obtain through manual design or conventional parameter optimization.

The object of evolution is not necessarily the model itself. It can also be the process used to construct, configure, or train that model.

This creates several distinct research directions.

3. Research scope

3.1 Network architectures

Investigate whether evolutionary search can discover effective neural network structures.

Research areas include:

- Multilayer perceptrons
- Convolutional neural networks
- Layer configurations
- Network depth and width
- Activation functions
- Architectural combinations

3.2 Learning procedures

Investigate whether the rules governing how a model learns can themselves evolve.

Research areas include:

- Parameter update rules
- Learning rates
- Optimizer configurations
- Training schedules
- Loss functions
- Combinations of learning components

The longer-term objective is to move beyond selecting an optimizer from a predefined list and investigate whether useful learning procedures can emerge through repeated variation and evaluation.

3.3 LLM worker systems

Investigate the evolution of systems composed of multiple model workers.

Research areas include:

- System prompts
- Worker configurations
- Thinking budgets
- Worker combinations
- Task allocation
- Multi-worker execution structures

The objective is to determine whether evolutionary search can find more effective ways to distribute and execute tasks across workers.

3.4 Quantum circuits

Investigate the evolution of circuit structures and configurations through simulation.

Research areas include:

- Circuit topology
- Gate configurations
- Circuit composition
- Task-specific circuit evaluation

4. Methodology

brut uses an iterative evolutionary process.

1. Initialization
   
   Generate an initial population of candidate solutions.

2. Evaluation
   
   Execute candidates against a defined task and measure their performance.

3. Selection
   
   Select candidates according to their measured performance.

4. Mutation
   
   Introduce changes to existing candidates.

5. Recombination
   
   Combine components or properties from existing candidates.

6. Next generation
   
   Use the resulting candidates to form the next population.

7. Recording
   
   Preserve candidate configurations, evaluation results, and evolutionary lineage.

The process repeats until a defined stopping condition or computational budget is reached.

5. Experimental evidence

The project has produced several concrete experimental results.

Experiment| Result
MLP evolution| 99.25% validation accuracy on a spiral classification task
CNN evolution| 62 candidates evaluated across 5 generations
Learning algorithm evolution| Initial benchmark failed across 3 independent seeds, with repeated convergence towards linear learning
LLM worker cascades| 2,704 real-model worker calls completed
Inference infrastructure| Approximately 40x higher throughput in a documented Ollama to vLLM migration on H200 hardware
Quantum circuits| Positive control successfully passed

These results demonstrate that different evolutionary search spaces have been implemented and explored.

They do not establish that evolutionary search consistently outperforms conventional approaches. In particular, the learning algorithm experiments expose an unresolved problem: the search has not yet produced a successful result across the tested independent seeds.

6. Evaluation principles

A candidate should not be considered better simply because it performs well in the environment in which it evolved.

Experiments should distinguish between improvements on the search task and improvements that hold under independent evaluation.

Relevant measurements include:

- Task performance
- Computational cost
- Number of candidate evaluations
- Training and execution time
- Performance across independent random seeds
- Generalization to previously unseen tasks or data
- Stability of results
- Reproducibility

Where applicable, evolved solutions should be compared against manually designed baselines and conventional optimization methods under comparable computational budgets.

7. Research questions

The project is organized around the following questions.

Search capability

Can evolutionary search discover solutions that conventional parameter tuning does not find?

Representation

How should architectures, learning procedures, and computational systems be represented so that they can be meaningfully modified and recombined?

Generalization

Do improvements discovered on one task transfer to other tasks?

Efficiency

When does evolutionary search justify its computational cost?

Emergent structure

Can repeated selection and recombination produce useful structures that were not explicitly designed beforehand?

Reproducibility

Can the same findings be reproduced across independent runs and evaluation environments?

8. Long-term objective

The long-term objective is to investigate evolution as a general method for improving the processes used to build computational systems.

This means moving beyond the question of which model performs best and investigating how the structures, procedures, and configurations behind these systems can be discovered through experimentation.

A particularly ambitious direction is the evolution of learning procedures that can improve how subsequent systems are trained.

This is a research objective, not an established capability.

9. Current status

brut is an experimental open-source research project.

The framework already supports several different experimental directions, but the results vary. Some experiments have produced measurable performance, while others have exposed limitations in candidate representation, search behaviour, and evaluation.

The immediate priority is to establish reliable benchmarks, improve the evolutionary search process, and determine where it provides measurable advantages over conventional methods.

The central hypothesis remains open to being disproved.

That is precisely what the experiments are intended to establish.