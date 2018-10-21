
To apply the plugin in your Gradle project, simply add

```gradle
plugins {
    id "no.mechatronics.sfi.fmi4j.FmuPlugin" version "0.6.0"
}
```

The plugin will automatically adds a dependency to the FMI4j artifact ```fmi-import```. It defaults to the _implementation_ configuration. You can change this behavior through the _fmi4j_ extension. You may also set the version to use. E.g:

```gradle
fmi4j {
    version = "0.12.1"
    configurationName = "compile"
}
```

This will let you write code similar to this:

```kotlin
fun main(args: Array<String>) {

    ControlledTemperature.newInstance().use { slave ->

        slave.setupExperiment()
        slave.enterInitializationMode()
        slave.exitInitializationMode()

        //Variables are grouped by causality and have types!
        val tempRef: RealVariable
                = instance.outputs.temperature_Reference()

        val stop = 0.1
        val stepSize = 1E-4
        while (slave.simulationTime <= stop) {

            if (!slave.doStep(stepSize)) {
                break
            }

            tempRef.read(slave).also {
                println("t=${slave.simulationTime}, ${tempRef.name}=${it.value}")
            }

        }

    }

}
```

Where __ControlledTemperature__ is the name of the FMU and _temperature_Reference_ is a real valued variable named _temperature.reference_ with OUTPUT causality.