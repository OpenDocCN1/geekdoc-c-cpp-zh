without Java coding, and it has an extensive plugin architecture when more advanced customization is required. Solr comes with a simple word tokenizer, unable to meet the needs of Chinese text segmentation when indexing. So we need a highly efficient Chinese tokenizer. We chose IK Analyzer[11] 2012 in this paper, it’s an independent Java analyzer component and it’s easy to be integrated with Solr.

# 5.2 Experimental Data Collection

In this paper, we use Ubuntu Server 12.04 LTS operating system, JDK 1.7 and Eclipse Juno as the development environment. Nutch 1.6 and Solr 3.6 is used, and Tomcat 6 is used for Solr. SVMrank needs a training set to learn and acquire support vectors as the benchmark so as to do further ranking. So the first step is to get the training set. We manually chose some websites related to shipping industry and some unrelated as the initial URL seed, part of the list is as follows:

+   http://www.portofhamburg.com/en
+   http://www.portofmelbourne.com/
+   http://www.portofantwerp.com/en
+   http://www.portofamsterdam.com/
+   http://www.portoffelixstowe.co.uk
+   http://www.seattle.gov/Pages/default.aspx
+   http://www.portofhouston.com/
+   http://www.portfoakland.com
+   http://www.portoflosangeles.org/
+   http://www.portofacoma.com
+   http://www.portoftertterdam.com/en/Pages/default.aspx
+   http://www.portofhelsinki.fi/frontpage
+   http://www.portofsandiego.org/
+   http://www.portofhalifax.ca/
+   http://www.portofcork.com/
+   http://www.portofvirginia.com/

Fig. 3. Sample URL seeds list

Use Nutch to fetch URLs on the two lists respectively, and fetch about 7000 web pages for both collections. Then use bin/nutch readseg –dump command to dump text of the pages into files, and the result is as follows:

```
Recno: 664
URL: http://portofmontana.org/
ParseText::
Home Page || The Port of Montana 1-866-561-5065 Home Distribution Foreign Trade Zone Warehousing &amp Storage Solutions Who We Are Location Contact Economic Development/FTID The Port of Montana , located in the heart of Southwestern Montana, is a strategic gateway to rail and highway distribution. These transportation networks offer the most reliable and efficient access to
```