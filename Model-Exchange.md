FMI4j supports version 2.0 of FMI for Model Exchange (ME). While you are free to solve ME models on you own, FMI4j will handle it for you when provided with a solver. Any solver from [Commons Math](http://commons.apache.org/proper/commons-math/userguide/ode.html) can be used. 


##### Java API
```java
Solver solver = ApacheSolvers.euler(1E-3);
Fmu fmu = Fmu.from(new File("path/to/fmu.fmu"));
try (FmuSlave slave = fmu.asModelExchangeFmu()
                        .newInstance(solver)) {

    //assign custom start values
    ...

    slave.setupExperiment();
    slave.enterInitializationMode();
    slave.exitInitializationMode();

    double stepSize = 1.0/100;
    while (slave.getSimulationTime() <= 5) {
        if (!slave.doStep(stepSize)) {
             break;
        }
    }
    
} //slave is terminated
fmu.close();
```

##### Kotlin API
```kotlin
val solver = ApacheSolvers.rk4(1E-3)
val fmu = Fmu.from(File("path/to/fmu.fmu"))
fmu.asModelExchangeFmu()
        .newInstance(solver).use { slave -> 
        
            //assign custom start values
            ...
        
            slave.setupExperiment()
            slave.enterInitializationMode()
            slave.exitInitializationMode()

            val stepSize = 1.0/100;
            while (slave.simulationTime <= 5) {
                if (!slave.doStep(stepSize)) {
                      break
                }
            }
            

        } //slave is terminated
fmu.close()
```