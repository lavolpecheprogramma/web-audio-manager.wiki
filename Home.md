# WAM - Web Audio Manager
WAM is a small, flexible and dependency free library that helps you manage sounds on your website!

## Basic config
If you want to play a single track in loop on your site you just add this few lines

``` javascript
//create webaudio context
const wam = new WebAudioManager.default();

//create an AudioTrack and start to load
const track = new WebAudioManager.AudioTrack({
	url: './test.mp3',
	preload: true
}, wam.ctx());

// connect the track to speakers
track.gain.connectNode(wam.gain());

//play the track in loop
track.play(true);
...

// you can pause the track
track.pause()
//or fadeout in 1 second for example
track.fade('out', 1);
```

## Advanced config

### AudioGroup
If you want to play one track and then an other after an action or a deltatime you can create an AudioGroup that provide a fade transition between tracks calling `group.setTrack(id, fadeDuration, loop);`.
It is useful if you have a set of background tracks that have to play once at time and another set of sound like FX or other that you want to play indipendently.

``` javascript
//create webaudio context
const wam = new WebAudioManager.default();

// create an AudioGroup
const backgroundGroup = new WebAudioManager.AudioGroup(wam.ctx);

// add tracks to group
backgroundGroup({id: 'firstSample', url: './background1.mp3', preload: true});
backgroundGroup({id: 'secondSample', url: './background2.mp3', preload: true});

//connect group to speakers
group.gain.connectNode(wam.gain);

// play first track by id
group.setTrack('firstSample', 2);

// for example we have a button to change the track
button.addEventListener('click', function(){
	// play the second track with a fade transition of 2 seconds
	group.setTrack('secondSample', 2); 
});
```

### Analyzer
If you want to animate something in audio reaction or simply print on screen when a beat is detected you can use the `AnalyzerNode` that provides you some helpers.

#### Beat Detection
The most simple is the basic beat detection that you customize changing settings that you provide when call `analyzer.setupBeatDetection`.
In this example you can see the default configuration.

When you call `analyzer.detectBeat()`, the function return the number of frames from last detection of a beat, so you can decide for example how much of frame have to play your animation or simple you can check when the value is minor of one (`analyzer.detectBeat() < 1`) to call one shot your animation

**You have to call `analyzer.detectBeat()` after `analyzer.update()` to have the most recent info about the audio that come to analyzer.**

``` javascript
//create webaudio context
const wam = new WebAudioManager.default();

// create an analyzer
const analyzer = new WebAudioManager.AnalyzerNode(wam.ctx);

// connect the analyzer to speakers
analyzer.connectNode(wam.gain);
// setup analyzer to detect the beat
analyzer.setupBeatDetection({
    holdTime: 30, //num of frames to hold a beat
    decay: 0.98,
    beatMin: 0.5 //a volume less than this is no beat
});

//create an AudioTrack and start to load
const track = new WebAudioManager.AudioTrack({
	url: './test.mp3',
	preload: true
}, wam.ctx());

// connect the track to analyzer
track.gain.connectNode(analyzer);

// example function of beat detection
function analyzeAudio(){
	// every frame call this function
    window.requestAnimationFrame(analyzeAudio);
    
    // update track data 
    analyzer.update();

    // return the number of frame from last detection
    var isBeatDetected = analyzer.detectBeat();
    
    //if is the first frame after detection
    if(isBeatDetected < 1){
        console.log('[WAM] Beat detected!');
    }
}
// start to analyze audio that come to the analyzer
analyzeAudio();
```
#### Analyze specific frequency band

If you don't like the automatic beat detection, or if you want animate your dom element or 3d object based on a specific range of sound, you can use `analyzer.registerFreqBand(id, startFreq, endFreq)` to start analyze a specific frequency band.

Then you can call `getFreqBand(id)` a specific band or `getAllFreqBand()` if you want all frequency band that you have setup. When you call.

`getFreqBand(id)` return you a single value;

`getAllFreqBand()` return an object where the key is the id that you have setted during the setup and the value is a number between 0 and 1.

``` javascript
//create webaudio context
const wam = new WebAudioManager.default();

// create an analyzer
const analyzer = new WebAudioManager.AnalyzerNode(wam.ctx);

// connect the analyzer to speakers
analyzer.connectNode(wam.gain);

// setup analyzer
analyzer.registerBand('kick', 50, 70);
analyzer.registerBand('highFreq', 1500, 2200);


//create an AudioTrack and start to load
const track = new WebAudioManager.AudioTrack({
	url: './test.mp3',
	preload: true
}, wam.ctx());

// connect the track to analyzer
track.gain.connectNode(analyzer);

// example function of beat detection
function analyzeAudio(){
	// every frame call this function
    window.requestAnimationFrame(analyzeAudio);
    
    // update track data 
    analyzer.update();

    // return the number of frame from last detection
    var isBeatDetected = analyzer.detectBeat();
    
    // scale an element according to kick level
    div.style.transform = 'scale('+ analyzer.getFreqBand('kick') +')';
}
// start to analyze audio that come to the analyzer
analyzeAudio();
```