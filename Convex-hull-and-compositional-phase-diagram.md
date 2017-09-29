This note is planned for the condensed coffee on Sept. 29, 2017 in UNLV.

If you have any questions, please contact Qiang Zhu at qiang.zhu@unlv.edu.

Suggesting papers:
- 1, Zhang W.W., Oganov A.R., Goncharov A.F., Zhu Q., Boulfelfel S.E., Lyakhov A.O., Stavrou E., Somayazulu M., Prakapenka V.B., Konopkova Z. (2013). 
Unexpected stoichiometries of stable sodium chlorides. 
Science 342, 1502-1505.
http://science.sciencemag.org/content/342/6165/1502

- 2, Zhu L, Liu H, Pickard, C.J, Zou G-T, Ma Y, (2014)
Reactions of xenon with iron and nickel are predicted in the Earth's inner core
Nature Chemistry 6, 644–648
http://www.nature.com/nchem/journal/v6/n7/full/nchem.1925.html

## 1, Convex hull 
From time to time, we have found numerous literature presenting convex hull like phase diagram.

The formation energy for each structure is determined with respect to the most stable structure of the pure elements. To determine the ground states of a system one needs to find, as a function of composition, the ordered compounds that have an energy lower than any other structure or any linear combination of structures that gives the proper composition. This set of ground state structures forms a _convex hull_, as all other structures have an energy that falls above the set of tie lines that connects the energy of the ground states. 

Thermodynamically, the convex hull represents the Gibbs free energy of the compounds at zero temperature.

## 2, How to create the convex hull?
The above statement looks a bit awkward. Here is just some simple math.
Suppose we have a binary system, say A-B. For elemental A and B, let say 
- __A__ has an enthalpy of -5 eV/atom, 
- __B__ has -3 eV/atom. 
- If we find a compound with stoichiometry of __AB__, its enthalpy is -5 eV/atom. Will it be stable?

A simple way to do it is to calculate the following reaction
A + B -> AB
- __A__: -5 eV/atom, 
- __B__: -3 eV/atom.
- __AB__: -10 eV/2atom

The formation enthalpy of __AB__ is -1 eV/atom. Yes, it is stable!

Mathematically, we can create the following plot. Let's make a scatter plot of enthalpy versus composition for each structure.

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_1.png)

If we draw a line from __A__ to __B__, it defines the boundary whether the decomposition to A+B is favorable or not.
To make it more convenient, we can also make the line of AB horizontal. In this case, the y-axis exactly has the meaning of formation enthalpy! So, we shall talk about the formation enthalpy relative to A+B from now on.
- __A__: 0 eV/atom, 
- __B__: 0 eV/atom. 
- __AB__: -1 eV/atom. 

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_2.png)

Now, let's try to add more compounds. Suppose we have another compound __AB2__, which has the formation enthalpy of -0.5 eV/atom, will __AB2__ be stable?

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_3.png)

__AB2__ is definitely stable towards the decomposition to __A+B__. However, if we calculate another pathway of __AB+B__, 
it actually unfavorable (above the decomposition line of __AB+B__). Thus it is unstable.

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_4.png)

If we tried to add another compound __A2B__ with a formation enthalpy of -0.8 eV/atom. What will happen?

![A fake binary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_5.png)

__Bazinga__! A2B is below all possible decomposition lines. Therefore, it is a 100% stable points so far.

Therefore, the only stability criterion is that the new compounds need to be stable towards all possible decomposition pathways between any two stable substance (in this case, they are __A+B__, __A+AB__, __AB+B__). 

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

I hope you know the meaning of convex hull so far. As you can see, it is very simple with only some iterative
calculations on the formation enthalpy with different decompositions paths. 

Such tricks recently become very popular in high pressure sciences and perhaps some other fields as well, mainly
driven by the advances in computational crystal structure predictions and high-throughput calculations. Thanks to these methods, nowadays one could purely use the computer to predict a lot of possible structures for any compounds at any arbitrary conditions. Therefore, it becomes really necessary to use convex hull to present the stability of massive structures.

However, one has to be cautious with the interpretation of his/her results. 

- It is important to note that all compounds present on the convex hull are stable. One shouldn't say compound A
is more stable than B because it has more negative formation enthalpy relative to the elemental substances.

This is really a common mistake. Such claims have been found in many papers (even in very high profile journals like PRL, JACS, Nature Chemistry). Below is an example from a paper published in Nature Chemistry 2014 by Zhu et al.

_Studies of the Earth's atmosphere have shown that more than 90% of the expected amount of Xe is depleted, a finding often referred to as the ‘missing Xe paradox’. Although several models for a Xe reservoir have been proposed, whether the missing Xe could be contained in the Earth's inner core has not yet been answered. The key to addressing this issue lies in the reactivity of Xe with Fe/Ni, the main constituents of the Earth's core. Here, we predict, through first-principles calculations and unbiased structure searching techniques, a chemical reaction of Xe with Fe/Ni at the temperatures and pressures found in the Earth's core. We find that, under these conditions, Xe and Fe/Ni can form intermetallic compounds, __of which XeFe3 and XeNi3 are energetically the most stable__. This shows that the Earth's inner core is a natural reservoir for Xe storage and provides a solution to the missing Xe paradox._

Remember in our thermodynamics class, we always use the Gibbs free energy to construct the 
phase diagram. Since the compositional space is involved in determining the stability. We are now dealing with the grand canonical ensemble, in which *G=H-TS+uN*. For simplicity, let's skip _TS_ term since we are focusing on
zero temperature. If you check the convex hull diagram, you will immediately find
that we only use _H_ , where does _uN_ term come to play? __It is actually the slope of each line segment in the
convex hull.__ Yes, the left and right slopes for each point gives the information about the stability range as
a function of chemical potential. Of course, one needs to to careful math since the slopes have changed when we
make the horizontal line between the elemental substance. However, you could intuitively conclude that under the
extremes, the compounds with more concentrations of those rich chemical species will be more favorable. For instance, XeFe5 should be more favorable than XeFe3 under Fe-rich conditions. 

- Most convex hull construction are based on DFT calculations at 0 K. The reliability of results crucially depends on the choice of the reference energy(enthalpy) for the elemental substance. If one wants to check the stability of compounds like nitrides, oxides, s/he has to be cautious about the calculation of reference energy on the gas phases.

- One shouldn't simply use the convex hull to exclude the presence of metastable structure. It only tells you the
information of thermodynamics at 0 K. The metastable structures might be favored due to kinetically reasons.
 
## 4, Towards higher dimension (multi-component systems)
So far, we only talked about the binary systems. In fact, such schemes could be easily extended to multi-component systems as well. The philosophy is still to check all possible decomposition paths among all possible known stable compounds. The only problem is that such convex hull would be no longer convenient to visualize in high dimensional space. But the results should be reliable since the mathematical foundation is obviously quite solid as
shown above.

Nevertheless, we can still do good visualization for ternary systems. Here are some nice pictures.
- __A__: 0 eV/atom, 
- __B__: 0 eV/atom. 
- __C__: 0 eV/atom. 
- __ABC__: -0.2 eV/atom
- __AB2C3__: -0.4 eV/atom
- __ABC2__ : -0.6 eV/atom
- __A3B2C__: -0.5 eV/atom

Which compositions will be stable? What is the convex hull?

![A fake Ternary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_8.png)

![A fake Ternary system](https://github.com/qzhu2017/CMS/blob/master/img/convex_hull_9.png)
