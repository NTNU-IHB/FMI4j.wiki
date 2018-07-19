

New FMU instances are created using the Fmu class ```Fmu.from(path)```.

```java
Fmu fmu = Fmu.from(new File("myFmu.fmu")); //also takes URL as an argument

CoSimulationFmuInstance csFmu1 = fmuFile.asCoSimulationFmu().newInstance(); // Co-simulation
CoSimulationFmuInstance csFmu2 = fmuFile.asCoSimulationFmu().newInstance();

ModelExchangeFmuInstance meFmu1 = fmu.asModelExchangeFmu().newInstance(); //Model Exchange
EulerIntergratorintegrator solver = new EulerIntergrator(1E-3);
ModelExchangeFmuStepper meFmu2 = fmuFile.asModelExchangeFmu().newInstance(solver); //Self-integrating Model Exchange model
 
```

If the FMU allows it, new instances share the same C pointer.
FMUs cleans up after themselves on application exit.
