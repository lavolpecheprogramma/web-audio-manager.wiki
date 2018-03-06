### Constructor
``` javascript
const analyzer = new WebAudioManager.AnalyzerNode(wam.ctx);
```	

### connectNode(nodeTo)
``` javascript
analyzer.connectNode(wam.gain);
```
### disconnectNode()
``` javascript
analyzer.disconnectNode()
```

### setupBeatDetection(opts)
``` javascript
analyzer.setupBeatDetection({
	holdTime: 30, //num of frames to hold a beat
    decay: 0.98,
    beatMin: 0.5 //a volume less than this is no beat
})
```
### detectBeat()
``` javascript
analyzer.detectBeat()
```

### registerBand(name, start, end)
``` javascript
analyzer.registerBand('kick', 50, 70);
```
### getFreqBand(id)
``` javascript
const currentKickLevel = analyzer.getFreqBand('kick')
```
### getAllFreqBand()
``` javascript
const allRegistererBandLevel = analyzer.getAllFreqBand();
```

### update()
``` javascript
analyzer.update()
```
