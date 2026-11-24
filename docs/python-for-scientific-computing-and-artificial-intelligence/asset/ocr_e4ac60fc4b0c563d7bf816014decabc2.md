![](bbox=[0.12, 0.08, 0.88, 0.28])

Figure 19.3 (a) A contour plot of the Lyapunov function (19.5). (b) The corresponding surface plot wireframe, which has one local maximum and four local minima. A wireframe is used in order to see through the surface. Readers can rotate the three-dimensional image in Spyder.

```
ax.set_xlim3d(-1, 1);
ax.set_ylim3d(-1, 1);
ax.set_zlim3d(-0.2, 0.0);
ax.set_xlabel("$a_1$", fontsize = 15)
ax.set_ylabel("$a_2$", fontsize = 15)
ax.set_zlabel("$V$", fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
plt.subplot(1,2,2)
plt.contour(X,Y,Z,[-0.1,-0.06,-0.05,-0.04,-0.02,-0.01,0.05])
plt.xlabel(r"$a_1$",fontsize=15)
plt.ylabel(r"$a_2$",fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

# 19.3 LSTM RNN TO PREDICT CHAOTIC TIME SERIES

In 1997, Hochreiter and Schmidhuber invented the LSTM architecture [5] which partially solved the vanishing gradient problem when using backpropagation in RNNs. Figure 19.4(a) shows a single-unit RNN, where the output of a particular layer is fed back to the input to predict the output layer. The middle layer can consist of multiple hidden layers as shown in Figure 19.4(b), which shows the configuration of a LSTM unit. The data in a LSTM unit can be stored, written, or read, by means of gates that open and close. The sigmoid functions maintain values between 0 and 1, and help the network update or forget the data. The tanh functions regulate data flowing through the network and are used to avoid information fading. For more details, see [5].