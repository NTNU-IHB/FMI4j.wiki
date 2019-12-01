
New FMU instances are created using the Fmu class ```Fmu.from(path)```.

```java
Fmu fmu = Fmu.from(new File("myFmu.fmu")); //also takes URL as an argument

CoSimulationFmuInstance csFmu1 = fmuFile.asCoSimulationFmu().newInstance("slave1"); // Co-simulation
CoSimulationFmuInstance csFmu2 = fmuFile.asCoSimulationFmu().newInstance("slave2")

ModelExchangeFmuInstance meFmu1 = fmu.asModelExchangeFmu().newInstance("slave3"); //Model Exchange

```
