prompt to, so the code uses tokens[1] as the string pointer and updates the global prompt string.

# Remote Command Processing Example

This is where things get really interesting. Each remote command is tested, just as the local commands, but the difference is that instead of doing something locally to the user interface experience, the command is processed, parameters extracted and converted to proper formats, and then the handler(s) call down to the drivers on the other cores. Let's start with the "SOUND" command, since it's one of the simplest, relatively speaking. The parser is looking for "SOUND" to begin with. Once found, the parser needs to find one of the subcommands "PLAY" or "STOP" or "STOPALL." Each of these subcommands might have parameters as well, so there is a lot going on, but if you write the parsing functions cleanly in each handler, it's a snap. Let's take a look at the code for this handler:

```
{
(
Sound Commands
snd .play ( chan 0..4), ( freq 0..5000), ( dur in sec 0..255) - Plays the note on the requested channel, with sent frequency and duration.
snd .stop ( channel 0..4) - Stops the requested channel.
snd .stopall - Stops all channels.
})
elseif ( strcomp( tokens[0], string ( "SOUND" ) ) or strcomp( tokens[0], string ( "SND" ) ) )
' Case .PLAY
if ( strcomp( tokens[1], string( "PLAY" ) ) )
' SND [channel 0..3] [freq 0..4K] [duration 0...secs]
' Enter handler
' Channel 0..3
arg1 := atoi2( tokens[ 2 ] )
' Frequency to play
arg2 := atoi2( tokens[ 3 ] )
' Duration in seconds
arg3 := atoi2( tokens[ 4 ] )
' Issue command to sound core
if ( arg2 > 0)
snd.PlaySoundFM(arg1, sndSHAPE_SINE, arg2,
sndSAMPLE_RATE * arg3, 255, $3579_ADEF )
else
snd.StopSound( arg1 )
```