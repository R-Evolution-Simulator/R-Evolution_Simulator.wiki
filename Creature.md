## General behaviour
Every tick (unit of measurement of time), every creature search in the portion of world composed by 7x7 chunks around itself, where it should go (considering the quantity of food in every chunk e its distance from it). When it arrives to the destination, it eats, increasing its energy and decreasing the food present. Every tick the creatures lose a certain quantity of energy, which is proportional to their energy.

## Reproduction
Reproduction is random between two creature who are in a portion of the world of 7x7 chunks. In particular, if two creatures have got enough energy they reproduce, creating a new creature who has got similar characteristics.