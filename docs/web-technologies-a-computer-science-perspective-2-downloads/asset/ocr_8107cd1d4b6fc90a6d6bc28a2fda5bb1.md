```
```java
// JAXP classes
import javax.xml.parsers.SAXParserFactory;
import javax.xml.parsers.SAXParser;

// SAX classes
import org.xml.sax.XMLReader;
import org.xml.sax.Attributes;
import org.xml.sax.SAXException;
import org.xml.sax.helpers.DefaultHandler;

/** Count the number of link elements in an XML document */
class SAXCountLinks {

    /** Source for RSS feed */
    static String FEED_URL = "http://today.java.net/rss/21.rss";

    /** Initialize XMLReader and set up event handlers */
    static public void main(String args[]) {
        try {
            // JAXP-style initialization of SAX parser
            SAXParserFactory saxFactory = SAXParserFactory.newInstance();
            SAXParser saxParser = saxFactory.newSAXParser();
            XMLReader parser = saxFactory.newSAXParser().getXMLReader();

            // SAX-style processing of RSS document at FEED_URL
            parser.setContentHandler(new CountElementsHelper());
            parser.parse(FEED_URL);
        }
        catch (Exception e) {
            e.printStackTrace();
        }
        return;
    }
}
```
```

FIGURE 7.8 Initial portion of SAX-based program for displaying the number of links in an RSS 0.91 document.

"Java Web Services and XML Features") is passed to the parser. All further processing is performed by the parser and event handler class, so this is the end of the main program.

The SAX2 API class DefaultHandler provides a default set of essentially do-nothing event handlers for all of the core SAX2 events. As shown, a Java program using the SAX2 API typically creates a subclass of DefaultHandler that overrides some or all of the default event handler methods. This subclass—named CountElementsHelper in this example—encapsulates all of the event handling performed by the program.

Three of the key SAX2 event-handling methods are overridden in CountElementsHelper. The startDocument() and endDocument() methods are called at the beginning and end of document processing, respectively. The startElement() method is called each time the start of an element is encountered by the parser. The element start could be indicated by either a start tag or an empty-element tag (a tag such as <br />). As shown in the example, this method has four parameters. By default, the third parameter, qName, holds the qualified name of the element that is being started, and