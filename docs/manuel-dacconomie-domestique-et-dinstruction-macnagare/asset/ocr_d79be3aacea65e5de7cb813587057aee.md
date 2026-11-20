![](bbox=[0.138, 0.056, 0.482, 0.273])

FIGURE 1-3 Enable Autogrowth

# Decreasing Database Size

When a database is configured to autoshrink, Database Engine automatically shrinks databases that have free space. You configure the AUTO_SHRINK database option either by using the ALTER DATABASE statement or by configuring the database options, as shown in Figure 1-4. Autoshrink will cause indexes to become fragmented. If you remove a lot of data from database and want to reclaim space, it is often better from a performance perspective to shrink the database manually and then rebuild the indexes than it is to leave autoshrink on.

![](bbox=[0.138, 0.5, 0.62, 0.835])

FIGURE 1-4 Configure Auto Shrink on a database