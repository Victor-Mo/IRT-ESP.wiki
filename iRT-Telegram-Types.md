Message with the high bit (7) low (0x00 - 0x7F) are 'set' messages these are send from the thermostat to the boiler for setting parameters. Messages with the high bit (7) high (0x80-0xFF) are 'get' messages. The thermostat sends these messages to request parameters from the boiler.

# Set messages
Set messages are always 4 bytes long. The first byte is the telegram type (0x00-0x7f) the second byte is the value to be set, the remaining two bytes are not used: `TT VV xx xx`

# Get messages
Get messages are 5 bytes long. The first 4 bytes are send by the thermostat followed by a single response byte from the boiler. The first byte is the telegram type (0x80 - 0xFF) followed by 3 unused bytes, followed by the boilers response: `TT xx xx xx RR`

# Telegram Type : 0x05

Enable or disable warm water

Example:
```
05 04 E2 A6
```


| pos | description | notes |
| - | - | - |
| 0 | Type (0x05) | |
| 1 | mode | 0x00 warm water production off, 0x04 warm water production on |
| 2-3 | not used |  |

