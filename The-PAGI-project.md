# General introduction
This webpage aims at succintly describing the work I realized in private during the year 2025.
Note that I did not include any reference here, but I know them on demand.

# Goals & context
Our long-term goal is not only to find an algorithm that emulates Artificial General Intelligence (AGI).
In addition, it should be able to communicate its intentions and thoughts, and to explain its line of reasoning to humans.
For safety and ethical reasons, it should also show an interest in cooperation, as well as having consideration for life forms.
For practical reasons, it should be able to perform both theoretical and experimental research, as well as engineering in our world.

Finding such an algorithm is usually considered as an optimization problem, and as such follows the same general structure:
- defining a training objective
- defining a class of models, among which a solution to the problem is searched for
- defining a training method

After some review of the literature, we can notice some dominant choices.
For example, the training objective is often phrased as a completion problem, where a conditional distribution has to be learned.
Then, a common belief seems to be that, if a model can solve enough instances of a problem, then it may solve the general problem.
Also, considered models are most of the time end-to-end differentiable, which allows them to be trained using gradient descent, a greedy optimization method.
Lastly, benchmarks play a central role:
people seem to believe, that (1) making progress on a specific benchmark, will lead to progress on the corresponding real-world more general problem, and (2) general intelligence will emerge as a byproduct of performance at these benchmarks.


In theory, this would be true only in very specific cases.
In practice, this strategy has been combined to the scaling hypothesis, that states, that if large enough neural networks are considered, their generalization capabilities will increase, until matching a human-level of abstract thinking.
After more than 1.5 trillion spent on this hypothesis (by the USA alone), the very same failures are observed in every state of the art model.
It seems then, that some core hypothesis is wrong.

Instead, note that humans do not rely on such heuristics:
they

## Common training objectives
It seems that