This note is planned for the condensed coffee on Sept. 29, 2017 in UNLV.

If you have any questions, please contact Qiang Zhu at qiang.zhu@unlv.edu.


## 1, Convex hull 
From time to time, we have found numerous literature presenting convex hull like phase diagram.

The formation energy for each structure is determined with respect to the most stable structure of the pure elements. To determine the ground states of a system one needs to find, as a function of composition, the ordered compounds that have an energy lower than any other structure or any linear combination of structures that gives the proper composition. This set of ground state structures forms a _convex hull_, as all other structures have an energy that falls above the set of tie lines that connects the energy of the ground states. 

Thermodynamically, the convex hull represents the Gibbs free energy of the compounds at zero temperature.

## 2, How to create the convex hull?
The above statement looks a bit awkward. Here is just some simple math.
Suppose we have a binary system, say A-B. For elemental A and B, let say 
- A has an enthalpy of -5 eV/atom, 
- B has -3 eV/atom. 
- If we find a compound with stoichiometry of AB, its enthalpy is -5 eV/atom. Will it be stable?

https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_1.png![Energy versus composition in a binary system]

A simple way to do it is to calculate the following reaction
A + B -> AB
The formation enthalpy of AB is -5 eV/atom. Yes, it is stable!

Mathematically, Let's just make 


## 3, How to interpreter the results?
 
## 4, Towards higher dimension (multi-component systems)