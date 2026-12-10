---
source: "https://archive.org/details/bitsavers_univOfIlliLATOVPPT_4499698"
title: "univOfIllinoisUrbana :: plato :: X-50 PLATO V PPT"
author: ""
year: ""
captured_at: "2026-12-10T14:03:04Z"
updated_at: "2026-12-10T14:03:04Z"
capture_tool: "scrapem-book"
source_name: "archive"
keyword: "プラトン"
query: "Plato"
plain_text_url: "https://archive.org/download/bitsavers_univOfIlliLATOVPPT_4499698/X-50_PLATO_V_PPT_djvu.txt"
public_domain: true
subjects:
tags:
  - "古代哲学"
  - "イデア論"
  - "倫理学"
status: raw
---

# univOfIllinoisUrbana :: plato :: X-50 PLATO V PPT

- 著者: -
- 情報源: [archive](https://archive.org/details/bitsavers_univOfIlliLATOVPPT_4499698)
- パブリックドメイン: ✓

## Obsidian Links

- キーワード: [[プラトン]]
- 研究動向: [[プラトン-現代研究動向]]

## Full Text

PL M O V

l^^niniiimlik'llitsiiurnHHiTfTmiiuil

Copyright 1978
by Carroll Manufacturing
Champaign, IL

ii

TABLE OF CONTENTS

Page

ACKNOWLEDGEMENTS • • • • iii

INSTALLATION AND OPERATION iv

PLACEMENT iv

INPUT POWER REQUIREMENTS iv

Electrical iv

MECHANICAL iv

PLASMA PANEL iv

- LOGIC ELECTRONICS ". • V

KEYSET HOOKUP V

DATA INPUT (OUTPUT) V

POWER TURN-ON _ .- V

CONTROLS '. vi

Reset Switch vi

Abort Indicator vi

Console Switch vi

PLATO®V TERMINAL vii

DIAGRAMS 59

FUNCTIONAL BLOCK DIAGRAM 60

INTERNAL WIRING. . 62

CONNECTOR ASSIGNMENTS 63

LINE ADAPTORS 65

AC WIRING. , 66

POWER DISTRIBUTION ..... 67

PROCESSOR CARD LAYOUT 68

PROCESSOR PC - FRONT. 69

PROCESSOR PC - REAR 70

CPU 71

DECODING 73

INTERRUPT CONTROL 75

MEMORY 77

REFRESH CONTROL 79

SERIAL INTERFACE 81

PLASMA PANEL CONTROL 83

PANEL INTERFACE (X ADR) 86

PANEL INTERFACE (Y ADR) 88

. PANEL INTERFACE (DATA) 90

MODEM CARD 92

KEYSET 94

TOUCH PANEL OPERATION. 96

General 96

Circuit Operation. 96

Maintenance 96

PANEL REMOVAL. 100

ACKNOWLEDGEMENTS

The development of this report was due in large part to the efforts
of several people.

Jack Stifle wrote the X-50 report, which forms the major part of
the beginning of this manual. In addition, Jack Stifle, Mike Hightower
and the entire staff of Plato have been extremely helpful and cooperative
in providing the information necessary to document and manufacture the
terminal.

Special thanks are due to Roy Lipschutz, who did all of the drawings
and to Kathie Wissmiller for the typing and editing of this report.

iv

INSTALLATION AND OPERATION

PLACEMENT

The Carroll P2T2 is designed to fit on a standard 30" desk top
with keyset connected and placed against the front. The terminal oper-
ating environment is for room temperature conditions ranging from 20° to
40°C and moderate humidity.

INPUT POWER REQUIREMENTS
Electrical

The terminal requires electrical input power of 115 VAC, 50-60 Hz,
5A maximum. A power cord is included with each terminal.

MECHANICAL

Height: 21^ inches

Width: 18 inches

Depth (with Keyboard) : 23 inches

Weight: 90 pounds

Power: 115 V, 60 Hz, 5A

50°F to 100°F

10% to 80%

relative humidity

no condensation

PLASMA PANEL

Screen Area:

8.3 inches square (512 x 512 lines > 250,000
addressable points) .

Luminance :

Avg. point luminance exceeds 50 fl.

Capacity:

2048 1/8 inch character. Up to 4250 inches of
vectors ( . 033 inch grid) .

Write/Erase Speed:

3000 characters/second.

> 600 inches/second graphics.

V

Viewing Time: Until erased. (Static panel, will erase by

itself after typically 30 minutes.)
Full Screen Bulk Erase: 20 us.

Panel Assembly Includes Self-contained X-Y Decode and Driver Circuits for
both serial and parallel operation.

LOGIC ELECTRONICS

Input/Output interface (20 bits/word, 60 words/second)
Character generator 180 char/second

256 Character memory 128 ROM and 128 Alterable

KEYSET HOOKUP

The keyset connects to the front of the terminal through a flexible
cable approximately 2h feet long. The connector may be locked in place
with the retaining springs mounted on the chassis mating half of the connec-
tor. The flexible cord may be folded under the chassis if it is desirable
to place the keyset against the front of the terminal.

DATA INPUT (OUTPUT)

Data input (output) from (to) the computer or communications network
is at the Serial Data Connector. This connector is located on the rear of
the terminal and is identified by the marking "COMM." The connector is a
DB-25S type. The mating connector required is a DB-25P. One is supplied
with the terminal.

POWER TURN-ON

When all input-output connections and other conditions described above
have been satisfied the terminal is ready for turn-on. The power on switch
is at the lower center under the front ledge.

Within a second or two after turn-on, the plasma panel borders will
light. The borders can be seen at the edge of the display area although
they are partially masked by the front panel structure.

8080 P based
8K ROM
8K RAM

vi

CAUTION

If terminal is turned off, do not turn on again
for at least 10 seconds as this may damage high
voltage circuitry which drive the borders.

A check should be made to verify the fans are running. This may be
done by placing a hand at the rear of the terminal to detect air flow.
If the fan is not running, it is probable that the logic power supply fuse
is blown, and the terminal will not function, even though the panel borders
may be lit. Note that the terminal should not be operated if the fan is
not operating (or with the back removed) as it will not cool properly.

CONTROLS

The main control interface for the terminal is through the keyset which
transmits data to the computer. Two front panel switches and an indicator
are also provided. Their functions are described in subsequent paragraphs.

Reset Switch

The white RESET switch is a momentary type switch used for initializing
the terminal and clearing the "Abort" mode. The RESET switch will also
terminate any user program which may be running in the terminal.

Abort Indicator

When the terminal detects an error on input data, it enters the "Abort"

mode and turns on the red ABORT indicator. The indicator remains on as long

as the terminal is in the ABORT mode. The terminal remains in the abort

mode until it is cleared by an appropriate input word from the computer
or by actuation of the RESET switch.

Console Switch

This switch is at the lower left of the terminal. When pressed to the
left, the terminal is set for normal operation, as chosen by the user. When
in the right position, the console monitor routines have control, and provide
an on-screen presentation of register and program status. Details for use
of this feature are given subsequently.

THE PLATCT V TERMINAL
J.E. Stifle
Computer-based Education Research Laboratory
University of Illinois, Urbana, Illinois 61801

ABSTRACT

This report describes the architecture and programming of the
PLATO V terminal. This terminal contains an 8080 microprocessor and is
capable of being operated by programs resident in the terminal or by pro-
grams located in a host computer. The terminal contains 8k of memory
for storing local programs, a 4k ROM resident program which supervises
terminal operation, a 2k ROM character set and 2k of spare ROM memory.

PLATO is the registered trademark
of the University of Illinois.

I

Acknowledgments

The development of this terminal was due in large part to the
efforts of several people.

Mike Hightower and Ron Klass played a major role in the development
of the terminal firmware and the design of the ROM programming system.
Leonard Hedges performed the layout of the processor assembly and su-
pervised the construction of the terminal prototypes.

A special mention is due Donald Lee, who wrote an 8080 assembler
which greatly simplified and speeded the development of the terminal
firmware.

Bruce Sherwood helped define the external 10 protocol and Paul
Tenczar made a significant improvement in the character plotting pro-
gram.

A special thanks is due Joyce Lipschutz, who very patiently did
all of the typing and editing of this report, and to Roy Lipschutz,
who did all of the drawing.

TABLE OF CONTENTS
Chapter 1 - Terminal Architecture

1.0 General Description 1

1.1 Serial 10 Port 4

1.2 Abort Mode 5

1.3 Keyset 8

1.4 Touch Panel 8

1.5 External 10 8

1.6 Console Mode 10

1.7 Carrier interrupt 10

1.8 Display Interface 10

1.9 Memory 12

Chapter 2 - Operating Modes

2.0 PLATO Word Format 13

2.1 Control Word Format . 13

2.2 Processing Modes... 18

2.3 Mode 1. . . 19

2.4 Mode 2 19

2.5 Mode 3 20

2.6 Mode 4 ■. 30

2.7 Modes 5,6,7 31

2.8 Output Data Format 32

TABLE OP CONTENTS (continued)
Chapter 3 - Resident Program

3.0 General 34

3.1 Resident Subroutines.. , . 34

3.2 Resident Variables 44

3.3 Console Program 45

3.4 10 Addresses 47

Chapter 4-10 Bus Interface

4.0 Signal Definition 54

4.1 Timing... 55

4.2 External Device Specification §y

1

1. TERMINAL ARCHITECTURE

1. 0 General

The PLATO V terminal is actually a micro computer system contain-
ing all of the standard features of large computer systems including a
processing unit, memory, and an input-output (10) structure. Attach-
ing a plasma panel to the 10 structure and loading the appropriate pro-
gram in memory will make this system behave as a PLATO terminal . As
with any computer system, the contents of the memory determine the sys-
tem operating characteristics. This programmable feature enables the
terminal to be operated as a standard PLATO IV terminal or as a more
powerful PLATO V terminal with enhanced graphics capabilities.

This terminal may be operated by programs located in the central
computer, as in PLATO IV, or by local programs residing in the terminal
memory. The latter may be loaded into the terminal in much the same
manner as character set data is loaded, or they may be loaded from floppy
disks or other storage devices attached to the terminal. The terminal
is also capable of being operated in a time shared mode between local
and centrally resident programs.

It is this local programming feature which dramatically expands
the powerful and unique graphics capabilities of the PLATO system. In-
cluded in these graphics enhancements are:

• A character plotting rate in excess of 3000 characters per sec-
ond .

• Character plotting in both horizontal and vertical modes.

• Character plotting in two directions in both modes.

• Character magnification.

• A 6000 character per second selective block erase function.

A block diagram of the terminal is shown in Figure 1.0. Operation
of the terminal is under the supervision and control of an 8080 micro-
processor constructed on a single LSI chip. This chip is an 8-bit par-
allel processor operating with a 2ys instruction time containing 7 in-
ternal working registers.

O RS232 INPUT

MEMORY

DATA
( 16 BITS) ,

SERIAL
INPUT/OUTPUT
PORT

TT

RCV XMIT
INT INT

DATA BUS
(8 BITS)

10
BUFFER

DISPLAY
INTERFACE

PHONE
LINE

CARRIER
INT

iz

SLIDE
PROJ

(OPT)

PLASMA
PANEL

OCX

KEYSET

TOUCH
PANEL

AUDIO

(OPT)

EXTERNAL
DEVICE

(OPT)

EXTERNAL
DEVICE

(OPT)

INTERRUPT
CONTROL
A A A A A A

CONSOLE INT
EXT INT 1
EXT INT 0

• SOR INT

• SIR INT
■CARRIER INT

Figure 1.0. Terminal Block Diagram

3

An 8-bit bidirectional data bus connects the 8080 to the other
functional units within the terminal and to 10 devices external to the
terminal. The. data bus acts as a highway over which information flows
between internal (and external) portions of the terminal. In addition
to performing display generation functions , the 8080 must manage the
flow of information on this highway. Also present but not shown is a
16-bit address bus which is used to specify memory and input-output de-
vice addresses.

This terminal operates as an interrupt driven device; i.e., all
activity occurs as a result of an interrupt requesting service.

All service requests to the 8080 are made via the Interrupt Con-
trol Unit (ICU) . A device requesting service originates an interrupt
and presents it to the ICU. Within the ICU the interrupt requests have
a wired-in priority, and the ICU will pass to the 8080 the interrupt
request having the highest priority.

When an interrupt request is accepted by the 8080, normal program
sequencing is halted; the present contents of the program counter (PC)
are pushed into the stack in memory; and an RST (unconditional jump)
instruction to location 70 is forced into the instruction register.
Following the interrupt,, the 8080 reads a word from the ICU which con-
tains the address of the interrupting source. Program control is then
transferred to the processing routine for the interrupting source.

Within the 8080 is an interrupt enable flag which must be set be-
fore any interrupt requests will be accepted from the ICU. This flag
can be set by the EI (enable interrupt) and reset by the DI (disable
interrupt) instructions. Each time an interrupt is accepted by the 8080,
this flag is automatically reset, thus disabling further interrupts un-
til set by an EI instruction.

The ICU contains an 8-bit Interrupt Mask Register, each bit of which
is associated with an interrupt source. An interrupt is enabled if the
associated bit in the Mask Register is a "one," disabled if it is a "zero."
An interrupt will not be passed through the ICU unless it is enabled.

4

The 8080 can, therefore, selectively enable or disable interrupts by
the data loaded into the Mask Register. The data to be loaded into the
Mask Register is maintained in a protected location in memory. An inter-
rupt is said to be 'armed' if the associated bit in this location is a
"one," 'disarmed' if it is a "zero." The resident program can selective-
ly set (arm) or clear (disarm) bits in this word before sending it to
the Mask Register. Thus, an interrupt may be armed, but temporarily
disabled by the resident.

Figure 1.1 and 1.2 contain the flow charts describing the process-
ing for each type of interrupt. In these diagrams the symbol RTN means
return to the program in progress when the interrupt occurred; SAVE
means save the present contents of the registers and flags in the stack.
In performing RTN the saved information will be restored to the regis-
ters, and interrupts will be enabled as they are then armed.

The ICTJ provides for eight interrupt sources with the priority and
addresses shown in Table 1.

1.1 Serial 10 (SIR and SOR)

PLATO data from the central computer arrives as 21-bit words at
a rate of 57.14 words per second (1200 bps). The format of this data
is described in section 2.0. After each 8-bit byte of input data is re-
ceived, the SIR interrupt is generated to indicate the arrival of a
new byte.

The 8080 responds to the interrupt by reading the data byte and
storing it in memory. After three bytes have been received, the data
is assembled into a PLATO job (a job is a PLATO word) and placed in the
job stack. The job stack is a section of memory reserved for storing
incoming PLATO jobs in the event they arrive while the terminal is busy.
The job stack can hold up to 1.48 seconds of PLATO output (85 jobs).

The SOR interrupt indicates that the transmitter section of the se-
rial 10 port is available for use. The 8080 responds by loading any data
awaiting transmission or, if no data is waiting, by disabling the SOR
interrupt .

5

In addition to data, the serial 10 port contains three 10 status
flags: the Lost Data flag, the XMIT Ready flag, and the RCV Ready flag.
The Lost Data flag indicates that the 8080 failed to input one or more
previously received words. The XMIT Ready flag indicates the present
status of the transmitter. If this bit is "zero," the transmitter is
busy transmitting data; while if it is "one," the transmitter is avail-
able for use. Before loading data into the transmitter, the 8080 ex-
amines this flag to determine availability. The RCV Ready flag indi-
cates the arrival of an 8-bit byte in the port.

Request Interrupt Address (hex)

SIR highest priority 00
KST 01
TP 02
SOR 03
EXT0 04
EXT1 05
CONSCjLE 06
CARRIER 07
Table 1. Interrupt Priority

1.2 Abort Mode

The 8080 maintains a record (word count) of the number of non-NOP
(described in section 2.1) words received. Each time a non-NOP word is
transferred into the 8080, the word count is incremented by 1. Upon
receipt of a word containing a parity error or an indication of lost
data, the 8080 automatically transmits the value of the word count to
the computer center, sets the ABORT flag and enters the ABORT mode of
operation. The value of the word count transmitted will indicate to the
center the address of the word containing the error or the word that
was lost.

The ABORT Mode flag indicates the error mode status of the termi-
nal. If this flag is "zero," the terminal is operating normally; while
if it is "one," the terminal is in the ABORT mode of operation. A red

Figure 1.1. SIR Flow Chart

7

KST

DISABLE
INTERRUPTS

DISABLE
INTERRUPTS

DISABLE
INTERRUPTS

SAVE

SAVE

SAVE

DISARM
XMIT INTR

XMIT
DATA

USER
PROGRAM

J

DISARM ALL
BUT XMIT.RCV

^T^«

RESTORE

ENABLE
ARMED
INTERRUPTS

EXIT TO
INTERRUPTED
PROGRAM

Figure 1.2.

SOR, KST, TP, EXT Interrupts

8

indicator located on the front of the terminal indicates the status of
the ABORT flag.

Once in the ABORT mode, the terminal will refuse to accept any
further information except for an LDM instruction (described in section
2.1). Receipt of an LDM instruction with bit 14, a "one" will clear the
ABORT flag and return the terminal to normal operating mode. This method
of error control prevents the terminal from processing data in the wrong
mode in the event an erroneous mode change word is received.

Overflowing the job stack will also cause the terminal to enter the
ABORT mode. In this case the offending word is treated as though it ar-
rived containing an error .

1.3 Keyset (KST)

The KST interrupt indicates that a key has been pushed on the key-
set. The layout and coding of the keyset are shown in Figure 1.3.

1.4 Touch Panel (TP)

The Touch Panel is an input device which allows the terminal user
to touch the display surface and input positional information directly
to the microprocessor. The touch sensitive surface is a 16 x 16 array
of squares and the TP interrupt is generated whenever any square is touched.
A short audio tone is generated each time the TP interrupt is accepted
by the microprocessor.

1.5 External Input-Output (EXT0)

The EXTJ2) interrupt indicates that a device attached to the exter-
nal data bus is requesting service. The terminal provides for the attach-
ment to the 10 bus of up to 32 input and 32 output devices. Such devices,
all optional, include a random-access slide projector for the projection
of slide images on the rear of the plasma panel, a random-access audio
unit which can play back to the terminal user pre-recorded audio messages,
a ROM programmer, and a floppy disk system. Other user-defined output
devices may also be attached. Data rates in excess of 25K bytes per sec-
ond may easily be accomplished on the 10 Bus.

040

041

042

043

044

045

046

047

050

051

■ 173

f \

<

■

>

C

$

%

. >

f 1

*

f >
(

r v

)

0

>■

, 1 >

2

3

4

, 5 ,

, 6 ,

7

8

9

000

001

002

003

004

005

006

007

010

Oil

133

060 061

062

073

SUPER

SUB

TERM
ANS

COPY

054

056

161

167

CR
TAB

145

162

+

\

Q

164

171

t

W

165

E

014 016
055 057

151

157

121
141

Y

127
163

U

020 021 022 033
160 063 064 065 074

105 122
144 146

A

24
147

131 125
150 152

ERASE

FONT
MICRO

D

053

013

015
052

017

153

I 17
154

HELP

H

K

120 023 024 025 034
174 066 067 070 075

L

NEXT

X

101 123 104 106 107 110 112 113 114 134 026
. , i72 . 170 . '43 166 142 156 155 177 176 175

EDIT

BACK

LAB

027

030

035

SHIFT

Z

X

\

c

V

B

N

M

012

132

130

103

126

102

1 16
140

?

/

115

SHIFT

37

36

135

• >

DATA

STOP

031

032

BS
SPACE

100

1. Each key has two different inputs. The octal number below the box is the input when a key is pressed
singly (normal state), and the number above the box is the input when the "Shift" key is held down
os o key is pressed (shift state).

The Shift key olone doesnot imtrate .nput dato transfer, but merely causes an addition of 040
t octal) to o normal input.

2. There isototal of 124 different inputs.

. 3. The mpot codes 056, 037, 076, and 077 are not used.

Figure 1.3. Keyset Coding

10

The EXT 1 interrupt is used internally by the terminal.

1.6 Console Mode (CONSOLE)

Contained within the resident program is a routine which permits
the keyboard and display to be used as program debugging aids. To en-
ter this routine, the RUN-CONSOLE' switch must be placed in the CONSOLE
position.

In CONSOLE mode the user may display the contents of the 8080 regis
ters, the contents of memory, alter the contents of memory, step through
programs one instruction at a step, set a breakpoint, and jump to other
programs. This feature is described in detail in section 3.3.

1.7 Carrier Interrupt (CARRIER)

This signal is used to indicate an interruption of communication
with the central computer. The resident program will generate a message
on the display indicating loss of communication. (Use of this feature
requires a modem with carrier detect capability.)

1.8 Display Interface Unit (DIU)

The DIU contains the registers and control circuits required to
efficiently attach a plasma panel to the data bus. The DIU, shown in
Figure 1.4, contains the 9-bit x and y display address registers, a
16-bit parallel data register (PDL/U) , a 3-bit display mode (PDM) regis-
ter and the write-erase control circuits. Data for the registers and
control information is supplied to the DIU from the data bus. The x and
y registers are bidirectional counters which can be independently con-
trolled by the 8080. The parallel data register consists of the 8-bit
parallel data upper (PDU) and parallel data lower (PDL) registers. The
PDU/L registers are used only when operating parallel input display de-
vices.

The format of the PDM register is shown in Figure 1.5. Bits 0 and
1 specify the write/erase mode, and bit 2, the panel operating mode.
If bit 2 is "zero," the display is operating in the serial mode; and the
contents of the x and y registers specify the address of a point to be

11

D BUS

V

PDU

PDL

V

V

PDM

9 BITS
X ADDRESS

9 BITS

Y ADDRESS

DIU
CONTROL

C

16 BITS DATA

DISPLAY

WRITE

ERASE

BULK
READY

F'iciure 1.4 Display Interface Unit

written or erased. If bit 2 is "one," the display is operating in the
parallel mode; and the contents of PDL/U will be written or erased on the
panel at the address specified by the contents of the x and y registers.
The data will be displayed in a vertical column with bit 0 of PDL at
the bottom and bit 7 of PDU at the top.

Information is written on the display if WE Q = 1 or erased of WE 0 =
The use of these bits is explained in section 2.5 in the discussion of
Mode 3 .

PM

WE i

WE 0

Figure 1.5, PDM Register

12

1. 9 Memory

The terminal memory consists of 16k (k = 1024) words, half of which
is ROM and half RAM. The ROM portion of memory contains the resident pro-
gram and the data for the standard PLATO character set. The resident
provides all of the programs necessary to process PLATO data plus pro-
grams to service all interrupts. All graphical and 10 routines in the
resident are callable and may be accessed by user programs located in
RAM.

More will be said about the resident in section 3.

13

2. OPERATING MODES

2.0 PLATO Word Format

The data to be processed by the terminal consists of 20-bit words
(with start bit removed) with the format shown in Figure 2.0.

19 18

01 00

C/D

DATA

Bit 00
Bits 01
Bit 19

18

Figure 2.0. Terminal Word Format

Parity bit - even parity
Data

Control bit - 0 = control word
- 1 = data word

Terminal words may be of two types: control words and/or data words.
Data words (c = 1) contain the data to be processed by the terminal while
control words (c = 0) are instructions used to establish operating con-
ditions within the terminal.

2.1 Control Word Formats

The PLATO control word format is shown in Figure 2.1.

19 18 17 16 15

01 00

CONTROL INFORMATION

Bits 01 - 15
Bits 16 - 18

D = 000 (NOP)

Figure 2.1. Control Word Format

Control Information
Type of Control Word

19 18 17 16 15

01 00

14

This word is a NOP (no-operation instruction ) . There are two types
of NOP words, those generated by the PLATO communications hardware
(bit 01 = 0) and those generated by the PLATO software (bit 01 = 1) .
The hardware NOP is generated automatically when the central computer
has no data to be transmitted to the terminal. The software NOP can be
used by system software to insert timing delays in the output data stream.

The software NOP will cause the terminal word count to be incremented
while the hardware NOP will not affect the terminal status in any way.
Neither of the NOPs is stored in the job stack.

D = 001 (LDM) Load Mode (267ys)

19

18

17 16

15

14

13

07

06

01

00

0

0

0 1

I

WC

WORD COUNT

MODE WORD

P

This instruction establishes the operating mode of the terminal.
For each mode of terminal operation, there is an associated mode word
(bits 01 - 06) which directs the processing of incoming data. Once
placed in a given mode, the terminal remains in that mode until receipt
of a new LDM instruction.

Eight different processing modes are available, five of which are
incorporated in the terminal resident and three of which are reserved
for local programs. The processing modes are described later in this
section.

If bit 14 (WC) of the LDM word is "one," the word count register
will be set to the value specified by bits 07 - 13. It is the receipt
of this instruction with bit 14 set which will restore the terminal to
normal mode if it is in the ABORT mode. This is the only instruction
which the terminal will accept if it is in ABORT mode. Receipt of the
LDM instruction while in the ABORT mode will clear the ABORT flag and
initialize the word count, but will not alter the terminal processing.

Bit 15 of the LDM word is used to actuate or inhibit external

15

devices attached to the terminal. Receipt of an LDM word with bit 15
a "one" will disable the TP and EXTO interrupt.

The terminal mode word format is shown 'in Figure 2.2.

06 05 04 03 02 01

Bit 01

MODE

WE, WE 0

Figure 2.2. Mode Word Format

Screen Command. If this bit is "1,"
the entire display is erased.

Bits

02 -
WE-l

03
WE 0

Select write or erase function in the
DIU as follows:

0
0

1

0
1
0

Erase, write character background.
Write, erase character background.
Erase, suppress character background
write.

1

1

Write, suppress character background
erase. -

Bits

04 -

06

Specify terminal processing mode.

D = 010 (LDC) Load Co-ordinate (225us)

19 18 17 16 15 14 13 12 II 10 09
0 I 0 V^/

X/Y

01 00

X(Y)

This instruction loads the x register (bit 10 = 0) or the y regis-
ter (bit 10 = 1) with data as follows:

R

0
1

x
0

Load register with bits 01 - 09.
Load register with the arithmetic
sum of its present value and bits
01 - 09.

Load register with the arithmetic
difference between its present value
and bits 01 - 09.

16

In addition, if M (bit 13) = 1, the resultant value is also stored
in memory location m. margin. All carriage returns performed by the ter-
minal will set the x Register (y register if plotting vertically) to the
value contained in m. mar gin.

D = Oil (LDE) Status Request (267us)

19 18 17 16 15

08 07

01 00

A

STATUS REQUEST

This word is used to request information from the terminal or to
request certain operations to be performed. Presently used codes are:

Code (hex)
70

7B
7D

Operation

Request terminal type. Terminal
responds with code 73.
Generate 1 second audible tone.
(Touch panel must be attached for
this operation.)

Request terminal status information.
The lower seven bits of the memory
location specified by the Memory
address register (MAR) will be re-
turned to the best computer in a
Status Response word (see section
2.8).

D = 100 (LDA) Load Memory Address (229ys)

19 18 17 16 15

01 00

INITIAL MEMORY STORE ADDRESS

This instruction loads the Memory Address Register (MAR) . This
data word specifies the first storage address to be used upon entry into
a Mode 2 operation.

Note: Memory addresses below 2300 (HEX) are reserved for use by

the resident program. Attempting to write below this address
may result in erratic terminal behavior.

D = 101 (SSF) Function (223ys)

19

18 17 16

15 II

10

09

08

01

00

0

10 1

10 ADDRESS

R /
/ w

I

DATA

P

17

This instruction is used to read and write data to devices attached
to the external bus and to enable interrupts.

Bits 11 - 15 specify the device address.

Bit 10 specifies a read (input) operation

if a "1," a write (output) if a "0."

Bit 09 inhibits the actual read or write

function, but permits the device ad-
dress to be saved by the terminal.
The inhibit write function can be used
to establish a write address for
later use by the EXT command. The
inhibit read function can be used to
establish a read address to be used
upon the occurrence of an external
interrupt. If location m.extpa con-
tains 0, the resident will perform
a read from the selected device and
transmit the data to PLATO via an
External input word. PLATO may use
a local program to process the in-
terrupt by previously loading the
program and storing the program ad-
dress in m.extpa.

Write addresses 0 and 1 are special cases of the SSF instruction.
Address 0 is assigned to the slide selector and for this device only
the data field is 10 bits long. The SSF word format for this device
is shown below.

18

16

II 10 09 08

05 04

01

0

10 1

0 0

0 0 0

L

s

X

Y

P

Bits 01 - 08 are sent to address 00 and bits 9 - 10 to address 01.
Bits 01 - 08 select one of 256 slides for display on the plasma panel.
Bit 09 controls the projector shutter. For normal operation this bit
is always "0." However, if this bit is a "1," the shutter will be closed
and remain closed until receipt of a load slide command with bit 09 =
"0." Bit 10 controls the project lamp. The lamp will be turned on if
bit 10 is a "1" and off if bit 10 is a "0."

18

i

Device address 1 is assigned to the Interrupt Mask register located
in the ICU. The SSP word format for this address is shown below. Mem-
ory location m.enab will be loaded with a copy of the interrupt mask
data.

19 18 17 16 15 II 10 09 07 06 05 04 03 01 00

Bit 06 enables the Touch Panel if a "1," disables it if a "0."
Bit 04 enables the External bus interrupt if a ''1," disables it if a
"0." (This data is not actually transmitted to address Ql because the
Interrupt Mask Register is internal to the terminal.)

Following execution of this instruction, memory location m.enab
will contain a copy of the mask data.

D = 11X (EXT) Load External (275ys)

19

18 17

16

09

08

01

00

0

1 1

BYTE 0

BYTE 1

P

This instruction transfers two 8-bit bytes, byte 0 first, to the
external device selected by a previous SSF instruction.

2.2 Processing Modes - Mode 0

In normal operation, the terminal is assigned an operating mode by
sending it a LDM instruction followed by all of the data to be processed
in that mode.

The terminal resident program contains the programs for processing
data in. five modes. In addition, up to three additional user-def ined-
mode programs can be loaded into RAM.

Mode 0 is a point-plotting mode. Each mode 0 data word, Figure 2.3,
specifies the address of a point on the panel to be written or erased.

19

The W/Eq bit in the mode word determines which operation is performed.

19 18

10 09

01 00

Figure 2.3. Mode 0 Data Word
The processing time for a Mode 0 word is 238ys.
2.3 Mode 1

Mode 1 is a line drawing mode. Each data word, Figure 2.4, speci-
fies the terminal coordinates of a line, the origin of which is contained
in the x and y registers.

19 18 10 09 01 00

1

Xj

Yj

P

Figure 2.4. Mode 1 Data Format

The terminal point of a given line is also interpreted as the ori-
gin of the next line . Line origins may be relocated , however , by the use

of the LDC command without exiting from Mode 01. A line will be drawn if

WE^ is a "1," erased if this bit is a "0."

^ The processing time for a Mode 1 word ranges from 1ms for a line

length of one dot to 11.1ms for the maximum line length of 512 dots.
2.4 Mode 2

Mode 2 is a load memory mode. Each Mode 2 data word, Figure 2.5,
contains two eight-bit bytes to be stored in RAM memory. These bytes
are stored, lower first, in two successive locations starting with the
present contents of the memory address register (MAR) . After each byte

is

stored,

the

MAR is automatically incremented

by 1.

19

18 17

16

09

08

01

00

1

C| C 0

BYTE 1

BYTE 0

p

Figure 2.5. Mode 2 Data Word

20

As each byte is stored, a longitudinal parity check is performed by
exclusive "oring" each byte with a check word and left shifting the re-
sult. This check should be all zeros at the conclusion of the transmis-
sion of a block of data.

Bits 17 and 18 (Cq, C^) activate the block error check as follows:
c l c 0

0 0 Store data.

0 1 Byte 0 is the last byte of this trans-

mission and contains the block check
character to make the longitudinal
check word all "zeros."

1 0 Byte 1 is the last byte of this trans-

mission and contains the block check
character.

1 1 Not used.

After receipt of the block check byte, if the check word is not zero,
the terminal automatically transmits the STATUS REPORT code (05H) to
the central computer. If the data being loaded is character data, it will
appear when displayed as a vertical column with bit 01 of byte 0 at the
bottom and bit 16 of byte 1 at the top.

The processing time for a Mode 2 word is 288ys.

2 . 5 Mode 3

Mode 3 is a character-plotting mode. The data words in this mode
contain three 6-bit character codes as shown in Figure 2.6. Each code
selects one of 63 characters from one of the character sets contained
in the terminal.

19

18

13

12

07

06

01

00

1

CHAR 1

CHAR 2

CHAR 3

p

Figure 2.6. Mode 3 Data Word

21

The terminal provides for up to eight character sets of 63 charac-
ters each. Character sets MO and Ml are contained within ROM memory
and hold the characters shown in Table 2. The other character sets con-
tain user-defined characters and are stored in RAM.

The contents of the character memories are processed in Mode 3 as
63 arrays of sixteen 8-bit words. The contents of 16 consecutive addresses
are displayed as one character within a matrix as shown in Figure 2.7.
The top three rows and bottom row of all character matrices from MO and
Ml are always unfilled.

word-
no.

word
I

0 0

8 0

9 0

10 0
I I 0

12 I

13 0

14 0

15 0

0 1 00000
000 I I I 0
00 10000
00 I 000 I
00 I 0000
00 I 000 I
0000
000 I
0000
000 I
0000
000 I
00000
000 I 000
0000000
0000000

00 I

00 I

00 I

00 I

00 I
0 0

•

•

•

•

•

1

•

•

•

•

•

•

•

i

•

MATRIX
ORGANIZATION

STORED
DATA

character
origin if
forward plot

RESULTING
DISPLAY

character
origin if
reverse plot

Figure 2.7. Character Matrix

The data for the characters stored in ROM is shown in Figures 2.8.0 -
2.8.3.

The contents of any character memory can be enlarged via selection
of character size 2 (size 0 is normal size) . Selection of size 2 will
result in a 2X magnification of the characters. Figure 2.8.4 illustrates
characters drawn in size 2. All character format operations will be auto-
matically adjusted when using size 2 characters. The method of specifying
character size is described later in this section.

22

Character write/erase is specified by the write/erase bits WEO,
WEI in the mode word. (See LDM instruction.) If WEO = 1, characters
are written; if WEO = 0, characters are erased. The, inverse of the opera-
tion called for by WEO will be performed on the background or unfilled
portion of the character matrix if WEI = 0; while if WEI = 1, the back-
ground remains unaltered.

Character plotting speed ranges from a minimum of 355 characters
per second using a serial plasma panel and up to 3080 characters per second
using a parallel plasma panel .

There are several non-plotting control characters available for
formatting the display of data in Mode 3. These control characters may
be accessed via the use of the "uncover" code (77) . Upon receipt of a
77 code, the terminal interprets the next character code as a control char-
acter instead of a character to be plotted. Following execution of the
control character, normal plotting mode is resumed. If several uncover
codes are sent in sequence, the first non-uncover code will be treated
as the control character.

The operations performed by each of the control characters are shown
in Table 3. In the case of some characters, the operation performed is
a function of the character memory, the plotting mode, horizontal or
vertical, and the plotting direction, forward or reverse, which is being
used.

Horizontal plotting mode is set by the 30 code; vertical plotting,
by the 31 code. Forward plotting, set by the 32 code, is from left to
right in horizontal mode and from bottom to top in vertical mode. Reverse
plotting direction, set by the 33 code, is from right to left in horizon-
tal mode and from top to bottom in vertical mode.

Boldface characters are selected by the 35 code, normal size by
the 34 code.

The terminator code (00) is used to terminate character string plotting
from local programs. See the discussion of r. chars in section 3.1.

23

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•
•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

t

•

•

•

•

•

•

«

•

•

•

•

•

•

•

•

•

•

•

•

00

*

•

•

•

•

•

•

•

•

•

•

•

1

•

•

•

•

•

•
•

•

a

•

•

•

•

•

•

1

01

02

1

f

•

»

*

•

•

•

iff*

•

•

•:•{•>••

III!

Ml!

03

04

05

06

07

•

•

•

•

•

08

•

»

•

•

•

t

•

•

•

09

OA

OB

■

■

■

■

■

■

□■■□■■□a

n

■

E

n

c

1

z

■j

c

1

2

c

1

■

1

I

■

■

1

I

■

■

1

I

■

■

■

■

■

•

•

•

•

•

•

•

•

•

]•

•

I*

OC

1

h

l

•

•

•

&

•

•

•

•

•

•

•

•

1

l

"V

1

OD

OE

OF

VMannmrnm

am

■

■

■

■

□

■

am

•

□

□

•

•

•

•

•

•

10

■■□□□■□a

■

■

■

■

■

■

a

■

■

■

i

■

■

■

■j.

■

■

■

I

■

i

I

i

■

■

■

■

■

■

■

■

■

n

■

■

■

■

■

i

■

■

■

■

■

12

• ••»

■nncmm

aaanan«i

13

14

15

16

17

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

9

•

»

a

□

□

a

■

■

•

•

•

♦

•
•

•

•
•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

18

1

•

•

•

•

•

•

1

•

•

•

•

•

•

•

•

1

19

IA

1

1

!

I

•

0

•

•

•

•

•

•

•

•

•

•

1

■ r

T

4-

•

•

•

•

0

■

a

□

a

D

O

a

■

•

!•

f]

1

IB

IC

ID

IF

Figure 2.8.0. MO Characters 00 - 1F

24

•

•

•

•

•

•

•

•

•

•

•

•

1

i

1

•

•

•

•

•

•

•

•

•

•

•

•

1

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

20

21

22

23

24

25

26

27

28

ninnni

a

■

■

□

■

■

■

•

•

•

•

•

•

•

■

□

□

□

□

■

■

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

2A

2B

2C

20

2E

2F

•

•

«

•

f

•

•

•

•

f

■

I

■

•

•

-

D

D

C

C

c

•

1*

■

■

■

■

■

■

■

■

■

■

■

■

■

■

■

a

□

■

u

u

■

■

m

■

■

■

■

a

■

a

aHamaB

■

■

■

■

■

■

■

■

l

■

■

■

■

*

•

•

•

•

*

•

•

•

•

•

•

•

«

•

•

■

□

■

a

□

□

□

■

•

t

30

31

32

33

34

35

36

37

•

•

•

•

«

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

*

*

*

•

•

•

•

•

•

»

•

»

•

•

38

39

3A

3B

3C

3D

3E

3F

Figure 2.8.1. MO Characters 20 - 3F

25

•

«

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

*

*

I

-

— T~

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

|

•

•

•

•

•

•

•

•

•

□

c
c
c
n

I

•

I

+

i

•

•

•

•

•

•

i

i

•

•

•

rr

i

i

4-

!

•

•

*

»

*

•

1

1

j

i

t

1

•

-'! •

•

•

i

i

*

•

•

rr

-h

1

00

01

02

03

04

05

06

07

■

■

■

■

■

I

I

1

i

■

■

I

I

i

■

Z

■

1

i

E

■

I

i

j

C

I

1

i

□

C

I

1

i

c

z

:

:

c

I

i

i

L

I

i

i

a

L

I

i

■

Li

C

I

■

■

□

■

I

i

■

■

I

I

i

i

■

I

I

i

i

■

■

■

■

■

■

□

a

a

n

□

■

■

■■■■■■■■

•

•

f

•

•

•

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

«

•

•

•

•

•

•

•

•

•

■

1

53

HIIDII

■

■
1
■

■

■■■□MM

■

■

Z

a
z
a

•

•

•

•

1

i

•

•

•

*

•

•

•

♦

•

i

+

1 I

08

09

OA

OB

OC

OD

OE

OF

•

•

•

*

i

•

□

•

L

I

C

•

•

•

•

•

Z

c

c

c

■

■

1

■

•

•

•

•

i

•

p

9

mm

■

■

■

m

urn

■

■

U

mm

nn
urn
am

■

Z
I

!

-
■

■

c
1
1
1

-

mum

m
m

a

z

■
■

■

1

:

■

■

■

■

□■

■

1

□

Mi

■

1

■

■■
■1
■■

■
■
■

I
1
■

■■■

■■■

■■■

■

□

□

n

n

m

■

•

•

•

•

•

•

•

•

p

*

•

•

•

■■■

■■■

■■■

z\ac

KM

■ni

■31

■□■

■□■

■ai

mat

mmt

■■■

■■■

■■■

■

■

■

■

■

■

c

□

c

z

c

z

□

3

c

z

c

c

c

z

c

c

m

m

■

■

■

■

i

-U

Sh

c

C

«

C

•

c

•

□

•

•

•

•

•

♦

1

1

i.

|

10

12

13

14

15

16

17

□

□

□

□

□

□

□

■

•

•

•

•

•

•

•

•

*

•

*

*

•

*

*

*

»

•

•

•

*

18

19

IA

IB

IC

ID

IF

Figure 2.8.2 M1 Characters 00 - 1F

26

•

•

•

•

•

•

•

•

•

•

•

•

•

1

•

•

•

•

'»

I*

•

•

•

•

•

•

1

1

•

•

•

•1

•

•

I*

•

•

F

+

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

□

□

a

D

a

□

a

■

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

«

•

•

•

•

•

•

•

•

20

21

22

23

24

25

26

27

*

•

»

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

*

•

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

28

29

2A

2B

■

■

■

■

■

■

■

1

I

I

I

■

1

■

■

I

■

I

■

1

■

■

I

■

■

■

1

■

■

■

■

■

1

■

■

■

■

u

■

1

■

■

I

J

I

c

:

Z

Z

z

z

I

1

■

Z

1

I

■

Z

c

z

z

■

■

■

I

*

I

■

■

■

■

■

■

■

1

■

■

■

■

I

■

I

■

■

■

I

I

■

1

■

■

I

I

■

■

■

■

■

■

■

2C

2D

•

•

•

•

a

•

•

•

2E

2F

■

m

■

■

■

■

■

a

■

■

■

■

I

■

■

■

■

■

■

■

i

■

■

■

■

■

l

i

■

■

■

■

■

1

i

■

■

■

■

■

l

■

0

■

□

z

■

■

■

■

1

■

1

1

■

■

■

■

■

I

c

□

z

□

1

■

■

■

i

■

1

■

■

■

i

■

1

■

■

■

i

■

1

I

I

1

l

■

■

■

■

■

■

■

CMKUOiM

□

■

■

■

□

■

■

■

•

•

•

•

•

s

i

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

■

■

■

■

■

■

■

■

i

■

■

■

■

■

■

i

■

i

■

■

■

■

■

□

D

■

■

■

i

u

■

■

u

■

■

■

z

■

1

■

z

■

■

1

1

■

i

■

■

1

Z

■

■

■

■

z

■

1

z

■

■

□

■

■

m

□

■

■■□□una

■

■

■

■

m

■

■

■

i

■

■

I

■

■

■

■

■

I

■

1

■

■

■

■

■

■

■

■

■

■

■

■

30

31

32

33

34

■

■

■

■

■

■

□

•

n

•

□

•

n

•

□

•

□

•

•

•

E

C

•

•

■

■

35

■

■

m

■

I

m

■

■

■

■

I

■

■

I

M

■

■

z

■

□■okmm

■

□

■

z

z

c

z

■

I

i

I

I

1

■

■

36

37

■

■

a

a

□

■

•

•

*

»

•

•

•

•

•

•

i

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

e

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

J

•

•

•

•

•

I

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

*

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

•

38

39

3A

3B

3C

3D

3E

oaiaan
□■■aauaa

■

■

□

■

■

■

•

•

•

•

•

•

•

3F

Figure 2.8.3 M1 Characters 20 - 3F

27

This terminal is a prototype
for a PLRTO V terminal. It is
oper at ed under t he super v i s i on
and control of an INTEL 8080
microprocessor. It is actually
a miniature interrupt driven
t i me - shared cornput er syst em
with a plasma panel attached
to the i/o bus. The terminal
contains 12k bytes of memory,
8k of which are RRM which can
be used to store data or
programs which can be executed
at the terminal.
RBCDEFGH I JKLMNOPQRSTU V WX Y2 §>#? !
0123456789O 0 ./;ir

Figure 2.8.4 "Boldface" Character Set

28

ADDRESS .

MO

M1

ADDRESS

MO

M1

(OCTAL)

CHAR

CHAR

(OCTAL)

CHAR

CHAR

0

•

#

40

5

t

1

a

A

41

6

2

b

B

42

7

+

3

c

C

43

8

4

d

D

44

9

5

e

E

45

+

E

6

f

F

46

-

A

7

g

G

47

*

u

10

h

H

50

/

n

11

i

I

51

(

{

12

j

J

52

)

}

13

k

K

53

$

14

1

L

54

=

*

15

m

M

55

SP

SP

16

n

N

56

j

I .

17

o

0

57

•

0

20

P

P

60

=

21

q

Q

61

[

a

22

r

R

62

]

3

23

s

S

63

%

6

24

t

T

64

X

X

25

u

U

65

y

26

V

V

66

1 '

7T

27

w

w

67

II

P

30

X

X

70

»

a

31

y

Y

71

r

0)

32

z

Z

72

<

<

33

0

73

>

>

34

1

74

e

35

2

75

@

36

3

**

76

>

\

37

4

77

UNCOVER

UNCOVER .

Table 2. ROM Characters

29

SIZE 0

SIZE

9

OCTAL

HORIZONTAL

VERTICAL

HORIZONTAL

VERTICAL

CODE

FUNCTION

FWD

RVS

FWD

RVS

FWD

RVS

FWD RVS

nn
uu

1CX lllJ-llCl l—Ci

Ter

minate

Charactei

: String

Plotting

10

Backspace

x-8

x+8

y-8

y+8

x-16

x+16

y-16 y+16

11

Tab

x+8

x-8

y+8

y-8

x+16

x-16

y+16 y-16

12

Line Feed

y-16

y-16

x+16

x+16

y-32

y-32

13

Vertical Tab

y+16

y+16

x-16

x-16

y+32

y+32

14

Form Feed

x— J2) x— 504
y»_496 y~-496

y— 0
x— 15

y-—504
x— 15

x— 0

y— 480

x— 496
y— 480

Y'*~p Y — 4yo
x— 31 x*-3\

15

Carriage Return

x*—

y id

(MARGIN)
v-1 6

y— (MARGIN)
x+16 x+16

x— (MARGIN)
y-32 y-32

y— (MARGIN)
x+32 x+32

16

Superscript

y+5

y+5

x-5

x-5

y+10

y+10

x-10 x-10

17

Subscript

y-5

y-5

x+5

x+5

y-10

y-10

x+10 x+10

20

Select MJ2J

select

character

memory

0 (ROM)

21

Select Ml

select

character

memory

1 (ROM)

22

Select M2

select

character

memory

2 (RAM)

23

Select M3

select

character

memory

3 (RAM) ■

24

Select M4

select

character

memory

4 (RAM)

25

Select M5

select

character

memory

5 (RAM)

26

Select M6

select

character

memory

6 (RAM)

27

Select M7

select

character

memory

7 (RAM)

30

Horizontal

select

horizontal plot mode

31

Vertical

select

vertical plot mode

32

Forward

select

forward plot direction

33

Reverse

select

reverse plot direction

34

Select Size

0

select

normal-size characters

35

Select Size

2

select

large-size characters

77

Uncover

next

character is control character

Table 3. Control Characters

30

Six memory locations are reserved as address registers specifying
the origins of the loadable character sets. These locations, shown in
Table 4, are normally loaded by PLATO and the character sets are refer-
enced by the codes in Table 3.

Address Function

2306 Character set 02 origin.

2308 Character set 03 origin.

230a Character set 04 origin.

230b Character set 05 origin.

230e Character set 06 origin.

2310 Character set 07 origin.

Table 4. Character set Address Registers

Mode 4

Mode 04 is a block erase mode. In this mode each pair of data words
specifies the corners of an area to be erased. The area erased is that
enclosed by | Ax | = ^-x-J and |Ay| = ly^y-J. If x 2 = x ± and y 2 = y x ,
a single point is erased; while if x 2 = x-j^ and Y 2 ^ Y l' a vertical line
is erased; and if y 2 = y± and x 2 /x^, a horizontal line is erased.
The previous description assumes WEg =0; if WE Q =1, the area is written.

19

18

10

09

01

00

1

X,

Y,

p

WORD 1

19

18

10

09

01

00

1

x 2

Y 2

p

WORD 2

Figure 2.9. Mode 4 Word Format

After processing each pair of words in this mode, the terminal leaves
the display address registers set to x 1 and y 1 ~15. This is the address ...
appropriate to begin writing characters in the erased area.

31

2.7 Modes 5, 6,7

The word format for any of these modes is defined by the user. When
operating in any of these modes, the resident places the PLATO data in
the C, D, and E registers as shown in Figure 2.10, and transfers control
to the local program.

19 18 17 16

09 08

01 00

0

0

0

0

0

0

0,8

0,7

0,6

0,5

0,4

0,3

0,2

D„

D,o

D 0 9

Dos

0 0 7

Doe

0 05

Do4

D 03

D 0 2

Do,

Figure 2.10. Modes 5,6,7 Word Format

Three memory locations are reserved for use as address registers
specifying the origins of the local programs. These addresses are
shown in Table 5.

Address
2300
2302
2304

Symbol
m5
m6
m7

Function
Mode 5 program origin.
Mode 6 program origin.
Mode 7 program origin.

Table 5. Local Program Address Registers

Note: Once the resident has transferred control to a local program,
control of the terminal remains with that program until a
return instruction is executed (or until the clear switch
is depressed) . If the interrupts are left enabled the resi-
dent will continue to perform all 10 functions.

32

2.8 Output Data Format

Data transmitted from the terminal to the computer center consists
of 12-bit words with the format shown below.

Start Bit ,
Always "l"

II 10 09 08

01 00

1

ID

DATA

P

Identifies
Type of Data

Parity Bit,
Odd Parity

The six types of terminal data words are shown below:

II 10

09

08

07

01

00

1

0

0

0

KEYBOARD DATA

p

II 10

09

08

07

01

00

1

0

0

1

STATUS RESPONSE

p

1 1 10

09

08

05

04

01

00

1

0 1

TOUCH
X

PANEL
Y

p

II 10

09

08

01

00

1

1 0

EXTERNAL DATA

p

II 10

09

08

07

01

00

1

1 1

0

WORD COUNT

p

II

10

09

08

07

01

00

1

1 1

1

UNSOLICITED STATUS REPORT

p

Status Request code 70H is used to request terminal type. A re-
sponse of 73H indicates an 8080-type terminal with 8k of RAM memory.

33

The Unsolicited Status Report codes are used to inform the central
computer of the occurrence of some special event within the terminal.
A list of the presently used codes is shown in Table 6.

Status Report

(hex) Event Reported

02 Reset (clear switch has been de-

pressed) .

05 Longitudinal parity error occurred

in Mode 2.

Table 6. Unsolicited Status Report Codes

34

3. RESIDENT PROGRAM

3 . 0 General

The terminal memory allocation is shown in Figure 3.0. All of ROM
and that portion of RAM below address 2300 (hex) is reserved for use
by the resident. The resident program contains those programs required
to process PLATO data plus routines for operating the serial communication
port, the parallel 10 bus, servicing interrupts and communicating with
the Display Interface Unit.

The push down stack is used by the resident to store the status of
the terminal during the processing of interrupts. The job stack provides
temporary storage for incoming jobs in the event the processor is busy.
The resident and PLATO variable sections of memory contain terminal status
information which may be used by both the resident and user programs.

3.1 Resident Subroutines

The resident program provides several callable subroutines which
may be referenced by user programs. In using these subroutines the follow-
ing convention should be observed:

1. Single argument subroutines will have the argument passed in
the HL register pair.

2. Double argument subroutines will have one argument passed in
- HL and the other in DE.

3. Results are returned from subroutines in HL.

4. The user must provide for saving and restoring any register
or status he wants preserved.

5. Reference to a subroutine should always be by symbol and not
memory address.

35

ROM <

FFF

I7FF

1 FFF

RESIDENT

M0,M1
CHARACTER
DATA

2000

RAM < 2300-

3FFF

JOB STACK

PUSH DOWN
STACK

RESIDENT
VARIABLES

PLATO
VARIABLES

USER
STORAGE

MODE 05

MODE 06

MODE 07

CHARSET 2

CHARSET 3

CHARSET 4

CHARSET 5

CHARSET 6

CHARSET 7

Figure 3.0. Memory Allocation

36

Following is a list of the subroutines.
r.init (40)

This routine will initialize the terminal operating conditions as
follows:

a.
b.

e.
f .

The screen will be erased.

Memory locations m. margin, m.ksw, and m.extpa will set
to zero .

M.enab will set to enable the serial input port (SIR,
SOR, CARRIER), and the keyset (KST) interrupts.
Select character memory mO; select normal character size;
select horizontal left to right plotting mode.
Initialize other pointers required by the resident.
Remove ABORT condition if it exists.

Note: A jump must be made to this routine in which case control
will be returned to the resident after execution.

r.dot (43)

This routine will write (or erase) the point on the display screen
specified by the contents of the HL and DE registers.

V//////////////AA

'08

Xq7

Xq6

Xq5

Xq4

X 0 3

Xq2

x 0 .

Xqo

E

Y 0 7

Y 0 6

Yq5

Y()4

Y 0 3

Y 02

Yqi

Yqo

The WE Q bit in location m.mode specifies a write operation if a
"1," an erase operation of a "0." After execution of this routine
the x and y registers in the DIU will contain the values entered
in HL and DE.
r.line (46)

This routine will write (or erase) a line on the display screen
originating at the current address given by the x and y registers
and terminating at the address contained in HL and DE.

L

V/////////////A

<08

v//////////////x^

Xq7

X 06

X 05

Xq4

Xq3

X 0 2

Xqi

Xqo

E

Y 0 7

Yo6

Yq5

Yq4

Y 0 3

Y02

Yo.

Yoo

37

The WE Q bit in m.mode specifies a write operation if a "1," an
erase operation if a. "0." After execution of this routine the x
and y registers in the DIU will contain the values entered in HL
and DE .

Note: This routine will enable interrupts via execution of an EI
instruction.

r. chars (49)

This routine will write (or erase) a string of characters on the
display. Register pair HL specifies the string origin address.
The string must be terminated with an uncover code followed by the
terminator code (7700) . Character coding is the same as shown in
Tables 2 and 3. Character write/erase is specified by the WE Q and
WE^ bits in location m.mode as described in the discussion of mode
3.

r. block (4c)

This routine will erase (or write) an area of the display screen
specified by a list of coordinates stored in memory. Register pair
HL contains the origin address of the list. The coordinates are
stored in the following order:

hi

x7 xO

X l

lower

hl+JL

0000000x8

X l

upper

hl+2

y7 y0

Y l

lower

hl+3

0000000y8

Y l

upper

hl+4

x7 xO

X 2

lower

hl+5

0000000x8

X 2

upper

hl+6

y 7 y o

Y 2

lower

hl+7

0000000y8

^9

upper

Coordinates X-^l and x 2 y 2 are any tW ° corners of the area involved.
The area will be erased if the WE Q in location m.mode is "0," written
if it is a "1."

38

r.inpx (4f)

This routine will return the current display x address in HL.

0

0

0

0

0

0

0

X 08

X 07

X 06

X 05

X 04

X 03

X 02

X 0I

x oo

r.inpy (52)

This routine will return the current display y address in HL.

0

0

0

0

0

0

0

Y 08

V

Y 06

Y 05

Y 04

Y 03

Y 02

Y o,

Y oo

r.outx (55)

This routine will load the display x address register with the con-
tents (lower 9 bits) of HL.

H

0

0

0

0

0

0

0

X 08

X 07

X 06

X 05

X 04

X 03

X 02

X 0I

X 00

r.outy (58)

This routine will load the display y address register with the con-
tents (lower 9 bits) of HL.

0

0

0

0

0

0

0

Y 08

Y 07

Y 06

Y 05

Y 04

Y 03

Y 02

Y 0I

Y oo

r.xmit (5b)

This routine will transmit to PLATO the contents (lower 10 bits) of

HL.

0

0

0

0

0

0

Ioi

1 00

DATA

39

i^ig identify the source of data as follows :

0 0 keyset or status response word,
touch panel word,
external input word.

1 1 word count or unsolicited status word.

0 1

1 0

The output word formats are described in more detail in section
2.7.

r.mode (5e)

This routine will load location m.mode with the terminal and dis-
play operating mode as specified by the contents of HL.

0

0

M 02

Moi

M oo

S

WE 1 WE Q

mm, m.
2 10

specifies a full screen erase (the screen will
be erased when this routine is called if s is
"1," the screen is not affected if this bit is
"0").

specify the write erase mode as follows:

00 erase, rewrite mode.

01 write, rewrite mode.

10 erase, over strike mode.

11 write, overstrike mode.

specify terminal processing mode.

Note : The screen bit is discarded before storing the data leaving
m.mode with the following format:

0

0

0

M 02

M oo

WE 0 ,

WEqo

40

r.stepx (61)

This routine will increment or decrement the display x address regis
ter. The contents of location m.dir specify the operation to be
performed as follows :

0

0

0

0

0

0

XD

YD

xd specifies x d irection as f oll ows:

0 = forward (increment)

1 = reverse (decrement)

yd specifies y direction.

r.stepy (64)

This routine will increment or decrement the display y address regis
ter. The contents of location m.dir specify the operation to be
performed as in r.stepx.

r.we (67)

This routine will write (or erase) the current xy address.
r.dir (6a)

This routine will . setup the x and y direction flags for later use
by the r.stepx and r.stepy routines. Location m.dir will be loaded
with contents of HL.

0

0

0

0

0

0

XD

YD

xd specifies x direction as follows :

0 = forward (increment)

1 = reverse (decrement)

yd specifies y direction.

41

r. input (6d)

This routine will return in HL the last keyset, touch panel or ex-
ternal word received by the terminal. If location m.ksw is 0, the
word will also have been sent to PLATO. If m.ksw = 3, the word is
returned only to the users program.

The format of the data is shown below.

H L

D

0

0

0

0

0

Ioi

1 00

DATA

Vo

"0" if data present, "1" of no data,
specify source of data as follows:

0 0 keyset word.

0 1 touch panel word .

1 0 external word.

r.ssf (70)

This routine is used to read and write data to devices on the ex-
ternal bus and to enable interrupts.

0

Aq4

A 0 3

A 0 2

A 0 .

Aoo

R/W

I

DATA

a -a „
4 0

r/w

data

specify the device address.

specifies a read (input) if "1," a write (output)
if "0."

if this bit is "1," the device address will be
saved by the resident, but the actual read or
write operation will be inhibited.

in an ssf write operation, L contains the data to
be sent to the external device. In an ssf read
operation, r.ssf will return in L the data read
from the external device.

42

The inhibit write ssf is normally used to establish a write address
for later use by the r.extout routine (described later) . The in-
hibit read ssf is used to establish a read address for later use by
an external interrupt processing program. In this case, the user
must have previously loaded location m.extpa with the address of the
interrupt program. If m.extpa contains 0, the resident will perform
the read operation when the external interrupt occurs. The data will
be stored in memory and may be retrieved via the r. input routine.
Note that if the resident interrupt program is used, location m.ksw
must contain a 3 to prevent the data from also being sent to PLATO.

Write addresses 0 and 1 are special cases of the ssf routine. De-
vice address 0 is assigned to the slide selector and for this device
only, the data bits are sent to address 0 and bits 09 and 10 are
sent to address 1.

Device address 1 is assigned to the Interrupt Mask register which
is located within the terminal. The data format for this register
is described below.

SIR

KST

TP

1

EXT 0

0

CON

CAR

sir = serial input port interrupt
kst = keyset interrupt
tp = touch panel interrupt
ext Q = external 10 interrupt
con = console switch interrupt
car = modem carrier interrupt

An interrupt is enabled if the associated bit is a "1," disabled
if "0." Memory location m. enable will be loaded with a copy of
the interrupt mask data.

43

r.ccr (73)

This routine is used to establish character plotting conditions for
use by the r. chars routine.

u

D

S

%

C 02

Cqo

R

specifies that the last character plotted was the
"uncover" code (77) . This bit should normally
be set to "0."

specifies the character plotting direction. A
"0" = forward, a "1" = reverse. Forward direc-
tion is left to right in horizontal plotting and
bottom to top in vertical plotting.

specifies character size, 0 = normal, 1 = large.

c^c^Cq specifies character memory.

r specifies horizontal plot if "0," vertical plot

if "1."

Location m.ccr will be loaded with the data.
r. ex tout (76)

This routine will transmit the data stored in a buffer to the cur-
rently selected device on the external 10 bus. The device address
may be set by the r.ssf routine.

Register HL specifies the origin of the string and DE the length.
r.exec (79 )

This routine may be used to execute the jobs waiting in the job
stack. The job stack can hold a maximum of 1.48 seconds of PLATO
output (excluding NOPs) . The number of jobs awaiting execution is
contained in location m.jobs.

Careful use of this routine will permit time sharing of the termi-
nal by PLATO and local programs.

44

r.gjob (7c) '
This routine may be used to retrieve the next job awaiting execution
in the job stack. The job is returned in registers DE and HL with
the format shown below.

D I9

0,8

0,7

0,6

0,5

0,4

0,3

H

0

0

0,2

D„

D,o

D 09

D 08

D 07

0

0

D 06

0 05

D 04

0 03

o 02

Do,

The job retrieved will not be executed by the resident. Location
m.jobs will be decremented for each job retrieved.

Note: Attempting to use this routine when m.jobs is zero (emtpy
job stack) will cause erroneous data to be returned in DE
and HL.

r.xjob (7f)

This routine may be used to pass to the resident for execution the
job contained in registers E, H and L. The format of the job is
the same as for r.gjob,

3.2 Resident Variables

This section of memory contains information used by the resident
which may also be used by local programs. This data may be read direct-
ly by local programs, with the exception of m.dir and m.ksw, should be
written using the callable routines described earlier.

Note: Access to this data should always be by symbol and not by '
address!

Address
22EA

Symbol
m. flag#

22EB
22EC

22EE

m. type
m. clock

m . extpa

Function

status flags. The lower series
bits of this location are used to
indicate status information of a
local program. The function of
each flag (bit) is defined by the
user. The resident program will
reset (to "0") all flags when con-
trol is returned to the resident.

specifies terminal type.

16 bit clock having a period of
6.67ms. The SIR interrupt must
be enabled to insure accurate
timing .

specifies address of program to
process of external interrupts. A
value of 0 specifies the resi-
dent interrupt processing program.

45

Address
22F0

22F2

22F4
22F6
22F8

22FA

22FC

Symbol
m. margin

m. jobs

m. ccr

m.mode

m.dir

m.ksw

itwenab

Function

specifies present margin setting
to be used for carriage returns.

specifies number of jobs re-
maining in job stack. See
r.gjob and r.exec for use of
this data.

specifies character mode plotting
conditions. See r. chars for
definition of data.

specifies terminal operating
mode. See r.mode for defini-
tion of data.

specifies directional infor-
mation for display address
registers. See r.dir, r.stepx,
and r.stepy.

controls transmission of data
to central computer. If this
location contains 0, data is
transmitted to central computer;
if this location contains 3,
data is retained at terminal .
See r. input for more details.

specifies interrupt selection.
See r.ssf for more details.

3.3 Console Program

This program is provided in the resident for use as a program diag-
nostic tool. It permits the keyset and display to be used as a computer
console. To gain access to this program, the RUN-CONSOLE switch must
be placed in the CONSOLE position. The contents of the 8080 registers
will then be displayed across the top of the display screen and an arrow
appears in the lower left comer where directives may be entered from
the keyset. These directives and their function are described below.

Keyboard Entry Function

dxxxx Display 256 bytes of memory starting

at address xxxx^g.

ixxxx,DD Insert Data DD 16 into memory loca-

tion xxxx. r .

16

bxxxx Set breakpoint register (BP) to xxxx

16'

46

Keyboard Entry

Function

jxxxx

cxxxx

(space Bar)

□

key

shift

□

f xxxx, nn, cc

rn,xx

stop

Jump (call) to location xxxx . If
RUN-CONSOLE switch is in CONSOLE
position, one instruction will be
executed at xxxx and control will
return to the CONSOLE program. If
the switch is in RUN position, an
exit from CONSOLE mode will occur
to address xxxx.

Call program at address xxxx^
(called program must contain a RTN
instruction to return to CONSOLE
routine) .

Step. Execute one instruction at
the present value of the program
counter (PC) .

Execute program starting at the pre-
sent value of PC and continue until
the breakpoint address is encountered.
The contents of the 8080 registers
are displayed during program execu-
tion.

Same as above, but do not update regis-
ter display. The program will be
executed faster than above.

Fill memory, beginning at address
xxxx^g and continue for nn^ loca-
tions, with data cc 1& ' The full
character will be assumed 0 if cc
is absent.

Load register n with data xx -^g-

The registers are numbered from left

to right as they are displayed across

the top of the screen. 0 = A,

1 = flags (P), 2 = B, 3 = C, 4 = D,

5=E, 6=H, 7=L

Stop program execution.

Placing the RUN-CONSOLE switch in the RUN position and pressing
SHIFT-STOP or SHIFT-BACK will return control to the resident. Pressing
the CLEAR switch will also return control to the resident, but will also
initialize the terminal. If the space bar is pressed with the switch in
the run position, program execution will resume at the instruction shown
in the register display, and the monitor will no longer have control.
The monitor may be entered by execution of a rst 5 instruction in

any user program.

47

Input-Output Addresses

Input and output operations are performed by the IN and OUT instruc-
tions and involve the transmission of 8-bit data words between the accu-
mulator (A) register and devices external to the 8080 processor. In some
cases the OUT instruction is used to set control flags in the Display
Interface Unit, and no data is actually transferred. In these cases the
contents of A are immaterial.

The format of the I/O address is shown in Figure 3.1.

0 0

I/O ADDRESS

Figure 3.1. I/O Address Format

Addresses 0 through IF (hex) are used internally by the terminal
while 20 through 3F are used externally. Only external addresses may
be specified by the SSF instruction.

The address assignments are tabulated on the following pages. They
appear here for information purposes only; the user should not write
programs using these addresses, but instead should make use of the callable
subroutines described earlier.

48

INPUT

Input Address
(hex)

Mnemonic

Function

fifi

SIO

Input serial data byte

D 08 D 07 D 06 D 05 D 04 D 0 3 D 02 D 0I

J01

J02

COMSTAT

INTVECT

Input communication port status

T x R x x x l x x x

' I = lost RCV data

1 Recieve Data Ready

I - Transmitter Ready
0= Not Ready

Input interrupt vector and display type

L Disploy Type:

0 - Parallel

1 = Serial

Interrupt Device Address

as Follows:

000

SIR

00 1

KST

OIO

TP

01 1

SOR

I00

EXT a>

I0I

EXT 1

no

CONSOLE

1 1 1

CARRIER

J83
J34

Unused

KST

Input keyset word

0 K 06 ^05 ^04 ^03 ^02 ^01 ^00

TP

Input touch panel word

X 0 3 X 0 2 X 0 | Xqo Yq3 Yq2 Y 0 | Yqo

Horizontal
Position of
Touch

Vertical Position
of Touch

J06-J0F

Unused

49

Input Address
(hex)

Mnemonic

Function

10

XL

Input lower 8 bits of x register

*07 *06 *05 ^04 Xo 3 Xq 2 Xq, Xqq

11

xu

Input most significant bit (x ) of x and
the x direction flag

X

X

X

X

X

X

X

D X 08

1 :

0 = FORWARD

12

YL

Input lower 8 bits of y register

Y 07 Y 06 Y 05 Y 04 Y 03 Y 02 Y 0I Y 00

13

YU

Input most significant bit (y ) of y and
the y direction, long vector, and ABORT
flags

14-1F
24-3F

XX A L X X Y Q Y 08

ABORT FLAG ■
I = ABORT
0 = NORMAL

Y DIRECTION
I = REVERSE
0= FORWARD

Unused

-LONG VECTOR
I ='X
0 = Y

Available for user programs

50

OUTPUT

Output Address
(hex)

Mnemonic

Function

sio

Load the transmitter with the contents
of A and transmit to the central computer

D<57 ^06 D 05 D()4 P03 ^02 &0I

til

COMSTAT

Load the serial 10 port with the following
status word. This word conditions the
port to receive PLATO data.

I I

02
03

Unused
IMASK

Load the interrupt mask register with the
contents of A

1 Eo 0 CN CR

Rev

KST

Touch
Panel Xmit

L

^ — Carrier
Console

— External
Device 1

-External
Device 0

J04-J07
J08

0A

Unused
XLONG

YLONG

SETXR

0B

SETXF

Set the long vector in the DIU to x.

The contents of A are unused. SeetOUT CLOCKL

instruction for use of this flag.

Set the long vector in the DIU to y.

The contents of A are unused. See OUT CLOCKL

instruction for use of this flag.

Set the x direction flag in the DIU. The
x register will be decremented by all sub-
sequent clock x signals. The contents of
A are unused.

Reset (CLEAR) the x direction flag in the
DIU. The x. register will be incremented
by all subsequent clock x signals. The
contents of A are unused.

51

Output Address
(hex)

Mnemonic

Function

J0C

SETYR

Set the y direction flag in the DIU. The
y register will be decremented by all sub-
sequent clock y signals. The contents of
A are unused.

0D

SETYF

Reset (CLEAR) the y direction flag in the
DIU. The y register will be incremented
by all subsequent clock y signals. The
contents of A are unused.

0E

SETABT

Set the ABORT flag. This instruction
places the terminal in the ABORT mode.
The contents of A are unused.

0F

CLRABT

Reset (CLEAR) the ABORT flag. This instruc-
tion places the terminal in the normal
operating mode. The contents of A are
unused.

XL

Load the lower 8 bits of the x register
with the contents of A.

11

XU

Load the most significant bit (x g ) of the
x register with bit A^ of the accumulator
The other bits of A are unused.

12
13

YL
YU

Load the lower 8 bits of the y register.

Load the most significant bit (y ) of the
y register with bith A of the accumulator.
The other bits of A arfe unused.

14

PDL

Load the lower 8 bits of the panel parallel
data register with the contents of A.

15

PDU

Load the upper 8 bits of the panel parallel
data register with the contents of A and
write (WE^=1) or erase (WE 0 =4) the contents
of the parallel data register (16 bits)
on the display.

16

PDM

Load the DIU mode register with the lower
3 bits of A.

Operating Mode -

0 = Serial

1 = Parallel

Write/Erase Mode

52

Output Address „

„ . Mnemonic Function
(hex)

17

PDLU

Load both PDL and PDU with the contents
of A and write (WE =,0) or erase (WE =1)
the contents of the parallel data register
on the display.

NOTE: The write (erase) operation is
reversed in this operation.

CLOCKX

Clock the x register. The x direction
flag specifies the direction; forward
if reset (0) , reverse if set (1). The
contents of A are unused.

19

CLOCKY

Clock the y register. The y direction
flag specifies the direction; forward
if reset (0) , reverse if set (1). The
contents of A are unused.

1A

CLOCKXY

Clock both the x and y registers and
write (WE =1) or erase (WE =0) the resulting
address on the panel. The'x and y direction
flags specify direction of change. The
contents of A are unused.

1B CLOCKL Clock the long vector, x or y, (as specified

by the long vector flag) in the DIU if
A =0; clock both the x and y registers if
A =1 . The resulting address is then written
(WE 0 =1) or erased (WE^=0) on the display.
The direction flags specify direction of
xy change.

1C HCHAR Clock the y register and write (or erase)

the resulting address on the panel. The

contents of A rf and the WE bits in the
0

Panel Mode register specify the operation
performed as follows :

A 0

WE,
1

WE„
0

FUNCTION

0

0

0

write

0

0

1

erase

0

1

0

nop

0

1

1

nop

1

0

0

erase

1

0

1

write

1

1

0

erase

1

1

1

write

1D

VCHAR

Clock the x register and write (or erase)

the resulting address on the panel as

shown in the table for OUT HCHAR instruction.

53

Output Address
(hex)

Mnemonic

Function

IE

IF

20

WE

SCREEN

SLIDEL

Write if WE =1 or erase if WE =0 the

0 0
address specified by the contents of the

x and y registers. The contents of A

are unused.

Erase the entire display. The contents
of A are unused.

Load the lower 8 bits of the slide pro-
jector register with the contents of A.

X)3 A 02 *0I *00 '03 '02 '01 '00

Slide X
Address

Slide Y
Address

21

SLIDEU

Load the upper 2 bits of the slide pro-
jector with the lower 2 bits of A.

Lamp-
Shutter-

22
23
24
25

26-3F

Note: This address cannot be speci-
fied by an SSF instruction.
This operation occurs automati-
cally when using address 20.

Available for user defined equipment.

Available for user defined equipment.

PLATO IV Peripherals.

PLATO IV Peripherals.

Available for user defined equipment.

54

4. 10 BUS INTERFACE

4.0 10 Signal Definition

This section contains the information needed to design peripheral
equipment to be attached to the external 10 bus.

External devices communicate with the terminal via the 10 bus shown
in Figure 4.0.

c

TERMINAL

DATA (8)
10

ADDRE3S (6)

EXT WR

EXT RD

WRO

EXT0
EXT RDY

Figure 4.0. 10 Bus
The function of these signals is described below. All signals are posi-
tive logic TTL levels.

DATA

10 ADDRESS

EXT WR

EXT RD

WRO

EXTO

8 bits of bidirectional data.

6 bits of 10 address specifying the
external equipment to receive or send
data.

Low level indicates that 10 address is
an output (WRITE) address.

Low level indicates that 10 address is
an input (READ) address.

Low level indicates data bus contains
valid data to be used by external device.

Low level indicates that a device .
attached to the 10 bus requests ser-
vice. This line should be held low
until the requested service is performed.

55

EXT RDY High level indicates that external

equipment specified by address bus can
perform requested operation. Addressed
device should take this line low if it
is unable to perform requested opera-
tion. Terminal will then halt until
device is ready.

4.1 10 Timing

The timing diagram for the input operation is shown in Figure 4.1.
All times are in nanoseconds (NS) . No earlier than 90NS after placing
the 10 address on the address bus, the terminal issues the EXT RD signal.
The selected device places the data on the bus within 350NS after receipt
of the EXT RD signal. If the device cannot supply data within this time,
it must take the EXT RDY line low within 50NS after receipt of the EXT RD
signal or within 140NS after decoding the address.

10 ADDRESS

EXT RD

EXT RDY

INPUT DATA

-90MIN

-639—874

y-
i

50 MAX I*

350MAX ■

Figure 4.1. Input Timing
The terminal will then wait until the device has data ready. When ready,
the selected device places the data on the bus and raises the EXT RDY
line. Once issued, data must remain stable until the EXT RD is termi-
nated by the terminal.

56

The timing diagram for the output operation is shown in Figure 4.2.
No earlier than 90NS after placing the 10 address on the address bus,
the terminal issues the EXT WR signal indicating to the selected device
that data is forthcoming. The terminal places the data on the data bus
at least 200NS before issuing the WRO signal. The selected device can use
this signal to read the data. If the selected device is not ready to
receive data, it must take the EXT RDY line low within 50NS after receipt
of the EXT WR signal or within 140NS after decoding the address. The
terminal will still issue the WRO signal, but will halt with this signal
low until the selected device raises the EXT RDY signal. After receipt
of the EXT RDY signal, the terminal will hold the WRO signal and the data
signals stable for 500NS before terminating the output operation.

.

10 ADDRESS V

EXT WR

|«-90min—^

J

OUTPUT DATA

r

500

/ / /

STABLE

r

WRO

500 MIN

*\ 200 MIN |^—

EXT RDY

■•-50 MAX— m\

Figure 4.2. Output Timing

NOTE : The WRO signal must be "anded" with the EXT WR signal to prevent
erroneous transfer of data.

57

4,2 External Device Specifications

All equipment designed to operate on the external bus should adhere
to the following specifications:

1. All voltage levels must be TTL compatible.

2. All receivers should present no more than one standard TTL load to
the bus.

Note: Address line A Q5 is a special case. This line should

contain a 3.3k pull-up resistor to +5vdc. This resistor
will help insure that the equipment will operate with
other PLATO terminals.

3. All transmitters must be tri-state and be capable of driving
20 TTL loads. Recommended types are National 8097 or 81LS97,

. Signetics 8T97, and TI74367.

4. All equipment must look at the address lines at all times and
must place signals on the bus only when the equipment address
appears on the bus.

5. No equipment should interfere with bus operation when the
power is removed.

6 . Two identical connectors should be provided on each device to
permit "daisy chaining" of the bus.

7. All cables should be twisted pair type.

8. The device address should be switch selectable so that it can
be easily changed later.

9. The EXT RDY line will stop the 8080 on IO operations if it is
held low. Extreme care should, therefore, be exercised in its
use. If possible, the equipment should be designed such that
it is always ready to send or receive data. The EXT RDY line
may then be left disconnected.

10. The pin assignment for the 10 connector is shown in Table 7.
The mating connector is ITT Cannon DBC-25s or equivalent.

Pin

Function

1

Gnd

2

Address line

A oo

3

Address line

A oi

4

Address line

A 02

5

Address line

A 03

6

Address line

A 04,

58

Pin Function

7 Address line A

— __ _ O 5

8 EXT WR (external write address)

9 WRO (write output)

10 EXT RD (external read address)

H EXT RDY (external ready)

12 EXT 0 (external interrupt)

13 Gnd

14 Gnd

15 Dqq data bit 0 (lsh)

16 D data bit 1

17 'D ' data bit 2

18 D Q3 data bit 3

19 Gnd

20 Gnd

21 D Q4 data bit 4

22 D Q5 data bit 5

23 D„. data bit 6

06

24 , D Q7 data bit 7 (msb)

25 Gnd

Table 7. External 10 Connector

59

DIAGRAMS

FUNCTIONAL BLOCK DIAGRAM

The electronics of the terminal can be partitioned into functional
blocks as shown in this illustration. Most of these functions are located
on the processor card. The exceptions are the modem, the keyset, and the
touch panel. Detailed drawings with explanations are provided below. In
the functional diagram, many details, such as bus buffering and bus con-
trol are omitted. Generally, the identified blocks correspond to drawing
titles, but some functions are included with others (as the parallel inter-
face, on the decoding drawing) , and some are distributed beyond the boun-
daries of their specific drawings.

The central processing unit (CPU) provides the address bus; with the
attendant support circuits it provides control over the data bus; and
operates under control of programs stored in the read-only memory (ROM)
to direct activity in the terminal. The program in the ROM, (the "resident")
is fixed and is the basis for the operation of the terminal. A primary
use of the random-access memory (RAM) is to provide for storage of flags,
jobs, and miscellaneous data which are transitory in nature but required
by the resident in performing the terminal operation. The RAM can also be
used to store and execute any desired user programs. Programming details
are explained elsewhere.

The RAM is dynamic, hence it requires periodic refreshing. Refreshing
is accomplished by suspending normal processor operation every 2 ms and
performing a read operation from each of 64 "columns" in the memory. This
"refreshes" the bits in the 64 "rows" of each column, thus refreshing the
entire memory. The refresh sequence is described later in more detail.

The decoding circuits specify the device which has access to the data
bus. For the memories, most of the byte access decoding is done on-chip,
but the chip enable signals are generated by the decoding circuitry. For
the remainder of the circuitry, various strobes, latch triggers, gates,
sets and clears are needed, and these are generated as appropriate by the
decoding circuitry. Essentially, the decoding takes the 16 bits of the
address bus, and selects 1 of 64k locations to access. More detail is
provided later.

60

The parallel interface enables the microprocessor to conveniently access
both the keyset and the touch panel. It allows each to be addressed as a
separate port. In addition, it provides control signals that can be read
as status by the microprocessor, or used to generate interrupts of the
processor operation.

The serial interface section has been previously described (cf I. A.,
Terminal Architecture) . It interfaces with the serial communications line
that connects the terminal to its host. As with the parallel interface there
are several status bits which can be read by the processor to determine the
state of the interface, or alternately, the status signals can be used as
appropriate to generate interrupts to the microprocessor. The central piece
of the serial interface" in the present terminal is a US/ART (for Universal
Synchronous/Asynchronous Receiver-Transmitter) , with additional circuitry
for level conversion and clock generation. The present system can use any
of the various modems previously used in Plato® systems, or can operate
directly to either an RS232 line, or to a current-loop line.

The interrupt control logic has been previously described (cf I.,
General Description) . This logic provides the routing information required
to process interrupts. The interrupt control includes a "mask," which is
used to selectively inhibit the interrupts. Not a part of the interrupt
control unit, but very much associated with it, is the interrupt enabled sig-
nal from the microprocessor. This signal is not used much outside the pro-
cessor, but it is used internally to prevent any interrupt request from being
recognized.

The panel control circuitry, which includes the x adr, y adr, and para-
llel data sections, is the most complex and extensive part of the system,
occupying approximately 30% of the processor card. The control section
includes many features which provide greatly increased speed and simplified
operation of the plasma panel. Among these features are the four panel
writing modes (defined by WE^ and WE^) , the fast drawing of lines with a very
simple and fast software loop; and the extremely fast plotting of characters
(over 3000 per second, if the panel is operated exclusively in the parallel mode) .

The plasma panel itself is a complex portion of the system, shown here
as a simple single block. It provides an outstandingly clear presentation
of characters and graphics as generated by the terminal. Its inherent self-
sustaining memory characteristics make a bit map memory unnecessary, decreasing

the complexity of the circuitry required to generate and provide such displays.

DATA BUS (8)

MODEM
( IF USED)

COMM
LINE

KEYSET

TOUCH
PANEL

F71

INTERRUPT
CONTROL

SERIAL
INTERFACE

AO, At

PARALLEL
INTERFACE

7Y

EXTERNAL INT

V

READY

PANEL
CONTROL

X
ADR

Y
ADR

PARALLEL
DATA

16

— /—

DECODING

A

PLASMA
PANEL 1

7Y

1Z

ROM
MEMORY

ADDRESS BUS (16)

7Y

V

RAM
MEMORY

A

REFRESH
CONTROL

READY

7V

CPU

£2-4.

AZ.

EXT
BUS

^CAR ROLL^— Mf g Co. Champaign, IL

OES BY

DATE

TITLE

PROGRAMABLE PLASMA
TOUCH TERMINAL (P2T2)

DmBV RTL

DATE

DESCRIPTION

FUNCTIONAL BLOCK DIAGRAM

DWG NO

II9E-000

REV

DATE

CONSOLE
ABORT IND
RESET

o— '

BERG I4P DIP

BERG Q
2x25

PROCESSOR

BERG Q
2X10

BERG Q
2X20

FAN

LOG IC POWER

2ASB
F2

N

JO

AMPHENOL

110
VAC

L N

TO
BUS

J7B

1AFB

AMP530664-8 F3

2x31

J7C

D825P

PROJECTOR

PROJECTOR AC

D825S
J8 I EXT MODEM

CARROLL^-Mfg Co. Champaign, IL

DES BY

M. Gardner

PROGRAMABLE PLASMA
TOUCH TERMINAL (P2T2)

DESCRIPTION

INTERNAL WIRING

DWG NO

119 E 001

GND-
+ 5V-
J8-3.J5A-7-
J8-II-

J8-I8-
GND-
-SV-
J5A-I0.J8-2-

+ I2V-
-I2V-
J5A-6.J8-I5-

J8-I2-
J8-I3-
J8-8, J5A-3-

RCV DATA

PLATO FWD CH+

PLATO FWD CH-

XMIT CLOCK

PLATO RVSCH-

PLATO RVSCH+

CARRIER PET

J6

Al
A3
AI7
AI9
A22
A20
A3I
B5
B6
A30
B7
B9
BI2
BI3
BI5
AI8

INTERNAL
MODEM

J3-26-
J3-27-
J3-2S-
J3-3I-
J3-29-
J3-35-
J3-33-
J3-5-
J3-9-
J3-3-
J3-I -
J 3-39-
J3-40-
J3-I8-
J3-I9-
J3-M-
J3-I7-
J3-I5-
J3-I2-
J3-I4-
J3-I3-
J3-7-
J3-2I-
J3-23-
J3-38-

SNO

EXAO

EX A 2

EXA4

EXIOR

EXTINT

GND

EXTDI
EXTD2

GND

EXT 04

EXTD7

J7

i

2
3
4
5
6
7
8
9
10
II
12
13
14
15
16
17
18
19
20
21
22
23
24
25

J8

J9

J6-AI.J6-A7-
J6-A30.J5A-I0-
J6-AI7.J5A-7-
J6-A4.J5A-9-
J6-A5,J5A-5-

J6-AI-
J6-AI8.J5A-3-

JS-A22.J6-AI9-

J6-BI3-
J6-BI5-
J5A-I0-
J6-BI2.J5A-6-

J6-A6.J5A-8-

J6-A20-

J6-A30-
J6-A7-
J6-A8,J5A-I-
J6-A9.J5A-2

RTS

CARRIER DET

PLATO FWDCH+

PLATO RVSCH-

PLATO RVSCH+

RCV CLOCK

PLATO FWD CH-

LLD RCV DATA

LLP RCV DATA RET

I

2
3
4
5
6
7
8
9
10
II
12
13
14
15
16
17
18
19
20
21
22
23
24
25

MODEM

LLD

INTERFACE

J5C-5-
J5C-7-
J5C-9-
J5C-I1-
J5C-I3-
J5C-I5-
J5C-I7-

KST DO

KST D2

KST D3

KST D4

KST D5

KST 06

KST DATA ROY

J5C- I -
J5C-20-
J5C-2-
J5C-I9-
J5C-4-
J5C-6-

KST RESUME

GND

-I2V

GND

GND

J5C-8-
J5C-I2-

-Mfg Co. Champaign, IL

DATE

i2.-a-T)

PLATO V TERMINAL

DESCRIPTION

CONNECTOR ASSIGNMENTS

II9E 002A

j>2TTL

STSTB

CONSOLE

ABORT

CLEAR

6ND

-I2V-

-5V-

Jl

I

2
3
4
5
6
' 7
8
9
10
II
12
13
14

J2

i

2
3
4
5
6
7
8
9
10

12
13
14
15
16
17
18
19
20

FRONT
PANEL

LOGIC

POWER

SUPPLY

J5B-1 -
J5B-3 -
J5B-5 -
J5B-7 -
J5B-9 -
J5B-II -
J5B-I3 -
J5B-I5 -
J5B-I7 -
J5B-I9 -
J5B-2I -
J5B-2 -
J5B-4 -
J5B-6 -
J5B-8 -
J5B-I0 -
J5B-I2 -
J5B-I4 -
J5B-I6 -
J58-20-
J5B-24-
*■ J5B-26 -

TP DO

TP Dl

TP D2

TP D3

TP D4

TPD5

TP D6

TP D7

+5V

TP DATA RDY

TP RESUME

GND

JIO

I

3
5
7
9
II
13
15
17
19
21
2
4
6
8
10
12
14
16
20
24
26

*■ PINS 25 a 26 NOT USED AT
TOUCH PANEL END

TOUCH
PANEL

J4-II

J4-3

J4-I3

J4-5

J4-9

J4-I9

J4-7

J4-I7

J4-I

J4-I5

J4-30 -
J4-20 -
J4-22 -
J4-3I -
J4-29 -
J4-26 -
J4-23 -
J4-27 -
J4-28 -
J4-25 -
J4-2I -
J4-24 -

BULK

ERASE

X3

X5

X2

YO

-2/18 EVEN -

GND

JI2

i

z

3

4

5

6

7

8

9

10

II

12

13

14

15

16

17

18

19

20

21

22

23

24

25

26

27

28

29

30

D/M

JI3

SERIAL
PANEL
DATA

J4-34 ■
J4-38 ■
J4-33 •
J4-39 •
J4-42 ■
J4-37 •
J4-35 ■
J4-40 •
J4-44 •
J4-48 •
J4-50 ■
J4-46 •
J4-43
J4-45
J4-47 ■
J4-36
J4-4I

J4-49

SERIAL

PDl

PD2

PD5

PD6

PD7

PD8

PDl I

PDI2

PDI3

PDI4

PAR PANEL

I

2
3
4
5
6
7
8
9
10
II
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
K

PARALLEL

PANEL

DATA

^^AR ROLL^— Mfg Co. Champaign, IL

DESBY

DATE

TITLE

PLATO V TERMINAL

DRN BY y-a. ^ ^

DATE

DESCRIPTION DWG NO

CONNECTOR ASSIGNMENTS II9E002B

REV

DATE

J3

J4

ODD

EXTRDY

EXIOW

EXTD5

EXWR

EXTDI

EXTD4

EXTD3

EXTD2

EXTD6

EXTD7

EXAO,

EXA2

EXA4

EXTINTI*

EXTINT

BUS GROUND

I

3

5

7

9

II

13

15

17

19
21
23
25
27
29
31
33
35
37
39

2

THRU
40

I/O BUS

* NOT BROUGHT TO REAR
CONNECTOR U7)

126-5-

119- 12-

120- 12-
104-2-

104-12-
118-7-
118-12-
126-15-
126-2-
104-7-
109-12-
109-15-
109-10-
126-10-
126-12-
104-15-
112-15-
112-2-
112-5-

112- 10-

113- 10-
129-2-
129-5-
129-7-
39-10-

WRITE REQ

ERASE REQ

XO

BULK

X8

X7

Y2

Y6

P05

PARALLEL

J5A

ODD

LLD

1

CARDET

3
5
7
9

CTS

RCV DTA

RTS

PLASMA
PANEL
CONNECTOR

J4

EVEN

104-5-
104-10-
109-5-
109-7-
126-7-
109-2 -
86-9-
100-8-
113-15-

112- 12-

113- 12-

112- 7-

113- 7-
129-15-
129-12-
129-10-

GROUND
BUS

Y7

P0I4

PD8

PD9

MODEM
CONNECTOR

2
4
6
8
10
12
14
16
18
20
22
24
26
28
30
32
34
36
38
40
42
44
46
48
50

J5A

EVEN

114-2-
73-16
75-5-
75-4-
93-3-

LLD RETURN

SYNC

RCV CLK

131-18-

131-19-
131-20-

131-21-
131-22-
131-23-
131-24-
131-25-
BUS-
131-16-

86-3-

131-13-
131-4-
131-3-
131-2-
131-1 -
131-40-
131-39-
131-37-

J5B

ODD

TOUCH
PANEL
CONNECTOR

J5B

EVEN

PBO

PB2

PB5

PB6

PB7

+ 5V

TPDRDY

TPRSME

I

3
5
7
9
II
13
15
17
19
21
23
25

GROUND
BUS

KEY(+5V)

2
4
6
8
10
12
14
16
18
20
22
24
26

KEYSET
CONNECTOR

J5C

ODD

J5C

EVEN

KSTRSME

KSTDRDY

1

3
5
7

PAO

GROUND
BUS

PAI

PA2

9

KEY

PA 3

PA4

1 1
13

PA 5

15

+ 5V

PA6

17

-I2V

19

2
4
6
8
10
12
14
16
18
20

-Mfg Co. Champaign, IL

"BTL

DATE

PLATO V TERMINAL

DESCRIPTION

CONNECTOR ASSIGNMENTS

DWG NO

II9E 002C

PLATO V TERMINAL

FEMALE ON CHASIS

GND<

RS 232 TRANSMIT^
RS 232 RECEIVE <(
REQUEST TO SEND (RTS)<
CLEAR TO SEND (CTS)<
N.C. <
GND<

CARRIER DETECT <
N.C. <
N.C.<

PLATO FWD CHANNEL <
PLATO RVS CHANNEL <(
PLATO RVS CHANNEL <
RS 232 TRANSMIT (SAME AS PIN 2)<
TRANSMIT CLOCK <
N.C.<
RECEIVE CLOCK <
PLATO FWD CHANNEL <
N.C.<
N.C.<

LLD TRANSMIT (SAME AS PIN 2 ) <
LLD TRANSMIT GND<
LLD RECEIVE <
LLD RECEIVE GND <
N.C. <

AMPH
CONNECTOR

I

2
3
4
5
6
7
8
9
10
II
12
13
14
IS
16
17
18
19
20
21
22
23
24
25

MALE ON CA8LE

MALE PINS IN
FEMALE SHELL

-RS 232 PIGTAIL ADAPTER

WHITE

BLACK

MALE PINS IN
FEMALE SHELL

PLATO MODEM a 202 MODEM
PIGTAIL ADAPTER

^^ARROL^^-Mfg Co. Champaign, IL

DES BY

DATE

TITLE

PLATO V TERMINAL

0MB ^prru

DATE

1Z.-1 -T7

DESCRIPTION DWG NO

LINE ADAPTERS II9E002C

REV

DATE

BERG QUICKIE
2 X 10

MODEM POWER CABLE
(FROM INTERNAL MODEM SOCKET)

k;
k

o o

o o

K 0®

K
K

BARRIER STRIP
9-140- |w

SOLDER 8 SLEEVE WITH
HEAT SHRINK
7 PLACES

-REMOVE SCREWS a LUGS
-FROM POS #7 » #8

-5V

GND

+5V

RED # I8

TO PIN*I2 OF
PROJECTOR PLUG

MOUNT TO END OF
POWER SUPPLY

POWER SUPPLY DETAIL
POWER -ONE HCBB-75W

NEGATIVE 5 VOLT REGULATOR ADDED
TO POWER SUPPLY. MOUNTS WITH
SAME HARDWARE AS BARRIER STRIP
ONTO RIGHT ANGLE BRACKETS.

.J

DATE

u-n-T>

PLATO V TERMINAL

DESCRIPTION

POWER DISTRUBITION

DWG NO

1 19 E 004

U23 U22

■wv-
U4I

0

J42 U4I U40 l I U39
io t in ^ r-

UI8C

3UI7 aui6C3UI5 E=HJI4C=I UI3 UI2 Ul I UIO 119 1=1 U8 1=1 U7 C

3U5CZ1U4

•Wr
■VW
■VW

pi®-,

2708

2708

2708

2708

U50

U46 U45 U44

UI06 UI05

UI23 UI22

U43
O

U66 U65 U64 T U631

U80 U79 U78

U98
o

UII5

| J5C |

^^ARROLL^— Mfg Co. Champaign, IL

DESBV

DATE

TITLE

PLATO V TERMINAL

DATE

DESCRIPTION

PROCESSOR CARD LAYOUT

DWG NO

119 E 005

REV

date

^^ARROLj^-Mfg Co. Champaign, 1L

DES8Y

DATE

TITLE

PLATO V TERMINAL

DRN BY

DATE

DESCRIPTION

PROCESSOR PC - FRONT

DWG NO

II9E005A

REV

DATE

^^ARROLL^-Mfg Co. Champaign, IL

DES ev

DATE

TITLE

PLATO V TERMINAL

ORNBY

DATE

DESCRIPTION DWG NO

PROCESSOR PC - REAR 119 E 005B

REV

DATE

CPU

The CPU (central processing unit) contains an 8080A microprocessor, an
8238 system controller chip, an 8224 clock generator and other support
circuits.

The 8080 address outputs are buffered through U55, U56, and U57 to the ,
decoding circuits, where they are used to generate signals enabling the various
ROMs, RAMs, and other functions of the processor card.

The data bus is buffered by the 8238 system controller U71, which also
latches (under control of the 8080) the control signals required for operation
of the memory and input/output (I/O) functions. These control signals are
IOW, I0R, MEMW, and MEMR. The interrupt acknowledge input, pin 23, on the
8238, is connected to +12 v through a lk resistor which causes the 8238 to
force an RST 7 instruction on the data lines to the 8080 during an interrupt
servicing sequence. This action causes the 8080 to perform a call to location
38h which is the location of the interrupt servicing program, additional
information concerning interrupt processing can be found in the description
of the resident program elsewhere in this manual. Appropriate data, address,
and control signals are buffered through the 061, U38, and provided at J3 as
an external bus for the terminal.

Clocking signals for the microprocessor are provided by the 8224 clock
generator, U89. The two clocks, 01 and 02, are high level clocks (to +12
volts) required for the proper operation of the 8080 microprocessor. The 8224
also accepts a sync signal from the 8080 and combines it with 01 to generate
the STSTB signal. This signal occurs at the beginning of each machine cycle
to initiate one of the four functions: IOW, IOR, MEMW, or MEMR. STSTB is
used elsewhere on the board for control functions and is also taken off the
board at Jl to permit the use of single stepping test hardware. The output
from pin 6, 02TTL, is taken through U76 and provided to the serial interface
circuitry and the panel interface circuitry. The 8224 also generates the
rest and ready signals to the 8080.

An input from the discrete circuitry at the left connected to the reset
switch on the front panel, provides for a power-on reset via the 68 UFD capa-
citor, and for a switched reset through the filter network comprised of the
.1 UFD capacitor and 47K resistor.

71

The ready line is used to halt the 8080 when other portions of the
terminal have operations pending which must be concluded before continuing
processor operation. The interface ready signal as input to U85, pin 1 is
false whenever the panel interface already has an operation pending and hence
is unable to accept an additional operation. If the processor attempts to
write a new operation to the panel, as decoded by IOW and A5, then the pro-
cessor is halted with the output from U85 operating through U84 and U90.
The processor remains halted until the panel interface has completed its
pending operations on the panel, at which time the processor resumes acti-
vity, completes the load of the new operation to the panel interface, and
continues execution of the program.

The memory ready signal originates in the memory refresh circuitry and
halts the microprocessor any time an attempt is made to read or write RAM
while a memory refresh cycle is in progress. When the refresh ends, memory
ready again comes true and the processor resumes activity completing the
reference to RAM.

The processor can also be halted by references to the external bus when
the external ready signal is false, thereby permitting the operation of de-
vices which respond slowly. The processor can also be halted with the RUN
line, an input from Jl, provided to permit the use of external test equipment
with the card.

The abort flip-flop provides external storage of the abort flag. In
the abort mode the terminal will accept only LDM commands from the host. The
Q output from U48 is used to drive a front panel LED which indicates the
abort state.

Alh
A2l-
A3*-

A5

A4(~
U50 A5i-
Mo<J!—

7404

Asf-
A8(~

A»r

A 11 i—
A| 2 <-
Al3<—
A14I-
A15H

RESET !-

118-6 RESET (-

JI-7 CLRi-

U55
8T97

U56
8T97

U57

8T97

U82

01 T 3

<mwv— I 11

4.7/if

68/i.f

3 I IN9I4

U90
7404

U84|]

+ I2V

6

25

14

26

12

27

10

29

4

31

6

32

14

33

12

34

10

35

10 1

12

40

4

37

6

38

14

39

2

36

A|
A 2
A3

U72

8080A

A4 ^ P
As

A 7

Ac
'II
A|2
A|3
A|4
A|5
RST

RDY yjR
SYNC ^1

D 0

D|
D2
D3
D 4
D 5
D 6
O7
HOLD A
DBIN

1

-5V

-i INT 58-6
H INTE 132-5

2s[ 14

9

17

8

12

7

10

3

6

4

19

5

21

6

8

21

2

17

4

18

. 3

READY
RESET

+I2V

U89

8224
CLOCK GEN.

22

U7I
8238

SYSTEM
CONT.

U55
8T97

20

27

25

U55 8T97

Jir^

•^U5I 7404
_4£J

"MJ76 8T97

lOpf I

1

XTAL88
I8MHZ

JI-3 RUN \-

J3-I EXT READY f-

U90
_!3JS^i2_

56-5 A5)~

7404 r

71-25 IC»H
71-27 lOWt

IORI -J0JU85

U85

U85ll2-
2

7410

U70
7404

4 A S 50-2

-)D0
-?DI

-)D2

-fD3

-iD4
-|D5

HD6
-)D7

-I low

HIOR

i MEM W
^ MEMR

^WR

-t STSTB
HSTSTB J 1-2

-t^TTL Jl-I
-(OSC 87-2

IORf-

D3t~

Del -

AlH

A If-
A2|-

A3i-

A5H

IOW(-

IOR.!-
WRf-

90-13 EXT READY (■

ti

U58
7404

U62
8216

JI-6 t

HSET ABORT 65-7

— iCLR ABORT 65-9

-(INTERFACE RDY 103-8
-{ MEM RDY 43-8

7410

II

5| U6I
8216

U38
8T97

U76
8T97

P

-Wv—
47ft

■JWV-

_wv—

-Wv —
47fl

-wv —

-Wlr

47ft

47ft
— vw-

1 EDO J3-I9

■lEDI J3-II

^ ED2 J3-I7

\ ED5 J3-7

-)ED3 J3-I5
-)ED4 J3-I3

-IED6 J3-2I

-tED7 J3-23

-IEA0 J3-27
-!EA1 J3-25

-IEA2 J3-3I

-i EA3 J3-29

-IEA4 J3-35

-iEA5 J3-33

-iEXTIOW J3-5

-(EXTIOR J3-3

-fEXWR J 3- 9

^^ARROLL^-Mfg Co. Champaign, IL

OESBY

DATE

TITLE

PLATO V TERMINAL

DRN BY

DATE

OESCRIPTION DWG NO

CPU 119 E 006

REV

DATE

DECODING

The decoding circuitry (shown principally on the facing page but also on
others) generates control signals derived from the address present on the
address bus. These control signals can specify "locations" and/or "ports"
to be written into or read from.

During memory accesses, the MEMCYCLE signal at U69 pin 12 is active,
locking out any decoding of I/O ports. In this case, only U53 and U54 are
used, providing enable signals to the ROM and RAM. The upper address bits
(A10 through A15) are decoded by these two circuits to provide for 8K of
ROM starting at location OOOOhex and ending at ifffhex. ROM enable signals
are generated by U53, using A10, All, and A12, together with a signal from
U54 that enables U53 only when bits A13, A14, and A15 are all zero.

At location 2000hex, A13 becomes high, and U53 is disabled, and U54 be-
comes active. U54 has six RAM enable outputs, only two of which are used in
the present terminal. These RAM enable outputs are RAM2 through RAM7, and
are specified by decoding A13, A14, and A15.

Additional signals required for the operation of the memory are generated
by circuits shown on the refresh control drawing. These signals include CE
(chip enable) and WE (write enable) . More details are found in the descrip-
tion of the referenced drawing.

when an I/O port is to be accessed, U69 divides the I/O space into four
parts based on the value of A5, A4, and A3. When these three address lines
are low, the signal OX is active, enabling D67 for further decoding based on
the value of A2, Al, and AO. The 8255 Parallel Interface is also enabled by
OX. For other values of A3, A4, and A5, circuits U65, U66, and U68 become
active, providing control over additional ports. In the case of U68 and U69,
modified forms of 2X and 3X are delivered for further decoding in the plasma
panel control circuitry.

Circuit U67 decodes ports 0 through 7. Ports 0 and 1 address respectively
the data and control functions of the serial interface. Ports 2 and 3 are
used to load and read the interrupt vector. Port 4 reads the keyset and
Port 5 reads the touch panel. (These last two are actually decoded by the
parallel interface. The decoding of these ports at U67 is for the generation
of resume signals, which automatically clear the keyset or the touch panel

73

when they are read, so as to eliminate the need for separate software action
to accomplish this. ) Ports 6 and 7 are additional ports of the parallel
interface which should not be used, as they can change the mode of operation.
See the Intel Data Manual for details.

The parallel interface decodes ports 4 through 7 by being enabled by A2
(note 132 pins 10-9-8), with AO and Al as inputs. With software, the 8255
is configured as two input ports with appropriate control signals for oper-
ating the keyset and touch panel. Port 4 is the keyset, port 5 is the
touch panel, port 7 is the control port, used only by the resident. Port 6
(C) is used primarily for generating the control signals for the two devices.
Though designed for interrupt control, port 6 can be read, and used to indi-
cate the data ready status of the two attached devices. (Refer to the Intel
Data Manual for further details on the operation of the 8255.)

The signals corresponding to selection of ports 0 and 1 are ORed to-
gether at U84 to provide a single chip select for the US/ART. The US/ART
itself then uses AO to determine which of the two ports is being accessed.

Circuit U65 decodes ports 0 through 15. Note. that IX is ANDed with WR
before being delivered to the enable input of U65, making all of these ports
write-only and the outputs from U65 actually used to operate four flip-flops.
The abort flag is used to indicate error conditions and drives the abort
indicator on the front panel. The other three flags are used in the panel
interface.

Circuit U66 decodes ports 16 through 19. Note that the enable from U69
is ANDed with IOR, making these four ports read-only. These ports are used
to read the current screen address from the panel interface. Output operatip
of these same ports is provided by decoding in the panel interface.

Signals 2X and 3X are NANDed withWR by D68, and provided to other
circuitry for the generation of write-only ports. These are discussed in
more detail as they are encountered in the drawings.

KSTDRDY

J5C-3f

J5C-5^

J5C-7)-

S

J5C-9f-
J5C-1I (—
J5C-l3f-

J5C-I5(-

J5C-I7(-

KSTINTl.
22-12

TPDRDY

TP INT,
22-13^

J5B-I f—

J5B-3H
J5B-5}-

J5B-7(-
J5B-9i-

J5B-1 1 j-
J5B-I3(-

J5B-I5)-
J5B-I9)-

37

24

25

cs

UI3I
8255

A7

CI

Bo

Bl

Bz

B3

B4

B5

B6

B7

C2

GND RST

34

33

32

30

29

UI32
7400

U70

>— fe— 1 740'

J

81-9
OUT02X

81-4
OUT03X

58-4
IOR

24-3

MEMCYCLE A 5 A 4 A3

UI5

HD 0

-id,

Hd 2

-it> 3

-jo 4

"U>5
-(De
-lor

13I ho

U68 f\ /Su68

7402 l_J L-J7402

12 II 8 |9

12,

U86

<3=

7400

13

14

D C B
U66 7442
3 2

\ IOR

121 - 1 YU 1-
107-15 Yf_ (—
121-15 XUi-

66-1 XL(-

4 IOW

10-5 RAM 3 f

18-5 RAM g H

U24

44-3 ROM \

7400 4

U54

-1 A„

30-20 ROM7 1-

31 - 20 R0M 6 r-

32- 20 ROM5 (-

33- 20 ROM4 h-

34- 20 ROM 3 1-

35- 20 ROM 2 I-

36- 20 ROM 1 |-

37- 20 ROM 0 (-

7

6 D
U53

5 7442
4 C
3

2 B

T

O A

-I A,;

D

C B

;

\

U69

7442

3 "2

T

c

)

U70
7404

0X

D C B A
U65 7442

7 6 5 4 3 2 10

48-1 CLR ABORT

48-4 SET ABORTS

83-9 SET YF j-

83-13 SET YR (-

83-5 SET XF |-

83-1 SETXRl-

115-5 SET Y LONG |-

115- 1 SET X LONG r:

D C B A
U67 7442

3 2 10

9

U70V7 V7U82

7404 5 $7404

8 H

2 P I 5 _ 4

U86l I I IU86

7400 Kg/ \_/ 7400

3| 6[

I 10 9|_

?U43
7410
_

{ REF CYCLE 25-11

-/MEMRDY 84-12

t WR

HA 2
-I A,

^SIO 84-2

HCOMSTAT 84-4

— 1 INT VECTOR 70-11

-(LOAD INT MASK
40-9

-I IOR
58-4

j KST RESUME
1 J5B-2I

1 TP RESUME

' J5C-I

DATE

PLATO V TERMINAL

DESCRIPTION

DECODING

DWG NO

1 19 E 007

INTERRUPT CONTROL

This section provides for the retention and priority encoding of the
interrupt signals. A mask register is provided which permits inhibiting of
undesired interrupts, additional circuitry provides for data bus buffering
of the interrupt data and mask, and also conditions the console interrupt
so that its flag is set only after the instruction first following an
enable-interrupt instruction.

The holdoff of the console interrupt is a special interface with the
console software, allowing the single stepping modes of operation required
in the console procedures. The INTE signal (interrupt enabled) inhibits all
clocks to the D flip-flops making up the console- interrupt delay. The pro-
gram sequence that uses this hardware is 1) enable interrupts, 2) return,
3) execute the instruction that is returned to 4) be interrupted again by
the console flag. This software-hardware sequence is a result of the two
step delay in U133. The enable interrupt instruction enables clocks to D133.
The clock occurs when a new instruction is being fetched (indicated by D5
being high during STSTB) . The first clock occurs with the return instruc-
tion, and sets pin 5 of D133. The second clock occurs with the instruction
that is given control by the return, and sets pin 8 (low) of U133. This
signal is latched through H23 and generates an interrupt in the normal manner

The four interrupt signals at U23 are active low, while the four at 022
are active high. Note that the Q outputs from 023 are used, so that the
latched interrupt signals at the inputs to the mask gates are all active
high. A given interrupt signal is applied to a NAND gate with the associated
mask bit from the mask register. If the mask bit is low, the interrupt is
inhibited (blocked) . If the mask bit is high, the interrupt is operated on
by the priority encoder and passed to the processor as the interrupt signal,
INT.

019 is a priority encoder that generates binary coded information de-
tailing the state of its highest priority input. If any input is low, then
pin 14 is also low. This becomes the interrupt signal for the microprocessor
At the same time, the outputs C, B, and A take on the inverse of the value
indicating which input is active. If pin 1, for example, is low (a TxRDY)
interrupt), then pins 6, 7, and 9 will show a binary Oil. This is the

75

inverse of 100, or bed 4, which is the weight of pin 1. Similarly, an
interrupt from RxRDY will cause the output of 000, from KSTINT an output
of 001, etc., to the interrupt from CARRIER which causes an output of 111.
If two inputs are simultaneously active, the one with the greatest weight
will predominate.

The binary coded value is buffered to the data bus by 039 (together
with the signal from the parallel panel, if available) , and read under con-
trol of INTVECTOR. The interrupt mask is loaded directly from the data
bus under control of the LOADINTMASK signal, generated by the decoding
circuitry.

73-W 131-12 131-15 73-15

J3-39 J3-37 76-9

RxRDY KST1NT TP INT TxRDY IOR ^ 2TTL EXT1NT0 EXTINTI CARRIER

UI33
7474

PR

Q D
UI33

7474

U2I

74001

i 10

V

3 . uj« ,

UI32

g

72-14 INT(-

U58

A<p !4

7404

-ppp

|3 II 6

7400 4 3 7^0~ 2
U70
10 1 1

7404

7400' I3

M5

M2

MO

7 6 5 4 3 2 1 0

UI9

74148

PARALLEL PANEL I
J4-49 r

7

9

4

6

U39

8T97

U40

74175

U42

74175

U39

8T97

5-H

1

. L

3 5 7 9 II 13

U4I

8T97

0? D 6

D 5 D 4 D 3 D 2 D| D 0

CLK

■i CONSOLE JI-5
A INTE 72-16

-i STSTB 51-12

-ID 5 (8080) 72-4

1 INT VECTOR 67-3

-(IOR 58-4

-(LOADINTMASK
68-1

-Mfg Co. Champaign, IL

DATE

II-26-T7

PLATO V TERMINAL

DESCRIPTION

INTERRUPT CONTROL

DWG NO

1 19 E 008

MEMORY

On this drawing, the address signals are omitted.
These are bussed to all the memories and are indi-
cated on the pinout drawings of the 2708 and the
2107B-4 shown at the bottom of the diagram. For
the 2708 ROM's, the data signals are also bussed,
and these are omitted also. The 2107B-4 RAM's,
however, support only one data bit per chip, and
these are indicated.

Address bits A0-A9 are supplied directly to
the ROM's from the buffered address bus. The
enable signal ROMi is provided by the decoding cir-
cuitry to select one of the eight ROMs, within
which the address lines specify a single 8-bit word.
The output is applied to the memory data bus as
M00-M07. This memory data bus is buffered to the
processor data bus by U49 and U50.

RAM addressing is accomplished with the address
signals R0-R11, bussed to all RAMs and buffered from
the processor address bus by multiplexors U27, U28,
and U29 on the refresh control drawing. These
multiplexors also supply the refresh address during
refresh periods. Their operation will be di scribed
in more detail in the discussion of the refresh con-
trol circuitry.

77

If the memory reference is between 2000hex
and 3fffhex, RAM2 or RAM3 will be active, select-
ing eight of the RAM chips. The chip enable
signal (CE) will become active, allowing the
chips to actively drive the memory data bus MOO-
MO? with the selected data. If the reference is
a write, the data presented as MI0-MI7 will be
written into the RAMs when WE is brought low.
Note that these memories require that data be
presented at their inputs in complemented form,
while output data is normal polarity.

MOO

ROMor
53-1

ROMIr
53-2

53-3

R0M3r
53-4

R0M4^
53-5

ROMSr
53-6

ROM6(-
53-7

20

20

20

20

R0M7r
53-9

20

U37
2708

U36
2708

U35
2708

U34

2708

U33

2708

U32
2708

U3I
2708

U30
2708

ROM; {

A9 A8 A7 AE A5 A4 A3 A2 Al AO

2708
ROM

16

15

14

13

1!

10

9

H2V
A

-5V

M07 M06 M05 M04 M03 M02 MOl MOO

MOz

MO3I-

MEMR 71-24

Ml5(-

M06f-

U49

8216

U50
8216

\o 7

FROM U27.U28 8 U29

Rll RIO R9 R8 R7 R6 R5 R4 R3 R2 Rl RO

4

3

2

21

20

19

15

14

13

10

9

8

2I07B-4
RAM

-Mfg Co. Champaign, IL

DATE

II-2-S-Y)

PLATO V TERMINAL

DESCRIPTION

MEMORY

DWG NO

119 E 009

REFRESH CONTROL

The refresh control circuitry performs the refresh of the dynamic
RAM memories, as previously mentioned, and also prevents interference of
the refresh operation with the CPU . Refresh is accomplished by supplying
a "refresh address" to the memories in place of the CPU bus address.

The interval between refresh cycles is determined by oscillator Ul,
which generates a short pulse every 1.9ms. This pulse is gated with
REFRESH and a "busy" signal by U43. The gating with the refresh signal
is to provide that U26 pin 9 be cleared once U26 pin 12 is set. The
"busy" signal is generated by the multiple-input NAND gate U44, and pre-
vents initiation of a refresh cycle during pending accesses to the RAM.

Once a request has been successfully requested by the assertion of
K at pin 10 of U26, the two flip-flops synchronize the refresh cycle with
the operation of the processor. 02TTL is used as clock to provide the
synchronization. REFRESH is set active by the clock, and cleared by the
same clock after the J input has been asserted by the counter output from
pin 8 of U47. This counter output becomes active after 64 counts have
accumulated in counters U46 and U47. Note that this same counter output
is fed back to disable the counter trigger at U45. The refresh period
thus contains 64 counts, the binary equivalents of which are applied as
addresses to the RAM's by the multiplexors U27, U20, and U29.

The multiplexors are switched by the REFRESH signal, so that the
processor address signals (AO-All) are inhibited from reaching the memories,
and the refresh address (from counters U46 and U47) is applied instead.
The outputs from the multiplexers, R0-R11, are the address signals
applied to the memory chips. The blocks of memory are chosen using
A12-A15 as described under "decoding."

During half of each refresh address count time, a chip-enable
(REFCE) is generated by NAND gate U25 pins 9, 10, 8 and passed to the
chips via the CE circuitry by U25 pins 1, 2, 3. This extra chip en-
able is generated only during refresh periods.

79

The U24 NAND gates in the upper left hand corner of the diagram
inhibit the write-enable signal during the refresh period. This inhi-
biting occurs if the processor attempts a write to memory after a
refresh cycle has started and results in the halting of the processor
until the refresh cycle is concluded.

<k>TTL 76-5

U24

, U24

_J3 ^_

I" — I.9MS — J
k

150 3

U5I

REFRESH

Ul
555

J 01

U43

REFRESH

7410

U43

ry

J Q
U26
7473

K Q
CLR

CD"

U25 ,

43-9 REF CYCLE |

J Q

U45
7473

U82
7404

i

J Q
U26
7473

K Q

CLR

U24

71-24 MEMR

71-26 MEMW

55-3 STSTB f

69-12 MEM CYCLE f-

U45

7473

K 15
CLR

51-4 ROM(-

U44

ry

U46

7493A

3

0

A2

U47
7493A

U27

74157

j~Ro Ri

A5

3 5

A6 A7

AS A9 AlO All

14 G

U28
74157

~1
15^15

14 12

U29
74157

R2 R3

R4 Rs R6 R7

R8 R9 RlO

U25

7400

j- REF CE
o U25

1

7400

L^< 3 4 U25

1 7inn ' „ ' '

TO ALL 2I07B-4, U3-UI8

U2
MH0026CN

iioopf r ~1

IK

I

| 22

I

I I

L _1 +l ? v

-VW 1 CE

DATE

H-2I-T7

PLATO V TERMINAL

REFRESH CONTROL

DWG NO

119 E 010

SERIAL .INTERFACE

The serial interface provides a serial communications link to a
host processor. Provisions are included for the conditioning of both
the received and transmitted signals and for the generation of appropriate
synchronized clocks. Two sets of miniature toggle switches specify the
mode of operation of the serial interface.

The heart of the interface is an 8251 US/ART (Universal Synchronous/
Asynchronous Receiver-Transmitter) . This device is connected directly
to the data bus. It has loadable command words which configure it for
the reception and transmission of serial data under direct control of
the microprocessor. Command words which specify the operating mode of
the US /ART are loaded via the data bus and the four control signals AO,
IOW, SIO, and COMSTAT. For Plato® operation the device is configured
as a synchronous transmitter and receiver, and for ASCII operation it
is configured as an asynchronous transmitter and receiver.

The US/ART has the capability of interrupting the processor to re-
quest service by issuing either the RxRDY (receiver ready) or TxRDY
(transmitter ready) signal. These signals are supplied to the interrupt
control unit where they are processed according to the priority estab-
lished by that circuit. The status of the US/ART can also be read
directly as a data word from the data bus under the control of AO and
IOR.

The two signals SIO and COMSTAT are active when the ports 1 and 0
respectively are addressed by the microprocessor. AO is used by the
US /ART to distinguish between control and data words.

When AO is low (port 0 is being addressed) the SIO port is speci-
fied causing the US/ART to interpret the word on the bus as data.

If AO is high (port 1 is being addressed) the COMSTAT port is
specified causing the US/ART to interpret the word on the bus as control
of status information.

The 4.9152 MHz oscillator in the upper right corner of the diagram
is the master clock used to generate the baud rate signals. The output
from this oscillator is divided by U94, U95, and U96 to the various
required baud rate frequencies. The 19.2 KHz signal is taken from the
output of U74 and applied to the logic consisting of counter U59 and
NAND gate U60. Another input to this logic is a one-shot made of U91

81

required baud rate frequencies. The 19.2 KHz signal is taken from the
output of U74 and" applied to the logic consisting of counter U59 and
NAND gate U60. Another input to this logic is a one-shot made of U91
and inverter U58 together with the 8.2k resistor, .001 mfd capacitor,
and IN3064. This one-shot delivers a reset pulse at every positive-
going transition in the data stream. With this data-generated synchro-
nizing pulse, the counter/NAND structure will generate a clock pulse at
the output of U60 which will occur near the center of every received
data bit. This is a self- synchronizing clock used for the reception
of synchronous data, typically from a Plato® host. External receive
and transmit clocks may be provided at RS232 signal levels on the inputs
to U75 and routed through the switches to the US/ART.

The received data arrives either as an RS232 signal at the input
of U75 or as a current loop through optical isolator U114. The received
serial data is inverted by U77 and applied to the receive-data input,
pin 3, of the US/ART and to the synchronizing one-shot at U91. Trans-
mitted data leaves the US/ART at the transmit-data output, pin 19, is
inverted by U558, and applied to line driver chip U93. Several of the
drivers in this chip are tied together to provide a limited 30 ma current
loop output. In the RS232 mode, this chip will drive the load to the
required limits of ± 12 volts.

Additional signals which are provided which are typically used in
interfacing to dial-up modems of various types. There are two outputs,
request-to-send and sync, and two inputs, clear-to-send and carrier-
detect. The carrier detect signal is unique among these in that it
generates an interrupt which halts the normal processing of the terminal
when no carrier is detected, if that signal is made available from the
modem.

PLASMA PANEL CONTROL

This drawing shows most of the panel control circuitry, including
decoding of principal control signals. The exceptions are the x and y
direction control flip-flops, which are shown on the respective xadr
and yadr drawings, and several control signals which are generated on
the subsequent three drawings.

All the remaining decoding of the panel control signals is done
by U62 and U63 in the upper left corner of the diagram. The enables
for these are gated through D81 (with INTERFACE READY, to prevent a
change in control status while a job is pending) . The enables are 02x
and 03x, the decoded enable signals from the decoding circuitry. Re-
call that these have been formed by gating with WR, so that the outputs
from 062 and U63 can be active only during an IOW operation. Once one
of the panel control decoders is enabled, which of its outputs is active
(low) is determined by the low order address bits AO, Al, and A2.

Each of the signals from these two decoders has a load or count
function. The x and y direction, and the long vector, are set with
control signals from U65. SCREEN is an easy one of these to describe
first, and will serve as an introduction to the panel command register,
shown below the decoding. The LDPDM, or load panel data mode, is also
easy to describe, and will be subsequently presented before descriptions
of the remaining signals and circuitry.

The SCREEN signal from pin 9 of D63 is supplied to the screen
flip-flop U117 at pin 3, setting pin 5 high when a bulk erase has been
requested by the program. The output of this flip-flop is applied to
the J input of the bulk flip-flop, and the inverted output is applied
to NAND gate H102 at pin 13, causing a high signal to be applied to
the erase flip-flop at its J input, U120 pin 14. When the panel is
ready, U118 pin 9 will go high, allowing 02TTL to pass NAND gate 0102
pin 6, clocking the other three panel control flip-flops. The erase
and bulk flip-flops will be set, since their J inputs are held high by
the screen flip-flop. As soon as they are set, their Q outputs will go
low, feeding back to clear the screen flip-flop (and also the erase flip-
flop, if it was set) . The output from the erase and bulk flip-flops

83

is presented via J4 to the plasma panel, which will presently acknow-
ledge the request and set PANEL READY low, internally latching the
request. This will cause the ready flip-flop to change state (syn-
chronously with #2TTL) inhibiting further clocking outputs from NAND
gate U102 pin 6, and also clearing the request flip-flops.

At this moment the panel interface is empty, and a new request can
be written into the command input registers (erasei, writei, and screen)
even tough the panel is currently busy with the just-accepted task.
If a new request is output, the input flip-flops will be set waiting
the panel ready condition, at which time the request will be, as des-
cribed above, transferred to the request flip-flops until the panel
accepts the request and clears them. During any time that a panel
request is pending, some Q output will be low at an input to the
multiple- input NAND gate U103, thereby making the INTERFACE READY sig-
nal go false. If during this time, the processor attempts another write
to the panel interface, the processor will be halted by the ready cir-
cuitry previously described in the CPU section.

The LDPDM (Load Panel Data Mode) signal causes the loading of the
panel mode register shown in the upper right hand corner of the drawing.
The inputs ODO, 0D1, and 0D2, are buffered directly from the data bus.
The outputs establish the mode of operation of the panel interface, and
their action on other control signals will be described below. WE^ and
WE^ specify panel write or erase operation, and SERIAL and PARALLEL
(inverses) specify serial or parallel operation. In the case of para-
llel operation the parallel data register contains the data to be
written (or erased) on the panel.

Circuits 080, 081, and U82, are used principally while drawing or
erasing lines on the panel. The software calculates and sets x or y
as the long vector. Then, to draw the line, it merely issues outputs
on CLOCKLINE. This causes whichever counter is chosen as the long vec-
tor to be incremented (or decremented, depending on the setting of the
direction flip-flops) , and simultaneously requests panel operation for
a write or an erase as appropriate. Whenever it is time to step the
short vector as well, the least significant data bit, ODO at pin 12 of
081, is set high during the IOW, thereby generating a CLOCKBOTH pulse.

which clocks both the short and long vectors simultaneously. Most of
the time, the long vector is the only one being clocked, and ODO is
low during the output time. When a request is made to clock both, namely
the signal CLOCKXY, then this passes through NAND gate U81 and generates
a CLOCKBOTH signal just as did CLOCKLINE with ODO set.

The remainder of the control circuitry, on the right, routes the
control signals to cause either a write or an erase depending on the
settings of" WE and WE^ To get started, consider the four-input NAND
gate U79 at the lower left of the drawing. Its output is active (high)
during an IOW to any of its four inputs. This output is then routed
to one of the two four-input NAND gates depending on whether WE Q is set
or clear. If WE Q is set, then the IOW pulse is routed to set the write
flip-flop, and if WE 1 is clear, then it is routed to the erase flip-flop.
In this way, outputs to CLOCKXY, WE, LOADPDU, and CLOCKLINE can auto-
matically and simultaneously cause a write or erase depending on the
setting of WE Q .

Inputs to U99 are similarly routed by both WE Q and WE^ to auto-
matically cause a write or erase as required. This is the structure
used when the resident is plotting characters on the plasma panel. The
activating input to U99 is at its D input, pin 12. This is provided by
any of the three inputs to U98 at pins 1, 2, or 13. The other three
inputs to D99 serve to route the input to the appropriate output depend-
ing on DO, WEq and WE^ DO is provided from the character information
in memory, and WE Q and WE 1 define the mode, or, how the character is to
be plotted.

When WE Q and WE 1 are both low, output 0 (pin 1) will be active if
DO is low, causing a write; output 4 (pin 5) will be low if DO is high,
causing an erase. In this way, an image will be formed with dots on
where the character is off, and vice versa, in other words the terminal
is in mode reverse. With WE still off, but WE Q high, the two active
outputs are 1 (pin 2) and 5 (pin 6) , which are wired opposite of the two
just discussed, thereby causing an image corresponding to the stored
character pattern, and the terminal is in the normal rewrite mode (the
background is erased) . With WE Q clear but WE 1 set, the active outputs
are 2 (pin 3) and 6 (pin 7) . Note that pin 3 is not connected anywhere

34

and pin 7 is connected to coupled to the erase flip-flop. Hence, the
terminal is in the over strike erase mode, where dots corresponding to
the character pattern are erased, but the background is untouched. With
both WE Q and WE^ high, the active outputs are 3 (pin 4) and 7 (pin 9) .
Note that pin 4 is not connected anywhere, and pin 9 is connected to
the write flip-flop. Hence the overstrike write mode, where dots corres-
ponding to the character pattern are written, but the background is
untouched .

The LOADPDLU input to U98 is normally inactive except when SERIAL
is low, and WE^ has been set low. Then the loading of data to both
halves of the parallel data register at once will cause a write or erase
depending on the setting of WE Q . The sense of control here for WE^ is
reversed from its use as control for the writing of parallel characters,
which use the LOADPDU signal at 079 pin 5., This is so block erases
followed by parallel writes can take place without having to change
the panel mode.

PANEL INTERFACE (X ADR)

This drawing shows the buffers, counters, and
latches that provide the x panel address. The data
bus interface is made up of U106 and U123, which route
the data bus to the inputs of the counters U105 and
U122. These two counters contain the lower 8 bits of
the 9 bit panel address, and are loaded from the data
bus by LOADXL. Once loaded, the counters may be
incremented or decremented by the clocking pulses
provided from NAND gate U78, from any of CLOCKX,
CLOCKBOTH, or VCHAR. The direction of the count is
determined from the setting of the XREV flip-flop
at the right of the page. The outputs of the counters
(the present panel address) are latched for applica-
tion to the panel by U104 and U126. These same out-
puts are fed back as IXn to the data bus buffers
U106 and U102. When reading this port, XL provides
a low signal to pin 15 of the two buffers, driving
the data bus with the output of the counters.

The loading of the most significant bit of the
x address is done with the logic aroudn U127, the
flip-flop that serves as the most significant bit of

86

the counter. It is configured as a toggling flip-
flop, with a clock provided by the borrow-carry
output from the counter U122. It is ready by the
microprocessor by its connection to U121, which
also serves as the input port for a number of other
data as well. On U121, if XU is active, then 1X8
is read on DO, and XREV is read on Dl. If YU is
active, then IYB (the most significant bit of the
y address) is read on DO, YREV is read on Dl,
XLONG is read on D4, and ABORT is read on D5.

ABORT,
48-5 r

66-4 YU(-

SETY LONGl-

65-2

IY8, 2

127-9 ' '

XREV, 12

Y REVj |0

83-1 1 '

UI2I
8T97

LONG

VECTOR UM5
L 7400

D7 D6 05 D4 XL 66-1 D3 02 Dl Do

82-2
CLOCK LINE

UIIO
7400

2 I

g

U82
7404

Y

PR
Q D
UI27
7474

CLR

III

unorS

7400 1 I

I3| |I2
II I II

U80

7404

A

Y LONG X LONG LOADXU ODO

98-9 98-3 62-2 106-2

UI23
8216

1X7

1X6

IX S

1X4

UI06
8216

UI22
74191

14 13

Hi

P

U78

IX i

1X2

UI05

74191

* 5

1X8

1X7

1X6

®lll-

UI26
74174

X8

2

5

X7

X6

9 ?

1X5

7420

U98

7410

U80
7404

U83 DIRECTION

7400 |

XREV - 3,

IXC

©120-7

UI04

74174

2 15 7 10 5 12

X4 X3

22

20

J4

i CLOCK X
63-1

■I CLOCK BOTH
80-4

j V CHAR
^63-6

4 LOAD XL
62-1

■ISETXF
65-4

_j LOAD DATA
MI2-9

"CARROLL^-Mfg Co. Champaign, IL

DATE

PLATO V TERMINAL

DESCRIPTION

PANEL INTERFACE (X ADR)

DWG NO

119 E 013

PANEL INTERFACE (Y ADR)

The operation of the y address circuitry is es-
sentially identical to that of the x address circuitry.
Signals named similarly have similar functions on this
drawing. The x address drawing contained the bus
driver used for reading the YU information, so that
is not shown here. Also, the long vector flip-flop
was shown on that diagram, and only its output, YLONG,
is shown here as the input to pin 9 of U98.

The circuitry at the lower left generates a 1.6
MHz clock for use by a non-standard plasma panel, but
is not used in the present terminal.

LOAD YU i
62-4

J4-32
CLOCK !
1.636 MHZ

U80

7404

U87

NOT USED

UNO

IJ7400

0 PR D

UI27 CLK
7474

fSuno

1 7400

3t_

U86

7410

OSC
89-12

62-3

LOADYL Dt' D6 D5 D4 YL D3 D2 D| Do

10 6 13 3

UI24
8216

IY7

IY 6

IY 5

10 6 13 . 3

UI07
8216

IY 4

UI25

74191

IY 8

IY7

5 7

IY3

IY 2

IYi

IYo

UI08
74191

IY 6

UI26
74174

29

28

IY 5

IY4

IY 3

IY 2

U80 U78
§o<MC

U98

7410

U83

IY 0 CA)III-I 7400

J"

UI09

74174

27

Y 6

21

23

26

2?

30

24

LOAD DATA
112-9

1 YLONG 115-6

-i CLOCK LINE 82-2

-(ODo 106-2

{ H CHAR 63-5

-f CLOCK Y 63-2

■JCLOCKBOTH 80-4

-fl SET YR 65-5

-( SET YF 65-4

J4

^^ARROLj^^Mfg Co. Champaign, IL

DES BY

DATE

TITLE

PLATO V TERMINAL

D " ,l RTL

DATE

II-2S-77

DESCRIPTION

PANEL INTERFACE (Y ADR)

DWG NO

119 E 014

REV

DATE

PANEL INTERFACE (DATA)

When in parallel mode, the panel will perform
simultaneous write or erase to all the bit positions
specified in a vertical column of 16 dots. The regis-
ter shown on this page holds this data when output
from the microprocessor and provides it to the parallel
data inputs of the plasma panel.

The microprocessor can only output an eight bit
piece of data at a time, so this register must
generally be loaded in two parts, PDL (parallel data
lower) and PDU (parallel data upper) . The load sig-
nals for these portions are called LOADPDL and LOADPDU,
and are provided by the decoding that was shown on
the plasma panel control drawing. With these two
load signals, generated by -out- instructions in
the microprocessor, any sixteen bit data word can be
written in the register.

There are two registers, cascaded so that one oper
at ion for the panel can be pending while a previously
loaded one is actually being processed. The buffered
data bus, ODO through 0D7, is brought from buffers
U107 and U124 to the inputs of registers Ulll, U130,
and U128. It is loaded into these registers under

90

control of the latching signals as described above.
The data resides in these registers until such
time as a panel operation is initiated, at which
time the load data pulse from UlOl transfers the
data into the output registers U112, U113, and U129.
The parallel data are delivered to the plasma panel
through a portion of J4.

For block write/erase, the LOADPDLU signal is
provided. With a single -out-, the microprocessor
can load both halves of the parallel data register
at the same time. This is used by the resident to
speed up the operation of r. block, which will fill
or erase the screen at about a 6000 char/sec rate.

If the panel is operating in the serial mode,
the line labeled PARALLEL coming to pins 1 of U112,
U113, and U129 is low, thereby holding the parallel
data output at zero.

CM CM CM CM

i — i —
o o O

<0

a
o

Q
O

o
o
o

U64-6 LOADPDU

U64-9 LOADPDLU

II 14 6 13

74174

UII3

10

15

7

<o

Q

a

Q

0.

a.

0.

12

13

14

74174

UI28

10 12 IS 2 7 5

6 4 3 14 II 13

7475
UI30

16 15

13

14

13

74174

U 1 1 1

74174

UI29

7

5

2

15

10

CM

O

O)

CO

a

5

a

o

o

a.

a.

a.

a.

Q_

15 12 10 7 2 5

14

IK

IU9lf4

L0ADPDL U64-5

LOADPDLU U64-9

13

74174

UII2

12

2

5

7

10

15

to

CM

o

a

Q

a

a

o

a.

a.

a.

a.

a

PARALLEL UI00-9

L0ADDATA UI0I-I2

12

47 45 43 46 50 48

PARALLEL DATA TO PLASMA PANEL
(PART OF J4)

"CARROLL^— Mfg Co. Champaign, IL

PLATO V TERMINAL

DESCRIPTION

PANEL INTERFACE (DATA)

DWG NO

119 E 015

MODEM CARD

The modem shown is called a "local modem" and is the one normally-
supplied with the terminal. It is designed for operation on full duplex
(4 wire) telephone circuits of up to a few miles in length. Other modems
designed for operation in other conditions are available. If suitable
facilities for RS232 or current- loop data are available, the terminal will
operate without a modem.

The modulator section generates the transmit data . 09 - oscillates at
4800 Hz, which is divided by 010 to provide the 2400 Hz and 1200 Hz signals
used by the modulator logic . The 1200 Hz signal is provided as an output
to be used by the US/ART on the processor card as the transmit clock signal.

The NAND gates U6 with the inverter U3 form a multiplexer, selecting
one cycle of the 1200 Hz signal if the data is a one, or two cycles of
the 2400 Hz signal if the data is a zero. The composite signal is passed
through a low pass filter (R36, C8, LI, C9, R12, and C6) . This filter
removes the high frequency components and transforms the signal into an
approximation of a sine wave.

The signal is then amplified by Q5 and delivered to the telephone line.
The gain adjustment (R17) should be set to provide a 2.1 volt peak to peak
signal across the phone line.

The demodulator (receiver) circuitry is designed to recover signals
coded similarly to those just described. The incoming signal, from the phone
line is passed through a limiting amplifier U8 and comparator Ull (pins
12, 11, 9) which convert the sine wave back into a digital waveform. The
signal is then supplied simultaneously to a two-stage counter and to an
integrator and comparator (Q6 and Ull pins 1, 2, and 4). The recovered
data wave is coupled to the counter and integrator via the one-shots in
07, which provide clocking pulses on both the leading and trailing edges
of the signal. The pulses clock the counter and reset the integrator.

The counter will provide an output after two short half-cycles, but
only if the integrator /comparator has not detected a long half -cycle , since
the comparator latch (04 pins 3, 2, 6) holds the counter at zero unless
set. As soon as the comparator detects a "one," the comparator latch is

92

clocked high, which then, via its Q output, sets the output data latch to a
one. It also then allows the counter to count, which increments until pin 6'
goes low, resetting the comparator latch and the data latch. In this way,
the comparator becomes a detector of "ones" and the counter a detector of
"zeros."

There are three things that have to be adjusted on the modem — frequency,
transmit amplitude, and receive threshold.
Frequency

The frequency at test point 2 should be set to 1200 Hz. The most accu-
rate reference for this is the crystal controlled 1200 Hz signal at pin 14
of 096 on the processor card.
Amplitude

The setting of the amplitude has already been discussed.
Threshold

The threshold adjustment can be done with various techniques, one of
them being to watch the output data on test point 6 while the terminal is
connected to a Datacom line. Adjusting R32 to the upper third of the range
in which the start bit is plain and stable is reasonable. If a more
scientific approach is desired, simultaneously monitor test point twelve
and pin 1 of 03. In this way an exact knowledge of where the integrated
signal crosses the threshold will be obtained. It should be set so that
ones are comfortably detected, but zeros have little chance of being mistaken
for ones. Any single crossing of the threshold will generate a one, so do
not set the threshold too close to the maximum excursion of the integrated
short cycles. A half-turn past the point where the signal is wide and
stable is generally found to be a satisfactory operating point.

-5V

B5

6N0

+ I2V

Al

A3I

B9

B7

A3

A22

C4_

C31

5.6^7T

C2
5.6^7!"

Cl_[

5.6/ifT

■ AI9

A20-

U10
7473

TP2
O

J
K
R

CLK 0

RS232
SERIAL
DATA
OUTPUT

B6

A 30

Ul

13^
MCI489

. 7401

Rll

IK

TP3
O

U5
MCI488

RIO
I0K

47K

CR5 CR6 CR7
t l < 1 4 H 4

CI3
!0047

<RI8
?620

R20

— vw—

CR8 CR9 CRIO

t W M N

620

„ 7401
-§J vio R36

6 7401 ,(_2j <io R36

LI

BI5

DATA OUTPUT
3'C PHONE LINE

— 1

33MH

C8

MCI458

TP8

R23 CRM
I8K "
CRI4

CRI2

1

R24

I — wv-

47K

R2I
IK

H2V

7505

R28

27K

CRI3

— N-

CRI4

?

* CRI M R30

tR3l
>8.2K

CI8
A7fif

Ull

75107

I' 3
-5V

RECEIVER
THRESHOLD

"R" 1 4

R32
I0K

R33
-vst—m- 1

iok

HI— 1
ci9"iocy,f

A29

A28

A27

A26

A25

A24

A23

B27

B26

B25

B24

AI8

CARRIER
DETECT

AI7

RS232
SERIAL
DATA IN

13 7472

T=r-TL-

DESCRIPTION

DATE

n-n-77

PLATO V TERMINAL

MODEM CARD

DWG NO

119 E 016

KEYSET

The keyset is a simple crosspoint structure
using a General Instrument lookup ROM. The keyset is
scanned and provides one- key rollover. The codes
that are generated are given in the X-50 report.
The line drivers U2 and U3 buffer the data to the
cable. The DATAREADY signal is a short pulse that
sets the interrupt flag in the 8255 parallel inter-
face chip in the CPU section.

94

6000

Rl i
lOOKi

Q O O C) C) C) O O O O

FONT
MICRO

o o o o o o o o o o

hi j k I mnopq

o o 0 o o o o o o o

HELP

TAB

NEXT

S.B.

€3— €3--€3— O

EDIT

*+ O O / 00

o o o o o o

BACK

o 0 0 0 0 o

DATA

o o o o o o 0 o o 6

SUPER

STOP

SUB

COPY

TERM
ANS

□

ERASE

LAB

40

XI

38

36

34

33

32

23

20

SHIFT

29

CI
47pf

-i

- 20/i SEC.

+5V
5V

OSC

1^,
I

STB

X2 Ul

AY-5-3600-PR0
B3

X3

B5

X4

X6

BT

B8

B9

XS
Y9
Y8
Y7
Y6
Y5
Y4
Y3
Y2
Yl
YO

VOO

Vll

tR2

>6.8K

30

27

~^C2

~Jx)2

SHIFT

GI -SPECIAL
ROM

7437

U2.U3

14

7

AY-5-3600-PR0

Ul

30

IS

27

PART

REF

+ 5V

GND

-I2V

U3
R3
Jl

R3

6.8K

l" 7437

9_

10 7437

4 7437

12-

IT 1 - 1 — ^

I? 7437
2_

T" 7437

-9 v8

11-1 1 "7/

10^"^ 7437

4 7437

12

-li) vll

U2JO-

— ^7437

C3

.02

C4

.02"

JUMPER

— o — o—

vll

DATA READY

-O 10

D26

07

D25

06

D2 4

05

D23

04

D22

03

-02

D2°

O I

^OI2, 24

»J_ C6J+

GND Q I3,IS, 16,
17,23

-I2VDC

OI4

COVER PLATE

-020

SCREW
HOLE NO.G

"q?-n_

DATE

PLATO V TERMINAL

DESCRIPTION

KEYSET

DWG NO

119 E 017

TOUCH PANEL OPERATION
General

The touch panel is a standard input device which allows the operator to
touch the display panel and input X-Y coordinate pairs directly to the com-
puter. The touch panel consists primarily of a 16 x 16 array of light beams
projected slightly above the display surface. Whenever both an X and Y light
beam have been interrupted by a finger or other opaque pointer, the X/Y
coordinates are transmitted to the computer.

The electronics consists of the scanning system, light sources and
detectors, and control logic. Sequential scanning of the panel eliminates
optical collimation problems. Scanning is controlled by an Oscillator, U27;
a divide-by- four counter, H28; a strobe pulse circuit, D39; and a decoder, D30.
These circuits, in conjunction with a four-bit counter, U9, and drivers U14
and U15 ensure that only one pair of X-Y light emitting diodes is pulsed at
any time. The LED's utilized are TIL-31, narrow beam, infrared devices.

The phototransistors utilized are TIL-81's. These devices are located
directly opposite the LED's. Every fourth phototransistor shares a common
amplifier, D17 s U25 (with a gain of 8) and a common voltage comparator, U22
and D20. Due to the narrow beam-width of the LED's and the natural collima-
tion of the light beams, only four amplifiers per axis are required. U21 is
used to select one X and one Y comparator's output. This can be done, since
the light beams from activated LED's do not spread to the other photo-
transistors connected to that comparator.

The voltage comparator is provided with a dynamically changing refer-
ence voltage, produced by U35-4, diodes Dl and D2, and resistors R24 and
R25. The lower voltage threshold is used to detect a broken beam, while
the higher voltage is used to detect unbroken beams while the panel is being
pointed at by some type of pointer. The outputs of U21 (X-Signal, Y-Signal)
are sensed by the control logic. When an X beam is broken, its address is
stored in U7, while Y addresses are stored in U8. When both an X and Y
beam are broken, these addresses are sent to the Plato® terminal, along
with a Data Ready strobe signal. Scanning continues, and with each scan
any new detected positions are compared by circuits U4, U5, and U6 against
the addressed held in U7 and U8. Scanning continues until these addresses
disagree, whereupon the control logic resets. Touch inputs for the Plato®
terminal are limited to approximately 10/second by the control logic.

96

Circuit Operation

Oscillator U27 and circuits U28, U29, U30, and U31 generate the timing
signals required to operate the touch panel. These signals include LED GATE,
RESET GATE, LATCH RESET, <j>3, $1 and the clock for counter U9.

The outputs of counter U9 are decoded by Ull, 014, and U15 and strobed by
LED GATE. These drivers provide a current sink of -lOQma for -50usec for the
respective LED's. This produces a burst of light detectable by the photo-
transistors.

The signal from the phototransistors is coupled through a O.lufd capa-
citor to an amplifier (U17 or D25) " where it is amplified 8 times and applied
to the voltage comparator (U22 or U20) .

The comparator outputs are applied to multiplexor (U21) which uses the
two low order bits of counter (D9) to select the appropriate input line.
The multiplexor outputs (X-Signal, Y-Signal) are pulse trains representing
light pulses seen by the phototransistors. If pulses are detected, they are
stored in the X and Y DETECT flip-flops, U31. These flip-flops are sampled
by 1 and reset by 3. If a flip-flop is "0" when sampled by 1 (no light
pulse detected), the corresponding LATCH flip-flop (U33) is set. This causes
the contents of counter U9 to be stored in the appropriate register (U7 or
U8) . If only one broken beam is detected during a scan, both X and Y LATCH
flip-flops are reset by U35.

When both X and Y LATCH have been set, the GO signal is generated which
produces the DATA READY signal (D37) to the terminal. Upon receipt of the
DATA RESUME signal from the terminal, the DATA READY flip-flops reset and
timing circuits U12 and U13 are activated. This timing circuit produces a
50ms tone at -500Hz indicating to the user that the X-Y coordinates have
been accepted by the terminal. Additional control logic prevents multiple
input of the same coordinate pairs by comparing the new detected position
with the previous one.
Maintenance

Numerous test points are provided to aid in the checkout of the panel.
Additionally, an oscilloscope SYNC point is provided which is asserted at the
end of each complete panel scan. The presence of this pulse also indicates
that power is present, the oscillator is running and the clock is func-
tioning.

X and Y SIGNAL test points are most useful in troubleshooting. Each of
these should appear as a continuous train of pulses (16 between SYNC pulses).

No maintenance is required except to keep the LED and Phototransistor
appertures free from dirt and debris.

Y

COMPARE
U4-8

X

COMPARE
U4-6

+ 5V +5V

R27.J
1K<

U27
NE555

CI6j_ 2 rp

O.l^fT 4r

U28

7473

U28
7473

X SIGNAL,
U2I-7

.COUNTER CLOCK
U9-I4

Y SIGNAL,
U2I-9

+5V B29

r T]?l7 *^2K T Jcia

U30

74155

61 ^OI29

7404

RESET 7404
1 GATE

KJ29

j LED GATE
UN — 12

12 LATCH RESET

TP
SYNC

X-LATCH

JSi — iU33

I

11JLJ7473

OPTION
RESISTOR

R2I +5V

PART NO.

QTY

DES1G

Vcc

GND

RES. PACK ,47£1

1

U4I

RES.PACK, IOK

4

1116,19,23,26

LM3900

4

□17,20,22,25

14

7

NE555

4

U12, 13, 27,38

8

1

74155

1

U30

16

8

74153

1

U2I

16

8

74123

1

U39

16

8

7493

t

U9

5

10

7486

5

111,2,3,5,6

14

7

7475

2

U7,8

5

12

7474

3

1131,32,37

14

7

7473

3

U28,33,40

4

1 1

7445

2

UI4, 15

16

8

7420

2

U4, 10

14

7

7404

1

U29

14

7

7402

2

U34.35

14

7

7400

2

Ull ,36

14

7

fsvfil o o-

Vcc

1

+ CI4
-10/if

I — 1 1

@ —

: — t — '

ID +1=12 +_

1

4.7/i.f

CI3
4.7/if

„ 7400 ,
3* \. „ 7400 , 7400 I i

7402

DATA
READY

rioiji

R20.
47'

i+5V

X-LATCH " DATA

I <U7-4 ,, READY 7486

I M \, I 5 P L

ZJV*P> TT7U37

^ L2J7474

74Q2

,Y- LATCH
"""U8-4

7402

7402 s

!2 (U35£

+ 5V
i

+ 5V

RI3 ,

+ 5V" 1-*"

470K J_CII
Tn 1 1

1.R10
JIOK

UI2
NE555

3

UI3
NE555

-Lei I J_
JO.I/if =

r

C9

; R ,2

Jl

data rrn

RESUME L-ir

-Mfg Co. Champaign, IL

TOUCH PANEL DETECTOR

DESCRIPTION

PANEL REMOVAL

To remove the plasma panel from the terminal:

1. remove the front cover by loosening the four flat-
head alien screws near the four corners of the
screen. They are captive to the cover, and so turn
CCW until you can hear or feel the last thread
"skip."

2. remove the top cover plate by loosening the four
button head cap screws that are at the four top
corners of the terminal.

3 . remove the touch panel

4. remove the lower front cover plate by removing
the two button head cap screws that fasten it to
the frame. These are located under and at each
end of the plate, and are most easily loosened
by sliding the terminal so that the front of it
hangs over the edge of a table. There are only
two other screws just behind these, be careful to
loosen only the two forward screws.

5. remove the rear cover of the terminal by loosening
four button head cap screws, two on top of the
terminal and two at the rear bottom. Slide out
gently so as to avoid any scratching of the wood
slides, remove the power plug at the fan, and lay
the panel aside.

100

6. remove the connectors from the rear of the plasma
panel, by loosening the six button head cap screws,
one at each end of each of the three connectors.

Be careful to avoid dropping any, since they are
directly above the plasma power supply and dif-
ficult to find if dropped. It is recommended that
the power supply be covered with paper or card-
board to prevent this.

7 . remove the panel by loosening four button head cap
screws, two on each side of the plasma panel. Then
slide the panel forward , being careful to keep it
square with the sides of the terminal, to prevent
binding and scratches. It slides easily, since

t it is set on plastic "runners" for the purpose.
After it is about three inches forward, it can be
gripped firmly by its edges, or by the rear cutout
and top. A firm grip is strongly recommended since
the panel value represents about half the cost of
the terminal itself.

8. If a new panel is to be installed that does not have
the shield board and backets mo.unted, these can be
removed from the old panel and installed on the new
one. The procedure is nearly self-evident, the
only exception being to note that the two side rails
are NOT interchangeable.

## Notes

- 自動収集された未処理ノート。notes/ フォルダへの統合前に内容と出典を確認する。
