## Constructor
Return the instance of AudioTrack.
Accept two parameters:

- An object that define the information of track: 

``` javascript
const dataTrack = {
	id: 'sample', // required only when a track is added to an AudioGroup
	url: './test.mp3', // path to audio file
	preload: true	 // (optional) load on creation of AudioTrack
};
```
- The webaudio context

So to create a new AudioTrack you can do something like this:

``` javascript
//create an AudioTrack and start to load
const track = new WebAudioManager.AudioTrack({
    url: './test.mp3',
    preload: true
}, wam.ctx);
```

## track.gain
Return the gainNode instance attached to the instance.
It is useful to attach the track to a node or to change the volume.

``` javascript
analyzer.connectNode(track.gain);
```
or

``` javascript
track.gain.setVolume(1);
```

## track.load()
Start to load the audio file.
Return a promise.

``` javascript
track.load()
```

## play(loop, startVolume)
Play the audio file when loaded is completed.
The startVolume is useful if you want to play the sound, and then do a fade in of audio.
Return a promise.

``` javascript
// play the track not in loop
track.play()
```
or

``` javascript
// play the track in loop
track.play(true)
```
or

``` javascript
// play the track in loop, and with a start volume of 0;
track.play(true, 0)
```

## stop(delay)
Stop the audio file.
You can pass a delay to stop the track after n seconds (default is 0)
Return a promise.

``` javascript
track.stop()
```

or

``` javascript
//stop track after 1 second
track.stop(1)
```

## pause(delay)
Pause the audio file, you can use it if you want to play again the track from the last state.
You can pass a delay to pause the track after n seconds (default is 0).
Return a promise.

``` javascript
track.pause()
```

or

``` javascript
//pause track after 1 second
track.pause(1)
```

## fade(type, time, loop)
It allow you to create an audio fade (in/out) with a specified time (default is 0.5s).
If you make a fadeIn you can control if the track that fade in have to play in loop or not.

``` javascript
track.fade("in")
```

or

``` javascript
// fade out of 1 second
track.fade("out", 1)
```

or

``` javascript
track.fade("in", 0.5, true)
```
