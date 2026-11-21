```
```csharp
{
  //Get the image properties for the file.
  ImageProperties imageProps =
      await
  file.Properties.GetImagePropertiesAsync();

  //We are looking for the Rating property.
  uint rating = imageProps.Rating;

  //Rating is a number 0-100.
  //We need to factor this down to a 0-5 rating.

  //0 == 0
  //1-24 = 1
  //25-49 = 2
  //50-74 = 3
  //75-98 = 4
  //99 = 5
  if (rating == 0)
  {
      Rating = 0;
  }
  else if (rating > 98)
  {
      Rating = 5;
  }
  else if (rating >= 75)
  {
      Rating = 4;
  }
  else if (rating >= 50)
  {
      Rating = 3;
  }
  else if (rating >= 25)
  {
      Rating = 2;
  }
  else
  {
      Rating = 1;
  }
}
```
```

**Note**

We are making liberal use of the new `async` and `await` C# keywords in our code to reinforce app responsiveness via async processing. We touch on these keywords a bit in Chapter 3, “The .NET Languages,” but it will be well worth your while to understand these patterns in detail to support your WinRT development efforts. Here is the best place to start:
http://msdn.microsoft.com/en-us/library/hh191443(v=VS.140).aspx.