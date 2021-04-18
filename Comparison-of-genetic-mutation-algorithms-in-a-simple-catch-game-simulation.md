# Comparison of genetic mutation algorithms in a simple catch game simulation

## Description
AI is used in an ever-growing variety of different fields. In order to process data efficiently, they make use of many different parameters, whose perfect values are often hard to determine. In order to find these parameters efficiently, AI's are made to teach themselves. This process is called machine learning and can go even deeper than just changing parameters. For our project, we will be using one of the machine learning techniques - genetic mutation. This is a technique where our AI has to go through many generations, letting only its successful incarnations reproduce. After the reproduction it will mutate, meaning that some of its parameters will change based on an algorithm.

This document will elaborate on the multi-non-uniform algorithm by Houck, C R. (1995) and will compare it to a simple random mutation.
The parent selection will be done in a simple straight forward way that excludes any kind of chance or evolution to ensure validation of our data.

The project used is based on a repository from Yvens Rebouças Serpa. There we have a simple game where pirates hunt boats, that hunt for treasure.
A pirate gains few points for treasures and many for a boat, while a boat gains a medium amount for treasures and dies when caught by a pirate.
In the repository, we find that both pirates and boats are mutating over the generations. For our purposes, we will cut the evolution of the boats entirely and leave them only with standard parameters in each generation, since evolving both sides would make it hard to compare the two different genetic algorithms with another. The implemented chance-based mutation for the pirates has a random chance to mutate each parameter every generation for a random percentage.

## Multi-non-uniform mutation

![](https://ibb.co/2Sg9W9W)


Resources:

Houck, C. R., Joines, J., & Kay, M. G. (1995). A genetic algorithm for function optimization: a Matlab implementation. Ncsu-ie tr, 95(09), 1-10.

Andrea Garzelli, Luca Capobianco, Filippo Nencini (2008), 9 - Fusion of multispectral and panchromatic images as an optimisation problem, Editor(s): Tania Stathaki, Image Fusion, Academic Press, Pages 223-250, ISBN 9780123725295,
https://doi.org/10.1016/B978-0-12-372529-5.00005-6.
(https://www.sciencedirect.com/science/article/pii/B9780123725295000056)