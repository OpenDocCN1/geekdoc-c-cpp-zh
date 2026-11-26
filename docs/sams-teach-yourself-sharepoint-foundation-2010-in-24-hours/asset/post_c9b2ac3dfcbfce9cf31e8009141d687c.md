
- 6. Save the Page (File Save).

- 7. Go to the browser and look at the page there. (If necessary, Refresh the page.) You should see a screen where the main section contains two sets of information. You should see the first five items from The Book Documents list and the first five items from the BookLink List.

A question that will be looked at later in this hour is: Why do we use a DVWP to display a List from the same site? Why not just add the List itself? The answer as we see later lies in the enhanced formatting possibilities that can be done in a DVWP.

The next section deals with the creation of additional Data Sources that can be used in future DVWPs.

## Creating and Using Data Sources

In this section, we create and use additional data sources.

### Creating New Data Sources

In the first section of this hour, to add a top-level site’s List to a subsite, we needed in SPD 2010 to first create a web part of that top-level site’s List. Only when this had been done could the List be added to a subsite. The same kind of thing is necessary when creating an additional data source for a DVWP to use. Whereas SPD 2007 allowed this to be done within the DVWP creation routine, in SPD 2010 this is a completely separate action that at first seems to have nothing to do with a DVWP.

The following steps cover the creation of a new Data Source. The following section then deals with using that new Data Source in a DVWP.

- 1. You should still be located at the Page for Custom Web Parts.aspx; now click Data Sources in the left column.

- 2. Click Data Sources in the ribbon menu. The ribbon now looks like Figure 23.18.

![](img/8848800c444aaa5bf129d069a35c3822_387_0.png)

FIGURE 23.18 The Data Sources ribbon

There are quite a few alternatives (in the New section). The most common perhaps in production use is the Database connection option, which enables you to grab data from a database and display it in a SharePoint page. The problem with that option is that accessing a particular database requires a database connection string that works only for connections to that particular database. This typically isn't straightforward, and because I don't want to spend time in this SharePoint Beginner/Intermediate guide on how to connect to databases, I'm going to take an easier example, creating an HTML connection.

- 3. Click XML File Connection.

I have already created an XML file called greeting.xml and stored it in the C drive on the server. Here is the simple text of that file:

```
<?xml version="1.0"?>
<!-- greeting.xml -->
<greeting>
Hello World!
</greeting>
```

- 4. The XML File Connection routines ask you to specify the location of the file. Use Browse to find greeting.xml and click OK.

As previously stated, this file is stored in C:\ in the server. Because I am using an SPD 2010 copy installed on the server, that is an easy place to find it. In production you would have dedicated folders for such files, and they would probably be accessible from your client PC.

Figure 23.19 shows the warning window that appears in the case of a simple XML file like this.

![](img/8848800c444aaa5bf129d069a35c3822_388_0.png)

- 5. Click OK. This displays a screen that needs to be approved, this time for the import (see Figure 23.20).

![](img/8848800c444aaa5bf129d069a35c3822_388_1.png)

This section is XML Files (see Figure 23.21).

![](img/8848800c444aaa5bf129d069a35c3822_389_0.png)

FIGURE 23.21 The revised Data Sources page

### Using the New Data Sources

Most of this section is a repeat of the “Creating a DVWP from a List on the Same Site” section. Follow the steps there in general but select one of the free zones in the center of the page until Figure 23.15 displays. Then do the following:

- 1. Click More Data Sources and you’ll get the screen in Figure 23.22.

- Probably greeting.xml was visible in the previous screen too (just), but we’ve already had an image of that.

- 2. Click greeting.xml to select it.

- 3. Click OK.

- 4. Click File > Save to save the newest version of the page.

- 5. Open the page in your browser to see what it looks like. It’s a heading, which can be removed by modifying the web part of greeting.xml, and a text of greeting: Hello World! (Not fantastic, but then this isn’t an XML book either.)

![](img/8848800c444aaa5bf129d069a35c3822_389_1.png)

FIGURE 23.22 The More Data Sources page

Now that we've added two completely different kinds of data view web parts, it is time for the final section of this hour, which looks briefly at the formatting and other options that a Data View Web Part (the list we added in the first section of this hour) enables us to apply to the List and so on we added as a DVWP.

## Customizing the Look of a DVWP

The idea is just to indicate what options are available and to apply a couple of them.

> The customization process is not as easy as it might be. Follow the steps that follow to do the customization I do there, but be prepared for considerable trial and error when doing anything else.

Follow these steps to customize the look:

- 1. Open in SPD 2010 the Page for Custom Web Parts.aspx in Edit mode.

- 2. Select the BookLinkList section of the page (see Figure 23.23).

![](img/8848800c444aaa5bf129d069a35c3822_390_0.png)

I made the image slightly longer, so you can see greeting.xml on the page as well. Figure 23.24 shows what the left section of the ribbon looks like when BookLinkList has been selected.

![](img/8848800c444aaa5bf129d069a35c3822_390_1.png)

- 3. Click Sort & Group in the ribbon.

- 4. Make the changes (add Category and Sort and Group by it) that are shown in Figure 23.25.

![](img/8848800c444aaa5bf129d069a35c3822_391_0.png)

FIGURE 23.25 Sort and Group customization

- 5. Click OK. The DataView is updated, and you see that the DVWP is now grouped and the first group is Alerts. That screenshot will appear, but first let's use Conditional Formatting from the same ribbon (see Figure 23.24).

- 6. Click Conditional Formatting in the ribbon. The only valid option is Show Taskpane.

- 7. Click Show Taskpane.

Figure 23.26 shows a Conditional Formatting panel on the right where nothing is operable.

![](img/8848800c444aaa5bf129d069a35c3822_391_1.png)

FIGURE 23.26 A Conditional Formatting formatting pane with no valid options

- 8. Do what it says, which means click the Category column in the main section of the page. Click the word Category. Now Create is selectable in the Conditional Formatting pane.

- 9. Click Create.

- 10. Click Apply Formatting in the drop-down.

- 11. Complete the Condition Criteria box, as shown in Figure 23.27.

![](img/8848800c444aaa5bf129d069a35c3822_392_0.png)

- 12. Click Set Style (at the bottom of the Condition Criteria box).

- 13. Set the Font to bold, Large red, and underline (see Figure 23.28).

![](img/8848800c444aaa5bf129d069a35c3822_392_1.png)

- 14. Click OK; you see Figure 23.29. Note the large font, bold, and the underline. You'll have to assume the color.

![](img/8848800c444aaa5bf129d069a35c3822_392_2.png)

- 15. Complete by selecting File Save.

Again check the page in the browser.

## Summary

In this hour, we added content to a site from other sites, the present site, or other locations using SPD 2010. The hour also briefly looked at customizing a DVWP.

There is an alternative to the use of the ribbon for customizing a DVWP. There are extra credits for right-clicking something in the DVWP and customizing that way.

Note too that if all you want to do is to make a column head bold (or underline), select it, as shown in Figure 23.29, and press Ctrl-B (or Ctrl-U).

## Q&A

Q. Can I use a web part connection between a standard web part and a Data View web part?

A. Yes, provided they have a suitable matching field. You can also use the web connection technique between two different Data View web parts based on Lists (see the first section of this hour).

## Workshop

### Quiz

- 1. Are you restricted to creating DVWPs from lists and libraries?

- 2. Can I customize a Data view solely by means of selection boxes?

- 3. Should SPD 2010 be installed on a client machine or on the server?

### Answers

- 1. It is easier to create DVWPs from Lists or Libraries than creating them from most other things (provided the lists or libraries are in the same site). However, there are many other sources of information for DVWPs, such as databases (where it's best if these are SQL Server databases), which often are more powerful implementations and something you can't easily obtain any other way.

- 2. Yes, but some customization will require code.

- 3. In production you should install SPD 2010 on a client machine. (As stated in Hour 22, "Using SharePoint Designer 2010 to Create Workflows," if you also
