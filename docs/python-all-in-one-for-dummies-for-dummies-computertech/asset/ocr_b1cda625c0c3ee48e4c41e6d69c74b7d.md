```
def check_image_for_cat(text):
    e = dog_single_image
    data = np.expand_dims(text_img, axis=0)
    single_prediction = model.predict(data, verbose=1)
    print("Single Prediction: ", single_prediction)
    NamesElements = np.argmax(single_prediction)
    Element = class_names[NamesElements]
    print("The network concluded that the image is " + class_names[NamesElements])
    return class_names[NetworkElement]
```

```
try:
    print("Starting Sensing")
    Quit = False
    trigger_count = 0
    textToSpeech.LEDOn("RED")
    ev3.HeadL1().ledColor(16)
    camera = picamera.PiCamera()
    camera.resolution = (1024, 1024)
    camera.start_preview(fullscreen=False, window=(100, 100, 1000, 1000))
    time.sleep(2)
    while (Quit == False):
        current_distance = dist.check_distance_sensor()
        print("Current_distance = ", current_distance)
        if (current_distance <= DETECT_DISTANCE):
            trigger_count = trigger_count + 1
            print("Classifying Image")
            camera.capture("F:/iot/img.jpg")
            imagefile = "F:/iot/img.jpg"
            catdog = Image.open(imagefile)
            new_image = catdog.resize((100, 100))
            new_image.save("F:/iot/LEGO5708_img")
```