# Comparison of genetic mutation algorithms in a simple catch game simulation

## Description
AI is used in an ever-growing variety of different fields. In order to process data efficiently, they make use of many different parameters, whose perfect values are often hard to determine. In order to find these parameters efficiently, AI's are made to teach themselves. This process is called machine learning and can go even deeper than just changing parameters. For our project, we will be using one of the machine learning techniques - genetic mutation. This is a technique where our AI has to go through many generations, letting only its successful incarnations reproduce. After the reproduction it will mutate, meaning that some of its parameters will change based on an algorithm.

This document will elaborate on the multi-non-uniform algorithm by Houck, C R. (1995) and will compare it to a simple random mutation.
The parent selection will be done in a simple straight forward way that excludes any kind of chance to ensure validation of our data.

The project used is based on a repository from Yvens Rebouças Serpa. There we have a simple game where pirates hunt boats, that hunt for treasure.
A pirate gains few points for collecting treasures and many for a boat, while a boat gains a medium amount for collecting treasures and dies when caught by a pirate. Treasure floats in the Ocean openly.
In the repository, we find that both pirates and boats are mutating over the generations. For our purposes, we will cut the evolution of the boats entirely and leave them only with standard parameters in each generation, since evolving both sides would make it hard to compare the two different genetic algorithms with each other. The implemented chance-based mutation for the pirates has a random chance to mutate each parameter every generation for a random percentage.

### Screenshot of the game
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/game.png]]

## What is going to be compared
We will be comparing the non-uniform mutation under the use of different shape parameters.
At the first stage, we will be comparing their trend lines of the minimal, maximal and average points throughout the generations, as well as their average minimal, maximal and average points in total.

In the second phase, I will be testing the winning implementation against the pre-implemented mutation. I will keep the pre-implemented mutation non-deterministically and make a series of simulations, to avoid getting circumstantial data.

Here I will compare the best worst and average outcomes in points for both mutation forms. This will be done by comparing their trends and averages of total points.


## Multi-non-uniform mutation

The Multi-non-uniform mutation uses the non-uniform mutation not on just a single random parameter, but on all of them.
The formula that is applied to each parameter every generation is:

[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/formula.png]]

besides the information displayed here, we also have to note that **ai** and **bi** are boundary values for the min and max value of the parameter.
This has a 50-50 chance of either increasing or decreasing the parameter value. As for how it does that, I will begin with taking a look at the function graph **f(G)**.

### Function Graph with b=2
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/function_b2.png]]

### Closeup function Graph with b=2
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/function_b2_close.png]]

### Function Graph with b=3
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/function_b3.png]]

### Closeup function Graph with b=3
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/function_b3_close.png]]

As you can see we have a standard exponential graph at our hands, which is parable-like with positive b and goes from positive infinity to negative infinity when b is negative. Furthermore, we can note that the extreme value changes happen before and after the generations, that we are looking at.
This is because **f(G)** is only supposed to give us a non-uniform distribution of numbers between 0 and 1 while getting closer to 0 with each generation. We will notice that with higher **b** and lower **r1** we will approach 0 a lot faster.

So now that we understand the function, let's have a look at the rest of the formula.
**xi +** shows only that we are indeed modifying the last value of the parameter and not simply making up a new one.
the **bi - xi** makes sure that if we already have a high value, we will not be adding much more, but if we have a low value, we have a good chance of changing the value drastically. Likewise **ai + xi** does the same for the lower spectrum.
The function **f(G)** multiplies the result of the change by a number between 0 and 1 as we have already discovered. As we begin with our evolution, we want to test out a variety of different values, so we mainly need values close to 1 from our function. But as we Advance in the evolution we already have found our strong genes, so we can try to adjust them more finely over time, thus we require values closer to 0 from our function. But we want to avoid the function becoming 0 because that would nullify mutation. From this we can take away that we should not choose a high parameter **b**, since higher **b** means hitting 0 faster.
From testing out different **b** in the graphing calculator I decided that a reasonable value for **b** must be between 0.5 and 3 since everything above would render too many generations without further evolution.

### Note
I also made another version of the formula for min values below 0, that are not covered by the base formula. The adjusted formula is for the decreasing formula and based on Andrea Garzellis(2008) research: **xi + (ai - xi)* f(G)**
This was necessary since I discovered that without this, every parameter with the negative lower boundary would opt to maximize itself over the generations disregarding whether that is good or bad. For example, the pirates began dancing with one another since their interest in each other was maximized instead of minimized.

## Determining Generation parameters
Since the project only implements lower boundaries for most of the parameters, I will have to add most of the upper boundaries and the missing lower ones. To do this I monitored the values for a few simulations and added about ~20% extra for the boundaries.

With this, I started testing with the non-uniform mutation for good parameters in the test environment. For the random values, I am using deterministic random values so that all versions are working under the same conditions. I used the shape parameter **b = 2**. I first ran quick 10 generation tests and adjusted boundaries and made a deterministic environment by replacing all random calls with seeded system random calls from class variables. In all of the following, I already adjusted the boats to be generated with the same parameters and in the same amount every generation. Their positions are deterministically random, so not every generation looks the same but every **generation i = generation j where i==j** in different simulations.

### Note
I did not make the multiple-choice decision on how the boats and pirates act deterministically. This is because I do not want the simulation to be convoluted by an unlucky selection of seeds and do want to see whether the algorithms can hold their learning curves stable even though there is some randomness involved. Furthermore, this makes it more valuable to run multiple simulations and find out how big the differences are. With this, I can also prove that the AI learns and evolves stable even under slightly random circumstances.

Next, I started 100 generation tests to further test the used boundaries and see whether my deterministic approach holds true for more generations. The idea here is not that it has to be the same for every simulation, but that the trend should stay roughly the same. This worked out, but I found that there are some semi-random events happening too often, such as pirates hugging each other instead of hunting for boats/treasure, which is why I adjusted weights and made the variant of the non-uniform mutation for **r1 < 0.5**.

I discovered that increasing the number of boats from 30 to 60 and the simulation time from 5 to 6 seconds also increases the stability of the simulation data over multiple simulations, leaving less room for randomness and making the output data bigger in size, which helps in determining growth more precisely.

# Comparing different b
All of the following Graphs are going to have the following:
* Red data for the maximum value in each generation
* Blue data for the minimum value in each generation
* Yellow data for the average value in each generation
* a trend line for each color
Since my basic theory was that **0.5 <= b <= 3** the first 3 tests use 1, 2 and 3 as values for **b**.

With the described setup I ran 3 tests for each different b value over 500 generations each
The resulting graphs are:

### Graph over 500 generations with b=1
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b1.png]]

### Graph over 500 generations with b=2
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b2.png]]

### Graph over 500 generations with b=3
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b3.png]]

As you can see 1 is the winner if we look at the evolution trend, but if we consider the average amount of points over the entire 500 generations 3 actually comes out at the top with 2 following closely. Another interesting fact is that 2 seems to be trying to minimize the gap between highest and lowest points and distribute points evenly throughout all of the pirates. But since I do not want to build a communistic pirate society I will be making new tests with 0.5 and 1.5 against 1. My reasoning is that I can still compare the average data, but overall I am more interested in finding whether the learning ability is greater compared to the random mutation.

### Graph over 500 generations with b=0.5
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b05.png]]

### Graph over 500 generations with b=1.5
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b15.png]]

The 0.5 Graph has a great learning curve but low average values. It has a steady but slow learning curve beginning with quite low values and climbing slowly.
1.5 as a value has a more subtle learning curve for the maximum values but has better average values over the generations and better starting values.
Furthermore, the minimum and average learning curves show a promising increase.
Based on these circumstances I tried the last test with 1.25 for the value, hoping for a compromise between the learning curve of **b=1** with the good learning curves and **b=1.5** with the great average values.

### Graph over 500 generations with b=1.25
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b1.png]]

As you can see the results of the tests are what I was deducing. This also means that we can conclude that a higher b will give us better starting values and over 500 generations more average points, while a lower b will give us a better increase over time, but lower values at the start, giving us lower average points over the 500 generations.

Because 1.25 and 0.5 are both interesting in their own regards I already started the tests for the random mutation algorithm to gather data on better min and max values for the different ship parameter. I found that the weight values are way more efficient when they get a maximum at 50 and still keep a negative minimum of -10, while I logically deduced that all of the minimum parameters for sight and speed are way too low as well since being only able to look in a 1-degree angle for few centimetres, is the same as being blind and would never be relevant data. With the new parameters, I tested my two contestants for **b** (0.5 and 1.25) and their individual strengths stayed the same, but the maximum would not go up anymore. Furthermore, it even falls down in the case of 1.25. With these results, 0.5 is the clear winner and will be challenging the random mutation.

### b = 0.5 with after min and max parameter optimization
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b05_test2.png]]
### b = 1.25 with after min and max parameter optimization
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/graph_b125_test2.png]]

## Comparing the two mutations forms

To compare the two forms I will be performing 10 tests each and make Graphs out of them. I will compare their trends and their average points over the 500 generations and a simplified Graph to view growth within a specific time frame.

Both use the same parameter configuration and the environment is still being created deterministically.

### average multi-non-uniform mutation over 10 simulations of 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/NU_mutation_over10gen.png]]

### simplified average multi-non-uniform mutation over 10 simulations of 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/NU_mutation_over10gen_simplified.png]]

### average data for the multi-non-uniform mutation of all simulations over 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/NU_mutation_over10gen_averages.png]]

### average random mutation over 10 simulations of 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/random_mutation_over10gen.png]]

### simplified random mutation over 10 simulations of 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/random_mutation_over10gen_simplified.png]]

### average data for the random mutation of all simulations over 500 generations
[[https://github.com/Cellerworld/SmartBoats/blob/unity2020.2/Assets/Data/images/random_mutation_over10gen_averages.png]]

As we can see the learning trend in the random mutation is actually better than the one of the multi-non-uniform mutation. The minimum, average and maximum points are growing mostly evenly and in a steady manner. But this is only at first glance. Looking at the data more closely you can determine that the multi-non-linear mutation finds its maximum values in the first few generations and afterwards it only optimizes distribution, meaning that the minimum values and with them the average grow. This may be slower than the random mutation, but because the initial top values are so high from the beginning the overall points gathered by the pirates are higher over the entire evolution. In the simplified graph, we can even see that the multi-non-uniform mutation is more stable in its evolution and holds up its growth until the end, while the random mutation starts losing efficiency in the last generations.

Furthermore, the non-uniform variant has the highest max, min and average values overall, meaning that at its smartest point it was smarter than the random mutation at its smartest point.

## Conclusion
The data can be explained by the nature of the algorithms. Since the random mutation mostly depends on selecting previously successful parents and copying them with little difference, it makes sense that it has its ups and downs but overall keeps a clean evolution until it found the "optimal parents" and then it starts losing efficiency. 
The non-uniform mutation on the other hand tries to check different extremes at the beginning, thus finding optimal values early on for singular pirates and then slowly closing in on optimal overall distribution. This is because of our **f(G)** which starts off with values close to 1 and shrinks to values close to 0 later on.

We can conclude that the multi-non-uniform mutation is working a lot faster and gives a better result, but needs a lot of preparation work to determine useable parameter and it is harder to interpret than the random mutation. Especially if we are trying to optimize our AI in a specific way. 

## Resources:

Houck, C. R., Joines, J., & Kay, M. G. (1995). A genetic algorithm for function optimization: a Matlab implementation. Ncsu-ie tr, 95(09), 1-10.

Andrea Garzelli, Luca Capobianco, Filippo Nencini (2008), 9 - Fusion of multispectral and panchromatic images as an optimisation problem, Editor(s): Tania Stathaki, Image Fusion, Academic Press, Pages 223-250, ISBN 9780123725295,
https://doi.org/10.1016/B978-0-12-372529-5.00005-6.
(https://www.sciencedirect.com/science/article/pii/B9780123725295000056)