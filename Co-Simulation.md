FMI4j supports version 2.0 of FMI for Co-Simulation

##### Java API
```java
FMUBuilder builder = new FmuBuilder(new File("path/to/fmu.fmu"));
try(FmiSimulation fmu = builder.asCoSimulationFmu().newInstance()) {

    RealVariable myVar = fmu.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.setStart(2d);
                
    if (fmu.init() == FmiStatus.OK) {
        
        double myValue = myVar.read().getValue(); //read
        FmiStatus status = myVar.write(5d); //write
        
        double dt = 1d/100;
        while (fmu.getCurrentTime() < 10) {
            val status = fmu.doStep(dt);
        }
    }
} //fmu is terminated
```

##### Kotlin API

```kotlin
val builder = FmuBuilder(File("path/to/fmu.fmu"))
builder.asCoSimulationFmu().newInstance().use { fmu -> 

    val myVar =  fmu.getVariableByName("myVar").asRealVariable()

    //assign custom start values
    myVar.start = 2.0
    
    if (fmu.init() == FmiStatus.OK) {
    
        val myVal = myVar.read().value //read
        val status = myVar.write(5.0) //write
    
        val dt = 1.0/100
        while (fmu.currentTime < 10.0) {
            fmu.doStep(dt);
        }
    }
    
} //fmu is terminated
```