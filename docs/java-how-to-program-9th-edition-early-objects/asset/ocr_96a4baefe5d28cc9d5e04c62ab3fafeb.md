```
<h:form>
    <h:selectOneRadio id="topicSelectOneRadio" required="true"
        requiredMessage="Please choose a topic, then press Submit"
        value="#{selectionsBean.selection}">
        <f:selectItem itemValue="java" itemLabel="Java" />
        <f:selectItem itemValue="cpp" itemLabel="C++" />
        <f:selectItem itemValue="iphone" itemLabel="iPhone" />
        <f:selectItem itemValue="android" itemLabel="Android" />
    </h:selectOneRadio>
    <p><h:commandButton value="Submit" /></p>
</h:form>
<p><h:outputLink value="recommendations.xhtml">
    Click here for book recommendations
</h:outputLink></p>
</h:body>
</html>
```

Fig. 29.22 | index.xhtml allows the user to select a topic. (Part 2 of 2.)

# recommendations.xhtml

When the user clicks the h:outputLink in the index.xhtml page, the browser requests the recommendations.xhtml (Fig. 29.23), which displays book recommendations in an XHTML unordered (bulleted) list (lines 15–19). The h:outputLink (lines 20–22) allows the user to return to index.xhtml to select additional topics.

```
<?xml version="1.0" encoding="UTF-8" ?>
<!-- recommendations.xhtml -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
    xmlns:h="http://java.sun.com/jsf/html"
    xmlns:ui="http://java.sun.com/jsf/facelets">
<head>
    <title>Book Recommendations</title>
</head>
<h:body>
    <h1>Book Recommendations</h1>
    <ui:repeat value="#{selectionsBean.selections}" var="book">
        <li>#{book}</li>
    </ui:repeat>
</ul>
<p><h:outputLink value="index.xhtml">
    Click here to choose another topic
</h:outputLink></p>
</h:body>
</html>
```

Fig. 29.23 | recommendations.xhtml displays book recommendations based on the user's selections.