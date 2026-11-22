# **FIGURE 12.10** A simple entity-relationship diagram.

![](bbox=[0.196, 0.15, 0.396, 0.38])

# **FIGURE 12.11** A many-to-many entity-relationship diagram.

![](bbox=[0.483, 0.15, 0.683, 0.28])

# **FIGURE 12.12** A more complex entity-relationship diagram.

![](bbox=[0.2, 0.415, 0.6, 0.62])

right, a reader may own many novels. Two separate relationships are shown because a reader can read a novel without owning it, and a reader can buy a novel but not read it.

The next example is taken from the domain of suppliers and the parts they supply. Figure 12.11 shows a many-to-many relationship between parts and suppliers. That is, one supplier supplies many parts; conversely, a specific part can be obtained from many suppliers. This many-to-many relationship is reflected by the m n next to entity Supplier and the n next to entity Part.

More complex relationships are possible as well. For example, as shown in Figure 12.12, a part in turn may be viewed as consisting of a number of component Parts. Also, many-to-many-to-many relationships are possible. Consider the three entities Supplier, Part, and Project shown in that figure. A particular part may be supplied by several suppliers, depending on the project. Also, the various parts supplied for a specific project may come from different suppliers. A many-to-many-to-many relationship is necessary to model such a situation accurately.