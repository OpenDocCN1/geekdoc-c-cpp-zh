# # CHAPTER 11

# ## ACTIVE STREAMING, PROCESS SPACE “TRIPS” & HTTPS INSPECTION

> > The journey, not the destination matters...
> > 
> > - T.S. Eliot

# ### Background & Discovery

To this point in the book, our focus has been optimizing traffic being handled in the Accelerated and PSLXL paths; the vast majority of traffic on Check Point firewalls today generally tends to congregate in the PSLXL path. Getting that part of your configuration properly tuned up tends to yield substantial performance gains in most environments.

In this chapter we will focus on the CPASXL and F2F paths, and the associated Security Server Process Space “Trips” that tend to occur in conjunction with these two paths. HTTPS Inspection is the most common feature that cases traffic to be handled in the CPASXL path, and in general can have a dramatic performance impact on the firewall, so we will cover that feature extensively in this chapter.

Before we launch off into this chapter, does it even apply to your current firewall configuration? Should you go through this chapter in its entirety making tuning adjustments, or spend your valuable time elsewhere? Let’s find out.