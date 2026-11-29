
An element's start and end tags enclose

- text that represents a piece of data or

- other nested elements—for example, the rsp element contains one photos element (lines 2–12) and the photos element contains three photo elements (lines 3–11) representing photos that were found by the web service.

An element is empty if it does not contain text or nested elements between its start and end tags. Such an element can be represented by a start tag that ends with />. For example, lines 3–5 define an empty photo element with several attribute-value pairs in the start tag.

## Class XDocument and LINQ to XML

Namespace System.Xml.Linq contains the classes used to manipulate XML using LINQ to XML—we use several of these classes to process the Flickr response. Once the app receives the XML search results, line 68 (Fig. 23.4) uses XDocument method Parse to convert into an XDocument object the string of XML returned by the await expression. LINQ to XML can query an XDocument to extract data from the XML.

Lines 71–83 use LINQ to XML to gather from each photo element in the XDocument the attributes required to locate the corresponding photo on Flickr:

- XDocument method Descendants (line 72) returns a list of XElement objects representing the elements with the name specified as an argument—in this case, the photo elements.

- Lines 73–77 use XElement method Attribute to extract XAttributes representing the element's id, title, secret, server and farm attributes from the current photo XElement.

- XAttribute property Value (lines 73–77) returns the value of a given attribute.

For each photo, we create an object of class FlickrResult (located in this project's FlickrResult.cs file) containing:

- A Title property—initialized with the photo element's title attribute and used to display the photo's title in the app's ListBox.

- A URL property—assembled from the photo element's id, secret, server and farm (a farm is a collection of servers on the Internet) attributes. The format of the URL for each image is specified at

```
http://www.flickr.com/services/api/misc.urls.html
```

We use a FlickrResult's URL in imagesListBox_SelectedIndexChanged (Section 23.6.5) to download the corresponding photo when the user selects it in the ListBox.

## 23.6.4 Binding the Photo Titles to the ListBox

If there are any results (line 87), lines 89–90 bind the results' titles to the ListBox. You cannot bind a LINQ query's result directly to a ListBox, so line 89 invokes LINQ method ToList on the FlickrPhotos LINQ query to convert it to a List first, then assigns the result to the ListBox's DataSource property. This indicates that the List's data should be used to populate the ListBox's Items collection. The List contains FlickrResult objects, so line 90 sets the ListBox's DisplayMember property to indicate that each FlickrResult's Title property should be displayed in the ListBox.

## 23.6.5 Asynchronously Downloading an Image's Bytes

Method imagesListBox_SelectedIndexChanged (lines 99–115) is declared async because it awaits an asynchronous download of a photo. Lines 104–105 get the URL property of the selected ListBox item. Then lines 108–109 invoke HttpClient's GetByteArrayAsync method, which gets a byte array containing the photo. The method uses the URL specified as the method's string argument to request the photo from Flickr and returns a Task<byte[]>—a promise to return a byte[] once the task completes execution. The event handler then awaits the result. When the Task completes, the await expression returns the byte[]. Line 112 creates a MemoryStream from the byte[] (which allows reading bytes as a stream from an array in memory), then line 113 uses the Image class's static FromStream method to create an Image from the byte array and assign it to the PictureBox's Image property to display the selected photo.

## 23.7 Displaying an Asynchronous Task's Progress

Our last example shows how to display an asynchronous task's progress and intermediate results. Figure 23.6 presents class FindPrimes, which asynchronously determines whether each value from 2 up to a user-entered value is a prime number. During the asynchronous testing of each value, we update a TextBox with each prime that's found and update a ProgressBar and Label to show the percentage of the testing that has been completed so far.

```
1 // Fig. 23.6: FindPrimes.cs
2 // Displaying an asynchronous task's progress and intermediate results
3 
4 using System;
5 using System.Linq;
6 using System.Threading.Tasks;
7 using System.Windows.Forms;
8 
9 namespace FindPrimes
10 {
11 public partial class FindPrimesForm : Form
12 {
13 // used to enable cancellation of the async task
14 private bool Cancel { get; set; } = false;
15 private bool[] primes; // array used to determine primes
16 
17 public FindPrimesForm()
18 {
19 InitializeComponent();
20 progressBar.Minimum = 2; // 2 is the smallest prime number
21 percentageLabel.Text = $"{(0.0):P}"; // display 0 %
22 }
23 
24 // handles getPrimesButton's click event
25 private async void getPrimesButton_Click(object sender, EventArgs e)
26 {
27 // get user input
28 var maximum = int.Parse(maxValueTextBox.Text);
```

Fig. 23.6 | Displaying an asynchronous task's progress and intermediate results. (Part 1 of 3.)

```
29 // create array for determining primes
30 primes = Enumerable.Repeat(true, maximum).ToArray();
31
32 // reset Canceled and GUI
33 Canceled = false;
34 getPrimesButton.Enabled = false; // disable getPrimesButton
35 cancelButton.Enabled = true; // enable cancelButton
36 primesTextBox.Text = string.Empty; // clear primesTextBox
37 statusLabel.Text = string.Empty; // clear statusLabel
38 percentageLabel.Text = "{0:P0}"; // display 0 %
39 progressBar.Value = progressBar.Minimum; // reset progressBar min
40 progressBar.Maximum = maximum; // set progressBar max
41
42 // show primes up to maximum
43 int count = await FindPrimes(maximum);
44 statusLabel.Text = $"Found {count} prime(s)";
45 }
46
47 // displays prime numbers in primesTextBox
48 private async Task<int> FindPrimes(int maximum)
49 {
50 var primeCount = 0;
51
52 // find primes less than maximum
53 for (var i = 2; i < maximum && !Canceled; ++i)
54 {
55 // if i is prime, display it
56 if (await Task.Run(() => IsPrime(i)))
57 {
58 ++primeCount; // increment number of primes found
59 primesTextBox.AppendText($"{i}{Environment.NewLine}");
60 }
61
62 var percentage = (double)progressBar.Value /
63 (progressBar.Maximum - progressBar.Minimum + 1);
64 percentageLabel.Text = $"{percentage:P0}";
65 progressBar.Value = i + 1; // update progress
66 }
67
68 // display message if operation was canceled
69 if (Canceled)
70 {
71 primesTextBox.AppendText($"Canceled{Environment.NewLine}");
72 }
73
74 getPrimesButton.Enabled = true; // enable getPrimesButton
75 cancelButton.Enabled = false; // disable cancelButton
76 return primeCount;
77 }
78
```

Fig. 23.6 | Displaying an asynchronous task's progress and intermediate results. (Part 2 of 3.)

```
// check whether value is a prime number
// and mark all multiples as not prime
public bool IsPrime(int value)
{
    // if value is prime, mark all of multiples
    // as not prime and return true
    if (primes[value])
    {
        // mark all multiples of value as not prime
        for (var i = value + value; i < primes.Length; i += value)
            primes[i] = false; // i is not prime
        return true;
    }
    else
        return false;
}
// if user clicks Cancel Button, stop displaying primes
private void cancelButton_Click(object sender, EventArgs e)
{
    Canceled = true;
    getPrimesButton.Enabled = true; // enable getPrimesButton
    cancelButton.Enabled = false; // disable cancelButton
}
}
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_1006_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_1006_1.png)

Fig. 23.6 | Displaying an asynchronous task's progress and intermediate results. (Part 3 of 3.)

## Sieve of Eratosthenes

Line 14 declares the bool array primes, which we use with the Sieve of Eratosthenes algorithm (described in Exercise 8.27) to find all prime numbers less than a maximum value. The Sieve of Eratosthenes takes a list of integers and, beginning with the first prime, filters out all
