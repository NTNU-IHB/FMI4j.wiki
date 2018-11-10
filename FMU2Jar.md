
Fmu2Jar is a command line tool for packaging an FMU into a Java library. This allows you to use the FMU as any other Java library. 
The generated library also exposes all variables from the FMU through a type safe API.
Both Co-Simulation and Model Exchange FMUs are supported, with the latter wrapped as Co-Simulation FMUs.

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
        RealVariable temperatureSource = fmu.getParameters().getTemperatureSource_T();
        double value = temperatureSource.read().getValue();
    } //fmu has been automatically terminated
```


##### API example from kotlin
```kotlin
    ControlledTemperature.newInstance().use { slave ->  
        instance.parameters.getTemperatureSource_T().apply {
           val value: Double = read().value
        }
    } //instance has been automatically terminated
```
