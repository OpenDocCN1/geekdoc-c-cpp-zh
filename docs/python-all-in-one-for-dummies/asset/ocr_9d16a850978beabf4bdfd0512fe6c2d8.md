Most of the following code arranges the data from the original JPG picture to fit the picture format required by TensorFlow. You should be able to use this code to easily add your own pictures for more experiments:

```
```python
# read test dress image
imageName = "Dress28x28.JPG"

testImg = image.open(imageName)
testingLoad = []
data = np.asarray( testingImg, dtype="float" )

data = tf.image.rgb_to_grayscale(data)
data = data/255.0

data = tf.transpose(data, perm=[2,0,1])

singlePrediction = model.predict(data,steps=1)
print ("Prediction Output")
print (singlePrediction)
print()

NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)

print ("Our Network has concluded that the file '"
+imageName+"' is a "+class_names[NumberElement])
print (str(int(Element*100)) + '% Confidence Level')
```
```

# # The results, round 1

The results did not make us happy, as you will see shortly. We put the Dress28x28.JPG file in the same directory as our program and ran a five- epoch training run. Here are the results:

```
```
Prediction Output
[[1.2717753e-06 1.337902e-08 1.0487850e-06 3.3525557e-11 8.8031484e-99
7.1847245e-10 1.1177938e-04 8.832977e-12 9.998592e-01 3.2957085e-12]]

Our Network has concluded that the file 'Dress28x28.JPG' is a Bag
99% Confidence Level
```
```

Our neural network machine-learning program, after classifying 60,000 pictures and 6,000 dress pictures, concluded at a 99 percent confidence level ... wait for it ... that the Dress28x28.JPG photo is a bag. We don't usually laugh at software results, but we did when we read this one.