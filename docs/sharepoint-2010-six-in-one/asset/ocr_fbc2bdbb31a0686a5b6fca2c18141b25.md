"Plan Terms and Term Sets (SharePoint Server 2010)" at http://technet.microsoft.com/en-us/library/ee519604.aspx#section3.

# Infrastructure Planning

The next aspect of planning for My Site is related to performance. If the SharePoint farm is not set up to handle the traffic related to multiple users socially collaborating, users will complain of slow performance and view SharePoint as a time waste. There is nothing worse than a slow-loading web page, which can be avoided with the proper infrastructure planning.

# Performance and Capacity Planning

The first task is to determine the company's baseline. How many users are expected to have a My Site site? Do users currently have a personal file share on the network? If so, on average how much hard-drive space is consumed? These questions should be fairly easy; the difficult task is predicting growth and whether the existing hardware will accommodate this growth.

My Site has a site quota, just as other site collections do in SharePoint. Quotas need to be determined before My Site adoption, because this will assist in calculating SQL server hardware requirements. Site quotas can be altered for individual users or groups to provide flexibility for the power users who emerge inside the organization. For more information on managing site collection storage limits, visit http://technet.microsoft.com/en-us/library/cc263480.aspx#BKMK_Updatequotatemplateforsite.

In regard to performance, several resources can help the reliability and efficiency of your SharePoint farm. Understanding and determining hardware requirements depends on which features are being used. The following link will assist with performance planning: "Performance and Capacity Management" at http://technet.microsoft.com/en-us/library/cc262971.aspx.

# Maintenance Planning

Creating a plan to maintain the current SharePoint installation is a subject beyond this book, and in fact there are books about it. The topic is included here because someone needs to plan how to handle My Site personal sites that become stale or are attached to inactive employees (that is, those no longer employed). SharePoint has a solution for use confirmation and deletion. SharePoint will detect unused sites and send e-mail notifications to the owners of the sites. The system will automatically delete the sites after sending a specified number of notices. All these settings are configured inside the Central Administration application, which is available to the SharePoint administrator. This can be a sensitive subject because automatic deletion will permanently wipe out all the My Site content.

# Training

The last piece driving user adoption for a successful SharePoint My Site deployment is training. The last thing users need is to have a new software platform thrown at them without adequate training. Typically users are already busy and will view new platforms with resistance. The key with training is to portray SharePoint My Site as a method to decrease and streamline their current workload.