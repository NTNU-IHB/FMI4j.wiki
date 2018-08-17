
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