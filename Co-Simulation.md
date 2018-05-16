FMI4j supports version 2.0 of FMI for Co-Simulation

##### Java API
```java
Fmu fmu = Fmu.from(new File("path/to/fmu.fmu"));
try(FmiSimulation instance = fmu.asCoSimulationFmu().newInstance()) {

    RealVariable myVar = instance.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.setStart(2d);
                
    instance.init(); //throws on error
        
    double myValue = myVar.read().getValue(); //read
    FmiStatus status = myVar.write(5d); //write
        
    double dt = 1d/100;
    while (instance.getCurrentTime() < 10) {
        instance.doStep(dt);
     }
    
} //instance is terminated
```

##### Kotlin API

```kotlin
val fmu = Fmu.from(File("path/to/fmu.fmu"))
fmuFile.asCoSimulationFmu().newInstance().use { instance -> 

    val myVar = instance.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.start = 2.0
    
    instance.init()
    
    val myVal = myVar.read().value //read
    val status = myVar.write(5.0) //write
    
    val dt = 1.0/100
    while (instance.currentTime < 10.0) {
        instance.doStep(dt);
    }
    
} //instance is terminated
```