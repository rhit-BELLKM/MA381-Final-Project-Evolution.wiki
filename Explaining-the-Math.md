In evolutionary algorithms, the parent organism and child organism are related through genetic inheritance. The fitness level of an organism represents how well it performs according to a specific set of criteria or objectives. The mutation rate represents the likelihood that random changes (mutations) will occur in the genetic code of an organism from one generation to the next.

The correlation between the parent organism and the child organism can be thought of as a representation of how well the child organism will perform based on the genetic traits passed down from the parent organism. A high fitness level of a parent organism is often associated with a higher likelihood of producing offspring with high fitness levels. The mutation rate affects the genetic diversity of the population and can be used to introduce new traits into the population.

In a genetic algorithm, the parent organisms with higher fitness levels are more likely to be selected as parents for the next generation, and their genetic code is passed down to the child organism. The child organism may also undergo random mutations, which can result in new traits or variations in the genetic code. The fitness level of the child organism is then evaluated, and this information is used to guide the selection process for the next generation. The goal of the evolutionary process is to find the optimal solution for the problem being solved, which is usually reflected by the highest fitness level in the population.

## The Empty Graph
![image](https://user-images.githubusercontent.com/75048971/218196736-5309939c-bf55-46f9-8576-dfe06a906625.png)

As you can see, when the program is first started, the graph is empty and we are on the first generation. However, if I were to progress the generation further, it would illustrate how the fitness of the offspring increases depending on the fitness of the parent (as we have haploid reproduction implemented thus far) and the mutation rate, which can randomly change from generation to generation. 

## Graph w/ Default Mutation Rate - 0.1
![image](https://user-images.githubusercontent.com/75048971/218197652-664dc76e-3fc7-475e-a828-5a1fe1ede403.png)
![image](https://user-images.githubusercontent.com/75048971/218197695-c04580a9-c1c1-4284-afcf-328d38f730dd.png)

## Graph w/ Increased Mutation Rate - 0.75
![image](https://user-images.githubusercontent.com/75048971/218197508-dec19004-5408-4f9d-a847-a4f5401d18c8.png)
![image](https://user-images.githubusercontent.com/75048971/218197562-c82df9b5-5e6d-4cf7-aa93-38b50b56406c.png)

The increase in mutation rate in our code obviously causes significant changes in the fitness level of the offspring. When the mutation rate is high, there is a greater chance for random variations to occur in the genetic code of the offspring. Some of these variations may result in positive changes that increase the fitness level of the offspring, making it more adapted to its environment. The increase in fitness level is more stark when the mutation rate is high because the rate of change is much faster and more noticeable. With each new generation, the offspring's fitness level is likely to continue to increase, resulting in a more evolved and well-adapted population over time.
