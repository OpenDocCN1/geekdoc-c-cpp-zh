You print out the raw data:

```
NumberElement = singlePrediction.argmax()
Element = np.argmax(singlePrediction)
print(NumberElement)
print(Element)
```

```
print(singlePrediction)
```

Then you interpret the prediction:

```
print ("Our Network has concluded that the file "
+imageName+''' is a "class_names[NumberElement]')
print (str(int(Element*100)) + "% Confidence Level")
```

Next, you do the same with a single dog image:

```
# do dog single image
imageName = "Dog50x50.JPG"
testImg = Image.open(imageName)
testing.load()
data = np.asarray( testImg, dtype="float" )
data = np.expand_dims(data, axis=0)
singlePrediction = model.predict(data, steps=1)
NumberElement = singlePrediction.argmax()
Element = np.argmax(singlePrediction)
print(NumberElement)
print(singlePrediction)
print("Our Network has concluded that the file "
+imageName+''' is a "class_names[NumberElement]')
print (str(int(Element*100)) + "% Confidence Level")
```

# The results

Save the code to singleTestImage.py and then run it:

```
sudo python3 singleTestImage.py.
```

Here are the results:

```
import complete
WARNING:tensorflow:No training configuration found in save file: the model
was not compiled. Compile it manually.
```