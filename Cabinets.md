## Note

**Also see [[JVS Maps]] for more input details.**

# OutRun 2 SP SDX

## Full motion cabinet (Including taillights)

Connected via ttyS1:

```
  A    B    C    D    E    F    G    H    I    J    K    L    M    N    O
0xFF 0xF2 0x00 0x11 0x23 0xFE 0xFE 0xFE 0xFE 0xFE 0xFE 0xFE 0xFE 0xFE 0x3B  Base
            1                                                           1   Initialize
             1                                                           1  L ACT CW
             3                                                           3  L ACT CCW
             2                                                           2  R ACT CW
             4                                                           4  R ACT CCW
             5                                                           5  LR ACT CW
             6                                                           6  LR ACT CCW
             7                                                           7  L ACT CW R ACT CCW
             8                                                           8  L ACT CCW R ACT CW
                  0                                                      0  ACT Move Speed: Low
                  1                                                      1  ACT Move Speed: Mid
                  2                                                      2  ACT Move Speed: High
                       0                                                 0  Tail Lamp Off
                      -2                                                +2  Tail Lamp On
                      -1                                                -1  Tail Lamp All On
```

* A = Sync?
* B = ~(Length of packet)? (Always 13)
* CDE = Data
* FGHIJKLMN = Reserved?
* O = Checksum (Sum of 4 bit nibbles gets close)


## Drive Board (Wheel feedback?)

Connected via ttyS0:

```
  A    B    C    D    E    F    G
0xFF 0x00 0x00 0x7D 0x00 0x00 0x02 Initialize

Once the menu aborts the action:
0x84 0x01 0x00 0x04 0x01 0x00 0x00
0x80 0x00 0x00 0x00 0x00 0x00 0x00
0x84 0x01 0x00 0x04 0x01 0x00 0x00
0x80 0x00 0x00 0x00 0x00 0x00 0x00
```

* A = Sync? Packet type maybe?
* BCDEFG = ?


## More notes:

```
(from JenTest_OR2_EnabledSecretMenu)

Terms:

  hardacu = Cabinet actuators for deluxe motion
  hardcom = Wheel torque
  steer* API = API on top of hardcom?!
  CabinetCtrl* API = API on top of steer* API


MIDI:

  Normally we will need 6 bytes for each note of a chord:
  [9n][pitch][velocity] and [8n][pitch][velocity] 

Sega MIDI:

  JayFoxRox: 
  JayFoxRox: that's being done in steerReqSendA
  JayFoxRox: steerReqSend 

Functions:

  steerReqSendA

    basicly they send 6 bytes, which is 2x 3 byte commands
    which are user controlled MIDI commands, if one of the blocks is unused their command ID is 0x7D which is unspecified with MIDI because the status bit 0x80 is not set
    so effectively you have 3 methods of sending: first command only, second command only, both commands
    The number of used commands is in a4:

      if (a4 == 0) { buffer = { a1, a2, a3, 0x7D, 0x00, 0x00 }; }
      if (a4 == 1) { buffer = { 0x7D, 0x00, 0x00, a1, a2, a3 }; }
      if (a4 == 2) { buffer = { a1, a2, a3, a1, a2, a3 }; }

  steerReqSend

    will combine 6 bytes from parameters into the final message buffer

  steerReqSendOut

    It will set the status bit in the MIDI Message
    will calculate a XOR checksum and forward data to steerSendOut
  
      buffer = { b[0] | 0x80, b[1], b[2], b[3], b[4], b[5], ..., XOR(&b[0],len) }

    It will queue up up to 24 bytes this way! It seems to use 8 bytes per command and some sort of "MIDI Running Status"

  steerSendOut

    will send the actual message via hardcom which is a linux write wrapper

  CabinetCtrlMidi_Input
  CabinetCtrlMidi_Server
  CabinetCtrl_Turn
  CabinetCtrl_InitWork (displays power?!)

  DrCtrlMoveProgSend (uploads a new progam? has printf)


Variables:
  
  strCtrl[6] = Number of connected wheels?



Assumption:

  Each command is broken into 2 parts: left motor (player 0), right motor (player 1)
  - 11,32,04 = 
  - 06,47,02 = 
  - 03,XX,04 = Set torque to X
  - 00,00,00 = Disable all motors / reset?
  
  steerReqSendA(0,0,0,2) = Disable motors for both players ?
  steerReqSendA(4,1,0,2) = Set motor power of both players to 0% and choose clockwise spin if it would spin ?
  steerReqSendA(4,0,0x20,[0,1,2]) = Set motor to spin counter-clockwise to 0x20 for player 0 or 1 or both ?
  steerReqSendA(4,1,0x60,[0,1,2]) = Set motor to spin clockwise to 0x60 for player 0 or 1 or both ?
  steerReqSendA(3,power,4,[0,1,2]) = Set torque fade to power for player 0 or 1 or both ?
  steerReqSendA(3,power,4,[0,1,2]) = Set torque fade to power for player 0 or 1 or both ?
  steerReqSendA(3,16,4,0) = When activating player 0
  steerReqSendA(3,16,4,1) = When activating player 1
  steerReqSend(11,8*ctl[52],2*ctl[53],11,32,4) = When activating player 0
  steerReqSend(11,32,4,11,8*ctl[52],2*ctl[53]) = When activating player 1

Cabinet:

  Lamp 32 = Driver 1
  Lamp 4 = Driver 2
```