FMI4j support version 2.0 of FMI for Model Exchange (ME). While you are free to solve ME models on you own, FMI4j will do it for you when being provided with an integrator. Any integrator from [Commons Math](http://commons.apache.org/proper/commons-math/userguide/ode.html) can be used. 


##### Java API
```java
FirstOrderIntegrator integrator = new ClassicalRungeKuttaIntegrator(1E-3);
FmuFile fmuFile = FmuFile.from(new File("path/to/fmu.fmu"));
try (FmiSimulation fmu = fmuFile.asModelExchangeFmu()
                        .newInstance(integrator)) {

    //assign custom start values
    ...

    if (fmu.init()) {
       double dt = 1d/100;
       while (fmu.getCurrentTime() < 5) {
           if (!fmu.step(dt)) {
             break;
           }
       } 
    }
    
} //fmu is terminated
```

##### Kotlin API
```kotlin
val integrator = ClassicalRungeKuttaIntegrator(1E-3)
val fmuFile = FmuFile.from(File("path/to/fmu.fmu"))
fmuFile.asModelExchangeFmu()
        .newInstance(integrator).use { fmu -> 
        
            //assign custom start values
            ...
        
            if (fmu.init()) {
                val dt = 1.0/100;
                while (fmu.currentTime < 5) {
                    if (!fmu.step(dt)) {
                      break
                    }
                }
            }

        } //fmu is terminated
```

