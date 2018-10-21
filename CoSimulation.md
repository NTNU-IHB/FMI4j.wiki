FMI4j supports version 2.0 of FMI for Co-Simulation

##### Java API
```java
Fmu fmu = Fmu.from(new File("path/to/fmu.fmu"));
try(FmuSlave slave = fmu.asCoSimulationFmu().newInstance()) {

    RealVariable myVar = slave.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.setStart(2d);
                
    slave.setupExperiment();
    slave.enterInitializationMode();
    slave.exitInitializationMode();
        
    double myValue = myVar.read().getValue(); //read
    FmiStatus status = myVar.write(5d); //write
     
    double stop = 10    
    double stepSize = 1.0/100;
    while (slave.getSimulationTime() <= stop) {
        if (!slave.doStep(stepSize)) {
            break;
        }
     }
    
} //slave is terminated
```

##### Kotlin API

```kotlin
val fmu = Fmu.from(File("path/to/fmu.fmu"))
fmuFile.asCoSimulationFmu().newInstance().use { slave -> 

    val myVar = slave.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.start = 2.0
    
    instance.init()
    
    val myVal = myVar.read().value //read
    val status = myVar.write(5.0) //write
    
    double stop = 10 .0   
    double stepSize = 1.0/100;
    while (slave.simulationTime <= stop) {
        if (!slave.doStep(stepSize)) {
            break;
        }
     }
    
} //slave is terminated
```