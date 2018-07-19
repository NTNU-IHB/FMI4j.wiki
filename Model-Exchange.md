FMI4j support version 2.0 of FMI for Model Exchange (ME). While you are free to solve ME models on you own, FMI4j will do it for you when being provided with an integrator. Any integrator from [Commons Math](http://commons.apache.org/proper/commons-math/userguide/ode.html) can be used. 


##### Java API
```java
FirstOrderIntegrator integrator = new ClassicalRungeKuttaIntegrator(1E-3);
Fmu fmu = Fmu.from(new File("path/to/fmu.fmu"));
try (FmiSimulation instance = fmu.asModelExchangeFmu()
                        .newInstance(integrator)) {

    //assign custom start values
    ...

    instance.init();
    double dt = 1d/100;
    while (instance.getCurrentTime() < 5) {
        if (!instance.step(dt)) {
             break;
        }
    }
    
} //instance is terminated
```

##### Kotlin API
```kotlin
val integrator = ClassicalRungeKuttaIntegrator(1E-3)
val fmu = Fmu.from(File("path/to/fmu.fmu"))
fmu.asModelExchangeFmu()
        .newInstance(integrator).use { fmu -> 
        
            //assign custom start values
            ...
        
            instance.init()
            val dt = 1.0/100;
            while (instance.currentTime < 5) {
                if (!instance.step(dt)) {
                      break
                }
            }
            

        } //instance is terminated
```

