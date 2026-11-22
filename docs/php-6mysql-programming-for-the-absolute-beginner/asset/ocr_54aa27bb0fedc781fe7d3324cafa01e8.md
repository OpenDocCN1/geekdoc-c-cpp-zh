Regardless of the particular CMS, the general concepts are the same. A CMS system is nothing more than a data structure of some sort controlled by a series of PHP programs. All the content is stored in a database or other format, and the job of the PHP programs is to generate custom pages on the fly from the data sources.

Most CMS systems have multiple levels of access, so the administrator can make changes that the ordinary users cannot.

Any user with appropriate access (determined by the administrator) can alter content by adding news items, surveys, links, and other elements. Additionally, authorized users can change the site's overall appearance by choosing a new theme, which could include new colors, fonts, icons, and layout.

The simple CMS systems you'll build in this chapter aren't quite as sophisticated as the big boys, but they do have all the same key features, especially the ability to separate and re-use content.

As of this writing, none of the major CMS systems have been completely tested in PHP 6 (because I'm writing this book before the official release of PHP 6). For that reason, my screenshots were taken on an older system. The open-source scene tends to react very quickly to new releases, so you can expect to see new versions of all the CMS packages shortly after the final release.

# INTRODUCING SIMPLECMS

The CMS programs already described are powerful, but they can be overkill for many personal websites. Also, many of the CMS systems still cling to outmoded practices like table-based layout.

I wanted to create a lightweight content management system that provided many of the core features a more complex system provides, but be easier to build and maintain. I actually created two related CMSs, which I describe in the rest of this chapter.

The simpleCMS system is easy to use and modify and adds tremendous flexibility.

# Viewing Pages from a User's Perspective

A CMS system is designed to be changed, so although I can show an example of a site using the system, the actual possibilities are much larger than a particular figure will show. Still, Figure 8.4 illustrates how my web page looks using simpleCMS.