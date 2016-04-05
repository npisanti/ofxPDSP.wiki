DISCLAIMER: I'm taking for granted you have a good knowledge of subtractive synthesis concepts and nomenclature, as learning it while writing and compiling code would be difficult. So if things like "ADSR" and "oscillator" doesn't mean anything to you you should start somewhere else, sorry.

Ok, first thing first be shure to read about the [`openFrameworks sound stream`](http://openframeworks.cc/documentation/sound/ofSoundStream/) works, and also have a working oF example sound/audioOutputExample. 

Always remember that the oF audio callback runs in another thread of you app, so sometimes i will talk about what methods are thread-safe and what not in the next lessons.

The basic building block you need to declare in your `ofApp.h` even for making a simple beeping sound are:
```cpp
    void patch();
    
    // pdsp modules
    ofxPDSPEngine engine;
```
`patch()` is not mandatory, but will make following these tutorials simpler.

In pdsp we are always connecting objects using the >> operator (also called "patch" operator). A ofxPDSPEngine will always be the end of the chain, it will start and stop the input and output audio streams and it will fill the audio buffers.

In your setup method you should set the right device ID for the ofxPDSPEngine and then start it with the right sample rate and buffer size.
```cpp
void ofApp::setup(){
    
    //-------------------GRAPHIC SETUP--------------
    ofBackground(0);
    ofSetFrameRate(30);
    
    //--------PATCHING-------
    patch();
    cout<<"finished patching\n";
    
    //------------SETUPS AND START AUDIO-------------
    engine.listDevices();
    engine.setDeviceID(0); // REMEMBER TO SET THIS AT THE RIGHT INDEX!!!!
    engine.setup( 44100, 512, 3); 
    
}

```

Those are the basic things to get your system running, now we can patch something.

You can find the code for our init app [here](https://github.com/npisanti/pdsp-lessons/tree/master/init). We will use this code as starting point for many lesson, you need only to change `engine.setDeviceID(0)` and use your system output device id.

Now you are ready for the [next lesson](https://github.com/npisanti/ofxPDSP/wiki/Lesson-1:-Patching).
