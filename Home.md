Passthrough interface board for the Gen2 Toyota Prius engine ECU (ECM). It sits on the ECU's 135-pin connector and breaks 62 of the signals out to screw terminals, so every engine-side signal can be measured, tapped or rewired without cutting or splicing the factory harness.

Companion board to the [PriusHVConnector](https://github.com/hakanrolsson/PriusHVConnector/wiki), which does the same job for the Hybrid Vehicle Control ECU.

![PriusECUConnector](https://github.com/hakanrolsson/PriusECUConnector/blob/main/PriusECUConnector-top.png)

# Shopping list
1) https://en.wikipedia.org/wiki/Toyota_Prius_(XW20)
2) https://github.com/hakanrolsson/PriusECUConnector (order the PCB from `gerber.zip` — 2 layers, 159 × 187 mm, e.g. JLCPCB)
3) TE Connectivity 6376430-2 connector (135-pin, 4 sections)
4) 31 × 2-pin screw terminals, 5.00 mm pitch
5) Mounting screws/standoffs for the 6 mounting holes
6) Some cables, switches and relays

# Board

| Property | Value |
|---|---|
| Dimensions | 159 × 187 mm |
| Layers | 2 (F.Cu / B.Cu) |
| ECU connector | J1 — TE Connectivity 6376430-2 (135-pin) |
| Breakout | J2–J32, 31 × 2-pin screw terminals (2 signals each) |
| Signals broken out | 62 of 135 ECU pins |

## ECU connector sections

| Section | ECU plug | TE pads |
|---|---|---|
| E6 | C | 1 – 31 |
| E4 | A | 32 – 66 |
| E5 | B | 67 – 101 |
| E7 | D | 102 – 135 |

Pin mapping: `A(n) = TE(31+n)`, `B(n) = TE(66+n)`, `C(n) = TE(n)`, `D(n) = TE(101+n)`.

# Connectors

Screw terminal is given as `J<n>.<pin>`, matching the silkscreen (pin 1 is the square pad).

|Name|ECU pin|TE pad|Screw terminal|Description|stm32-car|Other|
|----|-------|------|--------------|-----------|---------|-----|
|E04|A1 (E4)|32|J21.2|Body ground|||
|#10|A2 (E4)|33|J22.1|Injector #1|||
|#20|A3 (E4)|34|J22.2|Injector #2|||
|#30|A4 (E4)|35|J23.1|Injector #3|||
|#40|A5 (E4)|36|J23.2|Injector #4|||
|E02|A6 (E4)|37|J24.1|Body ground|||
|E01|A7 (E4)|38|J24.2|Body ground|||
|IGT1|A8 (E4)|39|J25.1|Ignition coil #1|||
|IGT2|A9 (E4)|40|J25.2|Ignition coil #2|||
|IGT3|A10 (E4)|41|J26.1|Ignition coil #3|||
|IGT4|A11 (E4)|42|J26.2|Ignition coil #4|||
|OCV-|A14 (E4)|45|J27.1|Camshaft timing oil control valve (VVT-i)|||
|OCV+|A15 (E4)|46|J27.2|Camshaft timing oil control valve (VVT-i)|||
|VC|A18 (E4)|49|J28.1|Sensor supply 5V (throttle position sensor)|||
|THW|A19 (E4)|50|J28.2|Engine coolant temperature sensor|||
|THA|A20 (E4)|51|J29.1|Intake air temperature sensor (in MAF)|||
|IGF|A23 (E4)|54|J29.2|Ignition coils (confirmation)|||
|G2|A26 (E4)|57|J30.1|Camshaft position sensor|||
|E2|A28 (E4)|59|J30.2|Sensor ground|||
|VTA2|A31 (E4)|62|J31.1|Throttle position sensor|||
|VTA|A32 (E4)|63|J31.2|Throttle position sensor|||
|NE+|A33 (E4)|64|J32.1|Crankshaft position sensor|||
|NE-|A34 (E4)|65|J32.2|Crankshaft position sensor|||
|KNK1|B1 (E5)|67|J14.2|Knock sensor|||
|EKNK|B2 (E5)|68|J15.1|Knock sensor ground|||
|ME01|B3 (E5)|69|J15.2|Body ground|||
|GE01|B4 (E5)|70|J16.1|Throttle actuator motor ground|||
|M-|B5 (E5)|71|J16.2|Throttle actuator motor|||
|M+|B6 (E5)|72|J17.1|Throttle actuator motor|||
|HA1A|B7 (E5)|73|J17.2|Air-fuel ratio sensor heater (bank 1 sensor 1)|||
|EVP1|B14 (E5)|80|J18.1|EVAP purge VSV|||
|MOPS|B15 (E5)|81|J18.2|Oil pressure switch|||
|A1A-|B22 (E5)|88|J19.1|Air-fuel ratio sensor (bank 1 sensor 1)|||
|A1A+|B23 (E5)|89|J19.2|Air-fuel ratio sensor (bank 1 sensor 1)|||
|E1|B28 (E5)|94|J20.1|Body ground|||
|EVG|B32 (E5)|98|J20.2|Mass air flow meter ground|||
|VG|B33 (E5)|99|J21.1|Mass air flow meter|||
|HT1B|C6 (E6)|6|J2.1|Heated oxygen sensor heater (bank 1 sensor 2)|||
|E03|C7 (E6)|7|J2.2|Body ground|||
|IGSW|C9 (E6)|9|J3.1|Ignition switch|||
|FC|C10 (E6)|10|J3.2|Fuel pump control (circuit opening relay)|||
|TC|C14 (E6)|14|J4.1|DLC3 (OBD connector)|||
|W|C18 (E6)|18|J4.2|Combination meter (check engine lamp)|||
|OX1B|C22 (E6)|22|J5.1|Heated oxygen sensor (bank 1 sensor 2)|||
|CANL|C30 (E6)|30|J5.2|Junction connector (CAN)|||
|CANH|C31 (E6)|31|J6.1|Junction connector (CAN)|||
|NEO|D1 (E7)|102|J6.2|Hybrid Vehicle Control ECU (crank signal out)|||
|GO|D2 (E7)|103|J7.1|Hybrid Vehicle Control ECU (cam signal out)|||
|+B|D4 (E7)|105|J7.2|EFI main relay (switched 12V)|||
|+BM|D5 (E7)|106|J8.1|Throttle actuator motor power|||
|BATT|D6 (E7)|107|J8.2|Battery (constant 12V)|||
|MREL|D7 (E7)|108|J9.1|EFI main relay control|||
|FAN|D8 (E7)|109|J9.2|Cooling fan relay|||
|CCV|D13 (E7)|114|J10.1|Canister closed valve (EVAP)|||
|WPL|D15 (E7)|116|J10.2|Coolant heat storage water pump|||
|TBP|D18 (E7)|119|J11.1|Tank bypass VSV (EVAP)|||
|WBAD|D20 (E7)|121|J11.2|Water valve (coolant heat storage)|||
|TAM|D21 (E7)|122|J12.1|Ambient temp. sensor|||
|WSL2|D23 (E7)|124|J12.2|Water valve (coolant heat storage)|||
|WSL1|D24 (E7)|125|J13.1|Water valve (coolant heat storage)|||
|PTNK|D30 (E7)|131|J13.2|Vapour pressure sensor (EVAP)|||
|THW2|D33 (E7)|134|J14.1|Water temp. sensor (coolant heat storage)|||

# Screw terminals

Left column J2–J14, middle column J15–J27, right column J28–J32 (as seen in the picture above).

|Terminal|Pin 1 (square pad)|Pin 2|
|--------|-----|-----|
|J2|HT1B|E03|
|J3|IGSW|FC|
|J4|TC|W|
|J5|OX1B|CANL|
|J6|CANH|NEO|
|J7|GO|+B|
|J8|+BM|BATT|
|J9|MREL|FAN|
|J10|CCV|WPL|
|J11|TBP|WBAD|
|J12|TAM|WSL2|
|J13|WSL1|PTNK|
|J14|THW2|KNK1|
|J15|EKNK|ME01|
|J16|GE01|M-|
|J17|M+|HA1A|
|J18|EVP1|MOPS|
|J19|A1A-|A1A+|
|J20|E1|EVG|
|J21|VG|E04|
|J22|#10|#20|
|J23|#30|#40|
|J24|E02|E01|
|J25|IGT1|IGT2|
|J26|IGT3|IGT4|
|J27|OCV-|OCV+|
|J28|VC|THW|
|J29|THA|IGF|
|J30|G2|E2|
|J31|VTA2|VTA|
|J32|NE+|NE-|

# Building the board
See [[Building the board]] for the full KiCad → FreeRouting → Gerber workflow.

# Links
https://github.com/hakanrolsson/PriusHVConnector/wiki

https://openinverter.org/forum/viewtopic.php?f=14&t=701&start=80

https://openinverter.org/wiki/Toyota_Prius_Gen2_Board

http://www.eaa-phev.org/wiki/Prius_PHEV_TechInfo#CAN_Tools
