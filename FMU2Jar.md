
Fmu2Jar is a command line tool for packaging an FMU into a Java library. This allows you to use the FMU as any other Java library. 
The generated library also exposes all variables from the FMU through a type safe API.
Both Co-Simulation and Model Exchange FMUs are supported.

E.g. an FMU with a variable named "Controller.speed" of type Real, will have the method

```java
    public RealVariable getController_speed();
``` 

### Usage

```
usage: fmu2jar
 -fmu <arg>    Path to the FMU
 -help         Prints this message
 -mavenLocal   Should the .jar be published to maven local? (optional)
 -out <arg>    Specify where to copy the generated .jar. Not needed if
               "-mavenLocal true". 

```

##### API example from java
```java
    try (ControlledTemperature fmu = ControlledTemperature.newInstance()) { 
        double value = fmu.getParameters().getTemperatureSource_T();
    } //fmu has been automatically terminated
```


##### API example from kotlin
```kotlin
    ControlledTemperature.newInstance().use { instance ->  
        val value: Double = instance.parameters.getTemperatureSource_T()   
    } //instance has been automatically terminated
```
