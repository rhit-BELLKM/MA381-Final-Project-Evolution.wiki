## Organism - organism.py
This code implements a class Organism which represents a biological organism. The class has several attributes: fitness, mutations, mutation rate, fitness history, and a GUI object. The Organism class also has several methods to perform actions, such as reproducing, mutating, and returning a string representation of the organism.

The reproduce method creates offspring by either using haploid or diploid reproduction. In haploid reproduction, the offspring's fitness is equal to the parent's fitness. In diploid reproduction, the offspring's fitness is the average of the two parent's fitness. The mutate method adds mutations to the organism's fitness by using a normal distribution with mean 0 and standard deviation equal to the mutation rate. The __repr__ method returns a string representation of the organism, including its fitness, mutations, and mutation rate.

## Application - application.py
The code creates a GUI using the tkinter library to display the simulation of an organism's evolution over generations. The GUI contains a graph to display the history of the organisms' fitness, a button to reproduce the organism, buttons to calculate average fitness and reset the graph, display labels for generation, fitness, mutations, mutation rate, and entries to update mutation rate.

The code imports classes from the tkinter library, matplotlib library, and the organism module. The Organism class is not defined in this code, but it's used in the Application class which subclasses tk.Frame.

The Application class contains all the GUI components, including labels, buttons, entries, and a graph. The components are packed and displayed in the GUI window. The create_widgets method sets up all the components and their behavior. The reproduce method reproduces the organism and updates the fitness history and the update_mutation_rate method updates the mutation rate of the organism.