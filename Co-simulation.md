FMI4j supports version 2.0 of FMI for Co-Simulation

##### Java API
```java
Fmu fmu = Fmu.from(new File("path/to/fmu.fmu"));
try(FmuSlave slave = fmu.asCoSimulationFmu().newInstance()) {

    RealVariable myVar = slave.getVariableByName("myVar").asRealVariable()

    slave.simpleSetup();

    double myValue = myVar.read(slave).getValue(); //read
    boolean success = myVar.write(slave, 5d); //write
     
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

    slave.simpleSetup()
    
    val myVal = myVar.read(slave).value //read
    val success = myVar.write(slave, 5.0) //write
    
    val stop = 10.0   
    val stepSize = 1.0/100
    while (slave.simulationTime <= stop) {
        if (!slave.doStep(stepSize)) {
            break
        }
     }
    
} //slave is terminated
```