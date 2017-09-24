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

A simple way to do it is to calculate the following reaction
A + B -> AB
The formation enthalpy of AB is -5 eV/atom. Yes, it is stable!

Mathematically, we can create the following plot. Let's make a scatter plot of enthalpy versus composition for each structure.

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_1.png)

If we draw a line from A to B, it defines the boundary whether the decomposition to A+B is favorable or not.
To make it more convenient, we can also make the line of AB horizontal. In this case, the y-axis exactly has the meaning of formation enthalpy! So, we shall talk about the formation enthalpy relative to A+B from now on.
- A: 0 eV/atom, 
- B: 0 eV/atom. 
- AB: -1 eV/atom. 

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_2.png)

Now, let's try to add more compounds. Suppose we have another compound AB2, which has the formation enthalpy of -0.5 eV/atom, will AB2 be stable?

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_3.png)

AB2 is definitely stable towards the decomposition to A+B. However, if we calculate another pathway of AB+B, 
it actually unfavorable (above the decomposition line of AB+B). Thus it is unstable.

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_4.png)

If we tried to add another compound A2B with a formation enthalpy of -0.8 eV/atom. What will happen?

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_5.png)

Bingo! A2B is below all possible decomposition lines. Therefore, it is a 100% stable points so far.

Therefore, the only stability criterion is that the new compounds need to be stable towards all possible decomposition pathways between any two stable substance (in this case, they are A+B, A+AB, AB+B). 

Mathematically, it simply means that all stable structures in such formation enthalpy _vs_ composition diagram
will form a convex hull.

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_6.png)

You might ask that we don't we just calculate the formation energy one by one and show the stability in a 
more straight way. Yes, it is much easier to understand if we only have a few structures under consideration.
Say, if we only consider A, AB and B above.

However, it is very likely that we need to consider much more structures with different compositions.
Therefore, the convex hull representation is more advantageous for the are following reasons:
- 1, it gives a compact view of stability if we have many structures to check simultaneously
- 2, it is mathematically easy to deal with. 

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_7.png)


## 3, How to interpreter the results?
 
## 4, Towards higher dimension (multi-component systems)