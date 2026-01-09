# General introduction
This webpage aims at succintly describing the work I realized in private during the year 2025.
To save time, I did not include any reference nor preliminary results here, but I can provide for them on demand.

# Goals & context
Our long-term goal is not limited to finding an algorithm that emulates Artificial General Intelligence (AGI).
In addition, this AGI should be able to communicate its intentions and thoughts, and to explain its line of reasoning to humans.
For safety and ethical reasons, it should also show an interest in cooperation, as well as having consideration for life forms.
For practical reasons, it should be able to perform both theoretical and experimental research, as well as engineering in our world.

Finding such an algorithm is usually considered as an optimization problem, and as such follows the general structure:
- defining a training objective
- defining a class of trained models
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
A more pragmatic view is, that after more than 1.5 trillion of dollars spent on the scaling hypothesis by the USA alone, state of the art models are as far from AGI as before.
It must be then, that some of the choices mentioned above are misguided.
(Note that many researchers do not make these choices, so my point here is that these choices are more popular than they should be.)

That is why I started the PAGI project:
to rethink a more sound approach to AGI, taking lesson of the past efforts in deep learning, but also in artificial life and neuroevolution.

# General framework & motivation
Given that I am not interested in AGI alone, it seems best to consider not a single model, but a population of interacting embodied agents.
This way, if their virtual world is close enough from ours, they may develop a subjective experience with references close to ours, facilitating their cooperation with us.
Ethical considerations would then be easy to incorporate into their selection pressure.

# High-level strategy
<figure>
  <img width='50%' alt="run" src="https://github.com/user-attachments/assets/07661169-8e34-44d3-8149-5d2e811fd5c2" />
  <figcaption>
    <b>
      Test.
    </b>
    Two types of arrow can be seen, arrows that indicate a flow of information from one box to another and arrows that indicate the content of a box.
    Once a population of agents and a world have been initialized, they are evolved along a run through cycles.
    The state at cycle $n$ is obtained by applying iteratively a dynamic process $n$ times to the initial state.
    Note that only the controllers (artificial brains) are evolved, the bodies of the agents being kept the same.
  </figcaption>
</figure>



## Embodied setting: the virtual world
The precise training objective, trained model and training method should be tailored to the particular embodied setting we consider.
Importantly, the virtual world I consider is deterministic, has a discrete time and is Turing-complete (meaning we could build a computer in it).
I designed and impemented this world at the beginning of the year 2025.
See [this page](url) for more details about it.
Each agent is controlled by a separate computing system.
At each time step, it receives one integer-valued matrix and one string, and outputs

## Training objective
Recall that usual training objectives are the minimization of some cost function, or the maximization of some reward.
Even though it is undeniable, that if a model can solve any problem, then it must be generally intelligent, many alternatives to intelligence can yield a high performance on numerous problems.
In particular, AGI is not required to top most current benchmarks.
This motivates us to target AGI directly.
However, we do not know any function, that we can evaluate in practice, whose minimizers are AGI models.
This motivates the question:\
Given a specific setting (e.g. a population of agents in a given virtual world), what would be the observable consequences of AGI?
Said otherwise, how should these agents behave if they were generally intelligent?

We refer to such statistical properties as the prerequisites of AGI, as they should be shared by any population of AGI agents, in the chosen setting.
We can then formalize such prerequisites as particular distributions for some observables sampled from the free behavior of these agents.
Thus the training objective is, that every observable of interest should follow the identified target distribution.
This procedure can be pictured as follows:
1. define a generic property (for example, ``the more the agents knows, the faster it learns'')
2. introduce, in the chosen setting (virtual world), a finite set of observables together with target distributions, such that:
3. the property is satisfied iif every observable of the set follows its target distribution, when sampled from the free behavior of the studied agent

Let us now detail the eight properties we have identified so far, and how we chose to probe them in our chosen setting.

## Trained model


Each agent is controlled by a computing system, which is the trained model.
Since we are looking for individually intelligent agents, this model should have the capacity of emulating such intelligence.


artificial life.
This branch of AI deals with emulating evolutionary processes