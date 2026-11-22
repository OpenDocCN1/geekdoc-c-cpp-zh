
computer simply recording the gig. Even those in the front row won't be able to tell.

While there are many views about what actually constitutes a live performance, in this section I'll just be covering the various hardware and software configurations with which the performer can influence his arrangement or the overall sound in a live situation.

Of course, it's possible to transport your entire studio setup to the stage, substituting a more powerful amp and speakers for the studio monitors. You could then load each song in turn into the sequencer and play back the audio tracks and software instruments via the Mac's audio output and the hardware tone generators (i.e. synths and samplers) via the Mac's MIDI output. However, the difference between doing this and simply playing back a CD is moot.

On the other hand, if you're constantly changing your setup to adapt to the live situation, it's a little different. You might, for instance, be just muting individual tracks or groups, or you might be activating loops and modifying EQ settings and plug-in parameters in real time, which could be seen as being part of the performance.

To avoid having to load each song in turn when you're onstage, you just need to copy them all into a single file, inserting a few bars' rest between songs. And if there's more cheering between songs than you expected, all you have to do is press the Pause button and wait for the noise to die down.

Of course, using a synth onstage isn't without its hazards and is subject to many limitations; after all, MIDI-plus-audio sequencers were designed to replace the tape recorder, not to serve as tools for live performance. For this reason, you won't be able to access the parameters as quickly or as accurately as you might like. Furthermore, most sequencers' user interfaces are jam-packed with icons you'll never need onstage but which, if clicked by mistake, could ruin the entire gig – i.e. the Metronome's Record button.

It's almost impossible onstage to set up loops that repeat smoothly. While it's possible to start and stop loops without any hiccups on a modern sequencer, and while rough loop points can be input live with a reasonable degree of certainty, the interface is far from ideal. Getting the sequencer to jump from one part of the song to the next is easy enough, but what would be really useful is for the sequencer to finish the current bar first and only then jump to the new location. Unfortunately, this isn't a function offered by most studio sequencers.

Step forward Ableton Live, which is designed for live use and enables you, for instance, to trigger the playback of audio files of any length on the hard disk via MIDI or from the computer keyboard, compressing or stretching them in real time to fit the tempo of the song, enabling you to create arrangements spontaneously, live, by combining audio files. It can also record such arrangements, along with all the changes made to parameter settings during the performance, and you can then edit the recording later in the studio.

Emagic's Logic is also useful in live situations as it enables you to place and manipulate loop markers using keyboard shortcuts. Individual sequences or entire groups of sequences – including mixing and plug-in automation – can be controlled precisely from the keyboard via the Touch Tracks function and transposed at will. Of course, this function can only be used with MIDI, not audio.

As well as MIDI-plus-audio sequencers, there are other software applications that can be used by solo artists in live performance. Propellerhead's Reason, for example, and modular solutions like Reaktor can be used to tailor instruments and define access to them during live performances. However, while modular software might offer the greatest amount of freedom, using it to create your ideal performing setup requires knowledge and experience. On the other hand, some modular audio programs offer a large number of ready-made software instruments, which makes the task of setting up your system that much simpler.

## Ensemble Performance

When there are two or three of you onstage with computers, some things become more complicated and others things become simpler. Rather than being solely responsible for the sequence of events, if you're interacting with other musicians who also have instruments and computers, the performance can end up being exciting and surprising – and not just for the

![](img/6b59f69654272becace5a03e9e78e6a7_111_0.png)

![](img/6b59f69654272becace5a03e9e78e6a7_111_1.png)

TOP: The clips in Ableton Live's Session view enable you to alter a song's arrangement in live situations

BOTTOM: With Logic's Touch Tracks function you can trigger sequences from the keyboard

audience; things can often go wrong, leading to impromptu variations in the arrangement. While knowing that this can happen might add to the rush of playing live, unless you pay careful attention to your fellow performers and exercise a little self-discipline when working with multiple computers, things can go more than just slightly wrong and the entire performance could descend into farce.

If you're using sequencing applications on multiple computers simultaneously onstage, they can be synchronised via MIDI clock. However, if one of you is just adding effects or playing a VST instrument from a MIDI keyboard, MIDI synchronisation is obviously no more necessary than it would be if he was playing a violin.

Even with two sequencers, it might not be necessary to synchronise them. As long as they're not both used for percussion (if one were supplying the kick drum and the other the snare, for instance, synchronisation would be vital) it might be enough to set both sequencers to the same tempo and start both machines on a signal.

Synchronising machines via MIDI clock works well but is a little complicated to set up. As well as hooking up the MIDI cables correctly, you have to decide which of the computers is to be the master and which the slave, and then you'll need to read the software manual to find out how to go about setting this up. (Most applications feature a dialog or menu item enabling you to assign master or slave status to the respective computers.) You could even hook up a separate device and use it as clock master, whose sole job is to generate clock signals, in which case both or all of the computers would be designated as slaves.

If you aren't using a dedicated time-code generator, the decision of which computer should serve as the clock master should be based on the roles played by the various computers during the gig. For example, if there's only one sequencer being used, the role of clock master should logically be assigned to it rather than, say, to a software synth running on one of the other computers and supplying only arpeggios. Of course, even the most logical choice isn't always the best one, so be prepared to experiment if you run into difficulties.

Whoever ends up using the computer assigned as clock master has considerable responsibility. Before each song starts, he has to check that the correct tempo has been set (and although this might seem obvious, this is a frequent source of frustration), that everyone is ready, that all the files have been loaded and that all the necessary parameter changes have been made.

![](img/6b59f69654272becace5a03e9e78e6a7_112_0.png)

Live's Tap function provides great flexibility live. If the song is in 4/4, playback begins after the fourth tap

The same goes at the end of the song. If the ending is predetermined, whoever's using the clock-master computer should check that the sequencer isn't in Cycle mode and that playback really does stop at that point, rather than looping back to the beginning, which could prove embarrassing. If it's an open-ended song with no definite ending, it's his responsibility to call a halt to the proceedings.

Of course, even though the MIDI clocks of the computers are perfectly in sync, their audio signals might not be, and this could be due to the fact that they have different latencies. As I explained earlier, latency is the time it takes for a computer to process the data involved in performing tasks – in this case, the delay between pressing a key and hearing the sound. If you're using several computers on stage and latency differences become noticeable, these latencies need to be harmonised, and this is generally done by adjusting the buffer size of one or more of the computers in the network in an attempt to find the lowest common denominator – i.e. the lowest latency with which all the computers in the system are capable of functioning without drifting apart.

Finding the lowest common denominator is only important if one or more of you are playing notes. If you're not doing anything that needs to be split-second perfect, you're best off erring on the side of caution and setting a fairly high latency value – perhaps as high as 50ms or 100ms – to make sure you don't overtax
