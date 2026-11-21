The state space size for the SWN model must be computed for the case of both ordinary and symbolic markings, obtaining

$|RS_c| = 2^N = 8$
$|SRS_c| = N + 1 = 4$

where $RS$ denotes the ordinary reachability set and $SRS$ denotes the symbolic reachability set. We can then observe that, if we consider ordinary markings, nets (a) and (c) are perfectly equivalent, in the sense that whatever is computed and defined in (a) can be computed and defined in (c), and vice-versa: indeed (a) is the unfolding of (c), and (c) is the folding of (a) over the set of switches. Instead, if we consider symbolic markings, the reachability set of net (c) becomes perfectly equivalent to that of net (b).

Since the SRG construction is expensive, and its complexity depends on the colors associated with places and transitions, when a color component is not strictly required it is advisable to eliminate it from the net specification. The operation of deciding that a color component is “redundant” and its elimination from (part of) the net is called _decolorization_ and it will be extensively used in the reduction process.

# 3.4.3. SWN reduction rules

The SWN reduction techniques used in this chapter are: i) SWN _structural decolorization_, defined in the literature$^{7,10}$ only for the untimed case, and extended here with two new rules that allow to partially decolorize a color component and to preserve the timed behavior; and ii) elimination of immediate transitions (and therefore of vanishing states), as defined for GPSNs, and extended here to SWNs.

Structural decolorization is a purely structural method, that considers only the net, and the definition of colors and functions; it consists in recognizing and removing parts of the color specification, when they do not influence the behavior of the model.

# $CR_R$: Elimination of a redundant color component

This rule simplifies the color structure of a model in the case of an overspecification. To identify the color domains that can be simplified we need to introduce the concept of _color component$^{7,10}$_, which is based on the definition of a dependency relation $\mathcal{R}$ between color classes in