for this tutorial we need the basic setup object and also:
```cpp
    pdsp::VAOscillator osc;
    pdsp::Amp amp
    pdsp::Processor engine; // the name is the same and it is called in audioOut as seen in the setup wiki
```

we will do our patching in the of `setup()` method, before calling `ofxPDSPSetup()`.   