
To apply the plugin in your Gradle project, simply add

```gradle
plugins {
    id "no.mechatronics.sfi.fmi4j.FmuPlugin" version "0.2.1"
}
```

The plugin will automatically adds a dependency to the FMI4j artifact ```fmi-import```. It defaults to the _implementation_ configuration. You can change this behaviour through the _fmi4j_ extension. You may also set the version to use. E.g:

```gradle
fmi4j {
    version = "0.9"
    configurationName = "compile"
}
```

This will let you write code similar to this:

```kotlin
fun main(args: Array<String>) {

    ControlledTemperature.newInstance().use { instance ->

        instance.init()

        //Variables are grouped by causality and have types!
        val tempRef: RealVariable
                = instance.outputs.temperature_Reference()

        val stop = 10.0
        val stepSize = 1E-2
        while (instance.currentTime <= stop) {

            if (!instance.doStep(stepSize)) {
                break;
            }

            val read = tempRef.read()
            println("t=${instance.currentTime}, ${tempRef.name}=${read.value}")

        }

    }

}
```

Where __ControlledTemperature__ is the name of the FMU and __temperature_Reference__ is a real valued variable named __temperature.reference__ with OUTPUT causality.