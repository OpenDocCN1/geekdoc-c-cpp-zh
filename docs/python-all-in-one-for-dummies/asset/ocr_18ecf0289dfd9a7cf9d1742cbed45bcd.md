```
print("Our Network has concluded that the image number '15' is a "
      +class_names[NumberElement])
print (str(int(Element*100)) + '% Confidence Level')
print("Test accuracy: ", test_acc)
# read test dress image
imageName = "Dress28x28.JPG"
testImg = Image.open(imageName)
plt.figure(2)
plt.imshow(testImg)
plt.show(block=False)
plt.pause(0.001)
testImg.load()
data = np.asarray( testImg, dtype="float" )
data = tf.image.rgb_to_grayscale(data)
data = data/255.0
data = tf.transpose(data, perm=[2,0,1])
singlePrediction = model.predict(data,steps=1)
NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)
print(NumberElement)
print(Element)
print(singlePrediction)
print ("Our Network has concluded that the file "+imageName+
       " is a "+class_names[NumberElement])
print (str(int(Element*100)) + '% Confidence Level')
plt.show()
```

The results of running the program are shown in Figure 3-6. The window labeled Figure 0 shows the accuracy data for each of the five epochs of the machine-learning training. You can see the accuracy slowly increase with each epoch. The window labeled Figure 1 shows the test picture for the first recognition test. (The program found a pair of trousers, which is correct.) Finally, the window labeled Figure 2 shows the dress picture, which is still incorrectly identified as a bag. Harumph. With the black background dress picture, we got around 44 percent confidence shirt, after five epochs 39 percent t-shirt/top, and after ten epochs 39 percent shirt. Not perfect results, but better than bag.