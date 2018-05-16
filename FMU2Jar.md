
Fmu2Jar is a command line tool for packaging an FMU into a Java library. This allows you to use the FMU as any other Java library. 
The generated library also exposes all variables from the FMU through a type safe API.
Both Co-Simulation and Model Exchange FMUs are supported.

E.g. an FMU with a variable named "Controller.speed" of type Real, will have the methods

```java
    public FmuRead<Double> getController_speed();
    public FmiStatus setController_speed(double speed);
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

Here is an example of how the generated code looks like:

```kotlin

class ControlledTemperature private constructor(
    val instance: FmiSimulation
) : FmiSimulation by instance {

    companion object {
        
        // if model support CS
        @JvmStatic
        fun newInstance(): ControlledTemperature {...}
        //if model support ME
        @JvmStatic
        fun newInstance(integrator: FirstOrderIntegrator) {}
    }

    val locals = Locals()
    val inputs = Inputs()
    val outputs = Outputs()
    val parameters = Parameters()
    val calculatedParameters = CalculatedParameters()

    inner class Inputs {
        ...
    }

    inner class Outputs {
        
        /**
         * Temperature_Reference
         * Causality=OUTPUT
         * Variability=CONTINUOUS
         */
        fun getTemperature_Reference() = instance.variableAccessor.getReal(46)
            
        /**
         * Temperature_Room
         * Causality=OUTPUT
         * Variability=CONTINUOUS
         * min=2.0
         * max=4.0
         */
        fun getTemperature_Room() = instance.variableAccessor.getReal(47)
            
    }
        
    ...
            
}
```

Notice how the javadoc is populated with info from the ```modelDescription.xml```, and variables are sorted by their causality.
