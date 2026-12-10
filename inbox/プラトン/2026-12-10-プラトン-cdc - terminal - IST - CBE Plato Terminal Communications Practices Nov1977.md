---
source: "https://archive.org/details/bitsavers_cdcterminalCommunicationsPracticesNov1977_598291"
title: "cdc :: terminal :: IST :: CBE Plato Terminal Communications Practices Nov1977"
author: ""
year: "1919"
captured_at: "2026-12-10T14:03:13Z"
updated_at: "2026-12-10T14:03:13Z"
capture_tool: "scrapem-book"
source_name: "archive"
keyword: "プラトン"
query: "Plato"
plain_text_url: "https://archive.org/download/bitsavers_cdcterminalCommunicationsPracticesNov1977_598291/CBE_Plato_Terminal_Communications_Practices_Nov1977_djvu.txt"
public_domain: true
subjects:
tags:
  - "古代哲学"
  - "イデア論"
  - "倫理学"
status: raw
---

# cdc :: terminal :: IST :: CBE Plato Terminal Communications Practices Nov1977

- 著者: -
- 初版: 1919
- 情報源: [archive](https://archive.org/details/bitsavers_cdcterminalCommunicationsPracticesNov1977_598291)
- パブリックドメイン: ✓

## Obsidian Links

- キーワード: [[プラトン]]
- 研究動向: [[プラトン-現代研究動向]]

## Full Text

CONTROL DATA CORPORATION

CBE PLATO TERMINAL

COMMUNICATIONS FRACTICES

NOVEMBER 19°77

BRUCE L. MEYER

DATA COMMUNICATIONS FIRM

PROFESSIONAL SERVICES DIVISION
CONTROL DATA CORPCRATION

See ce eT ee oe ee
De

ORF ODOONNNKFPOFWNHKRFPOAWMPEPWNrFOO]O

 DWWAKMIMNNNN

page i
TABLE OF CONTENTS

ENTRODUCTION 6:6 o'v:0-0 6:0: 6:0:0:6 66:0 0.00 6 601006005 0.04.0. 080 ¥ 004.066 005.00 66 60s odes eews 1
COMMUNICATION ARCHITECTURE EVOLUTION. eccccccccccccccccccccccccscccccccce &
THEORY OP “OPERA TILONs:s:s:0.6\o:6'.o' so wie: a:e:nie oiw. 6 Sie 0 /sve 0:55 4.6 ow 0 Wie 6 96 Wa wSle'e's weenie oe 5
COMPUTER INTERFACE UNIT (OUTPUT MODE) .ccccccccccccccsccccccccccessescces 5
SITE. CONTROLLER: UNIT: (QUTPUT MODE) o2s.casess 00000006 caswwaweeeebiocsewen 7
PLATO TERMINAL (OUTPUT MODE, ) o'sis:deiais 3:6.9iwes eeu sab eeewe ses eeeceseseeseeses 10
PLATO TERMINAL (INPUT MODE) s:G4-se ee ewes SON CeseciueCewccbseees SeuRceseuewoll
SITE CONTROLLER UNIT (INPUT MODE )sssndeesevetes Coe oesiesweestaseseceuwnde
COMPUTER INTERFACE UNIT (INPUT MODE) cccccccccccccccccccsccsccccccccccccolh
TIME DIVISION MULTI PLEXER Os e's-0-6 6 06:0. 06 66.0.066-00 6.0 00006660 60s 6404 be eeee eee
PENRIL DTD Mise oo ecw so ee 0 G0 woe blo WS e O1b WSO CEG WWE C0 Wb 66 6 8G oealeSa ee ewae dD
CONTROL DATA Pa Glad lB) rere eee ene rar ee eS PT PN SAC ea eae Es
CONTROL DATA L6X TDM is 6:6:0'S: 6's: 6 6.0.69 0 ws 610-6 6ele 6 046 64106.5:546 445 606 04s 660s eee eed
TIMEPLEX 2x, LX, 8X TDM i e:s-6eis:. bei b bo SOO 66.000 0eobis's 64 6 c.0n Meee e eee ees seed,
MODEMS isie:e- 000.60 0:0 00 6 0'S.0.0'6:0'0b- 60 86-008 6610'S HSS 800 505 66300 o6 6 ee eeae eee Sawee Lo
SYNCHRONOUS MODEMS v'01606'0:6.6:6 060 -0:0 CSS O RES e ee bese SASw Eb Oe6s 6S 6 She eSS eNOS
ASYNCHRONOUS MODEMS «sc 60's 10:06 0 oe Woe be 56 Ws 606 0 6008 0S 64 00 6 ws OSC oO wewEe SLO
PRIVATE LINE MODEMS o.e:'-s's:.6ipe 4.4.0 6.0. 60 6 00.68.08 £0-60-06.6 0N'5.0'5.6.60 66 06s dese eeeeel
SWITCHED NETWORK MODEMS é «6 0'0:0'0 0e,0:6 6.6 000 666-06 0656.66.60 6.06604 6600: e eb ee eeeweL
DIGITAL DATA OLR LORS w\e:6 0:6 S.6:6:0-00'6 0:0:00o.0 010s 060.46 0on 6 eee ee eee eee ses aeee sence
ADAPTER Gi sia o:8 6-006, 600061666 6 Wee Wee 360 504 6.65.0 60 ONC NORE SO OR 669606 6KE es 5o RD
ACOUSTIC COUPLERS s oscccvcccesvecevescescsesececerecsscocseccceseecenesseas

OMNT TRG é.5ie 6 ave eeo.6: ts wS abo ww ties oe oie wie Oeieie se eibe os era's 60.5 SEs 066650 66S eS Ee SEL

CONTROL DATA. cocccescccccccscccccccevescccvescvevccsccccesccesvsceceses sil

1.0

2.0

page 1

INTRODUCTION

PLATO is different. Its telecommuinication signals have been optimized for
coding efficiency rather than code compatibility. The telecomminication
techniques originally developed by the University of Illinois were intended
to represent minimm cost in an environment of campus and urban signal dis-
tribution, where wideband CATV cables can provide very low cost commuinica-—
tions to classroom clusters of terminals through the medium of binary data

embedded in television video signals.

It became evident as PLATO networks expanded beyond campus and urban bound-
aries that the original ccnmniezeion system architecture was incompatible
with many industry standard data transmission techniques, character codes
and signalling rates. Steps were taken by Control Data in 1976 to minimize
these differences and to thereby reduce the costs of communication. Both

the original architecture and the revised architecture are described below.

In the systems descriptions that follow, the word "output" always refers to
data signals originating in the CYBER host processor. The word “input”

always refers to signals originating in a PLATO terminal unit.

COMMUNICATION ARCHITECTURE EVOLUTION

The early PLATO system data communication architecture developed by the
University of Dlinois was designed primarily for minimim cost and maximm
performance through the innovative selection of signalling rates, codes,
communication circuits, modems and interface circuits. Because the need to
utilize industry standards was secondary to cost and performance, the

following comminication features evolved: .

page 2

a<)/ 1260 band signalling ‘rate.

b. 21 bit data word output C('/-

c. 12 bit data word inpt —

d. inverted signal sense (negative start pulse) ¢/-
e€. marginal interface voltage (5.VDC) ©.

f. metallic circuit (local) modems

With the introduction of widely distributed terminals and clusters of ter—
minals that resulted from the establishment by Control Data of commercial
learning centers it became necessary to reduce the cost of data communication.
The system features that provided minim cost in an urban area did not
provide minimum cost for geographically dispersed terminals. It was quickly
determined that many terminals would have to share each telephone long line

if communication costs were to be held within acceptable limits.

The obvious technique for line sharing is mltiplexing; however, the 1260 3... °~

baud rate of the PLATO terminal did not fit into the industry standard which
includes integral miltiples of 1200 bauds. Some PENRIL Corporation and
General DataComm Indust. mltiplexers were procured which offered four ports
and or ports respectively for 1260 baud terminals. The PENRIL unit

included an internal modem operating at a non-standard bit rate.

The cost per port of 1260 baud terminal miltiplexing still appeared excessive.
A program was therefore initiated by Control Data to simultaneously reduce
m1tiplexer cost and to permit the use of separate modems having standard EIA

RS232C/CCITT V.24 interfaces.

ie,

page 3.

Specifications for low-cost time-division miltiplexers were delivered to

several mamfacturers, and the low bidder was issued a purchase order.

Interface adapters were constructed to invert the signal sense of the ter-

minals and site controllers to conform to the EIA/CCITT standards.

The TV system clock originating in the computer interface unit was adjusted
from 60 to 57.14 fields per second to move the data signalling rate from
1260 to 1200 bauds. It was required that all of the PLATO terminal clocks
and interfaces be made compatible at the same time. Accordingly, the
hardware conversion took place on a weekend in May, 1976. No software con—

version was required.

Finally, a family of modules was developed which allows interconnection of
all kinds of comminications networks except those exhibiting signal delaying
characteristics detrimental to PLATO operations. By these means, video
circuits, digital data circuits, and voicebamd telephone lines can all be
connected in tandem, using the appropriate classes of modems, data service
units and fine division mltiplexers to provide service to both isolated and
clustered PLATO terminals. Please refer to Figure 1, which illustrates

various signal distribution methods.

A more detailed description of the comminication equipment operation follows.

Vv | | page 4

1200 baud one-way intertacd Baseband Video Signal Output
1.5 MHz, O-dBm, 75 Ohms

RS-232C or LLD Interface

2-WIRE or 1200 baud RS 232C Interface,
L-WIRE Eight channels, ( Ports )
DATA LINK Full—duplex
1200/120
or .
1200/1200 9600 BPS,RS 232C Interface, Isochronous
Bauds One channel, Full-duplex

RS—232C
Interface

High-Speed Data Link, . <
Four-wire, Full—duplex

9600 BPS, RS 232C Interface, Isochronous
One channel, Full-—duplex

1200 baud RS 232C / LLD Interface,
Eight channels, ( Ports ), Full-duplex

LEGEND
RS 232C Interface

LLD Interface

1200 baud asynchronous data link, |
Two-wire or four—wire. .

SYSTEM CONFIGURATION

ra
H Cd

cRE systems | Figurel —
& SERVICES
DIV TO ON mcm: . _ |

3.0

page 5
THEORY OF OPERATION
In the descriptions that follow, the signal is traced, starting in the CYBER
host processor and working outward to the PLATO terminal. The signal is tnen
traced from the terminal keyboard, through the various interfaces, to the host
processor. The various transformations of the signal are described in suffi-

cient detail to permit system diagnostics or reconfiguration.

COMPUTER INTERFACE UNIT (OUTPUT MODE)

The CIU is a peripheral device connected to the I/O channel of a PPU ona
Control Data CYBER host processor. The CIU is a buffered time division mlti-
plexer whose internal clock rate is controlled by a quartz crystal. This
clock also regulates the flow of data on the processor I/O channel and estab-

dishes a timing reference for data commnications throughout the network.

The PPU delivers 12-bit bytes to the CIU in bit parallel format, across the

1/O interface, at a maximm rate of 1 x 10° bytes per second.

The CIU assembles three 12-bit bytes to form each 20-bit PLATO output word.
The words are placed in sequential locations in a buffer memory, to a limit
of 1008 word locations. Each location serves a different PLATO terminal in>
the system. If no data are available for a terminal that memory location is
bypassed. It then contains a "blank word" or NO-OP. The buffer memory
locations are to be read eesueniaeny by the hardware. All 1008 locations

will be scanned, regardless of their status of filled or empty.

When a CIU buffer memory has been filled with 1008 words it is disconnected
from the host processor output and made available to a bit serializer circuit

associated with the video output signal source. At the same time a second

page 6

buffer memory is connected to the processor output to receive data while the
first buffer is being emptied. The two CIU buffers automatically alternate
as they are filled and emptied.

An (almost) standard NTSC (television) monochrome video field is generated at
intervals of 17.5 mS, (57.14 Hz). It includes both horizontal and vertical
synchronizing pulses, used as timing references when emptying the CIU buffer
memory. Each tine of the TV field is divided into 100 time slots, 84 of

which are used to carry output data bits.

Bit mumber one of each data word for all of 1008 terminals is transmitted
before bit mumber two of any terminal. Twelve lines of the TV field are
required for all mumber one bits. The number two bits are carried by the next
twelve lines, and so on until bits mumbered 4, which occupy the last twelve
lines are transmitted, a total of 2140 lines. The remainder of the TV field

lines and retrace interval are not used for data.

The NTSC video field is transmitted serially at baseband into a 75 ohm coaxial
cable. There is no return channel into this coaxial cable, but 32 narrow

bandwidth input ports on the CIU are used for that purpose.

The nominal bandwidth required before output modulation is 1.5 MHz. The
maximum signalling rate is 1.21 MBPS, but extra bandwidth is required by the
synchronizing pulses in the NISC field.

Once a video field is placed on the coaxial cable by the CIU it mst be
delivered to demltiplexing devices for signal conversion to the form required

by a PLATO terminal. The demltiplexer is called a site controller unit, SCU.

3.2

page 7

Any mimber of SCU's, to the limit of 32 may be attached (bridged) to the
coaxial cable. The output signal may also be extended by means of CATV

cables or microwave channels to distant sites where SCU's are located.

y)
SITE CONTROLLER UNIT (OUTPUT MODE)

Each site controller is connected by means of a high impedance tap to the
output signal cable from the CIU. All site controllers receive every video
frame identically, but each SCU is programmed to recognize only the 32 (or
fewer) time slots associated with the PLATO terminals served by that SCU.
Whereas the data bits are embedded in horizontal lines in the TV fields, the
time slots for any specific word appear within vertical boundaries in the TV

field.

As data bits for a particular SCU are detected by the SCU, they are distrib-—
uted sequentially to 32 two-bit shift registers. Here the bits are re-timed
so that the serial bit data words for all 32 terminal ports exit simltane—

ously, (in phase).

The first bit of each PLATO output word at an SCU port is a start element of
logical ZERO polarity. (A spacing Signal.) The 20 bits that follow may be ONES
and ZEROES in any combination, except that the last bit represents even parity;
that is, the mmber of ONE bits, including the parity bit, must be even. See

Figure 2.

At the EIA interface a positive voltage represents a spacing ZERO state, and

a negative voltage represents a marking ONE state.

Each start element immediately follows the parity bit of the previous data
word. Stop elements are not required, although they are permitted if they are
of marking polarity. It is seen that transmission is isochronous, in spite of

the use of start elements.

POE Spey
CBE SYSTEMS
& SERVICES

oy ee Ee oy oP Ae ee

Vv page 8

en bits ~wugeeuanen

Parity Bit
| ( Even)...
Start Element (spacing) . .

LATO OUTPUT WORD STRUCTURE, ( To Terminal) —

12 bits J 7
. - (Idle) ©

Parity Bit .
SEVEN S27.
Start Element (spacing) 9” Sif A Bet oe

PLATO INPUT WORD STRUCTURE From Terminal

PLATO WORD STRUCTURE

CODE IDENT
Figure 2

_suser_Ro SF

page 9

When there is no output data word to be delivered to a PLATO terminal port
the SCU generates a blank word consisting of a start element followed by

20 elements of marking polarity. These words are called NO-OPS and are used
for time-fill.

Because the NISC TV field rate is 57.1h/sece, each of the 32 ports transmits
data at nominally 1200 BPS toward the PLATO terminal. This rate is carefully
controlled to remain just outside of, and below, the + 0.01 percent standard
clock rate tolerance of isochronous (synchronous) data links. The controlled
rate range is 1199.2 to 1199.88BPS. At these rates the data bit stream can

never exceed the capacity of a standard isochronous data link.

A directly-—connected PLATO terminal is tolerant of the reduced signalling

rate, as is any asynchronous data link. If, however, it becomes necessary

to employ an isochronous (synchronous) data link to convey output signals

from the SCU to PLATO terminals, means are required outside of the SCU to
periodically insert marking bits between PLATO words. This technique adjusts
the bit rate to the synchronous signalling rate standard, which includes integral
multiples of 1200 + 0.01% BPS. This is normally accomplished by an external

multiplexer that is an optional part of the communication system.

The time interval between inserted marking bits will depend on the rate dif-
ference between the CIU clock and the data link clock. The inserted marking

bits will be passed on to the PLATO terminal where they will be ignored.

Interconnection between the new SCU output ports and the PLATO terminals is

accomplished in four ways, as follows:

3-3

page 10

a. hard-wired de connection, RS~232C/CCITT V.24
be long-line driver (LLD) optical isolator
c. FSK long distance modems, RS-232C/CCITT V.2h

d. tdime-division mitiplexer, (TDM), RS-232C/CCITT V.2h

The LLD is an asynchronous device, used as an alternative to a hard-wired
RS~232C connection between the SCU and a PLATO terminal. It is less costly
than a local modem, and allows physical separation of the PLATO terminal from
the SCU of several thousand feet, without interference resulting from common
mode grounding system noise. The LLD interface employs optical isolators at
each receiving point,and a four-wire transmission system, two wires for each

direction.

The FSK long distance modems are described in Section 5.2, below. Time

division multiplexers are described in Section 4.0, below.

PLATO TERMINAL, (OUTPUT MODE)

The interface options of the SCU (Paragraph 3.2) are also the options of the
terminal. Serial-by—bit 21-bit words dreive at the terminal at the 1200 baud
rate established by the SCU. The terminal resynchronizes its crystal—con-
trolled receiving clock divider whenever a start element is recognized.

Thereafter it counts bits, looking for start elements at 21-bit intervals.

The clocking system provides for mid-bit strobes my means of a divide-by-16

counter that subdivides each data bit and resets on every data signal transition.
Although transmission to the terminal from the SCU is isochronous (synchronous),
the terminal resynchronizes its deserializer circuit on every data word or

NO-OP, in the manner of an asynchronous receiver. This eliminates the need

for a separate clock signal across the interface.

page 11

The internal circuits of the PLATO terminal analyze the 20 data bits of the
output word. Of these bits, one is parity and another is a control bit which
indicates the nature of the remaining 18 bits. The 18 may consist of two
9=-bit eee or three 6—bit alphamimeric chracters. The 9-bit addresses

specify points on the 512 x 512 display screen.

Whenever the parity check fails, the terminal automatically re-requests the
tast data sequence from the host processor via the input communication system.
If the request fails, the terminal operator must initiate a manual restart at

some comtrol point in the program or lesson.

PLATO TERMINAL, (INPUT MODE)

A PLATO terminal is a full-—duplex device. Data and NO-OP's arrive contimously
from the SCU, and are not interrupted for input transmissions from the terminal

to the SCU.

Input data can originate in the terminal keyboard, the touch panel, the auto-
matic re-request circuit, or in an external attachment to the terminal. The
data word, which is 12 bits long, consists of a (ZERO) start element plus a
7—bit character followed by a 3~bit modifier and a parity bit. Odd parity is

used. The modifier bits identify the code and source of code.

Unlike the output words, the input words are transmitted asynchronously, (start-
stop). ‘Words may be briefly contiguous, in which case there are no stop
elements, but under most conditions (marking signal) stop elements appear as time-

fill between data words. These are ignored by the SCU.

345

page 12

The interface between the terminal and the SCU provides RS~2326/V. 2h and
LLD options. Data bits are transmitted serially at any of the following
pre~selected rates:

0.1% bauds —

1+

~ 1200

1+

150.— 0.1%-bauds

I+

120 - 0.1% bauds —

75 =-0.1%-bauds
When the terminal is co-located with the ScU, or when 4-wire ui iaanples
comminication lines are available, the 1200 baud option is recommended to

minimize response time.

On two-wire telephone circuits, full—duplex transmission at a reduced input
rate is possible, using reverse channel modulation schemes. A rate of 120
bauds is required for compatibility with some older models of PLATO terminals,

but standard rates of 150 and 75 bauds are available for use in newer systems.

SITE CONTROLLER UNIT, (INPUT MODE

The SCU contains a maximum of 16 input modules, each of which can accommodate

two PLATO terminals operating at the same baud rate. The rate options are

described in Section 2.4, above.

The SCU contains a buffered mltiplexer which performs the following functions:
a. Accepts input data words from 32 ports independently, placing them in
32 feureyard buffers.
b. Deletes start elements from input words.

c. Adds five bits of port identification to each input word.

page 13

d. Adjusts word parity to include port identification bits.
e. Places each input word in a FIFO (first-in-first-out) buffer.
£. Withdraws each word and transmits it serially—by—bit at 1200 bauds
4
towards the CIU, first adding a start bit.
The interface options include LLD and the modem standard which complies

with the conventions of EIA STD RS~232C and CCITT Recommendation V.2), as

follows:
LOGICAL SIGNAL POLARITY
ONE MARKING “NEGAEDVE Pos
ZERO | SPACING POSEFEVE Woy

The transmission medium between each SCU and the CIU port assigned to that
SCU is a one-way 1200 baud asynchronous circuit. All 32 ports of the SCU are
served by this one 1200 baud circuit on a contention basis. Both RS232 and

LLD interfaces are provided at the SCU/CIU intercommnication ports.

If too many terminals contend for SCU service, data will be lost and each

- terminal operator affected must re-submit the keyboard entry. Normally the
keyboard duty cycle is low so that the FIFO buffer capacity in the SCU is

not exceeded. When data are lost because of buffer contention, the terminal
operator is ireavavely aware of that fact because of the absence of the rapid

responses characteristic of PLATO, (typically less than 250 millisecond delay).

3.6

page 14

COMPUTER INTERFACE UNIT, (INPUT MODE)

Each PLATO terminal input word arriving at a CIU port from an SCU is 17 bits
long, (12 bits plus a 5-bit SCU port identifier). The CIU discards the start

element, adds a 5—bit CIU port identifier, and replaces the parity bit with a

valid/invalid word "flag" bit. The resulting 21-bit word is placed in a CIU

buffer from which it will be read by the CYBER host processor.

‘Every PLATO terminal is identified to the processor by the ten bits added by

the SCU and CIU to each input data word. This is the only identification
required by the communications network, although the terminal user mist be
separately identified for accounting and security purposes. User identifi-

cation procedures are not described here.

The CIU divides each 21-bit word into two parts for compatibility with the
12-bit I/O requirements of the CYBER host. In two input cycles the host
reads the input data and the address of one PLATO terminal. A few milli-
seconds later the processor responds to the terminal input, transmitting the
response via the CIU. This closes the signalling description "loop" ybich

began with the host processor output to the CIU.

TIME DIVISION MULTIPLEXERS

Several TDM designs have been tested in PLATO service. TDM's are employed
between the SCU ports and distant PLATO terminals to reduce the mmber of
telephone lines required. Earlier TDM versions used non-standard interfaces,
modems and signalling rates. Later design allow TDM inbertacds to run at

industry standard signalling rates and to use EIA standard interface signals.

## Notes

- 自動収集された未処理ノート。notes/ フォルダへの統合前に内容と出典を確認する。
