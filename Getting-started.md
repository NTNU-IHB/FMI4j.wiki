

New FMU instances are created using the FMUBuilder ```FMUBuilder(path)```.

```java
File fmuFile = new File("myFmu.fmu");
FmuFile builder = FmuFile(path); //also takes URL as an argument

CoSimulationFmu csFmu1 = fmuFile.asCoSimulationFmu().newInstance(); // Co-simulation
CoSimulationFmu csFmu2 = fmuFile.asCoSimulationFmu().newInstance();

ModelExchangeFmu meFmu1 = fmuFile.asModelExchangeFmu().newInstance(); //Model Exchange
val integrator = new EulerIntergrator(1E-3)
ModelExchangeFmuWithIntegrator meFmu2 = fmuFile.asModelExchangeFmu().newInstance(integrator); //Self-integrating Model Exchange model
 
```

If the FMU allows it, new instances share the same C pointer.
FMUs cleans up after themselves on application exit.