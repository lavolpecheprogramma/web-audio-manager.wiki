### Constructor
Return the instance of GainNode.

``` javascript
gainNode = new GainNode(wam.ctx);
```

### gainNode.connectNode(nodeTo)
Connect node to another node
``` javascript
gainNode.connectNode(wam.gain)
```

### gainNode.disconnectNode()
Disconnect node to parent node
``` javascript
gainNode.disconnectNode()
```

### gainNode.connectBuffer(buffer, loop)
Connect a buffer to gainNode and set if it will be played in loop or not
``` javascript
gainNode.connectBuffer(buffer, loop)
```


### gainNode.disconnectBuffer()
Disconnect the buffer to gainNode
``` javascript
gainNode.disconnectNode()
```


### gainNode.setVolume(volume, fadeDuration)
Set volume of gainNode. If you set a fadeDuration you can make a fade to the volume param.

``` javascript
gainNode.setVolume(1)
```
or

``` javascript
gainNode.setVolume(1, 1)
```

### gainNode.play(atTime){
Play the buffer attacked. atTime define at what time of track it have to start.
``` javascript
// Play from start track
gainNode.play(0)
```
or

``` javascript
// play from 0.2 second
gainNode.play(0.2)
```

### gainNode.pause(delay){
Pause the track instantly or after a delay.

``` javascript
//Pause the track instantly
gainNode.pause()
```
or

``` javascript
Pause the track after 1 sec
gainNode.pause(1)
```

### gainNode.stop(delay){
Stop the track instantly or after a delay.

``` javascript
//Pause the track instantly
gainNode.stop()
```
or

``` javascript
Stop the track after 1 sec
gainNode.stop(1)
```

### gainNode.remove(){
This function disconnect the current buffer attached to the gain and disconnect gainNode to the parent node and delete the gain.

``` javascript
gainNode.remove()
```
