
## Constructor
Return the instance of WebAudioManager.
Accept one parameter that is the maxVolume of the master gain so you can easily control the volume of all your sounds.

``` javascript
const wam = new WebAudioManager();
```
or

``` javascript
const wam = new WebAudioManager(0.8);
```


## wam.ctx
Return the AudioCtx.

It is important because **you have to pass it during creation of other nodes.**

``` javascript
// create an analyzer
const analyzer = new WebAudioManager.AnalyzerNode(wam.ctx);
```
or

``` javascript
//create an AudioTrack and start to load
const track = new WebAudioManager.AudioTrack({
    url: './test.mp3',
    preload: true
}, wam.ctx);
```

## wam.gain
Return the gainNode instance attached to webaudio manager, **it is automatically attached to speakers**.
It is useful to attach other nodes to speakers or if you want to change the volume of all you sounds;

``` javascript
analyzer.connectNode(wam.gain);
```
or

``` javascript
wam.gain.setVolume(1);
```


## onChangePageVisibility(pageIsVisible)
This method allow you to automatically toggle volume on page visibility

``` javascript
var hidden, visibilityChange; 
if (typeof document.hidden !== "undefined") { // Opera 12.10 and Firefox 18 and later support 
  hidden = "hidden";
  visibilityChange = "visibilitychange";
} else if (typeof document.msHidden !== "undefined") {
  hidden = "msHidden";
  visibilityChange = "msvisibilitychange";
} else if (typeof document.webkitHidden !== "undefined") {
  hidden = "webkitHidden";
  visibilityChange = "webkitvisibilitychange";
}

function handleVisibilityChange() {
	wam.onChangePageVisibility(!document[hidden]);
	
	//.... other things to do on page visibility changes
}

// Warn if the browser doesn't support addEventListener or the Page Visibility API
if (typeof document.addEventListener === "undefined" || typeof document.hidden === "undefined") {
  console.log("Your browser doesn't support Page Visibility API.");
} else {
  // Handle page visibility change   
  document.addEventListener(visibilityChange, handleVisibilityChange, false);
}


```