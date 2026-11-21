The function call

```
>> sound(y,Fs)
```

will play the song represented by the vector y at the frequency Fs. For example, to hear a gong, load the variables from the MAT-file and then play the sound using the sound function:

```
>> load gong
>> sound(y,Fs)
```

Sound is a wave; the amplitudes are what are stored in the sound signal variable y. These are supposed to be in the range from -1 to 1. The plot function can be used to display the data. For example, the following script creates a subplot that displays the signals from chirp and from train, as shown in Figure 13.1.

# chirptrain.m

```
% Display the sound signals from chirp and train
subplot(2,1,1)
load chirp
plot(y)
ylabel('Amplitude')
title('Chirp')
subplot(2,1,2)
load train
plot(y)
ylabel('Amplitude')
title('Train')
```

The first argument to the sound function can be an n x 2 matrix for stereo sound. Also, the second argument can be omitted when calling the sound

![](bbox=[0.35, 0.63, 0.8, 0.9])

FIGURE 13.1 Amplitudes from chirp and train