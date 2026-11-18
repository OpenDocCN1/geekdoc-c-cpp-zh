# CHAPTER 8

# SignalR and Two-way Communication

# Introduction

Real-time interactivity is a must in modern-day Web applications. When you visit a social media website, you expect to receive a notification as soon as you get a message or a post response. You are not expected to keep refreshing the page. The same applies to delivery tracking applications or any other application where the client (either the browser or a mobile app) is expected to receive updates from the server as soon as certain events take place.

Traditionally, building fully interactive applications where the client and the server can communicate with each other in real-time has been difficult as there were multiple options available. But none of them was easy to implement. As this functionality is expected to behave differently from how the standard request-response model of the internet has been designed to behave.

Normally, the client would send a request to the server, and the server would send a response back. But in an interactive app, you need to be able to send information either way on an ad-hoc basis. When you look at your delivery tracking app and watch the driver moving in real-time, it is the server that sends the information to the client and not the other way around.

Several techniques existed, but they were not necessarily easy to implement. One of such technique, long-polling, would work by submitting a request to the server