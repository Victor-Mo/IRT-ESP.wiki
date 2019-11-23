Message with the high bit (7) low (0x00 - 0x7F) are 'set' messages these are send from the thermostat to the boiler for setting parameters. Messages with the high bit (7) high (0x80-0xFF) are 'get' messages. The thermostat sends these messages to request parameters from the boiler.

# Set messages
Set messages are always 4 bytes long. The first byte is the telegram type (0x00-0x7f) the second byte is the value to be set, the remaining two bytes are not used: `TT VV xx xx`

# Get messages
Get messages are 5 bytes long. The first 4 bytes are send by the thermostat followed by a single response byte from the boiler. The first byte is the telegram type (0x80 - 0xFF) followed by 3 unused bytes, followed by the boilers response: `TT xx xx xx RR`

# Telegram Type : 0x05 (Set)

Enable or disable warm water

Example:
```
05 04 E2 A6
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x05) | |
| 1 | mode | 0x00 warm water production off,<br>0x04 warm water production on |
| 2-3 | not used | |

# Telegram Type : 0x07 (Set)

Request heating water temperature

Example:
```
07 CF D0 6C
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x07) | |
| 1 | temperature | A value request a specific water temperature. The value seems the be an index between 0x00 and 0xFF. It is related to the maximum water temperature setting of Telegram 0x90. This value will never be greater then the maximum value reported by the 0x90 telegram. |
| 2-3 | not used | |

# Telegram Type : 0x73 (Set)

Unknown

Example:
```
73 52 25 43
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x73) | |
| 1 | unknown | |
| 2-3 | not used | |

# Telegram Type : 0x78 (Set)

Unknown

Example:
```
78 07 FF A1
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x78) | |
| 1 | unknown | |
| 2-3 | not used | |

# Telegram Type : 0x82 (Get)

Boiler status

Example:
```
82 4A 0A 3E 84
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x82) | |
| 1-3 | not used | |
| 4 | status | bit 7: 0x80 - Burner on<br>bit 6: 0x40 - ??<br>bit 5: 0x20 - Warm Water<br>bit 4: 0x10 - 3-way valve (0 - cv / 1 - ww)<br>bit 3: 0x08 - ??<br>bit 2: 0x04 - central heating on<br>bit 1: 0x02 - ?? (seems to be 1 in maintenance mode)<br>bit 0: 0x01 - Warm Water|

# Telegram Type : 0x83 (Get)

Unknown

Example:
```
83 C3 79 E1 00
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x83) | |
| 1-3 | not used | |
| 4 | unknown | |

# Telegram Type : 0x85 (Get)

Unknown

Example:
```
85 C3 79 E7 74
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x85) | |
| 1-3 | not used | |
| 4 | unknown | |

# Telegram Type : 0x86 (Get)

Burner max power setting. This message reports the setting on the UBA of the max power setting (1-10).

Example:
```
86 C3 79 E4 E9
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x86) | |
| 1-3 | not used | |
| 4 | max  burner | Reports the maximum burner power setting (1-10)|

I did some measurements on my boiler, below the results:

|setting on<br>boiler|value in telegram|
|-|-|
|1|0x16|
|3|0x40|
|5|0x75|
|7|0x9B|
|10|0xE9|

# Telegram Type : 0x8A (Get)

Reports the temperature of the external temperature sensor of the boiler.

Example:
```
8A C3 79 E8 67
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x8A) | |
| 1-3 | not used | |
| 4 | temperature | |

I do not have an extremal temperate sensor. I have but in two separate resistor:
0x9A - 15.38kOhm resistor
0x67 - 6.93kOhm resistor

# Telegram Type : 0x90 (Get)

Maximum heating water temperate. This is the value of the knob on the boiler controlling the maximum (heating)water temperature.

Example:
```
90 AE 5F B0 CF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x90) | |
| 1-3 | not used | |
| 4 | temperature | Index value of the knob. when set on 40 degrees it reports 0x15, when set to 90 degrees it reports 0xEA. |

I did some measurements on my boiler, below the results:

|setting on<br>boiler|value in telegram|
|-|-|
|40|0x15|
|50|0x35|
|60|0x6A|
|70|0x90|
|80|0xBF|
|90|0xEA|

# Telegram Type : 0x93 (Get)

Pump on or off

Example:
```
93 C3 79 E1 FF
```

| pos | description | notes |
| - | - | - |
| 0 | type (0x93) | |
| 1-3 | not used | |
| 4 | pump | 0x00 - pump running<br>0xFF - pump off|

# Telegram Type : 0xA3 (Get)

Display code (-H, =H)

Example:
```
A3 07 D3 CA 53
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA3) | |
| 1-3 | not used | |
| 4 | status | bit 7: 0x80 - 0 - normal status, 1 - Fault code<br>bit 6: 0x40 - display code 1<br>bit 5: 0x20 - display code 1<br>bit 4: 0x10 - display code 1<br>bit 3: 0x08 - display code 1<br>bit 2: 0x04 - display code 2<br>bit 1: 0x02 - display code 2<br>bit 0: 0x01 - display code 2|

# Telegram Type : 0xA4 (Get)

Current water temperature in Celsius.

Example:
```
A4 5D 17 42 19
```

| pos | description | notes |
| - | - | - |
| 0 | type (0xA4) | |
| 1-3 | not used | |
| 4 | temperature | water temperature in Celsius|

