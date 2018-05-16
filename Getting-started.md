

New FMU instances are created using the FmuFile ```FmuFile.from(path)```.

```java
Fmu fmu = Fmu.from(new File("myFmu.fmu")); //also takes URL as an argument

CoSimulationFmu csFmu1 = fmuFile.asCoSimulationFmu().newInstance(); // Co-simulation
CoSimulationFmu csFmu2 = fmuFile.asCoSimulationFmu().newInstance();

ModelExchangeFmu meFmu1 = fmu.asModelExchangeFmu().newInstance(); //Model Exchange
val integrator = new EulerIntergrator(1E-3)
ModelExchangeFmuWithIntegrator meFmu2 = fmuFile.asModelExchangeFmu().newInstance(integrator); //Self-integrating Model Exchange model
 
```

If the FMU allows it, new instances share the same C pointer.
FMUs cleans up after themselves on application exit.