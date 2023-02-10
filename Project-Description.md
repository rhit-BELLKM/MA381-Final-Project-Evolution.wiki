## Project #4: Evolution
The development of the theory of (biological) evolution is one of humankind’s crowning achievements, but its
fundamental mechanisms are often misunderstood. Randomness plays a key part in the process, and so the goal
of this project is to build a toy model to simulate evolution, and to run some simulations on it. This project
will have less mathematical theory than the rest, but will require very clear explanations of your model and its
assumptions, clearly communicated output data, in graphical form or otherwise, a nontrivial amount of coding,
and a certain amount of understanding of basic biology.

**What to do**: Build a probabilistic model to simulate the evolution of an organism. A lot of the details are up
to you (but of course you need to explain what these details are and how you’re implementing them!), but your
model should include at a minimum the following fundamental evolutionary mechanisms:
* Each organism has a quantifiable (reproductive) fitness level;
* There is a reproduction mechanism (haploid or diploid, it’s up to you);
* There is heredity – the fitness of the offspring is generally positively correlated with the fitness of the parent(s);
* There are mutations that cause randomness in the transmission of fitness from parent to child – that is, a child’s fitness level is not exactly the same as its parent’s;
* These mutations are, on average, deleterious – that means that the average fitness of a child is less than that of its parent;
* There is differential reproductive success as a function of fitness: fitter individuals will produce (on average) more offspring.

With all of these mechanisms in place, with the right set of parameters, the average fitness of a population will tend
to increase – even though mutations tend to decrease fitness – because the fitter offspring will have more offspring
of their own and pass down their (relatively) fitter genes. Describe your model, identify some key parameters, and
track the evolution of the average fitness of the population as you run some simulations. Ultimately you should
find a set of parameters and a time-scale where the average fitness of the population (usually) increases, while
still respecting the above requirements. Upload your code to Moodle so that I can play with it too!
