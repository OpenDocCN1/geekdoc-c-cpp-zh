
## THE BROADCOM VIDEOCORE-IV ON THE RASPBERRY PI 3B+

The Videocore-IV is a low-power mobile graphics processor. It is a two-dimensional DSP (digital signal processor) that is set up as basically a four-GPU core unit. These GPU core units are called slices and can be very roughly compared to GPU computer units, such as those used by AMD and Nvidia (which can have 256, 512, or more individual GPU units, far outclassing the Videocore-IV units to power their GPU cards, which are now proving to be very popular with AI researchers and hobbyists).

This processor is really designed to be used in video encoding and decoding applications and not so much for AI use. However, some researchers have made use of the four slices to accelerate neural-network processing on the Raspberry Pi to achieve up to about three times the performance of the four-core main processor used alone.

One of the main barriers to using the Videocore on the Raspberry Pi for AI type of applications is that the specifications, development tools, and product details have only been available under NDA (non-disclosure agreements), which do not go along with open-source development. However, you can now get full documentation and the complete source code for the Raspberry Pi 3B+ graphics stack under a very nonrestrictive BSD license, which should provide a path forward.

Remember from our previous chapter that the bulk of the computer time in building any kind of machine-learning AI system is for training and that when that training is done, it doesn’t take a lot of processing to actually characterize an unknown or new picture. This means you can train on one big machine and then deploy on a simpler computer such as the Raspberry Pi in the application. This doesn’t work all the time (especially if you want to keep learning as the program runs) but if it does work, it allows you to deploy sophisticated machine-learning programs on much simpler and less expensive hardware.

Performing AI analysis or training on the small computers that are connected to a network, is called edge computing or, phrased a different way, computing on the edge of the network.

## Adding Hardware AI to the Raspberry Pi

It turns out that there have been a number of companies starting to build specialized AI compute sticks, many of which can be used on the Raspberry Pi. Typically, you will find that there are Python libraries or wrappers, and often TensorFlow Python libraries, that support using these sticks. Two of the most interesting ones are

> The Intel Movidius Neural Compute Stick (NCS): The Movidius NCS stick plugs into the USB port of the Raspberry Pi or other compute and provides hardware support for deep learning based analysis (refer to Chapters 1-3).

For example, you can use the Amazon cloud to perform image analysis, processing and classification up in the cloud from your small computer system which moves your computationally expensive task from your Raspberry Pi to the cloud. This does cost money and bandwidth (and latency in your system) to do this. Doing the analysis with your trained deep learning neural network on the edge by using a NCS stick can help and can possibly allow you to disconnect your device running on the edge of the network from the internet entirely. It runs around 60X faster than doing image analysis on the Raspberry Pi and costs less than $100. Figure 4-2 shows the Movidius Compute Stick.

![](img/dcee1ad8be3cf272156328b546ca6285_435_0.png)

FIGURE 4-2: The Intel Movidius Neural Compute Stick 2.

You can do facial recognition, text analysis, monitoring and maintenance using this NCS stick. Pretty cool!

There is one concept that we need to emphasize here, however. The NCS stick is used to perform analysis and to conduct inferences on data, but it is not used for training models! You still need to build and train the models. It has a good interface with Keras and TensorFlow, so this is possible to do in a reasonable fashion.

Think of it as an accelerator for use by your final project when the training is done.

> The Google Edge TPU accelerator: The Google Edge TPU (tensor processing unit) has a USB Type-C socket that can be plugged into a Linux-based system to provide accelerated machine learning analysis and inferences. Does the word tensor sound familiar? Tensors are matrices like in our neural-network examples in Chapters 2 and 3. Figure 4-3 shows the Google Edge accelerator.

![](img/dcee1ad8be3cf272156328b546ca6285_436_0.png)

FIGURE 4-3: The Google Edge TPU accelerator.

Well, it turns out, much like the Intel NCS stick above, this device is all about executing trained machine-learning models. We still train the machine-learning networks using other techniques, and then we execute the model on the stick.

## A FINAL COMMENT ON MACHINE-LEARNING ACCELERATORS

Oh, boy. In the next four years, this type of specialized hardware for running machine-learning models will explode. You will see multiple different architectures and solutions come from Google, Intel, Nvidia, AMD, Qualcomm, and a number of other smaller companies from around the world. Everybody is starting to climb on the AI accelerator hardware bandwagon.

## AI in the Cloud

In the tech industry, everyone loves to use buzzwords such as *the cloud*. Often, the use of such language results in arbitrary and nebulous terms that leave consumers (or even sophisticated technical people) unsure what they

When a company says, “your data is in the cloud” or that “you can work in the cloud,” this has nothing to do with being white, fluffy, or aboveground. Your “in the cloud” data is on the ground and is stored somewhere in a data center with a bunch of servers that are more similar to your PC or Mac than you may think.

Some people define the cloud as software or services that run on the Internet rather than on your local machine. This is correct to a degree, but nothing really runs on the Internet; it runs on machines that are connected to the Internet. Understanding that in-the-cloud software runs on servers and is not “just out there” tends to really quickly demystify the cloud and its functions.

If you have two computers networked together and use the other computer for a data server, you have your own “cloud.”

This goes for basic services like storing your data in the cloud, but there is much more than just storage available on the cloud and that is where it gets really interesting.

The advantage of using the cloud is that you can use services and storage unavailable to you on your local network (and in one of the most important game changers of cloud computing) you can ramp your usage up and down depending on your computing needs on a dynamic basis.

Using the cloud requires Internet access. Not necessarily 100 percent of the time (you can fire off a cloud process and then come back to it later), but you do need connections some of the time. This limits the cloud in applications such as self-driving cars that aren’t guaranteed to have good Internet access all the time. Interestingly, this “fire and forget” mode is useful for IOT (Internet of Things) devices where you don’t want to stay connected to the net all the time for power considerations.

So, how do you use the cloud? That depends on the service and vendor, but in machine-learning applications, the most common way is to set up the Python on a computer that calls cloud-based functions and applications. All cloud vendors provide examples.

What is a great consumer example of cloud usage? The Amazon Echo and Alexa. It listens to you, compresses the speech data, sends it to the Amazon AWS cloud, translates and interprets your data and then sends back a verbal response or commands to make your lights come on.

A number of cloud providers for storage and services exist and more are arriving all the time. The top four cloud providers for AI at the time of this writing are

- Google cloud
- Amazon Web Services
- IBM cloud
- Microsoft Azure

## Google cloud

The Google cloud is probably the most AI-focused cloud provider. You can gain access to TPU (tensor processing units) in the cloud, which, like the Google TPU stick above, can accelerate your AI applications. Much of the Google cloud’s functionality reflects the core skill set of the company — that of search.

For example, the Cloud Vision API can detect objects, logos, and landmarks within images. Some excellent students at the University of Idaho are building a Smart City application called ParkMyRide, which uses a Raspberry Pi-based solar-powered camera to take pictures of the street and determines street parking availability by using the Google Cloud Vision API. The software sends a picture of the street to Google and gets back the number of cars found and where they are in the picture. They then supply this information to a smartphone app which displays it graphically. Pretty neat.

Other featured services of the Google cloud are: Video content search applications and speech-to-text/text-to-speech packages (think Google Home — very much like Amazon Alexa). Like Amazon and Microsoft, Google is using its own AI-powered applications to create new services for customers to use.

## Amazon Web Services

Amazon Web Services (AWS) is focused on taking their consumer AI expertise and supplying this expertise to businesses. Many of these cloud services are built on the consumer product versions, so as Alexa improves, for example, the cloud services also improve.

Amazon not only has text and natural language offerings, but also machine-learning visualization/creation tools, vision recognition, and analysis.
