In this lesson we will learn about making new modules out of basic elements. Copy again the [init](https://github.com/npisanti/pdsp-lessons/tree/master/init) app code and be ready to modify it. 
Also add a theremin.h file to you /src folder. We will write our new class in the .h code (really bad coding practice, but we are just sketching).
In theremin.h 
```cpp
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