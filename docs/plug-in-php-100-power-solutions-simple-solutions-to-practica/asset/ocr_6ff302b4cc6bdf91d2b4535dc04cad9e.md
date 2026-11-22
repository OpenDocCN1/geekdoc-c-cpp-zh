```
{
  for (j = 0; j < len / 20 ; ++j)
  {
    var k = Math.floor(Math.random() * len)
    matrix = matrix.substr(0, k) + html[k] + matrix.substr(k + 1)
  }

  if (O(id).innerText) O(id).innerText = matrix
  else O(id).textContent = matrix

  if (++count == INTERVAL)
  {
    O(id).MT_Flag = false
    O(id).innerHTML = html
    clearInterval(iid)
  }
}
```

# TextToMatrix()

This plug-in provides the inverse functionality to the MatrixToText() plug-in. It takes some text and slowly scrambles it over a period of time specified by you. Figure 9-4 shows some text that has been fully scrambled with this plug-in.

# About the Plug-in

This plug-in takes an object containing some text and replaces it with random characters over a time period you specify. It requires the following arguments:

+   * id An object, object ID, or array of objects and/or object IDs
+   * msecs The number of milliseconds it should take to scramble the text

![](bbox=[0.22, 0.67, 0.78, 0.86])

Figure 9-4 This plug-in slowly scrambles text over a specified length of time.