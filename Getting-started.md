

New FMU instances are created using the FMUBuilder ```FMUBuilder(path)```.

```java
File path = new File("myFmu.fmu");
FmuBuilder builder = FmuBuilder(path); //also takes URL as an argument

CoSimulationFmu csFmu1 = builder.asCoSimulationFmu().newInstance(); // Co-simulation
CoSimulationFmu csFmu2 = builder.asCoSimulationFmu().newInstance();

ModelExchangeFmu meFmu1 = builder.asModelExchangeFmu().newInstance(); //Model Exchange
ModelExchangeFmuWithIntegrator meFmu2 = builder.asModelExchangeFmu().newInstance(new EulerIntergrator(1E-3)); //Self-integrating Model Exchange model
 
```

If the FMU allows it, new instances share the same C pointer.