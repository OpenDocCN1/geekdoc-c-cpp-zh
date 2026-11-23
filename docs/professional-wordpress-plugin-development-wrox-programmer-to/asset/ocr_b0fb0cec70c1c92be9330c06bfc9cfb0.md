# DIFFERENCES

WordPress Multisite is included in every install of WordPress since version 3.0. Multisite, however, is not enabled by default. There are some key differences between standard WordPress and Multisite, so you need to understand those differences when developing plugins for WordPress.

# WordPress Versus Multisite Network

By default when you install WordPress you install a single site. Since WordPress 3.0, Multisite (sometimes shortened to WPMS) has been included in WordPress. WordPress Multisite enables you to run multiple sites in a single installation of WordPress. When enabling Multisite you have a choice on how sites will be viewed in WordPress: either as subdomains (site.example.com) or subdirectories (example.com/site/). You can even map domain names to each site (example.com) so that visitors to your sites would have no idea they are all powered by a single install of WordPress.

As you can imagine this is an extremely powerful feature in WordPress. There is no limit to the number of sites WordPress can run; the only restriction is the resources available on your hosting server. WordPress.com is actually a Multisite install of WordPress and powers millions of sites on the Internet. For example, WordPress.com hosts sites ranging from a single blogger to TechCrunch.com.

# Understanding Multisite Terminology

You need to understand the terminology used in WordPress Multisite. Two important terms in Multisite are network and site. A network is the entire Multisite installation, or the network. A site is a single site inside the network. Therefore WordPress Multisite is a network of sites.

When developing plugins for Multisite, you need to determine whether you want to work across the network or in a single site. For example, you may want to retrieve posts from a single site in the network. Alternatively, you may want to create a networkwide option for your plugin.

All sites in your Multisite network have a status. The status is important and can determine whether the site is viewable by the public. Following is a list of the available site statuses in Multisite:

+   - Public — Site is public if privacy is set to enable search engines.
+   - Archived — Site has been archived and is not available to the public.
+   - Mature — Site is flagged as mature.
+   - Spam — Site is considered spam and is not available to the public.
+   - Deleted — Site is flagged for deletion and is not available to the public.

The only two statuses that don’t remove the site from public viewing are Public and Mature. Mature can be used if you want to allow mature sites in your network, but need a way to warn users prior to them viewing the content. Public is based on the privacy settings and whether search engines are allowed to index the site.