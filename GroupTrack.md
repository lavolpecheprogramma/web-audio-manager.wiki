### Constructor
Return the instance of GroupTrack.
Audio context required.


``` javascript
//create an AudioGroup
const group = new WebAudioManager.AudioGroup(wam.ctx);
```

### group.gain
Return the gainNode instance attached to the instance.
It is useful to attach the group to a node or to change the volume.

``` javascript
analyzer.connectNode(group.gain);
```
or

``` javascript
group.gain.setVolume(1);
```

### group.addTrack(trackData)
Add an instance of track by id and connect the track gain to the AudioGroup gain.

``` javascript
group.addTrack({id: 'sample', url: './test.mp3', preload: true})
```

### group.getTrack(id)
Return an instance of track by id.

``` javascript
group.getTrack('sample')
```

### group.removeTrack(id)
Remove single instance of track by id.

``` javascript
group.removeTrack('sample');
```


### group.setCurrentTrack(id, fade, loop)
Set the new track to play by id.
Optionally you can set the fade in of the track and if it have to play in loop or not.
If another track in this group is playing, it will fade out automatically with the same duration fade you have passed like param.

``` javascript
// play the track without transition
group.setCurrentTrack('sample'); 
```
or

``` javascript
// play the track with a fade transition of 2 seconds
group.setCurrentTrack('sample', 2); 
```
or

``` javascript
// play the track in loop with a fade transition of 2 seconds
group.setCurrentTrack('sample', 2, true); 
```


### group.remove()
Remove all instance of tracks instanciated in this group.

``` javascript
group.remove();
```