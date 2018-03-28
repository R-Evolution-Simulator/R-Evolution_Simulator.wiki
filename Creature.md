A Creature is an inhabitant of our virtual world, which evolves, reproduces, interacts with the other creatures and dies.

## General behaviour
Every tick (unit of measurement of time), every creature search in the portion of world composed by 7x7 chunks around itself, where it should go (considering the quantity of food in every chunk e its distance from it). When it arrives to the destination, it eats, increasing its energy and decreasing the food present. Every tick the creatures lose a certain quantity of energy, which is proportional to their energy.

## Reproduction
Reproduction is random between two creature who are in a portion of the world of 7x7 chunks. In particular, if two creatures have got enough energy they reproduce, creating a new creature who has got similar characteristics. During the reproduction, parents lose a certain quantity of energy, which they give to they child.

## Causes of death
The death of creature can be caused by three factors:
* Old age: the maximum age is calculated at birth according to a random number with Gaussian trend with mean equal to 1000 tick and standard deviation of 200 tick.
* Temperature: every creature has its own genotype considering its capability of resisting to the temperature (comparable to the presence of fur). In particular there are three different kinds of alleles: a dominant one (N), without particular characteristics; two recessive alleles (l and c), respectively adapt to live in a hot climate and in a cold one. The possible genotypes are homozygous (NN, ll and cc) or heterozygous (Nl, Nc, lc). Genotypes NN, Nl, Nc, and lc correspond to the phenotype N, which is adapt to live in moderate climates and die easily in extreme conditions (hot and cold).