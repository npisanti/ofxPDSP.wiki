In this lesson we will learn about more basic functions. Copy again the [init](https://github.com/npisanti/pdsp-lessons/tree/master/init) app code and be ready to modify it. First we need to declare some modules we will use:
```cpp
    // pdsp modules
    pdsp::PRNoiseGen noise;
    pdsp::MultiLadder4 filter;
    pdsp::Amp amp;
    pdsp::TriggerControl gate;
    pdsp::ADSR ampEnv;
    pdsp::AHR modEnv;
    pdsp::PitchToFreq p2f;
    pdsp::Processor engine; 
```
now in the `ofApp.cpp` code:

```cpp
void ofApp::patch(){
    gate.out_trig() >> ampEnv.set(0.0f, 50.0f, 1.0f, 800.0f);
                       ampEnv * 0.5f >> amp.in_mod();
                               noise >> amp >> engine.channels[0];
                                        amp >> engine.channels[1;
}

void ofApp::mousePressed(int x, int y, int button){
    gate.trigger(1.0f);
}

void ofApp::mouseReleased(int x, int y, int button){
    gate.off();
}
```