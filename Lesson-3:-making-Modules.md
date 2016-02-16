In this lesson we will learn about making new modules out of basic elements. Copy again the [init](https://github.com/npisanti/pdsp-lessons/tree/master/init) app code and be ready to modify it. 
Also add a theremin.h file to you /src folder. We will write our new class in the .h code (really bad coding practice, but we are just sketching).
In theremin.h 
```cpp
#pragma once
#include "ofxPDSP.h"

class Theremin : public pdsp::Patchable{ 
public:
    Theremin() {
        //add inputs / outputs with this methods 
        addUnitInput("amp", amp.in_mod()); // arguments are tag and the Unit in/out to link to that tag
        addUnitInput("pitch", osc.in_pitch());
        addUnitOutput("signal", amp ); 
        //patching
        osc >> amp;
    }
private:
    pdsp::Amp amp;
    pdsp::FMOperator osc;
};
```
`pdsp::Patchable` is the base class you have to extend for creating new modules. Our `amp` and `osc` objects are private, but using the methods `addUnitInput(const char *tag, Patchable &unit)` we are making some of those objects inputs/outputs available for patching outside the class using the `in("tag")` and `out("tag") `methods. When you are adding an input you can set its tag name as first argument and you can select the input/output to assign as second argument ( if you are not selecting an in/out defaults are used).

So in our `ofApp.h`
```cpp
// remember to put this on the top
#include "theremin.h"

//then on the bottom
    // pdsp modules
    pdsp::Processor engine;
    Theremin theremin; //our new class
```