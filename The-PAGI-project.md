# General introduction
This webpage aims at succintly describing the work I realized in private during the year 2025.
To save time, I did not include any reference nor preliminary results here, but I can provide for them on demand.

# Goals & context
Our long-term goal is not only to find an algorithm that emulates Artificial General Intelligence (AGI).
In addition, it should be able to communicate its intentions and thoughts, and to explain its line of reasoning to humans.
For safety and ethical reasons, it should also show an interest in cooperation, as well as having consideration for life forms.
For practical reasons, it should be able to perform both theoretical and experimental research, as well as engineering in our world.

Finding such an algorithm is usually considered as an optimization problem, and as such follows the general structure:
- defining a training objective
- defining a class of models, among which a solution to the problem is searched for
- defining a training method

After some review of the literature, we can notice some dominant choices:
The training objective is often phrased as a completion problem, where a conditional distribution has to be learned.
Then, a common belief seems to be that, if a model can solve enough instances of a problem, then it may solve the general problem.
Also, considered models are most of the time end-to-end differentiable neural networks.
Their differentiability allows them to be trained using gradient descent, a greedy optimization method.
The choice of the class of neural networks is often justified by the universal approximation theorem, and by the massive parallelization it enables during training.
These models have also a huge number of parameters, which is motivated by the so-called scaling hypothesis:
if a model has enough parameters, its generalization capabilities will increase, until matching a human-level of abstract thinking.
Lastly, benchmarks play a central role:
people seem to believe, that (1) making progress on a specific benchmark, will lead to progress on the corresponding real-world more general problem, and (2) general intelligence will emerge as a byproduct of performance on these benchmarks.

Let us now notice, that most 2025 state of the art models show the same cases of failure as the very first convolutional neural networks.
A plethora of works can be invoked to support this, but this is not my role here.
A more pragmatical observation is, that after more than 1.5 trillion of dollars spent on the scaling hypothesis by the USA alone, state of the art models are as far from AGI as before.
It must be then, that some of the choices mentioned above are misguided.

That is why I started the PAGI project:
to rethink a more sound approach to AGI, taking lesson of the past efforts.
For the most part, this project belongs to the intersection between two branchs of AI, that have been vastly underrated with respect to deep learning:
artificial life and neuroevolution.
However, I draw also on work in deep learning.

# General framework & motivation
Given that I am not interested in AGI alone, it seems best to consider not a single model, but a population of interacting embodied agents.
This way, if their virtual world is close enough from ours, they may develop a subjective experience with references close to ours, facilitating their cooperation with us.
Ethical considerations would then be easy to incorporate into their selection pressure.

## Training objective
Recall that usual training objectives are minimizing some cost function, or maximizing some reward function.
Even though it is undeniable, that if a model can solve any problem, then it must be generally intelligent ; many alternatives to intelligence can yield a high performance on numerous problems.
In particular, AGI is not required to top most current benchmarks.
This motivates to target AGI directly, instead of considering it as a property that should emerge from some high score.
However, we do not know any function, that we can evaluate in practice, whose minimizers are AGI models.
This motivates the alternative considerations:
1. even though we do not know what AGI is, we may know what are some of its prerequisites
2. in a specific setting (e.g. a population of agents in a given virtual world), we may formalize such prerequisites as target distributions of some observables of the free behavior of these agents
3. then the training objective is, that every observable of interest should follow the identified target distribution

## Trained model


Each agent is controlled by a computing system, which is the trained model.
Since we are looking for individually intelligent agents, this model should have the capacity of emulating such intelligence.


artificial life.
This branch of AI deals with emulating evolutionary processes