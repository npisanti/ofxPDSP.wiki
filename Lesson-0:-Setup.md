DISCLAIMER: I'm taking for granted you have a good knowledge of subtractive synthesis concepts and nomenclature, as learning it while writing and compiling code would be difficult. So if things like "ADSR" and "oscillator" doesn't mean anything to you you should start somewhere else, sorry.

Ok, first thing first be shure to understand how [`ofSoundStream`](http://openframeworks.cc/documentation/sound/ofSoundStream/) works, and also have a working oF example sound/audioOutputExample. 

Always remember that the oF `audioOut()` callback runs in another thread of you app, so sometimes i will talk about what methods are thread-safe and what not in the next lessons.

The basic building block you need to declare in your `ofApp.h` even for making a simple beeping sound are:
```cpp
    void exit();
    void audioOut(ofSoundBuffer &outBuffer);
    void patch();
    void audioOut(ofSoundBuffer &outBuffer); // the oF audio callback  
    ofSoundStream audioStream;
    pdsp::Processor engine;
```
ok, `exit()` and `patch()` are not mandatory but they will make our work easier.

and your `audioOut()` methods should look like this:  
```cpp
    void ofApp::audioOut(ofSoundBuffer &outBuffer) {
        engine.processAndCopyInterleaved(outBuffer.getBuffer().data(), outBuffer.getNumChannels(), outBuffer.getNumFrames()); 
    }
```

In pdsp we are always connecting objects using the >> operator (also called "patch" operator). A pdsp::Processor will always be the end of the chain, and when its `process...()` methods are called all the connected objects evaluate each others. The result will be copied to the output buffer and streamed out by your system audio drivers.

In your setup method you should set the buffer size and the sample rate and then init pdsp and the soundstream, for example:
```cpp
    // somewhere at the end of your setup() method
    patch();
    int expectedBufferSize = 512; 
    double sampleRate = 44100.0; 
    ofxPDSPSetup( expectedBufferSize, sampleRate ); // never forget this
    ofSoundStreamListDevices(); // lists available devices IDs
    audioStream.setDeviceID(0); // set the right id for this
    audioStream.setup(this, 2, 0, static_cast<int>(sampleRate), expectedBufferSize, 3); 
```

Those are the basic things to get your system running, now we can patch something.

PS: It is also a good idea to close the stream before exiting

```cpp
void ofApp::exit() {
    // we clean everything before shutting down
	audioStream.stop();
	audioStream.close();
}
```

You can find the code for our init app [here](https://github.com/npisanti/pdsp-lessons/tree/master/init). We will use this code as starting point for many lesson, you need only to change `audioStream.setDeviceID(0)` and use your system output device id

Now you are read for the [next lesson](https://github.com/npisanti/ofxPDSP/wiki/Lesson-1:-Patching).