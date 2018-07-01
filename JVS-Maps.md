# Outrun 2 SP DX/SDX

## STANDARD

TODO

## UPLIGHT

### Test setup

- Switches: 2 players, 32 switches per player
- Coin slots: 1 slots
- Analog: 16 channels, 16 bit each
- General outputs: 1 bank (8 bit each)

### Inputs

- STEERING(1P): `analog[0]`
- STEERING(2P): *???*
- GAS(1P): `analogs[1]`
- GAS(2P): `analog[5]`
- BRAKE(1P): `analog[2]`
- BRAKE(2P): `analog[6]`
- GEAR POSITION: (DOWN) `player_switches[1][0] |= (1 << 4)`
- GEAR POSITION: (UP) `player_switches[1][0] |= (1 << 5)`
- START: `player_switches[0][0] |= (1 << 7)`
- VIEW CHANGE: `player_switches[0][0] |= (1 << 4)`
- SERVICE: `baseboard.service`, `player_switches[0][0] |= (1 << 6)`
- TEST: `baseboard.test`
- MOTION STOP: 

### Outputs

- START BUTTON: `output[0] |= 0x80`
- VIEW CHANGE BUTTON: `output[0] |= 0x08`
- TAIL LAMP: [See cabinets](cabinets)
- DRIVER LAMP L: `output[0] |= 0x20`
- DRIVER LAMP R: `output[0] |= 0x04`

## DX

TODO

## SDX

TODO

# Let's Go Jungle!: Lost on the Island of Spice

## Unknown (default cabinet?)

### Test setup

- Switches: 2 players, 32 switches per player
- Coin slots: 1 slots
- Analog: 8 channels, 16 bit each
- General outputs: 1 bank (8 bit each)

### Inputs

- 1P GUN X: `analog[1]`
- 1P GUN Y: `analog[0]`
- 1P GUN TRIGGER: *???*
- 1P START BUTTON: `player_input[0][0] |= (1 << 7)`
- 2P GUN X: *???*
- 2P GUN Y: `analogs[2]` (inverted?)
- 2P GUN TRIGGER: 
- 2P START BUTTON: 
- SERVICE: `baseboard.service`, `player_switches[0][0] |= (1 << 6)`
- TEST: `baseboard.test`

*There also seem to be gun sensors which are shown in the "output test"*

### Outputs

- 1P GUN MOTOR: `output[0] |= 0x08`
- 1P START LAMP: `output[0] |= 0x80`
- 2P GUN MOTOR: `output[0] |= 0x40`
- 2P START LAMP: `output[0] |= 0x10`
- ROOM LAMP: `output[0] |= 0x20`
- COIN LAMP: `output[0] |= 0x04`