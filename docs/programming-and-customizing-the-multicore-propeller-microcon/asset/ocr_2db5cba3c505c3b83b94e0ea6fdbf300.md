a maximum amount of bytes to be written to the main memory in the HYDRA. If we store that maximum amount of data, there could still be more in the W5100 waiting for us to read it. But how could we know? The answer is to call the read_rsr method. If, after we call RX with a size argument of 32 and we get a return value of 32 and we call the read_rsr and it returns 0, then we know we got all the data. If it returns a non-zero value, we know there is still data left over in the internal W5100 buffer for us to read out. The code for this method is shown here:

```
PUB read_rsr : ret_val

" Read the receive size register.
" This will return the value in the receive size register
" in the W5100.
" A non-zero value indicates that there is data to be read.

ret_val := read(804, 926)
ret_val := ret_val << 8
ret_val += read(904, 927)
```

# Creating a Simple Networked Game

To show how to use the Propeller to implement networked applications in a multicore environment, we will create a simple networked game, since the HYDRA is a game development platform, after all. Our new game will be called “Button Masher.” The game is on a split screen, where the player’s score appears on the left and the opponent’s score appears on the right. Whenever the player hits any button on the gamepad, his score is increased. Conversely, whenever the opponent hits a button, his score is increased. The first person to hit a button five times is the winner. The entire source code for “Button Masher” is found in the Chapter_08/Source/ButtonMasher/Spin/ directory. Also, most readers will not purchase two HYDRAs to network together (although it is a blasty blast), so a C program was created that will send an updated score to the HYDRA whenever you press ENTER. That way, you can simulate another HYDRA using your PC. You can find this program executable and source in the Chapter_08/Source/ButtonMasher/C directory.

A key thing here is that when the player presses a button, he increments his score and sends his new score to the opponent in an Ethernet packet (using the UDP protocol). Of course, when the opponent presses a button, his score is incremented and he sends an Ethernet packet to the player.

So, what will we need to implement this game? Of course we need a means to display the graphics of the game on the screen. We will also need to monitor the gamepad and, when a button is pressed, increment our score and send the new score to the opponent. Last, we need to monitor the EtherX card to see if the opponent has sent us his updated score.