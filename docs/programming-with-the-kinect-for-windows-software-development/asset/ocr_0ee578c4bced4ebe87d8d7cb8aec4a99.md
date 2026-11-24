# # Capturing the context

Before you can start detecting gestures using the Kinect sensor with the help of the skeleton frame, it is important to understand the “discussion context.”

This concept defines all the things that help you understand what a person wants to express. For example, when you are speaking with someone, you are also looking at that person and you can understand the gestures she makes while talking because of the discussion context. The gestures are just one part of a collection of information that also includes speech, body position, facial expressions, and so forth.

This point—that communication includes movement as well as words—is central when you are trying to detect gestures. Indeed, there are two categories of gestures: the desired and the undesired. The desired ones are those you produce willingly and that you want the system to detect. Undesired gestures are those that the system detects by mistake.

Capturing the “discussion context” helps you filter false gestures from the true gestures the system needs. Of course, for the system, it is not so much a matter of understanding what someone is doing or saying as it is using this context to get some hints about the will of the user.

In this chapter, you will write a set of tools to help you determine when a gesture is really a gesture.

# ## The skeleton's stability

The first tool involves determining the stability of a skeleton. If a person is moving in front of the Kinect sensor, it is easy to conclude that he is not ready to give an order to your application. But to make this determination definitively, you must find the center of gravity of a skeleton (as shown in Figure 5-1). Fortunately, Kinect for Windows SDK provides this information for every detected skeleton.