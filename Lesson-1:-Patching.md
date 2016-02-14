for this tutorial we need the basic setup object and also:
```cpp
    pdsp::VAOscillator osc;
    pdsp::Amp amp
    pdsp::Processor engine; // the name is the same and it is called in audioOut as seen in the setup wiki
```

we will do our patching in the of `setup()` method, before calling `ofxPDSPSetup()`.   

You can use the patch operator >> to connect pdsp objects (that we will call "modules"). All the modules have some input and outputs, when you use the >> operator you are connecting one of those outputs to one of those inputs. For example in the setup method, before `ofxPDSPSetup()` we could write.

```cpp
    osc >> engine.channels[0];
```
we have just patched the oscillator output to our system left channel. Lower your system volume out, compile and run. You should hear a buzzing pitched sound from your left speaker / headphone.