```
'position to first element
readMovieInfo.Read()
readMovieInfo.ReadStartElement("MovieOrderDump")
Do While (True)
    readMovieInfo.ReadStartElement("FilmOrderList")
    readMovieInfo.ReadStartElement("multiFilmOrders")
    'for each order
    Do While (True)               readMovieInfo.MoveToContent()
        movieId = readMovieInfo.GetAttribute("FilmId")
        readMovieInfo.ReadStartElement("FilmOrder")
        movieName = readMovieInfo.ReadElementString()
        quantity = readMovieInfo.ReadElementString()
        readMovieInfo.ReadEndElement() ' clear </FilmOrder>
        FranticallyFaxTheMovieSupplier(movieName, movieId, quantity)
        ' Should read next FilmOrder node
        ' else quits
        readMovieInfo.Read()
        If (FilmOrder <> readMovieInfo.Name) Then
            Exit Do
        End If
    Loop
    readMovieInfo.ReadEndElement() ' clear </multiFilmOrders>
    readMovieInfo.ReadEndElement() ' clear </FilmOrderList>
    ' Should read next FilmOrderList node
    ' else you quit
    readMovieInfo.Read() ' clear </MovieOrderDump>
    If ("FilmOrderList" <> readMovieInfo.Name) Then
        Exit Do
    End If
Loop
readMovieInfo.ReadEndElement() ' </MovieOrderDump>
End Sub
End Using
```

Code snippet from FilmOrderReader2

The values are read from the XML file using the `ReadElementString` and `GetAttribute` methods. Notice that the call to `GetAttribute` is done before reading the `FilmOrder` element. This is because the `ReadStartElement` method advances the location for the next read to the next element in the XML file. The `MoveToContent` call before the call to `GetAttribute` ensures that the current read location is on the element, and not on white space.

While parsing the stream, it was known that an element named `name` existed and that this element contained the name of the movie. Rather than parse the start tag, get the value, and parse the end tag, it was easier to get the data using the `ReadElementString` method.

The output of this example is a fax (left as an exercise for you). The format of the document is still verified by `XmlReader` as it is parsed.

The `XmlReader` class also exposes properties that provide more insight into the data contained in the XML document and the state of parsing: `IsEmptyElement`, `EOF`, `HasAttributes`, and `IsStartElement`.

.NET CLR-compliant types are not 100 percent interchangeable with XML types, so ever since the .NET Framework 2.0 was introduced, the new methods it made available in the `XmlReader` make the process of casting from one of these XML types to .NET types easier.