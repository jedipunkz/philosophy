---
source: "https://archive.org/details/bitsavers_cdcterminalexibleDiskSubsystemHardwareMaintManualA_12213309"
title: "cdc :: terminal :: 721 :: 62949100K PLATO Flexible Disk Subsystem Hardware Maint Manual Aug83"
author: ""
year: "1983"
captured_at: "2026-12-10T14:03:52Z"
updated_at: "2026-12-10T14:03:52Z"
capture_tool: "scrapem-book"
source_name: "archive"
keyword: "プラトン"
query: "Plato"
plain_text_url: "https://archive.org/download/bitsavers_cdcterminalexibleDiskSubsystemHardwareMaintManualA_12213309/62949100K_PLATO_Flexible_Disk_Subsystem_Hardware_Maint_Manual_Aug83_djvu.txt"
public_domain: true
subjects:
tags:
  - "古代哲学"
  - "イデア論"
  - "倫理学"
status: raw
---

# cdc :: terminal :: 721 :: 62949100K PLATO Flexible Disk Subsystem Hardware Maint Manual Aug83

- 著者: -
- 初版: 1983
- 情報源: [archive](https://archive.org/details/bitsavers_cdcterminalexibleDiskSubsystemHardwareMaintManualA_12213309)
- パブリックドメイン: ✓

## Obsidian Links

- キーワード: [[プラトン]]
- 研究動向: [[プラトン-現代研究動向]]

## Full Text

(

62949100

CONTRpL DATA
CORPORATION

CDC® PLATO®FLEXIBLE DISK SUBSYSTEM

o

o

HARDWARE MAINTENANCE MANUAL
(SITE AND SUPPORT INFORMATION)

REVISION RECORD

REVISION

01
(08-13-80)

(10-03-83)

B-Interim
(12-17-83)

(01-23-81)

(03-02-81)

E-Interim
(08-13-81)

(10-08-81)

(01-19-82)

H
(11-23-82)

(05-11-83)

DESCRIPTION

Preliminary release.

Final release. Includes changes per ECOs 14165,
14190, 14199, 14203, 14246, 14258, 14317, 14323, and
14328.

I Manual revised to incorporate ECO 14376.

I

iManual revised to incorporate ECO' s 14469, 14468,
114454, 14391, 14329, 14321, and 14279. Incorporates
IeCO 14376 (B-Interim) in its final form & makes
I technical corrections/changes .

iManual revised to incorporate ECOs 14514 and 14571.

I

IManual revised to incorporate ECO's 14539, 14591,

114582, 14613, 14663, and 14721.

I Manual revised to incorporate ECOs 14742, 14774, and
114838. Also includes technical changes to include
Imedia update and product name change.

IManual revised to incorporate ECOs 14885, 14985,
114965, 14820, 14778. Also includes change in SAM 3,
I product name change.

[Manual revised to incorporate ECOs 15294, 15351, and
115462. FCC certification information also added.

IManual revised to incorporate ECOs 14663 (Rev B) ,
114999, 15634, 15675, 15771, 15786, 15812 and 15867.

Publication No. I

I

62949100 I

REVISION LETTERS I, 0, Q AND X ARE NOT USED

©1980, 1981, 1982, 1983

by Control Data Corporation

Printed in the United States of America

t)

*Mi^

Address comments concerning
this manual to:

Control Data Corporation
Publications and Graphics Div
2401 North Fairview Avenue
St. Paul, Minnesota 55113

or use Comment Sheet in
the back of this manual.

O

iia

r

O'

O

O

REVISION RECORD (CONTD)

REVISION

K
(08-16-83)

Publication No,
1 62949100

DESCRIPTION

Manual revised to incorporate ECOs 15917, 15945,
16005 and 16060.

iib/iic

o

o

MANUAL TO EQUIPMENT LEVEL CORRELATION SHEET

r

This manual reflects the equipment configurations listed below.

EXPLANATION: Locate the equipment type and series number, as shown on
the equipment FCO log, in the list below. Immediately to the right of
the series number is an FCO number. If that number and all of the
numbers underneath it match all of the numbers on the equipment FCO
log, then this manual accurately reflects the equipment.

O

o

EQUIPMENT TYPE

SERIES

WITH FCO'S

COMMENTS

FA501-A

01

ECOs 14328, 14376, 14454

01

—

ECO 14165 (S/N 141)

02

—

ECO 14468 (S/N 274)

03

14571

S/N 401

04

ECO 14663 (S/N 701)

05

—

ECO 14985 (S/N 1115)

06

-

ECO 15771 (S/N 4635)

07

FA501-B

01

•—

ECOs 14238, 14376, 14454

01

-

ECO 14165 (S/N 141)

02

14571

S/N 401

03

ECO 14663 (S/N 701)

04

—

ECO 14985 (S/N 1115)

05

-

ECO 15771 (S/N 4635)

06

FA501-C

01

..

ECO 14985, 15043

01

-

ECO 15771 (S/N 4635)

02

FA501-D

01

^

ECO 14985

01

—

ECO 15771 (S/N 4635)

02

BR810-A

01

■ -

ECOs 14240, 14165, 14328,
14403

01

—

ECO 14468 (S/N 274)

02

ECO 14985 (S/N 391)

03

BR810-B

01

«.

ECOs 14240, 14165, 14328

01

ECO 14985 (S/N 391)

02

■

62949100 J

iii

MANUAL TO EQUIPMENT LEVEL CORRELATION SHEET (CONTD)

EQUIPMENT TYPE

SERIES

WITH FCO'S

COMMENTS

o

XA243-A

FT116-A

01

01

O

iv

62949100 J

r

(5

O

O

LIST OP EFFECTIVE PAGES

New features, as well as changes, deletions, and additions to informa-
tion in this manual are indicated by bars in the margins or by a dot
near the page number if the entire page is affected. A bar by the
page number indicates pagination rather than content has changed.

PAGE

REV

PAGE

REV

Cover

m-

I6A-5

F

WARNING

1 6A-6 thru 6A-8

G

Title Page

-

iia thru iic

K

! PROCEDURES

iii/iv

J

1 Section 6B

v/vi

K

I6B-1

C

vii thru xi

G

I6B-2

F

xii

J

I6B-3/6B-4

A

xiii

G

1 6B-5 thru 6B-9

G

PLATO HOTLINE

-

I6B-10

A

1-1 thru 1-4

G

1-5

F

1 PARTS DATA FOR

2-1 thru 2-3

G

1 PREPRODUCTION

2-4

F

1 UNITS ONLY

3-1 thru 3-4

G

17-1/7-2

A

3-5

K

17-3/7-4

J

3-6 thru 3-8

G

1 7-5/7-6

G

3-9

F

|7-7

J

4-1/4-2

F

17-8

A

4-3

C

|7-9

J

4-4

A

17-10

A

4-5

F

17-11 thru 7-16

C

4-6/4-7

G

17-17 thru 7-20

E

4-8

A

4-9

F

1 PARTS DATA FOR

4-10/4-11

A

1 PRODUCTION UNITS

4-12

F

1 ONLY

4-13

C

17-21 thru 7-30

J

4-14

F

17-31/7-32

G

4-15

G

17-33 thru 7-38.10

J

5-1

A

17-39 thru 7-42

J

5-2 thru 5-16.2

J

5-17

J

|CC»4M0N PARTS DATA

5-18 thru 5-22

A

I APPLICABLE TO BOTH

5-23 thru 5-25

K

1 PREPRODUCTION AND

6-1 thru 6-3

A

1 PRODUCTION UNI1S

6-4/6-5

F

17-43 thru 7-47

D

|6-6

A

17-48 thru 7-48.12 !

J

i6-7

F

1 7-49/7-50

F

1

17-51/7-52

G

ISAMS Section 6A

17-53 thru 7-55

H

I6A-1

A

17-56 thru 7-61 !

K

I6A-2

F

18-1

A

I6A-3

C

1 Comment Sheet 1

K

I6A-4

A

1 Mailer

-

62949100 K

-

PAGE

I Back Cover

REV

v/vi

o

w.

o

r
6

PREFACE

This manual provides information to aid in the installation,
checkout, and maintenance of the CDC® PLATO* Flexible Disk
Subsystem. Information is provided for both on-site and tech-
nical support use. The subsystem provides flexible disk storage
capability to an Information Systems Terminal {IST-II and
IST-III).

Product number correlation for the various subsystem configura-
tions and associated memory options is as follows:

O

Equipment Number
FA501-A

BR810-A

FA501-B

BR810-B

FA501-C

FA501-D

XA243-A

PT116-A

Description

Primary Flexible Disk Subsystem,
60 Hz, 120 V ac.

Secondary Flexible Disk Drive, 60 Hz,
120 V ac.

Primary Flexible Disk Subsysten,
50 Hz, 220/240 V ac.

Secondary Flexible Disk Drive, 50 Hz,
220/240 V ac.

Control Data 110 Primary FD Subsystem,
60 Hz, 120 V ac.

Control Data 110 Primary FD Subsystem,
50 Hz, 220/240 V ac.

Additional 16K by 8-bit RAM Option (up
to three RAM options may be added to
the FA501-A/B). The FA501-C/D has 64K
RAM standard.

Terminator assembly for 1ST parallel
I/O channel .

O

Organization of this manual is divided into eight major sections;

Section 1 - General Description

Section 2 - Operation

Section 3 - Installation and Checkout

Section 4 - Theory of Operation

Section 5 - Diagrams

Section 6 - Maintenance

Section 7 - Parts Data

Section 8 - Wire Lists

62949100 G

vxx

other manuals providing reference and operator information on C

the flexible disk subsystem, maintenance information on the

flexible disk drive assembly, and maifttenance information on the

1ST terminal are listed as follows. All manuals may be ordered i-u

from: \^

Control Data Corporation

Literature and Distribution Services

308 North Dale Street

St. Paul, Minnesota 55103

T^^tle Publication Number

PLATO* Flexible Disk Subsystem Operators

Guide 62940005

9406 Flexible Disk Drive Assembly

Hardware Maintenance Manual 77614903 f

Information Systems Terminal II

Hardware Maintenance Manual (IST-II) 82100083

Information Systems Terminal III

Hardware Maintenance Manual (IST-III) 62940007

Engineering Services Diagnostic Disk for
PLATO Flexible Disk Subsystem
Operators Manual 62940015

Control Data 110 Microcomputer System

Installation and Diagnostics Manual 62940024

Control Data 110 Software Users Manual 62940025

In addition to these publications, an instructional flexible
disk and user's installation guide are available as follows;

Micro Plato Instructional Flexible Disk 76773000 A

Micro Plato User's Installation Guide 76368339

The disk and the guide may be ordered, using an Education Order
Form, from:

Order Administrator

Education Company

8100 34th Avenue South

P.O. Box

Minneapolis, Minnesota 55440

^^^'^ 62949100 G

\.J

r

6

o

Diagnostic disks to support CDllO and Micro Plato are available
as follows:

CDllO Users Diagnostic Flexible Disk 66314929

Engineering Services Diagnostic Disk 76774999

Control Data Corporation

Software Development and Distribution (ARH230)

4201 Lexington Avenue North

Arden Hills, Minnesota 55112

Or telephone:

Gerald J. Ferber, ARH230,
Software Distribution

Phone 612-482-3744
Control Net 235-3747

The 1ST II and the 1ST III have been approved by the Federal
Communications Commission (FCC) as not being harmful to the
telephone network when connected directly to the telephone
lines. Instructions for fully complying with Part 68, FCC Docket
19528 can be found in the Site and Support manuals that accompany
the particular terminal being used.

o

v 62949100 G ix

CONTENTS

1. GENERAL DESCRIPTION

Subsystem Configuration 1-1

Primary Flexible Disk Subsystem 1-2

Control Data 110 Primary Flexible Disk Subsystem . 1-2

Secondary Flexible Disk Drive 1-2

RAM Expansion Feature 1-2

ROM Expansion Feature (Future Availability) . . . 1-2
Media 1-3

Equipment Specifications 1-4

2. OPERATION

Voltage Select Switch ........... 2-1

Power On/Off Switch/Circuit Breaker 2-1

Device Address Strap (Primary Units Only) 2-2

Master Reset Switch (Primary Units Only) ...... 2-2

Diagnostic Control Switches (Primary Units Only) . . 2-2

Switch 20 2-3

Switch 2l [ 2-3

Switch 22 2-3

Switch 23 . . ! 2-3

Switch 24 and 25 . ! 2-3

Switch 26 ^ ^ 2-4

Switch 2^ . ! ! ! ! 2-4 ^'

LED Indicators , 2-4 C

3. INSTALLATION AND CHECKOUT

Packaging 3-1

Installation !!!! 3-1.1

Subsystem Installation . ! ! 3-2*

RAM Option Installation 3-6

Checkout 3-7 V

4. THEORY OF OPERATION

AC Power Entry Panel 4«2

Power Supply .,...! 4-2

Backplane [ [ 4_3

Flexible Disk Drive (FDD) Assembly 4-4

Controller Board (Primary Units Only) . . 4-6

Z80A Microprocessor , 4-8

9517A-4 Direct-Memory- Access (DMA) Controller . . 4-8

1791A-02 Flexible Disk Controller (FDC) 4-9

2716 Erasable Programmable Read-only Memory (EPR0M)4-9

Z80 Counter /Timer Circuit (CTC) 4-10

9519 Interrupt Controller 4«11

* 62949100 G ^

r

o

External Interface Pin Assignments ......... 4-12

Internal Connector Pin Assignments . . . . . . • . . 4-12

5. DIAGRAMS

Schematic Diagram, 9BED . . . ... . . ... , . . . 5-2

Schematic Diagram 9BKD (PFDS Power Supply) ..... 5-18

Schematic Diagram (9BMD) (FDD Controller Backplane) . 5-21

50/60 Hz A.C. Power Wiring 5-22

Schematic Diagram (lAFD) (PFDS Power Supply) . . . . 5-23

6 . MAINTENANCE

General Maintenance Information ..... 6-1

Suggested Emergency Maintenance Procedure . . . . 6-1

Before Leaving for Customer Site ....... 6-2

Upon Arriving at Customer Site ........ 6-2

Safety Precautions 6-3

Maintenance Tools and Materials . 6-3

MOS Circuit-Handling Precautions ......... 6-3

Maintenance Aids .6-4

Location of Major Assemblies 6-4

Diagnostic and Corrective Maintenance ........ 6-4

Diagnostic Self-Test Routines .......... 6-4

LED Test 6-5

Test - ROM Checksum , . . , . 6-5

Test 1 - RAM Test 6-6

Test 2 - Interrupt Generator . . -. . ... . . 6-6

Test 3 - Flexible Disk Controller . 6-6

Test 4 - DMA Test . 6-6

Test 5 - I/O Loopback Test .......... 6-6

Test 6 - CTC Test 6-6

Test 7 - Writing and Reading the Disk ..... 6-7

DIAG Flexible Disk Diagnostic Tests ...... . 6-7

Explanation of SAM Format 6-7

Organization of SAMs and Procedures . 6-7

Procedure 1 - Power Application/Removal . ... 6B-1
Procedure 2 - Flexible Disk Installation/

Removal ......... .. 6B-2

Procedure 3 - Front Panel and Cabinet Hood

Removal/Replacement 6B-4

Procedure 4 - Controller Board Removal/

Replacement 6B-5

Procedure 5 - Power Supply Removal/Replacement. 6B-6
Procedure 6 - Disk Drive Unit Removal/

Replacement ...... ,. 6B-8

o

( 62949100 G xi

7. PARTS DATA

(Pre-Production Units Only)

SPL Primary Flexible Disk Subsystem 7-3 O

SPL Secondary Flexible Disk ..... 7-5

Genealogy Chart Primary Flexible Disk Subsystem 60 Hz 7-7

Genealogy Chart Primary Flexible Disk Drive 60 Hz . . 7-8

Genealogy Chart Primary Flexible Disk Subsystem 50 Hz 7-9

Genealogy Chart Secondary Flexible Disk Drive 50 Hz 7-10

PLATO Flexible Disk (TLA) 7-11

AC Entry Assy, Flex Disk 7-17

(Production Units Only)

SPL FA501A/C (60 Hz Primary) 7-21

SPL FA501B/D (50 Hz Primary) 7-23

SPL BR810A (60 Hz Secondary) 7-25

SPL BR810B (50 Hz Secondary) 7-27

Genealogy Chart (60 Hz Primary) . . 7-29

Genealogy Chart (50 Hz Primary) . 7-30

Genealogy Chart (60 Hz Secondary) ..... 7-31

Genealogy Chart (50 Hz Secondary) . 7-32

PLATO Flexible Disk (TLA) ...... 7-33

CDllO Flexible Disk (TLA) 7-38.5

AC Entry Assembly . 7-39

(Common Parts Data)

P.C. Card Assembly, 9BED (Disk Controller) . . . . . 7-43 .(^

P.C. Card Assembly, 9BED-3 (Disk Controller) .... 7-48.4

P.C. Card Assembly, 9BED w/Full Memory 7-48.8

Card Assembly Controller Module w/Full Memory .... 7-48.10

P.C. Card Assembly, 9BKD 7-48.12

P.C. Card Assembly, lAFD 7-52

P.C. Card Assembly, 9BMD 7-60

8. WIRE LISTS 8-1

FIGURES

1. GENERAL DESCRIPTION

1-1 PLATO Flexible Disk Subsystem 1-1

1-2 PFDS Primary and Secondary Unit Details .... 1-3

2. OPERATION

2-1 Control and Indicator Locations ........ 2-1

xii 62949100 J

k-.

.-J-

O

r

1^

3. INSTALLATION AND CHECKOUT

3-1 Flexible Disk Subsystem Packaging 3-2.1

3-2 Controller Board Switches and Indicators . . . 3-4

3-3 I/O Cable and Terminator Installation 3-5

3-5 Power Supply Voltage Indicators 3-7

4. THEORY OF OPERATION

4-1 Major Elements of Subsystem . 4-1

4-2 Subsystem Block Diagram 4-2

4-3 Drive Assembly Functional Block Diagram .... 4-5

4-4 Controller Board Block Diagram 4-7

4-5 External Wiring of the CTC for Head-Load Timing 4-10

4-6 External Wiring of the CTC for Real-Time Clock 4-11

4-7 Flexible Disk Interrupt Network 4-12

4-8 Internal Connector Pin Assignments . . . . . . 4-15

6 . MAINTENANCE

6-1 Location of Assemblies in Subsystem 6-5

6-2 SAM Exan5)le 6-8

6B-1 Power On/Off Switch Location 6B-1

6B-2 Disk Installation/Removal 6B-2

6B-3 Front Panel and Cabinet Hood Mounting Details . 6B-4

6B-4 Controller Board Layout . 6B-5

6B-5 Power Supply Voltage Adjustments 6B-7

6B-6 Disk Drive Unit Installation 6B-9

6B-7 Drive Pulley Details 6B-10

TABLES

1. GENERAL DESCRIPTION

1-1 Equipment Specifications . . . . 1-4

4. THEORY OF OPERATION

4-1 Parallel I/O Channel Pin Assignments 4-13

4-2 Secondary Drive Unit Channel Pin Assignments . 4-14

7. PARTS DATA

7-1 Explanation of Column Headings on Assembly

Parts Lists ...... 7-1

( 62949100 G xiii

^ A

o

o

r

6

c

Should difficulties be encountered in
installing, testing, or running this
equipment, you may obtain assistance by
contacting your CDC sales representative
for the telephone number applicable to your
installation. After obtaining the number,
write it here for future reference:

TELEPHONE NUMBER

o

o

o

GENERAL DESCRIPTION

6

This section provides a general description of the PLATO Flexi-
ble Disk Subsystem (PFDS) configuration including the related
equipment specifications. The PFDS is a Z80 microprocessor-
based programmable storage subsystem that is intended for use by
an Information Systems Terminal. The subsystem interfaces with
the terminal via the, PLATO parallel I/O channel. Refer to
figure 1-1 for an exterior view of the subsystem.

O

03892

Figure 1-1. PLATO Flexible Disk Subsystem

SUBSYSTEM CONFIGURATION

to

The PFDS is configured as two basic versions:

• Primary Flexible Disk Subsystem

• Secondary Flexible Disk Drive

62949100 G

1-1

o

Each version is available as either a 60-Hz or 50-Hz product/
equipment. Re£er to the preface for product/equijanent number
correlation.

The subsystem can consist of a single primary unit or a primary
unit and one secondary unit. The two units (primary and
secondary) are interfaced by attaching the signal lines of both
9406 Disk Drives together via a 50-pin interconnecting I/O
cable. The net effect is that the controller logic board of the
primary unit is interfaced to both 9406 Disk Drives connected in
parallel as shown in figure 1-2.

PRIMARY FLEXIBLE DISK SUBSYSTEM

The Primary Flexible Disk Subsystem contains a CDC 9406 Flexible
Disk Drive, a 50-Hz or 60-Hz ac power entry panel, a mother-
board backplane, a dc power supply, and a Z80-based controller
logic board.

CONTROL DATA 110 PRIMARY FLEXIBLE DISK SUBSYSTEM

The Control Data 110 Primary Flexible Disk Subsystem contains a /t ^
CDC 9406 Flexible Disk Drive, a 50-Hz or 60-Hz ac power entry ^J
panel, a mother-board backplane, a dc power supply, and a
Z80-based controller logic board with 64K of RAM.

SECONDARY FLEXIBLE DISK DRIVE

The Secondary Flexible Disk Drive is identical to a primary unit
except that the Z80-based controller logic board is removed.

RAM EXPANSION FEATURE

The standard subsystem random-access memory consists of 16K
8-bit words in the FA501-A/B. The RAM size may be expanded to a
total of 64K 8-bit words in 16K-word increments. Each 16K RAM
option consists of eight 16-pin integrated circuits (ICs). IC
sockets are provided on the controller logic board for installa-
tion of the RAM chips. The FA501-C/D has 64K as standard.

1-2 62949100 G

(
6

MEDIA

The recommended media for use in the subsystem is a good commer-
cial flexible disk (double-sided, double-density). These flexi-
ble disks have the following characteristics:

• Index - 1

• Sectors - Programmable

• Cylinders - 77

• Tracks per cylinder - 1 for single-sided disk, 2 for
double-sided disk.

• Surfaces - 2

• Tracks per inch 48

• Bits per inch - 6816 double density

C

50-Hi,2ZO/240-VAC
OR
60-Hi,IZ0-VAC
LINE VOLTAGE

50-Hz, 220/240-VAC
OH
60-Hz, 120-V AC
LINE VOLTAGE

AC
ENTRY
PANEL

120 V AC

•*■

POWER
SUPPLY

DC

VOLTAGES

FAN

9406
FLEXIBLE
DISK DRIVE

DC
VOLTAGES

77

<z

280- BASED

LOGIC
CONTROLLER

BOARD

IC

IX

+5 VOLTS

PRIMARY FLEXIBLE
DISK SUBSYSTEM

TERMINATOR
OR CABLE
TO ANOTHER
DEVICE*

^

SHIELDED

9406

SIGNAL

CABLE

\

L^

J 1. ^

IP ^ CABLE

HFB TO THE 1ST

C:

AC
ENTRY
PANEL

120 V AC

*••

9406
FLEXIBLE
DISK DRIVE

<>

DC
VOLTAGES

FAN

POWER
SUPPLY

DC
VOLTAGES

, fMfSS/NG)
I Z80- BASED
H LOGIC

I CONTROLLER
I BOARD

LT

+5 VOLTS

SECONDARY FLEXIBLE
DfSK DRIVE

o

*The other device could be another Primary Flexible Disk
Subsystem, Graphic Printer, etc,
**These connectors are not used.

Figure 1-2. PFDS Primary and Secondary Unit Details

62949100 G

1-3

EQUIPMENT SPECIFICATIONS

Equipment specifications for the subsystem are listed in table 1-1. Q

TABLE 1-1. EQUIPMENT SPECIFICATIONS

CHARACTERISTIC

Dimensions:
Height
Width
Depth

Weight:
FA501-A/C {60-Hz primary)
FA501-B/D (60-Hz primary)
BR810-A (60-Hz secondary)
BR810-B (50-H2 secondary)

Power Requirements
(Nominal)
FA501-A/C
FA501-B/D

BR810-A

BR810-B

Temperature :
Operating
Nonoperating
Change/h

Relative Humidity)
Operating
Nonoperating
Change/h

Operating Altitude:
Heat Dissipation (Air)

SPECIFICATION

202.85 mm (7,99 in)
381 mm (14.99 in)
502.5 mm (19.78 in)

16.78 kg (37 lb) maximum
20.19 kg (44.51 lb) maximum
16.33 kg (36 lb) maximum
19.73 kg (43.5 lb) maximum

120 V ac, 60 Hz, 1.4 A, 0.18 kW maximum
220/240 V ac, 50 Hz, 0.8 A, 0.19 kW

max imum
120 V ac, 60 Hz, 1.2 A, 0.16 kW

maximum
220/240 V ac, 50 Hz, 0.68 A, 0.16 kW

maximum

lO'C to 32*C (50''F to 90»F)
-34«C to 66''C (-30"F to 150**F)
6.7°C (12*F)

10% to 80%
5% to 95%
10%

3000 m (9850 ft) maximum

555 Btu/h (161.3 W) maximum, fan cooled

a

1-4

62949100 G

r

r

TABLE 1-1. EQUIPMENT SPECIFICATIONS (CONTD)

O

c

CHARACTERISTIC

SPECIFICATION

Disk Storage Capacity:*
Bytes/Track
Bytes/Cylinder**
Bytes/Surface
Bytes/Disk**
Bits/Byte

Double Density

10 416

20 832

802 032

1 604 064

8

Transfer Rate:*

Double Density
500 k b/s
62.5 bytes/s

Seek Time:

3 ms

Head Stabilization Time:

20 ms

Head Load Time:

40 ms

Disk Rotation:

360 r/min +3.5%

Latency;
Maximum
Average

166.7 ms
83.3 ms

Recording Method:

Modified Frequency Modulation (MFM)

♦Storage capacity and data transfer rates are a function of
the formatting used on the disk and the programming of the
controller.

**Applies to double-sided disk only.

t>

62949100 F

1-5
A

o

o

(

6

OPERATION

This section describes the controls and indicators of the flexi-
ble disk subsystem. Locations are shown in figure 2-1. Refer
to the Micro Plato user's installation guide and Micro Plato
instructional flexible disk or the Control Data 110 Microcom-
puter System User Installation and Diagnostics Manual for
information on associated operating programs (see preface for
publication/part numbers).

POWER SUPPLY
LED INDICATORS

DEVICE ADDRESS
STRAP/SWITCH

DIAGNOSTIC CONTROL
SWITCHES

o

VOLTAGE SELECT
SWITCH

VOLTACe AOJUSTMENT
POTENTIOMETERS

MASTER RESET
SWITCH

CONTROLLER BOARD
LEO INDICATORS

POWER ON/OFF SWITCH/
CIRCUIT BREAKER
(LATE VERSIONl

POWER SWITCH
(EARLY VERSION)

Figure 2-1. Control and Indicator Locations

VOLTAGE SELECT SWITCH

The voltage select switch is present on 220/240-V, 50-Hz units
only. The switch is located on the bottom of the cabinet and
selects taps on the transformer primary winding to match the
input site voltage available. A metal plug covers the access
hole .

m

POWER ON/OFF SWITCH/CIRCUIT BREAKER

Two versions of the Power On/Off switch/circuit breaker exist.
Early units have the switch/circuit breaker mounted toward the

62949100 G

2-1

o

rear of the unit with a connecting rod attached to a push/pull
control knob at the front of the unit. Power is applied by
pulling the knob forward and power is removed by pressing the
knob in. Later units have a rocker switch/circuit breaker
mounted on the front of the unit.

A power application initializes all internal control logic
circuits, and if bit 27 of the diagnostic control switches is
down, initiates the self-test diagnostics.

The circuit breaker provides necessary overload protection for
the subsystem.

DEVICE ADDRESS STRAP (PRIMARY UNITS ONLY)

The subsystem device address is wired to position 7 by the
device address strap at the front of the controller board. In
early units the subsystem device address is established by a
10-position binary-coded-decimal rotary switch at the front of
the controller board.

MASTER RESET SWITCH (PRIMARY UNITS ONLY) d"^)

Pressing the Master Reset switch reinitializes the operating
program. Holding the switch pressed more than three seconds,
reinitiates the self-test diagnostics (if selected), and reloads
the operating program into RAM memory. The operating program is
loaded from the flexible disk if available. If a flexible disk
is not present, the flexible disk subsystem trys to load from
the PLATO system.

DIAGNOSTIC CONTROL SWITCHES (PRIMARY UNITS ONLY)

There are eight switches on the front of the controller board
that provide manual control of the program and self- test
diagnostics. Diagnostic test descriptions are provided in
section 6. Control functions selected by these switches are as
follows:

O

2-2 62949100 G

r

SWITCH 20 - Not used

SWITCH 2l

•Up - Allows result of detailed memory test to be
displayed in LEDs per switch 22 setting.

• Down - Bypasses displaying result of detailed memory test
selected by switch 2^,

SWITCH 22

Up - Allows failing roCTiory IC within a RAM bank to be
displayed in LEDs. Switch 2l must be in up position to
view this display. Also note that for subsystems having
more than 16K of RAM, failing memory bank must first be
determined by having switch 22 down.

Down - Allows failing memory bank to be displayed in
LEDs. Switch 2l must be in up position to view this
display.

c

SWITCH 23

• Up - Bypasses test 7 {write/ read on disk) of diagnostics.

• Down - Enables execution of diagnostic test 7.

SWITCH 24 and 25

These switches define what banks of RAM are installed

Switch 25

Down
Down
Up
up

Switch 2^

Down

Up

Down

up

RAM BANKS
AVAILABLE

1 (16K)
1, 2 (32K)
1, 2, 3 (48K)
0, Ir 2, 3 (64K)

ADDRESS

RANGE

(HEX)

4000 -

7FFF

4000 -

BFFF

4000 -

FFPF

0000 -

FFFF

o

All FA501-C/D units have 64K RAM; both switches 2^ and 25
roust be up.

62949100 G

2-3

SWITCH 26

• Up - Allows looping on diagnostic tests. ^

• Down - Does not loop on diagnostics.

SWITCH 27

• Up - Bypasses diagnostic test execution.

• Down - Enables execution of the diagnostics except when
switch 20 is up.

LED INDICATORS

Primary units have four red LED indicators on the controller
board that are visable through holes in the front panel. The
LEDs are used by the self-test diagnostics to indicate detected
errors. LED 23 (leftmost) indicates a diagnostic error and
LEDs 20 through 22 identify the failing memory bank or IC as
determined by the settings of switch 20, 2l, 22, and 27
of the diagnostic control switches.* At successful completion
of the diagnostics, LED 20 is assigned as the power-on
indicator. These LEDs are also user programmable.**

Both primary and secondary units have four red voltage LEDs on

the power supply PC board. The front panel must be removed to
view the indicators. These LEDs indicate presence of +24 V, +12

V, +5 V, and -5 V at the power supply outputs. Note that a lit

LED does not conclusively indicate that the correct voltage is
present, only that there is sufficient voltage to bias the
device on.

Two adjustment potentiometers are also on the power supply PC
board. These provide for adjusting the +24-V and + 5 -V power
supply outputs.

LEDs 20 through 22 define which test section has failed.
If diagnostic control switch 2l is up and there is a memory
error, then LEDs 20 through 22 identify the failing memory
bank or IC depending on setting of switch 22.

**After completion of the self-test diagnostics, the operating
system uses LED 23 as an Error indicator, LED 22 as a Read
indicator, LED 2l as a Write indicator, and LED 20 as a
Power-on indicator.

2-4 62949100 F

A

O

r

6

INSTALLATION AND CHECKOUT

c

This section provides information on packaging, installation,
and checkout of the flexible disk subsystem.

CAUTION

Control Data 110 Terminal Subsystem
users must use installation, check-
out, and diagnostics procedures
described in Control Data 110 Micro-
computer System User Installation
and Diagnostics Manual.

CAUTION

Observe MOS circuit handling precau-
tions (described in section 6 of
this manual) when handling or pack-
aging the controller board.

PACKAGING

o

The flexible disk subsystem is packaged for shipnent using
foam-in-place chemicals (figure 3-1). If the subsystem is to be
reshipped it must be packaged as it was originally received from
the factory. Use the existing packing materials or if not
available, order new packing materials from CDC Corporate
Traffic. Request pre-formed packing materials for the
FA501/BR810 per packing instructions 41039800. Packaging
materials may be obtained from:

Control Data Corporation

Corporate Traffic

8100 34th Avenue South

Minneapolis, Minnesota 55440

When returning other assemblies for repair, use the packaging
material that the spared assembly was shipped in.

NOTE

When shipping any disk drive be sure
to insert the cardboard head-protect
flexible disk into the drive unit.

62949100 G 3-1

INSTALLATION

Vlit ^^^s^ct ion provides information for installing the flexible ^
disk subsystem (primary and secondary units) and for field
installation of the RAM options if applicable to the primary

NOTE

Selective FCO CD14283 must be in-
stalled if the disk is to be used on
an IST-II with a serial number below
3000. This FCO provides a new ROM
with a disk loader. The part number
for FCO CD14283 is 66202932.

o

o

^"^ 62949100 G

r

6

PACKING MATERIAL

FLEXIBLE DISK
SUBSYSTEM

PACKING MATERIAL

CONTAINER
(CDC 41037502)

o

Figure 3-1. Flexible Disk Subsystem Packaging

SUBSYSTEM INSTALLATION

Install the flexible disk subsystem per the following.
Procedure numbers used in the steps refer to specific procedures
contained in section 6B of this manual.

1. Unpackage subsystem (refer to figure 3-1), and move to
desired location. Remove cardboard head-protective
flexible disk from drive unit and store with subsystem
packaging materials. Note that secondary unit may be
stacked on top of primary unit or primary unit may be
stacked on top of secondary unit or units may be placed
side-by-side if desired.

2. Inspect for any shipping damage.

3. For 50-Hz units, verify that Voltage Select switch
(bottom of cabinet, metal plug covers access hole) is set

©

62949100 G

3-2.1

o

c

o

(

6

correctly to match site ac primary input voltage as
follows:

Switch Position

Voltage Range

120

V

Not Used

220

V

191

V

to

235

V

240

V

208

V

to

257

V

c

o

NOTE

Cover unused voltage designation on
ID plate (figure 3-4) with black
tape.

4. This step applies to primary flexible disk units only.
Remove front panel of unit (procedure 3) and locate
switches at front of controller board (figure 3-2).

• Check that device address strap is wired to address 7
as in figure 6B-4. (Set device address switch to
address 7 if unit has .switch.)

• Set Diagnostic Control Switches as follows j

Switch 20 - Not used

Switch 2l - Down (bypasses displaying result of
detailed memory test selected by
switch 22 ) .

NOTE

Switch 2l must be down to display
the failing test number in the LEDs.
If a test 1 (memory test) failure is
detected, place switch 2l up to
display the specific memory bank or IC
failure as selected by switch 22.

Switch 22 - Down (allows failing memory bank to be
displayed in LEDs).

Switch 23 - Up (disables running test 7 of resident
diagnostics).

Switch 24 and 25 - For FA501-C/D set both switches

up. For FA501-A/B set to RAM memory
size available as follows (each
XA243-A option adds 16K of RAM):

Switch 2 5
Down
Down
Up
Up

Switch 2 4
Down
Up
Down
Up

RAM Size
16K (Standard)
32K (Option)
48K (Option)
64K (Option)

62949100 G

3-3

Switch 26 - Down (does not loop on diagnostics} .
Switch 2f - Down (enables running diagnostic tests)

O

NOTE. FLEXIBLE DISK DRIVE
ASSEMBLY REMOVED
FOR CLARITY.

EARLY MODELS

HAVE DEVICE

ADDRESS SWITCH

0S«»7-2

DEVICE ADDRESS
STRAP/SWITCH

20K SINGLE DENSITY POTENTIOMETER
(FACTORY ADJ. ONLY)

lOK DOUBLE DENSITY POTENTIOMETER
{FACTORY ADJ. ONLY)

ERROR •

READ-
WRITE-

Mtf^ER RESET
PUSH BUTTON

-POWER ON ^^

Figure 3-2, Controller Board Switches and Indicators

5. Refer to figure 3-3 and install I/O cable and terminator
assembly per the following as applicable:

NOTE

A Standard 25-pin RS-232-C compatible
cable CANNOT be substituted for the
specified I/O cable.

Primary flexible disk unit - If there are no other
devices attached to 1ST parallel interface channel,
connect 25-pin I/O cable (CDC 61408865) from parallel
interface channel of 1ST terminal to either 25-pin I/O
connector at rear of flexible disk unit. Connect
terminator assembly (type FT116-A) to other 25-pin I/O
connector of drive unit. Tighten retaining screws to
hold cable connectors in place.

6

3-4

6294 9100 G

r

If other devices are already attached to 1ST parallel
interface channel, remove terminator assembly from
last device on channel and connect 25-pin l/O cable
(CDC 61408865) between last device and either 25-pin
connector at rear of flexible disk unit. Install the
terminator assembly to other I/O connector of drive
unit. Tighten retaining screws to hold cable
connectors in place.

Secondary flexible disk unit - Connect 50-pin l/O
cable (CDC 61408976) between 50-pin connectors of
primary and secondary flexible disk units. Note that
25-pin I/O connectors are not used on secondary unit.

Verify that no flexible disk is installed in drive
unit ( s ) .

AC POWER
INPUT

SECONDARY
UNIT

PRIMARY
UNIT

AC POWER
INPUT

SECONDARY
50-PIN SIGNAL
CABLE 61408976

25-PIN CONNECTORS
(NOT USED)

I/O IN
25- PIN I/O
CABLE 6)406865
TO iST TERMINAL
PARALLEL INTERFACE

I/O OUT

FTII6-A TERMINATOR
OR I/O CABLE TO
ANOTHER DEVICE

Figure 3-3. l/O Cable and Terminator Installation

6. Connect ac power cord to rear of unit, check that power
on/off switch is in off position and plug ac line cord
into site outlet.

WARNING

o

Applying improper voltage to the
flexible disk subsystem can damage
components. Read label on back of
unit for proper voltage and
frequency.

62949100 K

3-5

RAM OPTION INSTALLATION (Applies to FA501-A/B Only)

Perform the following steps to install a 16K by 8-bit RAM option
(XA243-A) . Up to three RAM options can be installed in a
primary unit to expand the memory size to a total of 64K 8-bit
words. Observe MOS circuit handling precautions described in
section 6 when installing RAM ICs.

O

1. Remove controller board from unit.

2. Install RAM ICs in existing socXets on controller board
as follows:

• First RAM option in locations CI, C2A, C2B^ C3, C4A,
C4B, C5, and C6.

• Second RAM option in locations Dl, D2A, D2B, D3, D4A,
D4B, D5, and D6.

« Third RAM option in locations Al, A2A, A2B, A3, A4A,
A4B, A5, and A6.

3. Set Diagnostic Controls Switches 24 and 25 to total

RAM size available (see step 4 of Subsystem Installation
for required switch settings ) .

4. Reinstall controller board in unit.

5. Afix PCO log and equipment identification tag to rear of
unit as shown in figure 3-4.

APPROXIMATELY 3.25 in

ADDITIONAL OPTION
FCO LOGS

XA 243-A FCO LOG

EXISTING ID TAG

03B99

EXISTING
FCO LOG

XA243-AJ
ID TAG

ADDITIONAL OPTION
10 TAGS

FCO LOG

ESUIP. IDENT NO.

t/H

FCO NO 0«T£

i

I CUT AND
DISCARD

I THIS
PORTION

I 'I

L.._..J_[

Figure 3-4. RAM Option FCO Log and ID Tag Placement

O

3-6

62949100 G

r

CHECKOUT

Perforin the following steps to checkout the operational
capability of the flexible disk subsystem including any
installed options . If any problems are encountered , refer to
the SAM listings in section 6A for corrective action.

Cf

1, Apply power to disk subsystem (procedure 1) and verify
that four LEDs on power supply are lit (figure 3-5).

2. Observe four LEDS at front of controller board (fig-
ure 3-2). Immediately after turning power on (at start
of diagnostic test execution) all four LEDs are turned on
for a short period of time as an LED test. As the
self-test diagnostic executes, the lower three LEDs
indicate which test is in process. LED 23 lit
indicates a diagnostic test error. Note that with no
flexible disk installed, LEDs 20, 2I, and 22 should

be lit and LED 23 should be unlit indicating that
diagnostic is at test 7 but drive is not ready.

+5 V ADJUSTMENT

+5 VINDICATOR LEO
+I2V INDICATOR LEO
-5 V INDICATOR LEO

NOTE: FLEXIBLE DISK DRIVE
ASSEMBLY REMOVED
FOR CLARITY.

fC3-

+24 V ADJUSTMENT
+24 V INDICATOR LED

03894-3

Figure 3-5. Power Supply Voltage Indicators

o

62949100 G

3-7

3. Install Micro Plato instructional flexible disk (CDC part
number 76773000 A) in drive unit (procedure 2). This
initiates write/read checks of test 7 (last resident
diagnostic test). Upon successful completion, LED 20 €\
remains lit and functions as a power-on indicator.

4. Remove Micro Plato instructional flexible disk from drive
unit.

5. Verify that power is applied to last peripheral device
connected to parallel interface channel. Note that last
device must be powered on for correct operation of
parallel interface channel as this device provides +5
volts to terminator.

6. Load and execute DIAG Flexible Disk Diagnostics from 1ST
terminal as follows:

NOTE

For FA501-A/B terminals, the DIAG
Flexible Disk Diagnostics only work
with terminals having a 16K memory
option.

NOTE

There are two modes of operation in (^

the flexible disk subsystem that
allow the terminal to load informa-
tion into subsystem memory. One
mode is via DMA operations and the
other mode is via interrupt rou-
tines. Both operating modes are
tested by the DIAG Flexible Disk
Diagnostics.

For terminal log- in or diagnostic
loading problems, refer to the
applicable terminal hardware mainte-
nance manual (see preface for publi-
cation number) .

a. Log into PLATO system by use of procedures outlined in
Information System Terminals II and III manuals (see
Preface for publication numbers) .

b. Select the Flexible Disk Diagnostic found under DIAG.

c. Follow the DIAG instructions for test desired.

3-8 62949100 G

y

r

7. After successful completion of preceding tests, check
that all diagnostic control switches on controller board
are set as required and reinstall front panel of unit
(procedure 3). If Micro Plato instructional flexible
disk (CDC part number 76773000 A) is being used,
additional testing can be performed through use of stored
programs on this disk. Refer to Micro Plato User's
Installation Guide for test information (see preface for
publication number).

o

©

62949100 F 3-9

o

c

(

THEORY OF OPERATION

This section provides a functional description of the five major
elements of the flexible disk subsystem:

• AC Power Entry Panel

• Power Supply

• Backplane

• Flexible Disk Drive (FDD) Assembly

• Controller Board (Primary Units Only)

Also provided are the connector pin assignments for the external
parallel I/O channel and secondary flexible disk unit
interfaces, and the connector pin assignments for the internal
signals of the flexible disk subsystem.

Refer to figure 4-1 for location of the major elements within
the subsystem and to figure 4-2 for a block diagram of the
subsystem configuration.

O

o

BACKPLANE

FLEXIBLE DISK
DRIVE ASSEMBLY

CONTROLLER BOARD
{PRIMARY UNITS ONLY)

NOTE: COVER AND FRONT
PANEL REMOVED
FOR CLARITY.

POWER
SUPPLY

AC POWER
ENTRY PANEL

OSS 27- I

62949100 F

Figure 4-1. Major Elements of Subsystem

4-1

SERIAL

COMMUNICATION

LINE

AC
POWER

AC
POWER

i

60-Hz 663093
50-Hz 663093

1ST
TERMINAL

PARALLEL I/O

AC
POWER

1

SECONDARY
DISK DRIVE

9406
I/O

1---

LINE FILTER
AC CONTROL

50-Hi

AC ENTRY

MODEL ONLY

STEPDOWN
TRANSFORMER

120 VAC
NOMINAL

BACKPLANE

9406
DISK DRIVE

AC/DC
POWER

CONTROL
LOGIC

POWER SUPPLY

±5V+24V +12 V

LINE CLOCK

Figure 4-2. Subsystem Block Diagram

-J

03T97

o

AC POWER ENTRY PANEL

The ac power entry panel contains an RFI line filter and a
detachable ac power cord. A separate ac power entry panel is
used for the 60-Hz and 50-Hz equipments. The 50-Hz panel also
contains a step-down transformer and a 220/240-volt selector
switch. Early versions of both the 60-Hz and 50-Hz panels
contained the primary power circuit breaker. Later versions
have the circuit breaker mounted at the front of the unit.

POWER SUPPLY

The power supply is a switching supply contained on a single PC
card. Input voltage is 120 V ac nominal. The 50-Hz units
require an external step-down transformer (provided by the
50-Hz ac entry panel) to lower the 220-V/240-V ac input voltage
to 120 V. The power supply provides the following nominal dc
output voltages and full-load currents:

O

4-2

62949100 F

r

ft

/

o

• +12 V at 0.45 A

• -5 V at 0.1 A

• +5 V at 5 A

• +24 V at 2 A

The power supply is divided into two basic sections, a +24-V
section, and a logic voltage section for the +12-V, +5-V, and
-5-V output voltages. All dc outputs have over-current
protection and are not damaged by short circuits. The +5-V
output has an over-voltage sensing circuit that shuts off all
outputs when the +5-V output rises between +5.5 V to +6.0 V. No
other outputs have over-voltage protection.

The input ac line voltage is full-wave rectified and is chopped
at a high-frequency rate (25 to 40 kHz) through the primary of
( the input transformer by a switching transistor. The trans-

former steps down the high-frequency ac to the secondary wind-
ings. These ac voltages are then rectified and filtered to
provided the various power supply outputs.

Voltage control is performed in each power supply section by a
regulator IC that compares a sample of the output voltage to an
internal reference voltage. A resulting error difference is
used to control the conduction time of a switching transistor
through an optical coupler. Only the +24-V and +5-V output
voltages are sensed to control the switching transistor pulse
width in their respective power supply section. All other
outputs have 3-pin IC regulators to regulate their output
voltages.

The power supply contains four red board-edge LEDs that indicate
the presence of the +24-V, +12-V, +5-V, and -5-V outputs. Two
adjustment potentiometers are also provided for adjusting the
+24-V and +5-V outputs. Test points on the board edge of the
controller board are to be used when performing the +5-V align-
ment procedure. The +12-V, +5-V, and -5-V test points are
available on the controller board edge.

BACKPLANE

A printed-circuit mother-board backplane provides the internal
signal and power connections for the various modules of the disk
subsystem and provides the external I/O channel interface
connections.

t}

62949100 C 4-3

FLEXIBLE DISK DRIVE (FDD) ASSEMBLY

The flexible disk drive (FDD) assembly is a random-access, ' g^

data-storage device that writes and reads data from a rotating \M
flexible disk. All input/output data and control operations are
performed under microprocessor control from the controller
board. The basic function of the drive assembly is to indicate
to the controller when it is ready for operation, and respond to
controller commands to:

• Receive and generate control signals

• Position the read/write heads to selected tracks

• Write or read data on the flexible disk when selected

Signals received and transmitted by the FDD are shown in
figure 4-3. All signals received by the FDD are gated with Unit
Select so that no stepping, reading, or writing can be performed
on an unselected FDD. Also, all signals generated within the
FDD, except the Ready signal, are gated with Unit Select so that
no signals can be transmitted from an unselected FDD.

Controller Step and Direction commands initiate a track-seek

operation on a selected FDD. The FDD transmits Index pulses as

long as it selected. The selected FDD also transmits a Track 00

signal to the controller whenever the read/write heads are at /i^a

Track 00. W>

Positioning of the carriage-mounted read /write heads is
accomplished by a band-driven stepper motor. Each step command
increments the stepper motor which moves the band. The band
increments the read/write heads one track position for each step
command .

During a write operation, the selected FDD receives Head Select,
Write Enable, Write Data, and Low Current (Track 43 or greater)
signals. If a write fault occurs, a Write Fault signal is
transmitted to the controller. During a read operation, the
selected FDD receives a Head-Load command. The Write Enable
line remains high thereby specifying a read operation and the
FDD transmits Composite Read Data signals to the controller.

A read or write operation begins by placing the read/write heads
in contact with the flexible disk with a Head-Load command at
the desired track. To write on the disk, a Write Enable is sent
by the controller to condition the write logic. The write
current then in the head reverses polarity synchronously with

O

4-4 62949100

r

o

f

the low-to-high transitions of the Write-Data pulses .from the
controller. The current reversals cause magnetic flux reversals
on the desired disk track. Erasure of previously recorded data
is simultaneously accomplished during the writing operation in
addition to a delayed-tunnel erase, which ensures disk
interchangeab il ity .

^liLii^

. -READ DATA

r

READ
LOGIC

* (SEPARATtDj

~ (SEPARATED)
^ -READ DATA

READ.'WRITE
HEADS

(COMPOSITE)
-LOW CURRENT

1

^

WRITE

AND

FAULT

LOGIC

-WRITF DATA

1

-WRITf FNlARlf

^ -WRITE FAlJi^T

-WRITE FAULT

RESET -I

-POR
(POWER-Uf

^ -WRITE PROTECT

,. HEAD LOAD

CONTROL
LOGIC

HEAD SELECT

. . 1

-UNIT SELECT TO

WklTE-PROTECT SENSOR rHOLr } ^*'^^ PROTECT LE1>-»J

HEAD LOAD SOLENOID

TRACK 00 SENSOR <^^$J^*'^| TRACK 00 lEO-^

UNIT 1 OR 2
-DIRECTION OR

4

-STEP IN
-STEP IN OR

-STEP OUT
-LOAD HEAD

READY FROM

DOOR-CLOSED SWITCH OR DISK-IN-PLACE SENSOR

UNIT 1 OR 2
^ -INDEX

DISK TYPE

»A
0B
0C

<po

_ -TRACK '00 ■

STEPPING

MOTOR

l-tNDEX/SEC

TOR !

lENSOR

flNDEX

j'^lfsj^*! INDEX/SECTOR LED'S ^

03856-1

o

i.

Figure 4-3. Drive Assembly Functional Block Diagram

62949100 F

4-5

Ito read from the flexible disk, magnetized bits in the format of

the pre-recorded data are sensed by the read/write heads. This

signal is amplified, digitized, and transmitted to the
controller.

Refer to the 9406 Flexible Disk Drive Assembly Hardware Mainte-
nance manual for additional information (see preface for publi-
cation number) .

CONTROLLER BOARD (PRIMARY UNITS ONLY)

The controller board is present only in the primary units. A
single controller board provides control and directs all
operations of both a primary and optional secondary unit. This
is accomplished by interfacing the controller board to both 9406
Disk Drive assemblies (primary and secondary) connected in
parallel via an external 50 -pin signal cable.

Large-scale integrated circuits (LSI) are used in all major
areas of the controller's operation, ©lis includes:

• A Z80A microprocessor clocked at 4 MHz.

• A 9517A-4 direct-memory-access (DMA) controller.

• A 1791A-02 flexible-disk controller (FDC).

• Two 2716 (2K by 8-bit) eraseable programmable read-only
memory s (EPROM) .

• A Z80 Counter/timer circuit (CTC) .

• A 951 9A interrupt controller.

• 16K by 8-bit bytes of random access memory (RAM). IC
sockets are available for expansion to 64K by 8-bits for
the FA501-A/B.

• 64K by 8-bit bytes of random access memory (RAM) for the
PA501-C/D.

• Three 74LS374 8-bit data latches for I/O data, status,
and commands .

The controller board also includes eight switches that can be
read by the microprocessor for control and option-available
information, a device address strap for the PLATO parallel I/O
channel, a master reset switch that provides its status to the
control program, and four LEDs that provide visual status
indications .

A detailed block diagram of the controller board is shown in
figure 4-4. The following paragraphs describe the major logic
circuits. Refer to the applicable vendor manuals for details of
operation as required.

4-6 62949100 G

O

'o

o

(

6

O

*-•

tO<N

>*

E O D-

2 E o

OS W —

X

a: t
a 00

<

is

»£

to t-

u-i

X

u

O A U

0,

O^

f

<

ss

o m

to UL

QO

♦J

« w —

2

•J

E O fo

2 w ^

£

w ac
CO to

CC 1
Q <M

<

CE <

Sg

<

ft

OH
w

B

am

>•

SI

to

o: 1

a "N

§

m

"

lA

o

DO

t

s

us

<

OS

>*
tf

-So:

< EJ •-<
O CQ tt

m

'

s;

bl

i

5l

*■

2|

s

< in

S < i-t

o< w

HU

zo
o o

"*

<: .-. 1-1
ce 3: u

U (A U

s «

o

, T

■■'•■ ■""

«

CO

» REG

SELECT

1/0

rs

s

o Pw

a* a:

z

f ID ^R

u

0)

<

1

i «s

o u

M Q

i: o^H

■" ,

Iki
en

g

GQ

W

OS

o

(0

'

8

t- >< m
u oi vy
Id O u
« X u

sis

■

^

£ -^

s o

t* OS m

W H 3

> ZOO

w o

to C<
CO u
U Cm
PS tb

a 3

o w

Z D

8"

m

<

.

■

g

>

05

1

WW

to a

Q
<

,g

O W
K to
EJ W

Oh

► Jlt-S

OtAZ

a — =

E
ns

tji

■H

Q

A.;

V

o

rH
CO

•b
u
la
o

CQ

O

c
o
u

D

r

01

t)

62949100 G

4-7

Z80A MICROPROCESSOR

A Z80A microprocessor is used as the major control element of 1^
the module. The Z80 provides three major buses (16-bit address
bus, 8-bit bi-directional data bus, 13-line control bus); 158
different instructions; 208 bits of read/write memory; two sets
of data, control, and address registers; an arithmetic and logic
unit (ALU); and necessary instruction decode and control logic.

As each instruction is read from memory, it is placed in an
instruction register and decoded. The internal control logic
performs this function and then generates all the necessary
control signals to read/write data from or to the registers,
controls the ALU, and provides all required external control
signals.

All instructions are executed by stepping through a specific
series of basic control operations applicable to a given
instruction.

Each basic control operation - such as OP code fetch, memory

read, memory write, etc. - takes from three to six clock periods

to complete and may be lengthened to synchronize the CPU to the

speed of external devices. The additional clock periods are

termed wait states and increase the total instruction execution /^

time accordingly. The CPU examines the Wait line during T2 (and "^

every subsequent TW) of each machine cycle and adds in a wait

state of one clock period if the Wait signal is active.

Accessing RAM memory on the controller board does not require
any addition of wait states. The EPROM memory, used only for
the initial power-on diagnostics and autoload, requires the
addition of one wait state for each memory reference. The 1791A
flexible disk controller requires one wait state for each
reference made to it by the Z80. The Write Fault Reset to the
9406 Flexible Disk Drive assembly requires one wait state.

9517A-4 DIRECT-MEMORY- ACCESS (DMA) CONTROLLER

The 9517A-4 direct-memory-access (DMA) controller is a periph-
eral interface IC that allows direct memory access to the sub-
system RAM. Four independent DMA channels are provided. Each
channel is designed to enable an external device to transfer
information to or from the subsystem memory. In the flexible
disk subsystem design, however, only three channels are wired
for external device use. Channels 1 and 3 are both used by the
1791 flexible disk controller IC, and channel 2 is used by the 'gy,
PLATO parallel I/O channel. Channel is not used. Ij^

4-8

62949100

6

(

^ separate internal registers are provided in each channel for

mode control, current address, base address, current word count,
and base word count.

6

o

1791A-02 FLEXIBLE DISK CONTROLLER (FDC)

The 1791A-02 flexible disk controller (FDC) performs the func-
tions of a flexible disk formatter and controller in a single
integrated circuit. The FDC controls both single-density and
double-density formatting. The FDC provides a 16-bit cyclic
redundancy check (CRC) with the polynominal; G(X) = Xl6 +
Xl2 4. x5 + 1. The IC is designed for bidirectional one's-
complemented data transfers. Therefore, all commands sent to
the FDC, and status read from the FDC, must be transmitted and
received by the Z80 as one's-complemented data. Data is comple-
mented when written on the flexible disk and complemented when
read off the flexible disk. Therefore, true data written to the
FDC is also read from the FDC as true data.

It is possible to read and write to/from the FDC on a byte-by-
byte basis for single-density storage. However, to operate in
double density it is necessary to use the 9517A-02 EMA con-
troller to maintain the proper data rate for flexible disk
read/write operations.

2716 ERASABLE PROGRAMMABLE READ-ONLY MEMORY (EPROM)

The 2716 EPROM is a 16 384-bit (2K by 8-bit) ultraviolet
erasable and electrically programmable read-only memory. The
read access time for the IC is 450 ns. The standard subsystem
EPROMs uses memory addresses OOOO^g through OFFFis.

The stored program in the EPROMs provides subsystem diagnostics
that include LED testing, ROM checksum, LSI device testing,
memory testing, disk read/write testing, autoload, and initial
PLATO parallel I/O channel interfacing with the host terminal.

V 62949100 F 4-9

Z80 COUNTER/TIMER CIRCUIT (CTC)

The Z80 counter/timer circuit is a programmable IC with four
8-bit internal independent channels that provide counting and
timing functions under control of the Z80 microprocessor. The
Z80 can configure the CTC channels to operate under various
modes and conditions as required. In either timer or counter
mode, an 8-bit, Z80-readable down-counter indicates the number
of counts-to-go until zero. Interrupts can be programmed to
occur on the zero count of any channel. The interrupt logic
provides automatic interrupt vectoring.

O

All four of the counter timer circuits have external enables
that can be selected by the Z80. Three of the counters have
count-zero outputs. Two of the outputs are wired to the inputs
of two of the other counters. This provides the ability to
cascade the network into two 8-bit counters or essentially one
16-bit counter for each two CTCs used. Each of the CTCs used as
an enable to one of the other has an external logic signal wired
to its own input (figure 4-5). One external input is the
Head-Down-Load (HDL) signal that indicates the disk was
instructed to lower its read/write head. The counters can then
be programmed to time out the mechanical delay that will take
place in the 9406 drive (approximately 40 milliseconds). The
zero-count output is sent to the 1791 flexible disk controller
IC as a status bit. This status input means that the read/write
head should be on the disk surface. This status bit is called
Head-Load Timing (HLT).

,4^

HLT
INPUT

1791

FLEXIBLE

DISK

CONTROLLER

IC

HLO

CTCO ZERO COUNT

ENABLE COUNTING
4- MHz CLOCK

COUNT CTCO
ZERO COUNTS

CTCO

74LS74

CTCI

ONE HALF OF THE CTC
INTEGRATED CIRCUIT

HEADLOAD TIMING (HLT)

Figure 4-5. External Wiring of the CTC for Head-Load Timing

6^

4-10

62949100

(

6

The other two CTCs of the integrated circuit are wired to allow
them to be used for timing as a real-time clock. There is a
circuit in the power supply that generates a pulse for every
period of line voltage that occurs. This pulse is wired to the
input of one of the CTCs (CTC2). The output of this CTC (CTC2)
is wired as the input of the fourth CTC (CTCS). Together, these
two CTCs provide a programmable down-counter 16 bits long
(figure 4-6) .

CTCE ZERO COUNTS

60-Hz/50-Hz LINE CLOCK

POWER
SUPPLY

COUNT
LINE CLOCKS

CTC2

COUNT CTC2
ZERO COUNTS

CTC3

ONE HALF OF THE CTC
INTEGRATED CIRCUIT

03800

Figure 4-6. External Wiring of the CTC for Real-Time Clock

Note that it is possible to use the four CTC circuits in the CTC
IC as four distinct timers by ignoring the input enables
(selected only by program control) and use the four CTCs to
count down the 4-MHz clock input to the IC.

O

9519 INTERRUPT CONTROLLER

The 9519 interrupt controller can manage up to eight maskable
interrupt request inputs, resolve priorities, and supply up to
four bytes of programmable response for each interrupt. The
controller board only uses seven of these interrupts. They are;

• IREQ7 Not Used

• IREQ6 Line Clock

• IREQ5 DMA End of Processes

• IREQ4 1791 FDC Interrupt

• IREQ3 Parallel I/O Data Out (to the terminal)

• IREQ2 Parallel I/O Data In (from the terminal)

• IREQl Read Status (to the terminal)

• IREQO Write Command (from the terminal)

|>

V.

The interrupt network is shown in block diagram form in
figure 4-7.

62949100

4-11

LINE CLOCK"

yEOP

PARALLEL

I/O
CHANNEL
SIGNALS

-DATA OUT
-DATA IN -
-STATUS —

-INTERRUPT

-COMMAND

@-

9519
INTERRUPT
CONTROLLER

-fc.

^

IREQ6
IREQ 5
IREQ4
I REQ 3
I REQ 2
I REQ I
I REQ
El

o

El lii. INTERRUPT

CTC

03801

Figure 4-7. Flexible Disk Interrupt Network

EXTERNAL INTERFACE PIN ASSIGNMENTS

Tables 4-1 and 4-2 list the external interface pin assignments
for the parallel I/O channel and secondary drive unit channel,
respectively. Both of the interfaces use standard TTL-to-TTL
circuits and logic levels. For external signal definitions,
refer to the applicable hardware maintenance manual listed in
the preface.

INTERNAL CONNECTOR PIN ASSIGNMENTS

Figure 4-8 shows the internal connector pin assignments for the
flexible disk subsystem. For signal definitions, refer to the
9406 Flexible Disk Drive Hardware Maintenance Manual (publication
number is listed in the preface).

o

4-12

62949100 F

(

6

TABLE 4-1. PARALLEL I/O CHANNEL PIN ASSIGNMENTS

6

o

1 Si

gnal

1 In/Out

1 Active
1 Level

1

1 Pin

Number |

I Data 20

1 Both

1 High

J6,

J7-15 1

1 Data 2l

1 Both

1 High

J6,

J7-16 1

1 Data 22

1 Both

High

J6,

J7-17 1

1 Data 23

1 Both

High

J6,

J7-18 1

1 Data 24

t Both

High

36,

J7-21 1

1 Data 25

Both

High

36,

J7-22 1

1 Data 26

Both

High

36,

J7-23 1

1 Data 27

Both

High

36,

J7-24 1

1 +5 V (Terminator

only)

36,

J7-13 1

1 Address 20

In

High

36,

J7-2 1

1 Address 2l

In

High

36,

J7-3 1

1 Address 22

In

High

36,

J7-4 1

1 1

1 Address 23

In

High

36,

J7-5 1

1 Address 2^

In

High

36,

J7-6 1

1 Not Used (in

this

device)

36,

J7-7 1

1 Not Used (in

this

device)

36,

J7-9 1

1 -External Write

In

Low

36,

J7-8 1

1 -External Read

1

In

Low

36,

J7-10 1

1 1
1 -External Interrupt

Out

Low 1

36,

J7-12 1

1 Not Used (in

this

device) I

■1

36,

J7-11 1

1 Ground

1

36,

J7-1 1

1 Ground

36,

J7-14 1

1 Ground

36,

J7-19 1

1 Ground

36,

J7-20 1

1 Ground

36,

J7-25 1

62949100 C

4-13

TABLE 4-2. SECONDARY DRIVE

UNIT CHANNEL PIN ASSIGNMENTS

Signal

In/Out

Active
Level

Pin Number*

-Read Data Composite

In

Low

J5-2

-Head Load

Out

Low

J5-4

-Track 00

In

Low

J5-6

-Index

In

Low

J5-8

-Low Write Current

Out

Low

J5-10

-Step

Out

Low

J5-12

-Direction (Increase)

Out

Low

J5-14

-Write Enable

Out

Low

J5-16

-Write Data

Out

Low

J5-31

-Unit Select 1

Out

Low

J5-33

-Unit Select 2

Out

Low

J5-29

-Unit Ready Status 1

In

Low

J5-50

-Unit Ready Status 2

In

Low

J5-48

-Write Protect

In

Low

J5-42

-Head Select (low = head 1;
high = head 0)

Out

Low

J5-40

-Write Fault

In

Low

J5-38

-Write Fault Reset

Out

Low

J5-36

-Diskette Type (Two Sided)

In

Low

J5-34

*Pins 1, 3, 5, 1, 9, 11, 13, 15, 17, 18, 20, 22, 24, 26, 28,
30, 32, 35, 37, 39, 41, 43, 45, 47, and 49 are at logic
ground; pins 19, 21, 23, 25, 27, 44, and 46 are open.

4-14

62949100 F

(

6

AC ENIRY
6630331 B 60 M
efi3093l9 iD H2

6

03932

HOT

m^

PI

JI

13

13

fOWER SUPPLY

9BKD
90446140

12

12

OR

lAFD

90446443

U

li

15

lb

Id

ID

I

• 1

oc

«2<V

*24V

»24»

BUD

SUP

swo

1

2

f
2

3

3

BtCHPlANE

3(110

8(l«6143

lliv_

CHtmin nut 7F^

cwwBCi Dtr< ; i

cHMnii nu ?'

CrnWHEi DMA 2 3

CHABWil DATA 2'

■TEB«IHAl IKTFIHIIPT

CHAHHEl DATA 25

-Be nm n

CHAltHEL OAU 26

•w uwi! mwi

CHAWKtl DATA 27

-HP IMK Pllisr

-GHAMIil till It

-ac UHII KiAIlt 7

-CMAWMfl UfAn

■K *mi m\w.

zuma iwuSiT

-DP Disurm itPF

CHAIWEl ADDHiSS 21

-DP WITt fAUir

CHANHil AnBBIW 72

■ DC n>t BtAO

CHAHWEl ADOBESS 23

-DC »aiTE lAliil HFSfl

CHAKMil ADnHfS; H

- no UlilTE D>T»

I m^ ?i»(:i

-DP IIHIT SELECT 1

-DC 10» UBITE CUB

^DD »RITE ENAeiE

-m DIBEITiOl,

LINE STUC

SHD

CONTROLIEB
9BED

9e<4ei2<

Figure 4-8. Internal Connector Pin Assignments

O

62949100 G

4-15
A

o

o

(

DIAGRAMS

This section contains logic and schematic diagrams for the con-
troller board {9BED), power supply {9BKD), backplane (9BMD), and
ac power wiring of the flexible disk subsystem. For logic dia-
grams on the drive unit, refer to the 9406 Flexible Disk Drive
Hardware Maintenance Manual (publication number is listed in the
preface).

d^

ti

(^ 62949100 5_1

N

n

^'W%

\

^

3S8

^S
*?

m J

X d

<C <0

^ <.•«

1 <: -r

=c*

< <

< ^

!_<<

<<

<C aj

^li'^

<•«;

aaAa

S =!

^^

-Hfc-

S s:

n =

S ■: =

:5 s

;:5 s

S . -, 3

■aF

S S g g g

...J I i I I

"f :;:; s is as isss =

"SB^j-sS'-is Ms S"*=!a

Si^ii^isi: §: 1=1=2

2S-„.;riS5s= K5 s=s=-

|fcesg||i|5 II liii-

rf" S"

<1<^ <1 <1<^

J-8 S

m

H — «

§-§

o-r,

.£ Q

S-S

g_|l B

B-«

iSsQ

•lies

;sgS3

L.HI

iSa

^SS:

■I -I A

a

lit
o

2*
4

<
o
u

S

UJ

X

b5

00
lO
CM
(O

*?

o

IS?^

E§ S

C9

w 0»

82

O 1

«5

I.

i.

SSSj

e e S 3 i

\u

JH

i

N?

tfT

^ai

fm

er

ffi

Ti^S

^FPT

5-2

62949100 J

«

«

♦n UK;

-CD DOS

■oo; <ia>

003 ©■

«oi i(5|>-

•MORESS emsiE

;4LS04

Em

OK <ij>-

ic-UUI

, 1436! F

M, Q 7«t»°«» «{«

om (Ij>-

-«E«ORr 11! lit

JLb

Lt

003 (m)-

00} <!«>-

004 <1^

-tun I

*\/t REOUEST 8

012 <J!)"

-wt stuci

is 0-

r

-CD 001 002 0)2

CO

If)

CVJ

Is

§ 2

10

z
<

o
<
o
u

i

UJ

X

o

to

■(D 001 009 012 013 014,
015

-40DIIESS tmBLE

-Q3 Ml 004

-l/t HEOUEST

-1,/C BEH

-1/0 imti

— <l) 003
-<i) 003
— (£} 003

— (D Ml 004
— QD 001

^

74S04
CIO

l!ili«!I! (0„4 I

I

weii-3 lit I

CROSS f\/v\
REF WO UW

u

(D

62949100 J

5-3 •

o

5-4

62949100 J

r

6

o

cs

n

■.5V .

— VXr—

( PULL-UP I

_(^ 00_8,00?i

iu.

(fUU-UP «)

-<S> m.oio.

01}, 014,

•" 00

741SS4

et4E

(PuiL-oP g)

-(^ 004,011.

-(^ nO.MI DO

003 <T^

DCO (T) '° ■^ ' i^^'"

D03 (B§>-

003 ^C)-

74504

m

2t5

214

®-

ill 15

RGTR

74LS37:
013

>fr

>C «I4I

z —

» 74S74

M 74S74

y->C E'B

74S04
kl3B

,, i?N

(
74S00

oi;o

74S0C iJL

onc

t

74SGg
DI2A

t

741SI0
01 4C

V 1?

74SD0 bJ
0120

ti oec

W-T

741SD0
084

,_lt^

, 741SO0

raLSO^i^

a

74LS08

f-TT

74SI0 t>J.
07C

t

74SI0
078

t

74SID

476

(

74SI0
>7C

T_2M

a

MLSOe
EIIA

-(V) 010

•lEIIOIiy (DDOtSS SELECT

r

■® 003,014

1014 FOR BOED-2

^

74S20
Alio

HliC,47,A6 ^£i? . ,

VW =Zi; C*0 005.006

5 6 ^^

RI0*,4T,D6 .,,

CM
(0

SO
i«7>

is

-(A^ ooi toe

-O 006

—WV— ^S^-^ .(^ 006

R!iD,4T,A6 _Hic 5 . .

-wi- 5i^-i CM> »M

B 7 ^— ^

RllB^47jA6___jjsj_

4 3

-(»5> 105

MLSiQ.^ -POM SELECT 2 gj^ ^^,,^,

DIIA

74LSZ0 ^° -TOMSElfCT . ^ gg^_^

8

I

a
til

<
a:

(9

z

UJ

X

u

^9

o

i^EPWD 092

62949100 J

5-5

*amit il»}*>

«IEMII« «W»tK SUtCT

(M

«

^ mm
ao«,«io.ei2

•os.m

J-^

(A

00

in

1

(M

u>

)»>

't

o'*"

8

1°

iJ

cd

l!^

§ ^

mil

i_

o

Ul

A

3
<

o

Z

Ui

X

o

<«) «tj

^W

^^^

o

<U) 000 010

oc; 004

004 012

000,004,010

000,002 ,OO4,OI0/H2

002

012

o

jyifiBMtL.

oi, ia*""° °"'

<2>

♦DmBUS!'*!'

2l

jr~;

?? -"

2j:

80 »->

Er

t r,«.

1741S245
J "I,

_:==_£_

— =?

— X

2 >» ' 5 I\

tnu 2'-»i'

■(g) w. wen 1. 112 013

U

CROSS

003

O

5-6

62949100 J

CM

o *

M

002 <Ag)-

ooo (Ty

(PULL-UP e)

-gff"

010 ®-

- WRITE FAULT RESET

-ROM SELECT 2

-ROM SELECT I

003 (m)-
012 I^DgV-

■ SELECT CONTROLLER

003 (bb)-

003 {^-

003 ^y)-

-*i» BEQUEST B

001 (ae>

, DATA BUS 2°— » 2^

74LSI4 ■

llj74L520
H)4B

IOk HI4B

iai,„

,7«ILS!I2
'' F14B
OK

,aiL

£12

-W I T (^ (J,

_lj, -^74LS1I2

^iM

. 74LS02
£j& CI2B

74LS04
CI40

-^74LS04

-^> 000,010,
— 0I2-.0I4

J3b

74LS74
>C GI3B
R

iS^ S.

f — 'i^74LS04
EI4E

74LS0O^

EI3C

- CONTROLLER READ

-(g> 009

^?4LS04

■ CONTROLLER WRITE

-(mf) 009

-^Bj) 014

-@) 012

XCVR I

^ 2! —*

006 <EJ>M

MEMORr OATA 2"

2° ^

g'» — >

.21.

,4-

-^ 2?

-20-

mmmmmm

MEMORY DATA 2'

|0*2'

KE) 006

001 <T>

000 (ay
014 ^t)-

014 ^v)-

-MEMORY READ

001 ®-^^et

000 (7),-*°»"s ^Moa.^

014 (^

i.

CO

in
pj

. t

o
o

8 S

o
m

<

O

!5

s
u
I
u

CROSS -^^^
REf WO U04

o

62949100 J

5-7

oaa <1^

♦«M« !'-»2'*

(Tr>-

♦5¥

L

v-EI

_IS_

I03«

SI2

Ki

121

M

32

16 «J«*'

s teooo

10

-4-

\3:

002 <7^

■i^

1024

512

2S6

IZS

E4

32

It «20t7

iOBgg

31

2716

— 2r>

-jrv

-JlPv

003 Qv)

*« *0D« 2''-»-2*,

\i

■C2:

«

-ms I

062 (H>— tsLioamL

7^

.tip.

-6-

J -» Y
.BIJ2
C2D' 4036

I3tn

C2C- 1024
C2D. 512

C)D'

"OT 8

t20- 256
C2Dfl2!

64 «lE3e3

Jiooiioa

16

W- 1
TO 1

i *..C3

n

A

f.f

^

4tlG

3D t1

•

UO t2«

1

MS I2B

ir

m »3 »f

>30 »4

MO «5« >F

>at >56 IT

1311 tt i rl

-5V

00

in

CM

o

m
w

s*
<

<
Q

t-

Z

UJ

I
u

o

jIN

-C"

J^ -HIEIOOV OiT» 2°*2^

i<ij> 004

u

CO

^?%% 005 I

5-8

62949100 J

r

o

003 ©i

♦II llODR 2" -* J^

OD'. (ny

w

o

002 (wy-

n

002 (Tn)-

-»AS i

♦S«
k

-J*

!■ ■ 4098

■ MO- - 1024
155: -512
TUT- 256
ran. 126
CIJ.. 64 »163J3

^-£

Clfr-'

.ng . 32 ioboiio
fnc. !6

ttb:- 2

I. -ti

JS>

»--f

\75

\21.

Is?:

MS

li^

tl

1 t

t2C
CMj

C20-
CM;
C20;
C7C-
CID'
CIO-
cTff

IL

CID'

ma

819?
4096
2048
1024
512
256
128
E4 AI83B3

h" mm

J + C3
V ■

o

•<E>

*M(»mi DUA 20— ► 2'

A

nr

4116

m 51

• 3D

130

C2A

C5t

TsT"

HP C6

JJ6

2

"IT-

A

4116

*30 81

430 824 tf

»3C 828

430 83

430 84

430 854
430 858

Tie TT

<S

.C7D- -11124

■raE+512

U-t>>

i^

■8192
t?0+4096
Tit- -2046

Tmc.

C1D--8
T1ir-4
■TO-!
^■1

C2y-25E
126

™ -32 IBiii

16 ■

t .; C2

" -- C3

t -- f

2'
2^^

A

i^

OMEII

4116

MO 01

AF

430 1124 AF

430 D?g <F

430 03

430 04
430 D5A

_£L

IT

"0 058 AF

^6

u

m

^
^

8<

00

in

o

Ui
(!)

<

o

<

CROSS rtnc
REFWO 006

62949100 J

5-9

^ m

no 017

<iii> 013

4D «13

4l) M9

ii

00

tf)

CJ>

o
o

s9

o

(O
0>

<

O
<

Q

<
UJ

I
o

^9

o

%J

m^

ifUlL-ttP »1

M.(r>iiAJBL

r-

I :

— OGI-e El-llo—
—061-5 '

— 061-4
— 61-3

-061-J

-OEI-I

I WT llStO I

■HI>T> jtW

-^j} 015

u

007

O

♦ 5-10

62949100 J

«

fO

tt

009 ^F)-

«L0« miTE CUDIIENT

013 ©r

-(SINGLE OENSI T

Jn

T41SD4
CI4B

(

, I . i;4isn

* 4, !- 0I4B

Li!74lS04{i

HI 20

OOj (Eg) (^"tL-UP)

0,2 (JH) (fHU-lfC)

ODD

too

©=^

18 «H2

> CLOCK

015 d?)-

015 (CB>

016 dD-

-COIfOSITE 0>T»

015 (!.>— ^

-OCll-t
-0 611-7

-ooii-g
-oeii-10

-OF4-4

-Of 4-10
-OF4-I3

BI2-I20-

f4-S O— O-

H

O 61 1-2
012-14
F4-11

k ll,F2

CIO. .047.20i;.F2l

016 (|f>
016 <2e>

C7.tl»ciF.M,F3

fcmi

E2

JTXL

■HI' HZ
F3

— V'

CO.} 2.2K.
= 3SV,F4j,

■>» WtZ * 4 12

IWPER 6-
F3

♦5»
J

-® 000

-© ms

D07
OtS

-<|D OOB

-dD 010

SU,
CO

in

Is

8 12

CD
9)

s
<
a:

o

<

z

ki

X

o

CO

00

o
o

CROSS nrxa

u

CD

62949100 J

5-11 •

N

n

<E[> on

^cd) nin

IIJQ

00
ID
CM

*o

Ifl
C9

o

o

CD

o>

<
<

<
2

UJ

X

o

CO

^1

6

BOIIIDI

om 01?
mt
oni
on/ 010

ra.

■^llt Ml> (15) 007

u

WEf NO PQj

Q

5-12

62949100 J

(

6

N

o

M

00* ^F>
009 <E[>-

-tBITi f>Ult/SEP>li>TOII til

OB, ® aljIT^ "ULT

■-^ ♦Ml It BUTE
eos fe) — ^

t

74LS03
KtlC

tZF^

»12ll,lll«.Jt2 f

(

MLSOZ

-(t^ tIJ.IIS

o

Btf MO Ul U

62949100 J

5-13

«M

n

lie
lit

-TE/»W

JI-2S ^. ♦CII«K t«T» 3

ji-;3 vC*tmK o«T» ;8

jFIT

^>^

J MS

^ywm un i'

^ymn wh ?;

014 (g)-
013 ^V>-

- mtP MTA OUT REG

-TM

Jljr

0,0 <c5) — -P'T* ?\)i„

-OUTPUT lAl STATUS

-TOS

10 Kl — ■ 1

013 <Bl)—

-STATUS

( K

1
74LS0O
G3C

8 1?

1

741S04
H7F

010 ^^sV—

-, -Tl

4 K;

< -D«T« III

si:

7<LSI0

j -COWAIID

S 1,

014 <5)-

-READMTA IN REC

003 d^

•HlATAjH-^j'

1-^

00

«n

CM
(0

o

u

CD
A

i

3
u

X

o

El

u

assjui.

on

O

5-14

62949100 J

CM

M

OOJ @

. DATA 2°-

003 ®"

ADOR zO--zli

-I/O REQUEST B

-MI8

003 <EG> „,.„ „

000
000

. (?/? A pj.pCK

■ RESET

010 ^Cx)-i

TIMER IMTERRUPT ENABLE

009 <CF)-ii

007 ?BT>-ii

002 <AF>-

004 (^y

003 {aW>-^

001 (K)-

0O4 ^N>-^

010 ^t)-

010 <cuV

013 ^X)-

001 ^^-^

002 <D "■"■-'-"'' °'

>^X

2°

\_si

n

' DATA

n — '

i^i.

USI

COUNTER /TIMER

ZBOA CTC

HI

CHANNEL SEL

-iSji CHIP SEL
-!^ l/OREQ
*" MEM CTC I
■6^ REAO/SHTE
CLK
'^N RESET

INTERRUPT CONTROL

INTRPT ENBL IN INTRPT REO

INTRPT ENBL OUT

CHANNEL

CNT/ENBL CHO CMT

CHANNEL I
CNT/ENBL CHI CNT

CHANNEL 2
CNT/ENBL CH2 CNT

CHANNEL 3
CNT/ENBL

"U"

» HEAD LOAD TIMING

-^m) 001

-<»> 009

<5e) 010

^DF^ 000,001
■^) 004,009

^r) 003

pL) 013

004, S07

^5^ 001,013

013

, — V . UNIT ADDR lA)

3

t

v4

t

7406 ■
JBA

^2

-UNIT SELECT 2

VVJ8-43

<EC>

CI46

-UNIT SELECT 1

f

TTL/fr

V

.6

VVJ8-4I

00

if)

CM

C9

12

o

o

UJ
CD
0>

<

o

■<

CROSS 1^ f o
REf NO U I g

u

ea

62949100 J

5-15

•12 ®^

-letD I Al VECTW

HI! ^ -im IMDICATOB

CM

■HI«TA 2»->2'

012 (dS>-

-MfflOISIt STATUS

Deo (ry

HIAMUAL ttStT

tl/H KADY

♦DISH COKTBOUiB READY

■HIWIT 1 BEADY

'HWIT I RCAOY

-CWCLi SI Dtp

012 ^3)-

-IIUIl aftBATION SIITCH

«

2'

/^ —

Jjbt

■i 74LSH
^* tlOA

tt±R

/V

741S1M
Ft 1

x-^;

IT F

4r

IKT« I

741S374 I

AlO

♦5V

ll7A.I0k.At

I — — vw— —

II7C.IOk.A6
VA

lYH.IOk.At

)I7E.I0«,»
— -VS^

■TC.IOA.At
— W »

f2
fl

^omn r

MIS2M

no

-TOS

-(n) III

^

"mT

- vIO

-Tt»ll»AL imnwupi

^>-

11-20

-IC

♦OLOCA tWAOU

im comuft

♦siiisit tmsnr

tun IT adI

oSrf/i

/if

CII3
All

^.

//

a^

ni

AI2

e

< lED 2

00

in

CM

o

si

b

Cd

Q
hi
ID

<n

z
<

<
o

z

u

X

o

ImL-

u

Q

CROSS ^\a «

o

• 5-16

62949100 J

-BUS ACKN0WLED6E

-PHK I

CODER
T4LS4S

S

002 ^1^

000 (±y^

010 ^ctV-

»LSO»

J5C

013 <5x)-!-

BLOCK ENABLE

012 ^k)-

-INPUT I/O COMMAND/DATA

010 (cu)-^

-ili|74LS04^
J SB

r

X

TtlSOOfiS
iMB

N

012 <oh:

-OUTPUT I/O DATA

M'1 INPUT tm SeED-3

.J

Jii,

MLSOe
J2D

- C PACK Z

- C PACK 3

004
004

-®

_u2iir

jiL

CD

>C FSB

.X see BEQUEST

-®

. r4LS74
i>C J3A

.labf

^741574
" J3B

13j,

i

74LS04

J5F

WLSOO
J4D

.^±

74LSoep-

J2B

6 - READ DATA IN REG

1 7- 74LSI0 ^

_aci

74LS0e
J2C

.6 - LOAD DATA OUT REG

001 (ly

-MEMORY READ

8

74LS0O

J4A

^

004 <g?) • "° "^"""^ °
I READ B

004 (ejy^

74LS00 ki-
EI3A

i_t

WLSSO
G12A

0!0 (H)-

-6IHT

#-^

74S04

G7S

-0 — t

s

74L50S
KI!A

^RI2J
>IOk
r JI2

-®

-©

-OD

-®

-©

00

w

CO

o
si

C9

to
ex
■1 (^

8 2

o

UJ
CO
0>

<

<
o

o

s

Ul

X

u

m

m

I jjj /0 v ««t»iiiiT mmsi una
[_ _ M-l IWUT fw Mtc-;

I

I

.J

62949100 J

5-16.1

git (^

0,, QB imsEJL

,„ <® — aiiiJSL

(„ (® dUJUSIl.

Ml ®>-

*WHZ *4im

-KSET

B

« FI2-3
US-}

o tt-n

-o M-J
_0 1(3-5

Co 11
c;

O 87-! 3
O Kl-S

-•— OH5-«
I— OHS-S

112-1 O— f-
J6-2 0-4
IM-4 o— I

H5-6 O-

-d?) US

-(CR) IDS

00

<0

bO
„0>

o

si

Cd

8 2

o

UJ

m

S

i

<
S

UJ

X

El.

m (O) fflkSJL

-oM-ia

HS-I O-

.-COFOSITE D(T«

-(n) HI. on

REFNO 015

• 5-16.2

62949100 J

010 <a>-

N

oo« <«)-

5,3 ^ *}|Ki|,{ K)iS\ri

m

>— ^^A« — f— -vw

♦5V

1)29

It

Jt4

A»S

IBEO-2

id fia

EI!7«tS74

-m»f

r«27,iii.mi

' VIA

(3l.2tt R32,g2B

3 1

m,' " I

lOliJVn •34 . 2 1

«s 1 M lot ; *"

I T ' «I0 ' 3

03
|2H2t07

mi

M, ® J4U4IL.

1

74LS««
Kt3B

VU-

JOif

741S08
F13C

-© DBS

v5_

kaze

E2.2K

[ El

.Jit,!

if* El*

814.3 4eK.II.FI
-AW

-® 008

{1129

; :2.2k

" lll5.3.4»li,l«,F1
— — vwv

J^e

i*>B mi*

ii£«

Jin I

!) 74SHI
11 2B

1
14011

t

7400

I113»

-^

t ^74123
il4t

t I39,»

IS 114

X cm

it T •'"'

•2uF

a3t.su.iu

n

M£i

CI12
IStliF

m

T 16 114

> T4I23
1141

7400
M3C

» @ 000

030
vlOt

:;'» :t^04

<" 047

20i
lll8.l.lt.l<.G2| El

CS.I300uF.2«.
^1-

•*■ lOOV.Bl

-COIPOSITE OtTt

00

in
jcn

C9

o

CM

O
UJ
09
(J)

s*
<

o

<

o
o

Ul

X

o

to

o

si

EL.

-® 008.009

016

V

62949100 J

o

5-17

^ 9'Sl9t'P'06m

5-18

62949100

r
6

o

000 ©-

000 (J)^

CI3
Z:.0033
tOOOV
JU

N

o

0112 (T)-

CIII4.fi

— w—

CRt5.FI
— H —

CRI6.EI
►(

CRW.EI
M

CI4..33,IDDV.I0».F2

-^k .

CIS. 300 .2SDV,

>II24

<4?0k , ,

cms,

II — «vW * w

1/2»,F3 IB5B15,
III.F3

I126.I.3.1./2I,F!
I I Vs/V~

IH3.4-3.9r.I0SF2

tee. 100, 21. E5

CRZO.INSelS.BO

vLcie fA 510101
470

R2S

rooo

E3 Clfi.OOl, 15 p

R30.I.3K.F4

tCR19
F3

4 If 'KOM1 100
OS

2N9I0S
F4

CR2I.INSBI0

•!■ '

104.05

'■^' r.H 6io!6in:

1129,51. .51. IK F54*

R3I,47.1/2»,F5

R32.4.7KF6

II — vw — ■ — I M

■ 10»100S,F6

Cfl22

^• —

2N2222 V
F5

CR35,D7
— W

CR2e,

* — w —

,2CR2e.mi2i,3«,Ee

-1 0*10
FO

■^\-r

L4

jrm.

09

C25.470.-I0*«

F8*

L5f9

CR29.IIRe2l.3<

N

r/)ISI9ll8l7

C2e

■T 5000
12V
FB

' i > R33

-* J 1.3k

J"

020
vL270
71—10+10011

EID

-5VR
3SGA -
VRI.OIO

tdri

rr^

C«2^D12 -V
«E0 -^

EO /^'

C23
vL^70
"-IO*IO0«
,010

©■

:C24
2.2
35V

0)2

C22
■2.2
35*
012

)CR27,RED,D12

R3E
2,4K
012

^>

t) 002

OJ 002

:c2»

5000

"CD

♦S" s ' .il-7

-»

■^>

iia

^

CR30

M-^REO

E12

«40,lll,20S,l/2«.E12

3 1

-VSA «WV V^Ar-

!.2.7«,F!2 2
CI

R41,3k,FI2
— Wm 1

«44,33(I,F12 "•
I I WV

R30 9ID.FI2

-*>^

R42,3k,F1£
V\A^

C28.2.2,35V,fll

■Vll
334

Fli t

t29,.OI,»»0-20»,FI2
)|

-(D 002
-<r) 002

o

«

vO

CROSS rtft I

62949100

5-19

m <T>-

oBD (Ty-

001 <T>-
001 Q>

m

m (ry

001 (c>-

«46,S.8k.

— -Jyv*-—

r

M?. 5.011.

— wv—

; ;CII31

♦oi

f

'31

1165, t

I "' J

J7H7112 i7

r 0100308!

Hiw sync _ ^ ^)i 10

— t:>>in

C2t

tinv

07

':mo

CII33.4.JU10 /Or i M

■(TJOOI

00

Cd

oi
vD

Si

in

H_

CR8S-

002

fM

5-20

62949100

r

6

ti

o

«>>

la

i IH9trk06 (fl

H

ai

n

i

4

Ml

mm
iiitu

^liisi

8!

n

LU

1 't

o

,4?

n

P IFTPTmPMPIPIFIP

ir

3 t

Si

aw

II

- AA AA AA

'T''T' 'T' -^ •^'^ ^^ ^^ ^ 't^ 't'^ ^'^

v/K >

M=

I

IS

ok-;

I

f 1

I
I

I

-^^'"aaa'a*

m

A AA

-t=t -1

P IFIFIFIPTI IITI

n

\^ A

21 I

i

H

A AAA A

vA A

'f'yK ^ /tv j«v >4^ ^ .ifiL ^ i4\

A A AAA

11

Aa AA

m

■■ ■ ■■■■■

111 Illllli life ^Ife

I

I

tttt'''

A AAA

A-^.yfi't*,

62949100

5-21

i

o

8lUt . I

4 BlUi 3

E mm

3

r

PMEB SOfPH

-lA

HOTHEII BO«IID

I

DISK DRIVE UTDR

5)

II a

not lAx

2

o •-

i«'

" y J

JS

KS

CO

•#

H

I

E

wotw

1"

«D1E

U m ?8 M

4 HUE 3

? MH I

-o-r6-

^

o

3

MHTEL

foiEU suppir

-LI

MIIIEII lum

I «lLH«rS ARE II S« tODV IMIESS DTHERIISE tUKEO

O ===

90 M }7i 240 VAC

1

WIITfEl

OtSII DRIVE IQTOR

ID'

II GA

300V nti

W

5-22

62949100

r
6

o

o

V

62949100 K

5-23 •

M

—

§1

o
o

t

I

o

<D •«

<D M!

BRSir

001

O

• 5-24

62949100 K

Ul

r

o

m (jy-

000 (?)-

M

Ml Q>-

101 CZ>-

W1 CD-

MI (D-

Vw-

I IS79I300 1

ll 115 is

vv*—

r

■;CR3I

-Jf

r

i_.

"65, t

ll;3.470t,B2

— <I|VV— —

02

)2N!22J.il7

C41 .001.02

«;4.470t,D2

^^^

npn

C2I

MS. 100. Ft
WN^

2112222
Ft

mi

M
F(

T.oi

>{0-2tt
FO

470
FIO

01)13. Ft I,

•^ M

IN4I4>,

10 U

_-_j I

470

FT

09

.2112107

F7

197(1300

L,

47911
F7

">?

J

RS;..02.2I.EI2

»5S
'100

FH

'Hit
fio

Liin

Ftl

n

-5V

mo

1.9k
£11

EI2

■ * ' ^vv — •

J. CII24
V^k6.2

EI2 «IEy

■H.240.I/4I.J
E12

IBI,442.K.E11 «"'»""I2

<^^

Clt32.g.2V,FII

-(TJOOi

00

o

St

ej>

w O'

u

a
<

<

</)

^9

o

la

62949100 K

5-25

A

o

o

(

MAINTENANCE

6

This section provides information necessary to perform on-site
maintenance on the flexible disk subsystem. The material pre-
sented assumes familiarity with the PLATO system and basic main-
tenance techniques including use of common CE tools and test
equipment. The maintenance information covers checks, adjust-
ments, removal, and replacement of the field-replaceable com-
ponents as directed by the associated structured analysis method
(SAM) listings for the subsystem. Information is organized
under the following major headings:

• General Maintenance Information

• -Diagnostic and Corrective Maintenance

GENERAL MAINTENANCE INFORMATION

The following paragraphs provide information that the customer
engineer should be familiar with before performing maintenance
on the terminal. Topics discussed are:

• Suggested Emergency Maintenance Procedure

• Safety Precautions

• Maintenance Tools and Materials

• MOS Circuit-Handling Precautions

• Maintenance Aids

• Location of Major Assemblies

SUGGESTED EMERGENCY MAINTENANCE PROCEDURE

The following procedure provides suggested steps for the cus-
tomer engineer (CE) to follow when responding to a customer
request for maintenance on the subsystem.

I

62949100 6-1

Before Leaving For Customer Site

Before leaving for the customer site, the CE should call the ^
customer and talk to the person operating the subsystem at the
time the malfunction occurred, then;

1. Determine the following:

a. Type of symptoms subsystem exhibited to indicate that
a malfunction occurred.

b. Whether subsystem is operating and what symptoms, if
any, are present when an attempt is made to operate.

2. Decide course of action to take, for example:

a. Go to customer site and begin troubleshooting.

b. Deduce that subsystem itself is probably not at fault
and most likely cause of problem is either terminal
communication lines or a power reduction or loss. In
either case, CE can notify responsible party (common
carrier or customer) of problem.

c. Decide that an error in operating procedure, rather

than equipment failure, is probably cause of malfunc- z*^^,
tion, and notify customer of correct operating V^

procedure.

3. If a site maintenance trip is required, CE should try to
determine a probable cause for failure and gather neces-
sary tools, manuals, and spare parts that may be needed.

Upon Arriving At Customer Site

Upon arriving at the customer site, the CE should locate the
appropriate supervisory personnel and again talk to the sub-
system operator concerning the malfunction, then:

1. Visually inspect subsystem for correct input/output and
power cable connections.

2. Verify that a malfunction does exist, and then begin to
troubleshoot subsystem.

6-2 62949100

o

o

3. After source of malfunction is corrected, CE should:

a. Run diagnostic self-test routines and appropriate
PLATO DIAG tests to ensure that subsystem is
operational.

b. Demonstrate to customer that subsystem is now operat-
ing properly within system.

SAFETY PRECAUTIONS

WARNING

Observe the following safety precau-
tions at all times. Failure to do
so may cause equipment damage and/or
personal injury.

• Hazardous voltages exist in the subsystem. Do not
attempt repair unless qualified to do so.

• Exercise caution any time checks or adjustments are being
made to terminal when power is applied.

• Always turn power off and disconnect ac power cord when
removing/replacing components or cables.

MAINTENANCE TOOLS AND MATERIALS

The maintenance procedures require the use of metric tools and
common CE test equipment. No special materials are required.

MOS CIRCUIT-HANDLING PRECAUTIONS

Special handling procedures are necessary for printed-circuit
cards containing metal-oxide semiconductor (MOS) integrated
circuits. These ICs are susceptible to damage from static
electricity. Observe the following precautions when handling
the controller board :

• Turn power off before removing/installing or otherwise
connecting/disconnecting any circuits.

62949100 6-3

• Ensure that any item that comes in contact with card is
electrically grounded.

• Touch metal chassis frame to bleed off any accumulated ^ '\J
static charge before handling card and continue to touch
chassis while removing/installing card.

• Handle card only by a noncircuit portion. Connector pins
and circuit paths must not be touched.

• Place card in a special conductive envelope whenever card
is removed from chassis.

MAINTENANCE AIDS

There is no scheduled maintenance for the subsystem. In the
event of failure, the primary maintenance aids are the voltage
LED indicators, self-test routines, and DI AG Flexible Disk Diag-
nostic tests. These aids in conjunction with the SAM
troubleshooting listings are structured to isolate the failure
to a field-replaceable component/assembly and to provide a pro-
cedure number reference to the applicable maintenance procedure
to be used for correcting the malfunction. Refer to the Diag-
nostic and Corrective Maintenance heading for organization of
this material.

LOCATION OF MAJOR ASSEMBLIES

Figure 6-1 shows the location of the major assemblies within the
subsystem.

DIAGNOSTIC AND CORRECTIVE MAINTENANCE

The following paragraphs describe routines tests, and procedures
used to maintain the subsystem.

• Diagnostic Self-Test Routines

• Engineering Services Diagnostic Disk

• DIAG Flexible Disk Diagnostic Disk Tests

• Explanation of SAM Format

• Organization of SAMs and Procedures

DIAGNOSTIC SELF-TEST ROUTINES

The subsystem contains nine diagnostic tests stored in ROM. The
starting address is at OOOOig. Diagnostic execution is under ^-^
control of the diagnostic control switches on the controller \J

6-4 62949100 F

r

6

board. Status of the diagnostic tests is indicated by the four
LEDs also located on the controller board. Refer to section 2
for a detailed description of the diagnostic control switches
and LED indicators. The following paragraphs provide a descrip-
tion of the various test routines.

BACKPLANE

FLEXIBLE DISK
DRIVE ASSEMBLY

o

CONTROLLER BOARD
(PRIMARY UNITS ONLY)

POWER
SUPPLY

AC POWER
ENTRY PANEL

03927-I

note: COVER AND FRONT
PANEL REMOVED
FOR CLARITY.

Figure 6-1. Location of Assemblies in Subsystem

LED Test

All four LEDs light momentarily following a power application
and after a master reset to test the indicators.

Test - ROM Checksum

The ROM checksum routine tests ROM for the correct checksum
value of the stored contents.

62949100 F

6-5

Test 1 - RAM Test

Test 1 checks RAM memory (as specified by the diagnostic control O
switches) for correct operation. This test uses the diagnostic
control switches and LEDs to isolate to a failing RAM chip. The
first level of error detection is to a specific RAM bank, then
to the failing chip within that bank.

Test 2 - Interrupt Generator

Test 2 checks for interrupts by performing writes and reads to
the available registers in the interrupt controller IC.

Test 3 - Flexible Disk Controller

Test 3 checks the flexible disk controller IC by performing
writes and reads to all available registers in the IC.

Test 4 - DMA Test

Test 4 reads data from the flexible disk controller IC data
register to memory using DMA channels 1 and 3.

Test 5 - I/O Loopback Test

Test 5 tests the basic I/O capabilities by interfacing the
input/output registers and transferring data via the I/O data
bus and checking status.

Test 6 - CTC Test

Test 6 checks the counter/timer circuit by loading a count value
and determining that the proper interrupt is generated at
count 0.

O

o

6-6 62949100

r

o

o

V

Test 7 - Writing and Reading the Disk

Test 7 checks for a ready disk drive, then seeks side 1/
track 76, last sector and executes writes and reads using the
disk DMA channel. This surface area is reserved on all disks;
therefore, no alteration is made to stored disk data.

ENGINEERING SERVICES DIAGNOSTIC DISK

This disk provides off-line testing that is similar to the
diagnostics found in DIAG. For additional information on
diagnostics and where to order the disks, refer to manual titled
Engineering Services Diagnostics Disk for PLATO Disk (see
Preface for publication number).

DIAG FLEXIBLE DISK DIAGNOSTIC TESTS

Testing can be performed using downline-loaded diagnostics from
the PLATO system. Use lesson DIAG to call up the flexible disk
diagnostic tests. This diagnostic loads and tests information
via the terminal parallel I/O channel. Two modes are tested,
DMA operations and interrupt routines. Refer to checkout infor-
mation in section 3 for details of diagnostic operation.

EXPLANATION OF SAM FORMAT

A SAM listing is a specialized format used to present trouble-
shooting information in a logical manner. Figure 6-2 illus-
trates the basic SAM format. Any applicable assumptions or
advisory information is provided in the header information of
the SAM.

To interpret a SAM, start at the top of the page and determine
the response for the first question posed. Then follow the
appropriate dashed line beneath the Y or N response. Answer the
next question, etc. until the action numbers are reached.
Perform the action (s) listed in that column in numerical order
to correct the problem.

ORGANIZATION OF SAMs AND PROCEDURES

The SAMs and maintenance procedures are organized in two
separate subsections of this manual as follows:

• SAM Listings (section 6A)

• Maintenance Procedures (section 6B)

62949100 F 6-7

FIRST TROUBLESHOOTING-
QUESTION

FIRST ACTION TO BE
PERFORMED FOR A NO
RESPONSE TO STEP 002

6

YES OR NO RESPONSE
FOR QUESTION BEING
ASKED

SAM STEP NUMBER
(USED FOR REFER-
ENCING ONLY)

FIRST ACTION TO BE
PERFORMED IN THIS
COLUMN

UNDERLINE INDICATES
THE LAST ACTION OF A
NUMERICAL SEQUENCE
OF ACTIONS IN A GIVEN
COLUMN

UNDERLINE ALSO USED
TO INDICATE THAT
ONLY ONE ACTION IS TO
BE PERFORMED

INDICATES SAM IS
CONTINUED ON
PAGE 2, COLUMN B

SAM FTPl-1

SAM FTPl INITIAL TERMINAH TROUBLESHOrlrlNG CHECKS

This SAM is the Initial «/itry documeifc foe troubleshooting
terminal ptoblems. It a'.latines that 111 internal switches are
^et as required by the p/p/80 applic/ttion and that terminal has
n installed pet instrictions in t/jction 3 of this manual.

roOl) (y~^ /Do all equipments in
i T \<procedure FTPl)?

ternlinal power on correctly A

y N Does any equipment receive power?

^ /Check that terminal ac power cord Is plU99ed lntd\
i Vslte outlet and that site power is available. /

m Check for tripped main circuit breaker on ac entry
'^^ assembly.

• If tripped and unable to reset, disconnect all
loads from ac entry assembly one at a time and
retry to isolate load fault.

• If circuit breaker still trips with loads dis-
connected r replace ac entry assembly.

y N Does display power on OK?

Go to SAM PTP3.

Y N Does printer power on OK?
I
Q Co to SAM FTPS.

y N Is there a form feed power problem?
I
I Terminal equipments power on OK.

Go to SAM FTP? .

Does resident diagnostic execute following power on
application to terminal? Note - diagnostic LEDs LI
and L2 should light during execution and clear at
successful completion.

Check that diagnostic control switches are correctly
set. See section 2.

Figure 6-2. SAM Example

O

03*80

o

6-8
A

62949100

r

o

o

V

SAMS
SECTION 6A

o

o
w

r

SAM 1-1

SAM 1 POWER FAULT ISOLATION

This SAM assumes that the ac power cord is plugged into a live
site outlet and is firmly seated at the rear ac connector of the
unit.

O

001

002
003

004

005
006
007
008
009
010

y N Does unit circuit breaker trip when power is applied?
Allow time to cool and retry before proceeding with
additional steps.

Y N Are fan and drive motor running?
'I

1 Check that connector J3 from ac entry panel is

1 plugged into backplane.

2 Check internal ac wiring connections (see ac power
I wiring schematic in section 5).

3 Check power cord for continuity.

4 Check/replace circuit breaker.
I
5^ Replace fan or drive unit (procedure 6) as applicable,

y N Are all LEDs on power supply lit?

_1 Replace power supply (procedure 5).

Check that correct power supply voltages are present.
Voltages should be:

• +5 V +0.1 Vl

• -5 V +0.1 V p

• +12 V +0.1 vj

• +24 V +0.5 V

Test points at front edge of
controller board.

Check at J4 of drive unit (see
procedure 5)

NOTE

The +5-V and +24-V outputs are adjustable.
Refer to procedure 5. If correct voltages
are not obtained, replace power supply
(procedure 5).

O

2 2
A B

62949100

6A-1

A B

SAM 1-2

Oil Y N Is Power indicator (LED 20) lit on controller board
(primary units only)?

012 1 Replace controller board (procedure 4).

013 1 Internal power checks are OK.

014 1 Check internal wiring visually for shorts.

015 2 Unseat power supply board and retry. If circuit breaker
I no longer trips, replace power supply (procedure 5).

016 3 Unseat controller board (primary units only) and retry.
If circuit breaker no longer trips, replace controller
board (procedure 4).

017 4 Disconnect J4 from disk drive unit and retry. If circuit
breaker no longer trips, replace disk drive unit (pro-
cedure 6).

018 5^ Refer to ac power wiring schematic in section 5 and dis-
connect wiring/connectors from ac entry panel, line filter,
and transformer back to circuit breaker to isolate load
fault. Replace defective item.

6

6A-2

62949100 F

r

SAM 2-1

6

SAM 2 INTERNAL DIAGNOSTIC CHECKS (MASTER UNITS ONLY)

This SAM isolates faults detected by the internal diagnostic
tests. Refer to sections 2 and 3 for information on Diagnostic
Control Switches and LED Indicators, and to the Diagnostic
Self-Test Routines heading in section 6 for test descriptions.

o

o

001 Y N Do all four LEDs at front of controller board light
I momentarily following a power application or a master
I reset?
I

002 11 If no LEDs light, check for power fault per SAM 1.
II

003 \ 2 Replace controller board (procedure 4) .

004 N Y Is Error LED (23) lit and other LEDs off? (Indicates
I a ROM Checksum Test error.)
I

005 I 1 Replace ROM chips, Z80 chip, or controller board
(procedure 4) .

006 N Y Is Error LED (23) and Power LED (2°) lit? (Indicates
a RAM memory Test 1 error.)

NOTE

Verify that switches 24 and 2^ are
set correctly for number of RAM
banks present. See section 3, Sub-
system Installation.

007 I 1. Replace controller board (procedure 4), or isolate and
replace bad RAM chip as follows:

o Place switch 2l up and switch 22 down to display
failing RAM bank in LEDs 20 through 22 (bank is
row A, bank 1 is row B, bank 2 is row C, and bank 3
is row D) .

o Place switch 22 up to display failing bit (chip)
within bank in LEDs 20 through 22 (bit is at
location 6, bit 7 is at location 1, See figure 6B-4
for board layout) .

o Replace failing RAM chip and rerun internal diag-
nostic tests.

2
A

62949100 C

6 A- 3

A

I SAM 2-2

008

I j in I„"°Jrupt Genir^?fr"5is'? 2'erior',"" (Indicate. O

I ??feMl.^ --P~e ._.o._. •
; I 1'r^rrl.r. ilH-,^ -a ..0 ,.2, ,,„ ,,„,^^^^^^

0i4 N y Is Error LED (23\ d^,j r r,^ ->

°'' j- sTpltt r^li:''^^ ^o.r. ,,roce..re 4U Proble. with

"; I ^ ???-?! — ^-r -ar. ^proceaure 4). p.o.le. wit. Z80 ^

II Powe"EED%J\'l' «^f?;^?'^ (22), write LED (21) and
11 Disk Test 7 e^ror i ^'"^^^^^-^ - Waiting aniV^dfng the

j j S^jf^n^nrL^ilfr^^^ ^°"^^°^ -^^^^ -ttings (see

^^^ if --^^-^^-nexibleais. is properly .or.attea.

I I -^-ea?^^\|^:^i^i?,?^^^^i3 WrU^ Protected (slot

I I switch 23 up. ^'^ite Protected, set diagnostic control

022 14 replace controller board (procedure 4).

023 j5 Replace disk drive unit (procedures).

i I

019 I 1

I I

I I
020

I

3
A

6A-4

O

V
62949100

('

6

A B
2

SAM 2-3

024

025

026
027
028
029
030
031

II Y Is Error LED (23) off, and Read LED (22), Write

LED (21), and Power LED (20) lit? (Indicates that
controller logic is conununicating with drive unit, but
test is not complete).

Check that flexible disk is installed in drive unit
(procedure 2) and access door is closed.

2 Replace controller board (procedure 4).

3 Disconnect secondary unit (if applicable).
A Replace disk drive unit (procedure 6)

11 y Is Power LED (20) lit and other LEDs off?

1 Indicates successful completion of resident diagnostic,

_! Diagnostic test error. Begin at step 001 of this SAM to
isolate failure.

o

o

I

62949100 F

6A-5

.83^ 3-1

3^ 3 0X.O ^.XXB:. .XSK .X.0«0S«C CH.CKS

. elation information fo^ Pf ^^^Sis SAM

6

nni NY Is tnexc

11 '"'""' U«We terminal r-.r.ware'«aln«„an«„

1 ?rr";*Ucation number) .

M.y system sot Beady to I-ad or

; Y IB there a Dirt sy aisplayed?

I 1 incorrect Load m aisplay

\ 1 „y loading again by entering option

I 1 prompts. ,:iovible disX subsy

003
004

006

007

I I cTiannel. 4.»iied in drive unit

II ^ * «o flexible disTc is ^'^^J;^^ilonq master
i ] f.-.»- o^S^-rMafttr-Kireretit-^onger than

i 1 '^^ f Ccl'address etrap/swi«. =. -.ibie dirt

^ «.ec. seating o-^^ra^d^l^f f™-™^''^"'^ "
i 1 f„rttfad^-^"tTeriPh«al -vice.

I i Reseat controller board.

1 roller board (procedure 4) .

7 Replace controller ^ ^mtenance
I •nr.atele terminal ^*^^^^4„„ (see preface

8 B-f","„f?iiSS«».ooti''9 information Csee
1 rr-pubUcaSon number,,
i, I. there a Bad sert message displayed.

o

11

008 I 5

009
010
Oil I 8

1 I

2 2
A B

62949100 G

6A-6

r
O

o

013

014

015
016
017
018
019

020
021

022

023
024
025
026
027

028

029
030
031
032
033

A B
1 1
I

1

2
I
I

3
I

4
I
5

6
I
7

N y

I

1

o

I

I

3
I
4

SAM 3-2

Verify that side of flexible disk entered for seek and
track number are valid.

Check that a correctly formatted flexible disk is being
used.

Possible bad flexible disk, try a different one.

Reseat controller board.

Replace controller board (procedure 4).

Replace disk drive unit (procedure 6).

Refer to applicable terminal hardware maintenance manual
for additional troubleshooting information.

Does a switch-test error message appear?

Verify that switch being toggled is one being
referenced on terminal.

Verify that toggling switch does not change switch
position indicated on terminal.

Reseat controller board.
Replace controller board (procedure 4).
N Y Does a send-interrupt-to-terminal error message appear?
Reseat controller board.

1

I
2

3
I
I
I
4

N y

I

1

I

2
I

2
I

3 3
A B

Check seating of parallel l/O cable and terminator
assembly.

Verify correct terminal operation. If other devices
are connected to parallel l/O channel, verify that
interrupts work correctly to those devices.

Replace controller board (procedure 4) .

Does an index-pulse error message appear?

Reseat controller board.

Replace controller board (procedure 4).

Replace power supply (procedure 5).

62949100 G

6 A- 7

034
035
036
037
038
039

040

041
042
043
044
045

046
047
048
049

050
051

A
2

)
N

I

SAM 3-3

Does a line-sync error message appear?
Reseat controller board.

Check seating of internal cable connectors.
Replace controller board (procedure 4).

N

^ Replace power supply {procedure 5).

Is there a test-disk error (wrong density, number of
sides, etc.)?

Check flexible disk part number to ensure disk being
test has assumed characteristics (density, nianber of
sides, etc.) .

2 Reseat controller board.

1

3 Replace controller board (procedure 4).

^ Replace disk drive unit (procedure 6).

I

N

y Does error occur during read-a-sector test?

;. Try another flexible disk to verify that media is
okay.

2 Replace controller board (procedure 4).

3^ Replace disk drive unit (procedure 6).

N Y Does a device- address error message appear?

Ensure that device- address entry being made matches
setting of device-address strap/switch.

2 Replace controller board (procedure 4).

DIAG Flexible Disk Diagnostics executed OK.

O

(1) If a long master reset or power application is performed
with a system flexible disk installed, internal diag-
nostics will autoload from disk instead of terminal.
Therefore, flexible disk must be removed from drive
unit(s), or Switch 23, or Switch 27 must be up in
order to bypass test 7 or to bypass internal diagnostic
execution, respectively.

6A-8

62949100 G

r

PROCEDURES
SECTION 6B

o

i

o

o

o

(

6

Procedure 1 - Power Apglicatio n/Removal

This procedure assumes that the flexible disk subsystem is
plugged into the site ac outlet.

WARNING

Applying improper voltage to the
flexible disk subsystem can damage
components. Read label on back of
unit for proper voltage and
frequency.

NOTE

Correct operation of the 1ST parallel
interface channel requires that power
be applied to the last peripheral
device on the channel. Last device
supplies +5 V to the terminator.

b

1. First apply power to terminal. Then apply power to disk
subsystem by pulling forward on Power On/Off switch
connecting rod (early units) or by pressing Power ON/OFF
switch to ON position (later units). See figure 6B-1.

03692-2

/ POWER ONA)FF
SWITCH
(LATER UNITS)

•POWER ON/OFF

SWITCH
(EARLY UNITS)

Figure 6B-1. Power On/Off Switch Location

O

2. Power on is indicated by LED 20 being lit (primary
units only).

62949100 F

6B-1

n«/nf€ switch connecting
to 0«;^sluon1later units).

3. Remove power W pushing ^««^^/i„, powe
tod in (early units) or oy i-

,r to disk subsystem (procedure 1).

door (figure 6B-2)

1. Apply pOMiei

door latch to open access

2. Press

ACCESS DOOR
(OPEN)

tHSS-'

DOOR LATCH

Figure

6B-2. Dis). installation/Removal

o

6B-2

62949100 F

r

3. Remove flexible disk from storage envelope.

NOTE

If information is to be written onto
disk, Write-Protect slot must be
covered with tape that is opaque to
infrared light.

4. Hold flexible disk so that Write-Protect slot is to left
and slide disk into drive unit until solidly seated.

5. Close drive access door by pressing down on door until
latched.

6. To remove disk, press door latch to open door and remove
disk from drive. Place flexible disk in storage envelope,

NOTE

Care should be taken in handling the
flexible disks. Recommendations are:

• Do not use lead or grease pencils
when writing on flexible disk

w^ jacket label as these items

(|J) deposit flakes. Remove flexible

disk before writing on jacket.

• Do not fasten paper clips to
flexible disk jacket edges.

• Do not touch disk surface exposed
by jacket slot.

• Do not attempt to clean disk
surface in any manner.

• Keep flexible disk away from
magnetic fields and ferromagnetic
materials that may be magnetized.

• Protect flexible disk from
liquids, dust, and metallic
substances.

• Always place flexible disk in its
protective jacket when not in use.

O

• Store flexible disks loosely in a
vertical position, not stacked.

t^ 62949100 6B-3

Procedure 3 - Front Panel and Cabinet Hood Removal/Replacement

To remove the front panel or cabinet hood, refer to figure 6B-3
and perform the following:

1. Turn subsystem power off (procedure 1).

2. To remove front panel, remove two screws from panel and
tip bottom of panel forward to release.

3. To reinstall front panel, engage retaining slots at top
of panel, then tip panel down and install mounting screws

4. To remove cabinet hood, first remove front panel, then
remove four screws from Nylon feet at bottom of unit and
two screws at rear of unit.

5. When reinstalling cabinet hood, install two screws at
rear of unit first before installing bottom screws and
Nylon feet.

CABINET HOOD REAR
MOUNTING HARDWARE

0389Z-I

o

FRONT PANEL
MOUNTING HARDWARE

CABINET HOOD BOTTOM
MOUNTING HARDWARE

Figure 6B-3. Front Panel and Cabinet Hood Mounting Details

O

6B-4

62949100

r

P rocedu r e 4 - Controller Board Removal/Replacement

Perform the following steps to remove/replace the controller
board and/or RAM, EROM, and Z80 chips. See figure 6B-4 for
board layout.

1. Turn subsystem power off (procedure 1),

2. Remove front panel (procedure 3).

3. Release controller board extractors and slide pc board
out of unit.

4. Remove master reset push button and install on replace-
ment board. This button is eccentric which allows for
some adjustment. This adjustment is performed in step 6
of this procedure.

O

EARLY MODEtS HAVE
DEVICE ADDRESS SWITCH

tBANK 3) D — 1

(BANK 2) C-
(BANK I) B-
(BANK 0) A-

EBOM CHIP

PHASE LOCKED LOOP
NOMINAL FREQUENCY
POTENTIOMETER
(FACTORY AD J ONLY)

(BIT 0)

DEVICE ADDRESS
STRAP

SINGLE AND DOUBLE
DENSITY POTENTIOMETERS
(FACTORY ADJ. ONLY)

MASTER RESET
PUSH BUTTON

Z80 CHIP

03933-i

^mii

M

•sg^rgi§-G5>

w

SH3

mi sg*£i saai s^s

smai ESI

t <3>H2SB- SW

i ^m

SlOli 2^3

Emi zizz ^m!

^sDi SMS m

-Go-

i^s m

^

Jg^sSli.^Sl] ggmi S^Hin £1111 s^^g

^ Es«iii mm jsai 5fh?ii ssmg ^mb

PS~TI

^iz;:i:i

^feiai ESI 'szai ssEi

Essi ,sm} iS^

5gs?a

Figure 6B-4. Controller Board Layout

5. When installing a replacement controller board, verify
that device address strap* is wired to 7 and diagnostic

*If unit has device address switch, it must be set to address 7.

62949100 G

6B-5

o

control switches are set correctly for subsystem
operation (see section 3 for switch settings). For
FA501-A/B only, if RAM options are installed on a
controller board that is being replaced, transfer RAM
chips to new controller board. Locations for RAM options
are:

• 1st RAM option - locations CI, C2A, C2B, C3, C4A, C4B,
C5, and C6.

• 2nd RAM option - locations Dl, D2A, D2B, D3, D4A, D4B,
D5r and D6.

• 3rd RAM option - locations Al, A2A, A2B, A3, A4A, A4B,
A5, and A6.

6, Slide controller board in and replace front panel
(procedure 3} .

7. Rotate master reset push button unit until best fit is
achieved .

Procedure 5 - Power Supply Removal/Replacement

This procedure describes removal/replacement of the power supply
assembly. See figure 6B-5.

1. Turn subsystem power off (procedure 1). ^^

2. Remove front panel (procedure 3).

3. Release power supply board extractors and slide assembly
out of unit.

4. After installing a replacement power supply assembly,
perform voltage adjustments as follows;

• +5-V Adjustment

a. Connect meter leads as follows:

- Primary units - Attach meter leads to +5-V and
GND test points at left front edge of controller
board.

- Secondary units - Remove disk drive unit from
cabinet by pulling drive unit forward until free
of slides. Set drive unit on its side, rotated
to the left, to allow access to connector J4 at
rear of drive PC board. Check that board con-
nectors are seated firmly. Connect + meter lead
to J4 pin 2 (+5 V) and - meter lead to J4 pin 3
(ground)

6B-6 62949100 G

O

r

b. Apply power to unit.

c. Adjust top potentiometer on power supply board for
+5 V +0.1 V.

C)

+5V
TEST POINT""]

GNO
TEST POINT"

+5 V ADJUSTMENT

+24 V ADJUSTMENT

DISK DRIVE
UNIT

POWER SUPPLY
BOARD

03S3I-I

Figure 6B-5. Power Supply Voltage /^justments

6

• +24-V Adjustment

a. Turn power off.

b. Remove disk drive unit from cabinet by pulling
drive unit forward until free of slides but cables
remain firmly attached. Set drive unit on its
side, rotated 90° to the left, to allow access to
connector J4 at rear of drive PC board.

c. Connect + meter lead to J4 pin 4 (+24 V) and - lead
to J4 pin 6 (+24-V return) .

62949100 G

6B-7

d. Apply power to unit*

e. Adjust bottom potentiometer on power supply board f"
for +24 V +0.5 V. £\

f . Turn power off, disconnect meter leads, and rein-
stall drive unit. Check that cables do not bind
when installing drive unit.

Procedure 6 - Disk Drive Unit Removal/Replacement

Refer to figure 6B-6 and perform the following steps to remove/
replace the disk drive unit.

1. Turn subsystem power off (procedure 1).

2. Remove front panel (procedure 3).

CAUTION

Do not set disk drive unit down with
PC board at bottom. Damage to PC
components may occur.

W .J

3. Remove disk drive unit from cabinet by pulling drive unit
forward until free of slides. Set drive unit on its side
and disconnect three cables from rear of unit.

4. Remove slides and shields (figure 6B-6) from existing
drive unit. The shields are to be installed on the
replacement drive as follows;

• When replacement drive is a primary unit
(FA501-A/B/C/D Primary Flexible Drive), both side and
bottom shields must be replaced,

• When using the secondary unit as the replacement
(BR801-A,B Secondary Flexible Drive), only the side
shield must be replaced (figure 6B-6).

5. Verify that drive pulley on replacement drive unit is
installed correctly for 50-Hz/60-H2 operation as
required. Pulley must be reversed to change the rotating
speed of drive unit. Refer to figure 6B-7 for details.

o

6B-8 62949100 G

r

r

6. Verify that Unit Select switch (DIP switches 1, 2, 3, and
4) and Ready switch (DIP switches 5, 6, 7, and 8). are set
as follows:

o Primary Unit - DIP switch 1 and 5 ON, remaining
switches OFF.

o Secondary Unit - DIP switch 2 and 6 ON, remaining
switches OFF.

7. Remove cardboard head-protective flexible disk from drive
unit if replacement unit is being installed.

o

SIDE
SHIELD

DISK DRIVE
SLIDE

AC POWER CABLE
SIGNAL CABLE

DC POWER CABLE

CONTROLLER HOUSING
SLIDE

BOTTOM SH(ELD
(PRIMARY FLEXIBLE DISK DRIVE FA50I-A,B,C,D,0NLY)

0393f-2

io

Figure 6B-6. Disk Drive Unit Installation

i.

62949100 G

6B-9

PC BOARD
MOUNTING HARDWARE

DISK DRIVE

DISK DRIVE
PC BOARD

DRIVE PULLEY

o

03CI3-4

Note - Refer to the 9406 Flexible Disk Drive Assembly

Hardware Maintenance manual for additional information
if needed (see preface for publication number).

Figure 6B-7. Drive Pulley Details

O

6B-10
A

62949100

r

PARTS DATA

This section contains the spare parts lists, genealogy charts,
and assembly drawings for the flexible disk subsystem. Parts
data for the 9406 Flexible Disk Drive unit is contained in a
separate publication (see the preface for publication number).

NOTE

Parts list information is provided
under separate dividers for the
pre-production and production units.
Common parts list information is also
provided under a separate divider.

Table 7-1 explains the column headings on the asembly
parts lists.

TABLE 7-1. EXPLANATION OF COLUMN HEADINGS ON ASSEMBLY PARTS LISTS

o

o

COLUMN HEADING

EXPLANATION

FIND NO.
LI (Line Item)

PART NUMBER
CD (Check Digit)
QUANTITY

U/M (Unit of Measure)
PART DESCRIPTION
MO (Material Code)
YLD (Yield)

ECO NO. IN
ECO NO. OUT
S/N (Swial Number)
WK IN (Week In)

WK OUT (Week Out)

Identifies an electrical or mechanica! part on an assembly drawing. If more than
one listing appears {<x a find number, refer to LI, WK IN, and WK OUT,

Gives a chronological or historical record of the addition of a new part to a find
number. Fw example, 01 indicates that the part was the first one used, and 02
indicates the second, etc. See also WK IN and WK OUT.

Gives the Control Data Corporation part identificaticxi. Use this number when
ordering replacements.

Gives the information-control system a means of cross-cheeking the correctness of
a part number.

Lists the total number of a part required to complete an assemWy. The vertical
line ncffl- the centa- of the column acts as a decimal point. Numbers to the left of
the line are whole numbers. Those to the right of the line are tenths, hundredths,
and thousandths.

Indicates Ixiw the infcH'matian-control system coiaits cm* supplies a part.

Describes the physical appearance, type, or name of a part.

Supplies additional descriptive data to the information-control system.

A 2-digit number that indicates the usable portion of any quantity of parts
expressed as a percentage.

Engineering Change Order that adds a new part to an assemMy. See also WK IN.

Engineering Change Order that deletes a part from an assembly. See also WK OUT,

Used to specify an ECO's effecti\dty by serial number.

Lists the date when manufacturing begins using a new part and when it is available
for parts replacement. For example, 7222 means a part is available of the 22nd
week of 1972.

Lists the date when manufacturing no longer uses a part in building an assembly.
See also WK IN. Do not orda* a part after its week-out date.

62949100

7-1/7-2

o

V^'"

o

r

o

o

PARTS DATA FOR PRE-PRODOCTION UNITS ONLY

o

O

r

DWN

JUnSt nnNTRni ntrt

TITLE

PREFIX

SPL

DOCUMENT NO

REV ,

CHKD

e-I?»«! rr.^^-.

s&:^

SPL

J •

ENG

t^oiu^^

T\R

PRIMARY FLEXIBLE HStC SUBSySTEfl'

tfc3Dai23

MFG-

^ ""r' *

ST USED ON

SHEET

1 Of 3

*PPR

^yi.yU^

r-H-ft

CODE (DENT

fASOlA/B

H/fJJLyAa^

?-/<-* J

SHEET REVISION STATUS

REVISION RECORD

3

B

1

,EV

ECO

DESCRIPTION

DRFT

DATE

APP

oe

<5><>

OP

..

Aoo/-iZ

RELEASES CLASS S

y'

^;^i

Ol

01

ol Ol

5I009

ADDeO F/Nia^wirei

zM"

/'^

Ot

01

02. Oi

sioit

F/AI le WAS fcfc3 12007

a/zf/w

//»''

03

05

[?J

05

51 148

F/ttlZW(( UIJUI8

AS

7-/rV

f-fi^

fl>

A

A

A

/ISif-^

^£M£/>S£V e:^ss W

/ ?6*»>

A^

1

A

B

9

tirts

feM«i> 5^ 6CO

ji'./^.

f/*4filK*»C.

1

C

c

c

c

t-9^3,7Q,

i^t//S£i> PeA BOO

BB

///^/^

D

D

p

D

(457 1

ovk i,is,i9,»ci.rrfeK)6m3

to J^
3-Z-«l

3-3 ri

^e

B

Z>

£.

£

M-7ZI

P/M /fc W4i S04-1M-fO

£e.

j/aMl

009.

w

A

1 "

\j

F

Z>

/=

/=

/4i^3

Mtei> M/ 20

££.

^i/f/,w^

V

n

-

V

C

a

6

G

/4f3f

,<(|^ MTS- /a

£.&.

V^

t??

s

H

H

H

I4-6Z0

eevsEO KR eio

"V

II- 1- it

(^

J

J

J

J"

is8t,7

'By ittfshfof

^

*-»«

TU.^e

1

NQi

reS:

EaUIPflENT EflUIPnENT CONFIGURATOR TOP LEVEL ASSEOBLY

FASOIA kOHZ lSt322D5 lSi.32501
FASDXB SDHZ IStBEEOt lSt3gSlD

TH3

IS SP

L API

'Lit

S

>NL

r T

> A

^eo-

1, E

3UI

'M£l

JTS

DETACHED LISTS -

o

o

s^

CONTHpHWA

CODE IDEMT

SPL

DOCUIilENT MO.

I>t>30£')£3

r

NOTES:

1. These parts ar& the total required for a unit with no options installed'

5. A unit could have 3 RAM options of ft RAft ICs for each option for a total of
3S RAM ICs in the unit.

'"♦■X Find Numbers 1 thru 7 and 11 are for the 1BE» Controller Board.

SX Use Find Nunfcer 6 for the FASOIA {bONZ unit and

use Find Number 1 for the FASDIB C5DHZ unit>.

Find Number 10 is for the SOHZ AC Entry only-

A
A

A

A

A

Find Number 11 is the signal cable used to connect the Primary Flexible
Disk Subsystem to the 1ST Terminal.

One of these devices is required on the last device on the Plato 1ST Parallel I/O
channel daisy chain configuration.

Original production units were built with P/N 904461AO. Current production units
are built with P/N 90446290. These cards are Interchangable .

miNTCD IN u.a*.

62949100 J

7-3

6

AMItl «V.i/I»

O"

Vy

o

• 7-4

62949100 J

r

6

DWN

? Trautman S

-80 1

CONTROL DATA

TITLE

PREFIX

SPL

DOCUMENT NO

REV

SPL SECONDARY rLEXIBLE JISK

bk30S151

E

MFC

Ai/4

FIRST USED ON

BRfllOA/a

APPR

r. >i tu-t.

7li-7>

CODE IDENT

'""T 3^ „^ 3

a'tMAc

?1t to

isieo

SHEET REVISION STATUS

REVISION RECORD

3

a

1

REV

ECO .

DESCRIPTION

DRFT

DATE

APP

««>

^>o

^>o

l>t>

X'PO'f^neUas^d Ciass 6

^

*4k

^

=i

01

1X>

01

o\

5I004

P/W 4 VU^S 5/697345'

J-//- *

oz.

oi

<52

02.

511/4

f^A/ 4 VW1S 5«4o«54

03

ojIoJ

^i

S</t«

J=/Mb WHS frt30f3/a

^"-"^

'ri^^^

A

A

A

A

ll5iS-^8

;aE,c.«^s££

C4MSS

>'

7-93-ee

/^

B

A

B

B

14/45-

teVfSl3> 5

»

TiB-«opraiL

C

A

C

<;

H7Z/

z?*!/ > /W5 90*fAt40

£&.

x5*^/

'j-m

^

H

b

-&

/*fU

/bt£J> fi«»■f^*^'«e.S'

S£-

'^>i^i

^

E

D

6

B

148ZO

(«ifs^ pee. Ko

l, iii

cwA

.

1

1

NO!

ES:

ElJUIPNENT EaUIPHENT CONFIGURATOR TOP LEVEL ASSET1BLY

BRSlDA bDHZ ISbBSeO? iSh3S2il
BR&IDB SDHZ lib35SDS lSb3E2],2

Tl

a%.

SP

L A

PPL]

tES

ON

LY ■

ro

k/8D

L

EflU

tPfl

:nt

i"

DETACHED LISTS

o

to

^^

A
A

A

COOe IDENT

SPL

DOCUMENT NO.

bb308iei

REV

These parts are the total required for e unit with no options Installed

Use find number 1 ibDHZ Power Cord> for the BR41D* -CbDHZ unlt> and find number B
■CSDHZ Power Cord> for the BR81DB -tSDHZ un1t>.

Use find number 3 for the SQHZ AC Entry only.

Find number M is the Signal Cable used to connect the BRSiOA or BR61DB to the
FASDlA or FASOIB.

Original production units were built wtlh P/N 90446140. Current production
units are built with P/N 90446290. These cards are interchangable.

62949100 G

7-5

■

HP

CODE IDENT
lS"iBD

SHEET 3

SPL

DOCUMENT NO

kib3Qa<?Sl

REV.

E

FIND
NO.

PART
IDENTIFICATION

OUANTITT BEOUIRED

UNIT

OF

MEAS

NOMENCLATURE
OR DESCRIPTION

SPECIFICATIONS,
NOTES, Oft MATERIAL

to

H7

SO

H7

1

isibsies

1

bOH2 Power Cord

A

e

ISlbSMZb

SDHz Power Cord

A

3

SltlfiTM

Step down Transformer

A

M

tmDei7b

1

SecoJKlsry SlRnsl Cable

A

S

■iS5671D3

1

Circuit Breaker

b

151bM35b

1

Line filter

7

77WiaODD

i

Flexible >isk Asseably

6

>O4461A0

BRT

)«Rf

9BKD Power Supply

A

•i

90446290

1

lAFD Power SuddIv

Interchangable
with F/N 8

10

lOMMbma

1

^Bnt Backplane

.

o

AMItt i»rv.«/ii

ntlMTKD IN U3.lt

o

o

7-6

62949100 G

(

M
-^

^
•^^

:i

"« = §33

S
S

ii

9 S 5

3 S S

_ K u u u

•r J ~ — ~

: s 3 s s

s : § 3 s

I v. 2 O <

?C

o

ss-

■as

\£s

ss:

til

fc • —

o

62949100 J

7-7

12

^

f

1

it

V S 3 S

.1 .
I I

ti S

s g

C9>

5PV

LS

o

tU to 4/>

> ss

W

iK

iii

o

7-8

62949100

(

6

i«

if

3

?

^

X =

_ _ 5 a

— S C0 es

o w u

o

o

62949100 J

7-9

lS;

■1}-.

: <^ :

s ■
^1

3
I
O

Si'

IS " "rr ? ?

11

5 3

i -I

OE (J U

5 -Q 3 -

u

§

o

UJ

cd

« I*.

(*!<

^Cftc

'is

7-10

62949100

r

o

o

ig

>UI

LiJ

5

SB's"

-5-l->

(0»^
Q. O-O-

333

a.cLa

1

<
T

<

T

-"-r

62949100 C

7-11

C

=

□

rJ \^^

5?

.

1

if.

!3

[

o

7-12

62949100 C

r

o

o

\

ASSEMBLY PARTS LIST

PUNT Mlt

MftI

Ml CHANOI *K>.

09-84-aO

titUliS

WV.

AIHMHV HUMHt | CD

•fv.

two. MKUniON

IK

IIATUI

imut ntn

fNG. Iltf.

mt BATI

(•tf

15632209 !t

8

D HEPtACEO »Y 15632972 14165

S ]

NA

09-04-60

fASOlA

e«.«4'60

r ■tN»NO

LI

HM MUMKI |<

• n| OUANTiTY

»/m

,»««.,,». m\^

Ko. ffo. m

KO- no. OUT

l/N

Ml* IN

NR OUT

6«309318 5

PC

REPLACED BY 61409021 14165 «

9044«t24 t

»C

CD ASSr 9eED DISK CONTP S

90*4«14« T

PC

CD ASSY 9BKD PMP SPLV «

9A446143 >

PC

CO ASSY 9BMD BACKPLANE «

71443032 a

PC

COVER HETAL AL f

71493037 7

PC

FACE PLATE (SH> PAINTED f

^1

7149305t

PC

BASE METAL CRS F

714929S0 2

PC

TRACK DISK MTO '

7l49e9Sl «

PC

SLIDE MSK NTO f

71492954 4

PC

ROD ACTUATOR f

71492955 I

PC

PANEL CABLE SUPPORT t

714929M B

PC

SUIOE CARD f

71493189 «

PC

BUTTOMt MIHSEO PPLATIC-BLK> t

7149296* 4

PC

BUTTON SKITCM »

71493053 4

PC

PANEL MITCH/INDICATOR t

SlSStiOO 9

PC

FAN* 5«CrN U5V 5t/60HZ IPH 1

94375401

PC

SUAROt FAN 56/60KZ f

77«1809« 2

PC

FLOPPY DISK ASSY »

71493064 1

PC

FOOT »

91976649 3

PC

MSCR PAN PHL M4X40MN i

91975724 5

PC

NUT HEKASON SZ 5MH (

'

BUILD ARC 440

ASSEMBLY PARTS LIST

VHSl

022 01

023 lOi
824 01

025 01

026 01

027
028
829
838
831
832
833
834
035
836

AisiwKr HWMf t at nv.

i mm'i '\ 1 , B

PAr *iuHHt

15164911

15164917

91976758 ^

91976B64 «

91976652

91975706

71493078

51918435

51918188

93169381

919756*4

93522018

94374980

69646204

51885706

REPLACED BY 15632572 14165

125

INA

VAtT MtCtlPTlOM

MSCR HEX-LK PLN N*XaMM STL ZP

NSCR HEX«LK PLN M5X8MM STL Z

MSCR PNH M5X10MM

MSCR NACH FLH ttSXlOMM

MSCR PAN ^HL M5X18MM

MASHER LK METRIC M5

STANDOFF HEX METRIC CRS

ENBLENt CDC ID

$P8« CONP

ST0FF<N0.1/'4 .25GL RD ZINC

WSHR METRIC SZ 5 SCREW

PLUStSNAP BUTTON 1 1/4 DIA HO

STRIP CONTACT

HSHRt NO.tO DISHED LOCK STL

BUMPER SELF STICKINS

0836 T0TAL LINES

mur BATl

6*-**-b4

STATUS BATI

o».»4.Be

fM CHANOI NO.

e«tl41i5

FA501A

KO. HO. OUT

09>84-S0

62949100 C

7-13

.»KD «»c t4. ASSEMBLY PARTS LIST

HMn Mit

MOC

nuCMutet HO.

09-tt-8t

1

0UUU5

•n.

AtHMWV WVMitll ; Cft [ HV. |

W».

MKMraoit

IK

lf*IW»

•TAIU* Mn

MO. mtr.

mtMi*

JUifl

iMs??iB:9! B 1

D

»CPL«CeO tY 15t32S73 141«5

e

|MA

e9-t4-IO

FASOIS

0«»«>««0

TfcwtflW

*'

CAtT WMMIR J»

*t 8W*NT>T^

U/M

Mir MicawnoM i

K no

KO, NO. IN

■». MO. Ml

Uh

MC M

<m owl

• •1

ti

•tsotiiojs

PC

RtPLACeo tV »1409022 t4l«S

t<t

ti

«6*4tlt*il

n

CD ASSY 9BCD DISK CONTR

••3

ti

t0«4«t4eJT

w

CO ASSY 9IK0 P«R SPLY

••4

ti

904MI41

PC

CD ASSY 9BND lACKPLAMC

••9

ti

Ti*9>03Z

PC

COVER «TAL AL

•«6

ti

ti493e3T

tc

PACE PLATE (SM) PAINTED

■

MT

ti

TI*93tSt

PC

■ASE NETAL CRS

tot

li

TUtjrtSO

PC

TRACK DISK MT8

tt«

ti

Ti4«e991

PC

SLIDE DISK MT8

tie

ti

Ti*929S*

PC

ROD ACTUATOR

tu

ti

Ti49Z955

PC

PANEL CABLE SUPPORT

tic

»i

Ti49Z9t«

PC

•UIDE CARD

tis

ti

71493119

PC

SUTTON* HIN6ED «PLATIC*BLK>

tu

ti

71492968

PC

BUTTON SNITCH

■

tl9

ti

71493053

PC

PANEL SHITCH/INOICATOR

tt*

01

sittttoo

PC

PANt StCFM tlBV SO/tOHZ IPH 1

tlT

01

9437S40I

PC

eUAROf PAN 50/6tMZ f

til

ti

mitoot

PC

PLOPPY DISK ASSY »

tl«

01

7i4930«4

PC

POOT 1

ttt

oi

9i97«649

PC

MSCR PAN PhL MAX40NH 1

til

ti

91975724 i\

PC

NUT HEXAtON SZ SNM I

o

BUILD ARC 440

mi.

lit

t23
t24
tSS
tBt

t«7

•t*
t29

tst

tSI
t)2
t33
t34

tss
tst

ASSMHtV HUMMt ] »

ASSEMBLY PARTS LIST

Uftw?tff;».

MfT MUMU ■

15164911
15164917
9i9767St
9i976t64
91976652
9i975T06
71493078
Si91S435
91918188
93199381
91975684
9352Z0I8
94374900
09040204
5i 805700

REPLACED BY 15632973 14165

125

INA

HSCR HEA-LK PLN N4X8MM STL ZP

MSCR HEX>LK PLN M5X8MN STL Z

MSCR PNH NSXiONM

NSCR NACN FLH N9XitMM

MSCR PAN PhL H9X10NM

HASHER LK METRIC H5

STANDOFF HEX METRIC CRS

EMBLEM* CDC ID

SP6* COMP

STOFr.NO.1/4 .2S0L RD ZINC

«5HR METRIC SZ S SCREW

PLUS* SNAP BUTTON 1 1,^4 01 A HO

STRIP CONTACT

KSHR, NO.lO DISHED LOCK STL

BUNPER SELF STICKINO

0036 TOTAL LINES

WtR •Aft

ttAtm »*n

••-•♦*»o

f CMAmi

14165

FAStlB

>. OVT t/N

09->08-80

WK IN mt OUT

o

7-14

62949100 C

r

6

c

Buao «c ♦« ASSEMBLY PARTS LIST

1 MnNT VATI

Mot rtU CNAHOf MO.

1 09-08-80

1 00014165

BIV.

AttltMtf NUMH* ; C»

nv.

WHO. MKWmOU

MC 11AIWI

■TATUI DATI

•MC. Mir.

fill »*tf

AIAO

iS«3221l!T

e

n

RJfPLtCED tV 15«a2574 14165

)

NA

o9-«*-eo

8R610A

09*08*80

r VINO HO

"

fAn NUMUIl ' c

h{ OUAKTIfY

it/m

PAtV MKimUN MCJ nft

KO. NO. m

■CO. HO. OUT

1/H WK m 1

WK OUT

001

01

6630«31t !

PC

PEPLACED BY 61409021 14U5 1

003

01

«64*61*0 1

PC

CO *SST 9BK0 PKB SPLY <

004

01

9«**6143 1

PC

CD ASSY 9BM0 BACKPLANE I

005

01

7149303216

PC

COVER NtTAL AL '

006

01

tl4»303T 1

PC

FACE PLATE «SM) PAINTED 1

SOT

01

TI4930S0 (

PC

BASE NETAL CSS <

IOC

01

T1492956 J

PC

THACK DISK HT8 1

••«

01

Tt492951 (

PC

SHOE 0I5K NTS 1

010

01

Ti 492954 '

PC

BOO ACTUATOR

on

01

71492955

PC

PANEL CABLE SUPPORT

012

01

71492966 1

PC

8UI0E CARD

013

01

71493109

PC

BOTTONt MINBEO #PLATie-«LK)

01*

01

71492968 <

PC

BUTTON SKtTCH

015

01

71493054 1

PC

PANEL SHITCM INDICATOR

016

01

SI 866600 ^

PC

FAN, BOCrn 115V 5C/66HZ IPH

OIT

01

94375401 1

PC

eUAROi PAN 50/60HZ

eit

01

t7«il8000 !

PC

PLOPPY DISK ASSY

010

01

71493064 1

PC

rooT

ezo

oi

91976649 .

PC

WSCR PAN PHL M4X40HM

OZl

01

9I9T5724j!

PC

NUT HEXASON SZ 5MM

022

01

l«1649ni(

PC

MSCR MEX-LK RLN H4X8HM STL ZP

o

1

BUILD ARC 440 ASSEMBLY PARTS LIST

- - '

mm MTi

PAM

nU CHAHCI MO.

04-08-80

i

odttUUS

mv.

ASIIUKV NUMHR | » HV.

VMO.

HKiimoN

MC

STAlUt ItATUt Wrn

IMG- H«p. nu »An

0860

_, lS63221i:7 B

REPLACED BY 15632574 14165

e

INA

09-04-80

8R810A 09-08-80

T MMBMO

PAIT MkNWMV 'cD »! OUAMTfTV

U/l*

rAtT MKUrriOM

MC

no

fCO. MO. IM

KO. MO. OUT

»/M

WK m

WK OVT

023

01

lS1649t7{5

7

PC

MSCR MEX-LK PLN NSXeMH STL Z

024

01

91976758 2

2

PC

MSCR PNH M5X10NN

025

01

91976864 8

PC

NSCR NACH rLH NSXioHH

026

oi

91976652 7

PC

MSCR PAN PHL MSXIONM

027

01

91975706 2

PC

MASHER LK METRIC «5

028

oi

71493078 1

PC

STANOOrF HEX METRIC CRS

029

61

51918435

PC

EHBLEM, CDC ID

030

01

51918188

PC

SP6, CONP

031

oi

93109381

PC

ST0FF*N0.1/4 .250L RO ZINC

032

01

91975684

PC

N5HR METRIC SZ 5 SCREW

033

01

93522018

PC

PLUStSNAP BUTTON 1 1/4 OIA HO

034

oi

94374900

2

125

PC

STRIP eONTACt

035

oi

09040204

1

PC

MSHR, NO.IO DISHED LOCK STL

036

oi

51805700 9

PC

BUMPER SELF STiCKINS

0035 TOTAL LINES

62949100 C

7-15

mm'mmAmmkm%r m^tkw^^m ■ itfvv

fWIt M»

fAOl

nt CMANOf wo.

■UILO ARC «4«

wo"

A99ElfU>kl rMKI9 M9I

•f««a*eo

1

•••I4US

MV

1 AlltlMlV HMIHI *»

1 i««i»i» «

wicnrriON

MC

IIAlUt

HATVI Mil

■NO. mf.

mi Mif

D

w

LtC^D lY 19&32STS UltS

•

|N*

•♦-#♦-•0

MSIOB

•••••••»

1 'tmuo

toi

•i

Msevsi* i

• h( OUANm*

U/M

rMtMKttmoM

ItC

n.

KO. NO. m

HO. NO. OUT

•/H

m IN

WKOtfT

^C

RIPLACCD BY tUV^tZZ I4U5

•03

•i

«a**6i«« 1

PC

CO ASSY 90110 PMR SPLV

•0*

•i

9S**«1*3 ]

PC

CO *SSV 9BM0 BACKPIANC

•OS

•1

Ti*«3ff3> 1

K

COVER HETAL *L

•0*

•1

TI4M«3T 1

PC

PiCE PLATE ISM) PAINTED

901

•1

Tl«f3«S^ 1

PC

BASE METAL CRS

•••

•1

Ti«*2»S0 J

PC

TRACK DISK NTS

••«

•1

TUtZVSl 1

PC

SLIDE DISK MTe

• It

•1

TU«Z«S* '

PC

ROD ACTUATOR

til

•I

TI4«Z«SS

PC

PANEL CABLE SUPPORT

•IZ

•1

Ti4«Z96t 1

PC

•UIDE CARD

• 13

•1

TI493tB« t

PC

BUTTONt HINSEO RPLATIC>BLK)

• 1*

• I

Ti4«Z«6« '

PC

BUTTON SXITCH

• IS

•1

Ti 4*3054 a

PC

PANEL SniTCH INDICATOR

•u

•1

;isa64ta i

PC

PAN. S«CFN 115V St/BtHZ IPH

• IT

•1

•43TS4«I

PC

•UARDt FAN SS/ABHZ

•la

•1

tT6l««I0 I

PC

FLOPPY DISK ASSY

•1*

81

'ri493ri«4 1

PC

FOOT

•t«

«t

91«T6»4«{3

4

PC

MSCR PAN PHL H4X40MM

•II

• 1

• l»TSTZ4! S

PC

NUT HEXAOON SZ SMM

•M

ii

lSU49Il|«

4

PC

MSCR HEK»LK PLN M4XBMM STL ZP

o

1

1

t

!

BUILD ARC 44, ASSEMBLY PARTS LIST

fmn •Alt

PAOI

Mtl CHAIKll MO

t«-*«-te

'

«4«UU5

WV,

•••0

-

tMMMT NUMHB ; CO

HV.

MIB.

me

•Mrwt

If ATWt MTI

IMO.

HI

,,._

fHM MTf

i563ZZlZ S

B

REP

LACED BY I563Z575 14165

e

INA

09**4-eo

BR810B

09-»B-te

t iiwHe

"

»tT NWMHI ](

*[ OUANTnv

itm

MIT HKMniOM

MC

nt

Ko. NO m

KO. NO. OUT

l/K

WV Ml

8WOWT

•t3

IBI*491T

PC

MSCR HEX-LK PLN M5XBMM STL Z

•Z4

9I9T6T5B i

PC

MSCR PNH MSXIOMM

•ts

919T6B»4

PC

MSCR MACH FLN MSXIOMM

•Z«

919T66BZ

PC

MSCR PAN PHL MSXIOMM

•ZT

9197ST06

PC

MASHER LK ME7RIC MS

tZB

71493078

PC

STANDOFF HEX METRIC CRS

•Z9

5191843S

PC

EMBLEMf CDC 10

•30

51918188

PC

SPSt COMP

•31

93108381

PC

ST0FF«N0.1/4 .ZSSL RD ZINC

83Z

91975684

PC

WSHR METRIC SZ 5 SCRCM

•33

935ZZaI8

PC

PLUBtSNAP BUTTON 1 1/4 DIA NO

•34

9437490C

}2S

PC

STRIP CONTACT

•35

•9«40Z04

PC

MSHR. NO. 10 DISHED LOCK STL

•36

5i885700

■

PC

BUMPER SELF StiCKINS
8035 TOTAL LINES

■
}

o

o

7-16

62949100 C

r

6-

o

o

4
z

Mm

CC, 1 D

u.

p

■=3.

&■

113

b

4^

CD

62949100 E

7-17

euiL" *bc

Jl£eS.

01

• 01

002 01

003 {01
OO^JOJ
OOBjOl
OOTJOl

o««|oi

009 j 01

oiojoi

Oil I 01
01*|0I

oisjot

i

Ot» 01
01*102

OlT
OIT

018

OIV
01«

0?0
020

021

0?*

tt3p93ia :S

2J0

wv
U

ASSEMBLY PARTS LIST

=r

T)»»?«52:«
TI*9?9S3:0
95587103 :3
l«l»«iS«>

i5oi2«o»;v

4*6T*u34:2

1«I»«91T S

9J 974625: 3

lri2Sao3>

l»12Ttlli2

»!9756»»:2

♦»6T*«34:T

517»r218:«
51 797218 1 8

2«53*7o7;5
5I7S8103.9

51906200:*

52K10001 9
5'KIOOOI :9

52810005 ;«
$7810005

51906001 6

9197572* is

WtVM

2*9
2*9

333
458

708
833

PC

»b»cket si(iTrH/riL7Ei»/«roRM

COVER 5KITCH/FH.TEB

CB 0-P 250 V»e 3 Uf>

FILTER RFl

RSHSl SNAP-tN ,500 M/H .3811)

CONN POWER "ECEPT

MSCR HEX-LK PLN M5X8MM STL 2

MSCR PAN PnL M3X6MM

MSHR. NO. 6 SPO LOCK STL 7P

MSCR PAN PHL »>32X.2Ss STL 2P

WSHR METRIC SCREH SZ 3

CONN PW RECPT

LU6t NO. 10 CRHP-R 22-l8*we
luet NO. 10 CRHP-R 22-UAws

SLV«. 3/1* MT/SHRINK BLK UL
INS SLVtCLRiPVC HE*T SHRINK

CONTi SkT 20-1*o« .ISOIT STR

«|R 180A STRD BRN 600V UL PVC
MIR 180* STRO BRN 600V UL PVC

NIR 186A STRn SRN 600V UL PVC
KIR USA STRO Of*N 600V UL PVC

CONN, 3 SKT PLUO flG 1 NYLON

NUT NEXAOON $2 5MM

«3-12-Bl I

09-0*-80 I '*50l»

0001*98?

main
03-12-Sl

1*199
1*199

»*199
1*199

1*199
1*199

1*199
1*199

8030
8030

8030
•030

8030
•o30

8030
8030

o

BIIILO ARC 230

0861;

025

026
027
028

♦»By?i?iS

91975671 :8
61*08888 is
52810006 is
10125605:5

ASSEMBLY PARTS LIST [-n^m

REPLACE D By 61*09021 1*1 65 i A I INA

6
REF

♦ 17

HASHER ex TOOTH SZ 5
REPLACED BY 61*09023 1*165
NIR 188A STRO BLU 600V UL PVC
XSHR, NO .6 TYP A PLN STL ZP
0«27 TOTAL LINES

MAtUiMn 1

1*199
1*199

(MM T MUOUMMMO.

I MIMIf

Us-U-M

FASOIA

•030
8030

o

7-18

62949100 E

(

6

o

o

Ban Apc 230 ASSEMBLY PARTS LIST

HHHrMtf

P*M

NUOUMMNO.

03-12-81

1

. 00014582

m

MMMKVNUMMI iCb

«lv.

MW.

■HBWIMI

MC fUTUI

IT.TVIMta

»M.«fir.

lU HTI

UB60

66309319 :3

RePCACEO BY 61409022 141 65

* IN*

09.04.80

F*501B

03.12.81

t mmm

u

PMTNUMMI |C

3 *j auAMmv

U/»

MirMmntOM

MC

yu

ICO.NO.M

KO.IIO.OUT

»/«

MM

WKOUI

OSl

01

TU92952i<

PC

8BACKET SHITCM/FILTER/XFOPM

002

01

71*92953 i<

PC

Cover skitch/fi^ter

003

01

95587103 1:

PC

CB 0-P 250 V»C 3 *MP

00«

01

151605«l(

PC

FILTER RFI

005

01

15012408 il

.

PC

aSH6< SN4*>tN .500 M/H .3810

OdT

01

♦♦67*o3*i<

PC

CONN POKER RECEPT

ooe

01

15164917;!

PC

MSCR HEX-LK PLN MSXeMM STL Z

•o»

01

9197662S;:

PC

MSCR PM P««t. M3X6MM

010

01

lal2S803i(

PC

WSHR, N0.6 SP8 LOCK STL ZP

ou

01

1012711114

PC

MSCR P«N PM. 6-32X.250 STL IP

012

01

5191HT89I!

PC

XF«R STEP O0i«N 22«/240V

013

01

15165001!!

PC

NUT METRIC HEX-LK H5

01*

01

9 19756*9 ji

PC

KSHR METRIC SCREW S2 3

015

01

♦4674 b36; 7

PC

CONN PBR RECPT

016

01

51797218 ;«

PC

LUe. HO.IO CRMP-R 22-184W6

OlJ
OlT

01

02

24534707;!
51756103:9

S83

249

FT

SLVSi 3/)6 HT/SMRINK BlK UL
INS SLV*CLR.P»C HEAT SHRINK

*

14199

14199

8030

B030

OIB

01

51906200 ;4

1

PC

CONTt SKT 20-14S4 .130IT STR

01«
01«

01

02

52810001:9
S2B10001!9

250
458

FT

FT

wIR 188* 5TR0 BRN 600V UL PVC
MIR 189* STRD BRN 600V UL PVC

14199

14199

8030

8030

020
020

01
02

52810005 :g

52810005:0

708
833

FT
FT

«IR 186* STRO 6RN 600V UL PVC
HIR 186* STRO BRN 600V UL PVC

14199

14199

•030

8030

"r:~r:-

rt. -;-=. tzr

BUtLO ARC 230

ASSEMBLY PARTS LIST ,3-»-Ti

mjt

022
023

024
025
026
028
0?»

663B9319;3| DIP

ce M MiMimv

51918969
51873600
91975724
91975671
61408889
10125605
51758101

REPLACEO By 61409022 14165

2

6

REF

2

001

188

SWITCH V0LTA6E SELECTOR
VARNISH INSUL REO SLPT
NUT HEX460N SZ SMM
MASHER EX TOOTH SZ S
REPLACED By 61409024 14165
MSHRt N0.6 TYP « PLN STL ZP
INS SLV CLR PVC KE*T SHRINK
0029 TOTAL LINES

IN*

09-04-80

14199
14199

00014582

F*5018

■09. HO- OUT

03-12-81

8030
6o3o

62949100 E

7-19/7-20

o

O

6

o

'.©

PARTS DATA FOR PRODOCTION UNITS ONLY

o

o

r

6

DWN

U.Glsier

fi/Aor

B

fnl

nw

TlTLt

icpi i;n/fin tti

n

PREFIX
SPL

DOCUMEKT NO-

REV

CHKD

7)^rf,'!w

?7<=ll

■lihlMMHI nriTLj.ni, ci rvTDi r"'iiTri^ mufurTr

bbBlBMD?

L .

-MFC

i^fet:^/

^

FI»ST USED on

FA501A-D

^^

SHEET

1 of 4

JPPR

^. / (^ ylj,. c

?->fe

CODE ICENT

1S12Q

'Z jyy /i

^ Jjf

SHEET REVISION STATUS

REVISION RECORD |

4

3

3

1

REV

ECO

DESCRIPTION

BRFT

BATE

APP

A

A

A

A

la7S-f-74

RELEASEI CLASS /\

*•?-&

&^

£

A

fi S

IV2?2

/\DD F/N Ife

OS

fSO . .fBK-.

C

<:

c

c

M3.76,

0H& fitj /,i2,

fe.^ Ec-o

ee^

iH-n

¥f

D

D

D

:>

1^571

7,PEnrt Hn-E.3

J-J-* (

?>r

£

J>

£

£

/¥<U.S

/)i)i£-S> fA' is

B.&.

y/i/^j

r-^..-..

f^

f^

P

F

H&BS

fiiB&i) ^/?/)M3*li7E 7

ae

Jn/eltir

F

6

G

&

WKtO

eevisPD PEE ECO

1 !-»-?(

n^v

'.;^

—

H

H

H

H

14685-

ADO fASOI/t conPii.

B-S-81

iij/.ti

vtt

—

--

-"

J

J

J

J

H9SS'

/^£l^/S£-£: P*^ £ca

££

y/y^^

we

'

/r

J

-t:

1^

z^-??/

CJttA/aei f^Z/y /z 4^1-0

£S

i/z'/i^

v:e

t

L

I

L

\L

'^(,t

^JUii

s-'i-u

-rue

NOTES 1. Quantities sho
EQUIPMENT Eq
FASOiA 60 H2

wn

UIP

are those used per equipment. CJuantltle
MENT CONFIGURATOR TOP LEVEL ASSY
15632205 15632572

s used for FASOIA
FA501B
FA501C
FA501D

are
are

are
are

under Heading A
under Heading B
under Heading C.
under Heading D.

FA

501

D 5

H

Z (

CDl

10)

1

563

298

1

15632982

DETACHED LISTS

HUNTED INUJ.*.

o

o

SSr

OONTDptaMA
CORTCMAnON .

CODE IDENT

SHEET 2

SPL

DOCUMENT NO.
bb313M07

NOTES! 2. These parts are the total required for a unit with no options installed.

3. The FA501A/B could have 3 RAM options of 8 RAM IC's for each option for a total of
32 RAM IC's in the unit. This is standard equipment for the FA501C/D.

"^ Find Numbers 1 thru 7 and 17 ore for the "JBEJ Controller Board-

/^\ Find Number 1 is the signal cable used to connect the Primary Flexible
Bisk Subsystem to the 1ST Terminal.

A

t.\ One of these devices is required on the last device on the Plato 1ST Parallel I/O
channel daisy chain configuration.

/7\ Original production units were built with P/N 90446140. Current production
units are built with P/N 90446443 . These cards are Interchangable .

•.WINTKD m u.s *.

62949100 J

7-21 •

CONTROL DATA

CODE lOENT
1S1BD

SHEET 3

SPL

DOCUMENT NO.
bb313>lD7

REV,

FIND
NO.

PAST
IDENTIFICATION

OUANTITV DEOUIItED

UNIT

OF
NEAS

HOUENCLATURl
0* DESCRIPTION

iPECIFICATIONS,
NOTES, OK HATERIAt.

B

C

D

t

bfaaia}70

1

271b 2KXB ROM

A

s

lSlS3fl?l

n

Mllb IbK RA(1

A

3

XSlb3201

2fiD Processor

A

M

isitaiMM

FJ1711 »isk Controller

A

£

151b3MSfi

1517 snt,

A

b

1S1I.3M51

HSl'i Interrupt Cont.

A

7

lSltMN21

1

28DA-CTC

A

A

ISlbSMES

bDHZ Power Cord

t

blMO&SbS

eS Pin I/O Cable

A

ID

1b837'iD7

Circuit Breaker

11

77bl«DDD

Flexible Sisk Assembly

IS

90446570

9BED-3 Controller Board

13

lOMMtlMD

REF

REI

■iBKIl Power Supply

A

m

lOMMtms

IBni Backplane

IS

I£b3a311>

FTllbA Terminator

A

lb

bllOIDSl

AC Entry Assy 60 HZ

USED OH SERIES CODl
A02/C01 AND LATER

i7

bb31BD7i

e7lb SKXS Rom

A

18

71493304

■SCR Shoulder Nylon

19

90446443

lAFD Power Supply

Interchangable
with F/N 13

20

90446571

ConCroller Board

w/Full Memory

**ai«i ittv. t/Tt

raiHTCO IM U.S.*.

CONTROL DATA

CODE 1

DENT

SHEET 4

SPL

DOCUMENT NO.

66313407

REV.

L

f tND
NO

PART
IDENTIFICATION

QUANTITY REQUIRED

UNIT

OF

MEAS

NOMENCLATURE
OR DESCRIPTION

SPECIFICATIONS.
NOTES. OR MATERIAL

A

B

c

21

15165426

1

50 HZ POWER CORD

22

61409022

1

AC ENTRY ASSY 50 HZ

USED ON SERIES COD IS
B02/D01 AND LATER

23

51918789

STEP DOWN TRANSFORMER

USED ON SERIES COD ;S
BOl ONLY

24

95587103

1

CIRCUIT BREAKER

USKl) ON SEKiES UUU :b
AOl AND BOl ONLY

25

15164356

1

LINE FILTER

USED ON SERIES COD :S
AOl AND BOl ONLY

**it«i

»K¥.«/7l

^ftlNTCO INU.I.*.

o

\^'

o

• 7-22

62949100 J

r

cf

o

o

DWN

U.Gla^r

fi/SDl

ffl

1!i

iWr

TITLE

■;r

H7

PREFIX
SPL

DOCUMENT NO.

REV,

CHKD

/}^'h

f-^l

^^^^^^■B nnTmntr pii-UTntr- vTri/ ci inn^ <^*i- m

bbBlBMOS

K

EHc cb^r;^^.../...

y^^

MFC

^KA.., f *«.*J

FIRST USED ON

FASOIB/D

SHEET

1 of 3

APPR

<-//. /(« ■-

yj-;>

CODE ID£NT
1S1B0

r!, JiAL

'fie.

SHEET REVISION STATUS

REVISION RECORD

3

e

1

REV

ECO

DESCRIPTION

DRFT

DATE

Arr

A

A

n

A

lZ7£9-74,

RELEASED CLASS "A"

y

%3-^

#«./

&

&

£

6

/-^2,y(h

/f£//S£.^ '^iE/<' £C(5

BE.

i/'V^fi

i^f

c

c

C

C

I4S7I

C«& r/A) 1,13,11, HlCTT 1X^3

MJJfe

JO-,!"

"^'l

t

c

b

c>

/'fi'&S

AbbEli //a) /f

ftS.

7//*/j>/

-rsr-

a

£

£.

E.

Mti^

AttSO f/fJ/

£S.

>4^/

tzt

E

F

F

F

14820

REVISED Pet

T

l/-i-J

■ifl

G

G

G

6

I46&5

KW Ffi50\/D coufk.

«-2l-8l

*ff

—

—

-

—

-

//

^

/i'

//

/■f9J-S
/S7-?/

£C<3

£■£

//^i

i'.'.*^

--^

cr

//

T T

^'/-W

SB-

^^

wt

i<

i<

K

k

I5S6,7

SY <.iS/3'i'07

/"O

j/Z./i'.'

Tt.'E

\

11

\/

I

—

\

F

t

f

/

V

1.

^

NOTES: 1. Quantltie

EQUIPMENT
FASOIB 50 HZ
FA501D 50 HZ (CDllO)

s shofc

IS

m are chose used per equipment. Quantities used for FASOIB are under Heading ,
WIPMENT CONFIGURATOR TOP LEVEL ASSY FA501D are under HeadlnE

15632206 15632573

15632981 15632982

DETACHED LISTS

llNTeP IMU.S'A'

^S"

CONTXplDIMA
CORTOIKVnON .

CODE POENT

SPL

DOCUMENT NO.

bt313MOa

K

NOTES!
2.
3.

These parts are the total required for a unit with no options installed.

The FASOIB could have 3 RAM options of 8 RAM IC's for each option for a total of
32 RAM IC's in the unit. This Is standard equipment for the FASOID.

/l" Fine Numbers 1 thru 7 and 17 are for the IBEB Controller Board.

/SA Find Number IQ is the signal cable used to connect the Primary Flexible
l^isk Subsystem to the 1ST Terminal.

l^\. One of these devices is required on the last device on the PLATO 1ST Parallel
I/O Channel daisy chain configuration-

n\ Original production units were built with P/N 90446140. Current production
units are built with P/K 90445443 . These cards are Interchangable .

TED IN U.S.*.

62949100 J

7-23 •

CONTROL DATA

CODE IDENT

IS-iHO

SHEET 3

yt

DOCUMENT NO.

bb313Hpfi

REV.

CIHO
NO

■"ABIT
IMNTIFIUTION

OUANTITr HEOUIIIED

UNIT

OF
ME AS

NOMENCLATURE
m DESCRIPTION

ircciFicATicNS.

NOTES, OR MATERIAL

B

1

bk31S070

271b BKXB ROM

A

s

151S3821

32

mib IbK RAH

A

3

isibsaoi

ZfiD Processor

A

><

ISlbSMMM

FW7'il Jisk Controller

A

5

lSlb3M58

1S17 IMA

A

b

lSlt3t51

■ISn Interrupt Cont.

A

7

ISlbMiai

Z80A-CTC

A

a

iSltSMSt

SDHZ Power Cord

t

blMOIDSS

AC Entry Assy

10

tlMDABbS

S5 pin I/» Cable

A

11

1bS37'iD7

Circuit Breaker

15

77biaDD0

Flexible >isk Assy

13

90446570

9BED-3 Controller Board

m

"^DM^bl^o

REF

REF

IBtCI Power Supply

A

IS

■)0M><bli|3

tBtn Backplane

It

15b3231b

FTllbA Terminator

A

17

bb31S07],

S71b EKXB Rom

A

18

71493364

SCR Shoulder Nylon

19

90446443

1

lAFD Power SuDolv

Interchangable
wi th F/K 14

20

90446571

Controller Board

W/Full Memory

o

AAtiw ncv,*/?!

rmmtto m u.».*.

C^

M-.

• 7-24

62949100 J

r

6

U. Glaper

j/gpj

gmH

fW

TITLE

~~~

bO

HZ

PREFIX
SPL

DOCUMENT NO

MV

cnfsp . 1

1^

|||||||||||M SPL SECONDAKY FLEXIBLE DISK

htaiBvo")

.£

Mro

JtB^^H —

i.X'^

FIRST USED ON

BRalOA

SHEET 1 of 3

APPR

'T- H,H,^

f-S'/t

CODE I0EN7

/^/p iif^A^

TA/s,^

- —v-' ' '■■

SHEET REVISION STATUS

REVISION RECORD

3

E

1

REV

ECO

DESCRIPTION

DRFT

DATE

APP

A

A

A

A

IZ7S4-7i

RELEASED CLASS 'f(

/

f-3-Se

,*<!/

B

fi

g

B

14292

ADD F/N 7

DS

960 5?3^_

c

C

c

i-

/fj??<P

*i!)£i3 ^ <(• .^^ -WTfc J

S^

•^^/

<^

D

c

D

D

|<^8^o

eeVlS£D PEB. eco

ll-l-i'

af^

£

£■

B

£.

r+999

,«=// e *i/,*s ia-ff6zfo

£S.

i/'.tM

Vie

'

NOTES: EaylPMENT
TOP LEVEL

co^

AS!

FIGURATOR - ISbSaSD?
lEHBLY lSt3aS7M

DETACHED LISTS

o

^5"

COHmpLDWA

oospoivnoN .

CCOe OENT

isnao

DOCUMENT NO

bb313H0-1

REV

NOTES: 1. These parts are the total required for a unit with no options installed.

^\ Find number Z is the Signal Cable used to connect the BR61DA or BRBIDB to tf)e
FASOIA or FASDIB.

/S\ Original production units were built with P/N 90446140. Current production
units are built with P/N 90446443. These cards are interchangable .

o

MIIHTCO IN U.I. I

62949100 J

7-25 •

o

o

62949100 J

7-26

r

6

OWN

W.Clasec

a/fiQi

■M

lid

Ifff

TITLE

so H7

1

PBEFIX

SPL

OOCU«IEMTNO

REV.

x'^-JD

^-$^1

■■■■■■Ml roi «^M»«.»^»,. ei rvTm c- 1%T<'*'

l.b313M10

b

Er<? ...«

aiflv^!!.

■■■■F

MFC

MC,. '

F(R$T USED OW

BRfilOB :

IHEET 1 of 3

APPR

PTTt^

\?-*l5

CODE lOENT
151S0

iT/^Ml W/I/^A

SHEET REVISION STATUS

REVtSION RECORD

3

s

1

«e»

ECO

OESCmPTlON

DBFT

D«TE

APP

A

A

A

A

/275#vK

RELEASES CLASS "A'

_y

^Sl-^c

W-

£

£

&

£

fiSif

Md^^'S't^^^'vt.j

s^

M^A/

tr

c

e

c

c

(4azo

EEVlSECi pee ECO

Br

n-i-f)

afcf

t>

7i

/)

a

H999

/=7^A/S l^/IS 9044629O

^<£.

i/^^n

tt/e

TCP LEV

NT CONFIGURATOR - l5b32S0a
E:L ASSEflBLY lSt35S7S

DETACHED LISTS

o

©

B5"

OOt'mfXOMA
OORpOIVaiOM .

NOTES!

CODE IDENT

IMEET a

SPL

DOCtWEHT HO

i.i>3i3ma

REV.

A

1. These parts are the total required for a unit with no options installed.

sX Find number 3 is the Signal Cable used to connect the BRfllOA or BR810B to
the FASDlA or FASOIB.

/3\ Original production units were built with P/N 9044€140. Current production
units are built with P/N 90446443. These cards are Interchangable .

62949100 J

7-27

CONTROL DATA

CODE lOENT
1S120

SHCET 3

SPL

DOCUMENT NO.
bb313410

REV.

Fmo

NO.

lOeKTiriCATlOH

4 QUANTITY KEQUIREO

UNIT

Of

HEU

MCMENCLATURE
OR DESCRIPTION

(PECIFICATIONS,
NOTES, OR MATERIAL

1

151b SI eb

1

SOHZ Power Cord

2

bmO^DPE

1

AC Entry Assy

3

bi>(oa<)7b

1

Secondary Signal Cable

A

M

«ib637^07

1

Circuit Breaker

S

7?blB0DD

1

Flexible tisk Assembly

b

■lo^^bl^O

REF

IBICl Power Supply

A

7

nOMMblM3

1

tent Backplane

8

90446443

1

lAFD Power Supply

Interctiangable
with F/N 1

o

#>IIMt«D W U.«.«

o,.

7-28

62949100 J

(

6

%

If

to

O 3

U o

IX *

*fi ^ IB —

r- ♦ 5 2 o

i nn

Si!

S S s <>

i § i i S i

M ti^ o S 5 ^

— K ^ U ^ ^

2 £ tj r jj B

* »; s a E 5

sg r: 3 g 2 3

tu ^ *^ t^ v> ij^

I

?hJ

U5

(M

o

n

i,*S

s

s

= sS

•«!cS

So*

m

K g to

KS^

=^i^.

o

S -

S n

>■ o

s *

s o

* 3

62949100 J

7-29 •

?ir

» R $ 5

cv C; ♦ w

S ■" J ~

§ 8 i

Cd

S ea rJ

8*

in

i g

S 9

S

U I/)

E S

= 5[

.<K

«

?i.;

si

est

iil

o

hi

s* ** *-

•/»" pj

9
9

s

E3

S

U

7-30

62949100 J

6

rt

^

\

oO u O uj

(M

|^/90ig99ia

11 1

-ill

K U U «j

^ I i|

*♦ M K 31

UJ

(J

g

« -

[iiiu"

!S

o

«

- ssg

B'S

=:g~

-III

K.-*-

•<

SC$

1

u a£ «

*-

:;

Jtf

.>-

,.,«

U.S«

S_"

= £ s

-tu

s

-^ -

K _

" rJ

-so

s K

o *

' 3

C4

o

62949100 G

7-31

|t/9Q|g99a

«^ "" ♦ S .',

I I

i 1 i s^

ui »? tq (o ^

4S

-ii

in

us

5"

E ^

-It'

8

s

Ci

s

I

1 o

n

w -

J

BS

\..y

CO

U

7-32

62949100 G

r

6

%

■^

_*

.^

i

'■^

TJ-'-h

i

■^
J

*

S

\ -y

^!

xj •

4^ Jt J

1

i

1

5

^

^

-

■i

S'

li:

^rll

1

i

^

5

■^

a

'5

I-

<SJ

1

{

d
s

5

ft

%
J

e

1.

1

s
1

s

1

•i

i

^ a
■ -J

is

si

i

]

ti

j!

•if

Ill

I

t

«

■J

^

u. »

.5

^kii-U

^ a «

-.-5 > 5

■^

IJ

o

W u

^

h -''

^^ <r

- 3 > i

5

«•

B

£

a

w -

l-l-h

7X2

- 3 > D

i

i

z .

K
s

«vf' J5

Sppeee

a a a. o. ex
(- ^ ^ ^ xh in

^0

> -

It
5 -in

i- ^U- t/) J tj >

>/i * . 2 < 1/-.

^ < **" _ ^i^Ul

i- w ? tti ^-rr-tj
a < E < 2"^s

o

o

M^

<^ o

<^

<0

62949100 J

7-33

i

s

!2)

! 1

k

A,:

WW

— iz

^ 5&i

)

\ )

\ [l

T1

\

u

lie':

u> f- <
r- O w

ri^

O

w

7-34

62949100 J

r
6

o

BuuD «..c MO ASSEMBLY PARTS LIST

mm MTi

MOf

»RI CNAHOI NO

•3-3»-B3

1

••tisiu

«v.

AiHMH* mmmt < c«

HV.

tmc.

MKHnWM

m

ITATUI

•TATUt MTt

(■0. ntr. Hit »An

0*60

1»63ZSTZ:2

«

fo

SBS« PrIMArV 60HZ ct*>

S

rCL

C9-«3-B0

FA5»1A OS-Sl-BS

T tNtMOJ i>

Mr mmmt

• |m| «UANTIfY

v/m

MttMKimPN

ac

Vlt

IC«. MO. M

KO. W. our

l/»

m M

Wt OUT

t«l

01

6U090Z1

i I

n

«C ENTRYi rLEX DISK 6eHZ

(Si

03
•4

«044*Z*4
9l**6ST0

I i

PC
PC

REPLACED By 9,4*«97, iSTT.
CO «SSY •BEO-S

l49Ti
18TT1

iSTT,

llll

831*

• 03

•3

9t**6**3

PC

PC CD «ssv uro

i*9as

•Z»9

•04

• 1

90**6143

PC

CD ASSY 9BM0 BACKPLANE

•OS

• 1

tl49303Z I

PC

COVER METAL *L

••6

01

T14931B5 '

PC

PACE PLATE

»0T

tl

Tl493ia8 1

PC

BASE

•00

02

71*93295

PC

TPACK DISK HTS

1*539

Bl*3

009

•Z

TU9329t <•

PC

SLIDE DISK NTS

14S39

B143

• 1*

01

96a3T90T 2

PC

CKT BPKB M/tSNETIC 3«0 AMPS

•u

•I

n*9Z955 I

PC

PANEL CABLE SUPPORT

• IZ

ei

TU92966 t

PC

8U10E CARD

•1*
•I*

oz

• 3

n*9Z9«8 4
61*09606 3

PC

PC

BUTTOK SUITCH
SKITCH BUTTON »SST

19B1Z

19BIZ

B3Z1

83Z1

»1S

HI

T1*930S5 S

PC

PAMEL SWITCH IMO

«l«

01

Sla666»^ «

PC

PANf 5«CP« IPK II5VAC 56/60HZ

• JT

01

9*3TS*oi t

PC

6UAR0. PAN 5q/6«HZ

• 1«

01

"ftl«000 z

PC

rLEX DISK DRV. 9*,6 z-STOEn

• 1,

oz

71*93350 *

PC

FOOT

16,53

8«"

020

01

9I9T66*9 3

PC

MjCr pan PM. tt*X40MN stL zp

•21

01

919TSTZ* 5

PC

NUT. HEX MS STL ZP

15786

a3zg

ASSEMBLY PARTS LIST

NMTOAn

M«

oS-Sl-BJ

*

A441SBV2

ttV.

AIIIMMV MVMMt ' Ct

HV.

WW.

MC

St ATM

■TAntt MTI

■IM Msr

nu »*n

0860

. i563J?7?;?

*

ro SBSt PRIKtRY 60HZ (TA)

6

REL

09-03'80

FA501A

OSoSl-SB

JT tINVNO

11

'Mn Hvifmw 1 c

D h| ftUAMtm

vm

fMm MKMPTIOM

MC

nt

tco. HO. m

KO. m. oyi

t/m

WK IN

WK Otit

•21

oz

1S16S001

r 8

PC

NUT« HEX/PlS-LK MS STL ZP

B

15786

8320

ozz

01

15164911 1

) *

PC

MSCR HEX/M-LK pLm M6X8MM STL

B

0Z3
023

01
02

15164917|!
1516*917 •

> *

i 12

PC
PC

MSCH HEX-«-LI! PLN NSX8MM STL

MSCP »«X/M-LK PLH M5XSMM STL

B

1SZ89

15289

8238

8Z38

•24

01

91976758 :

PC

HSCR PAN Pm. MSXioMM SST PtSS

l5zB9

BZ38

025

01

9l976a64 C

> *

PC

MSC PLT PhL MSXIOMM STL ZP

026
026

01

oz

9197665Z 1
919766SZ 1

r 5

r 2

PC

PC

MSCB PAN Phl mSXHMM STL ZP
HSCR PAN PHL MSXIOMM STL ZP

I5Ze9

15ZB9

BZ3B

8Z38

027

01

919TST06 I

s^

PC

WSHRt MS LOCK SST PASS

15289

8Z3e

02*

01

Tl493o78 ]

'

PC

STANOOPF Hex METRIC CfiS

029

03

51918435 1

PC

EMBLEM. CDC ID

1*T*2

8136

03l

01

»3,o938i «

a

PC

STOFP.NO.i/* ogSflL RD ZIMC

03Z
032

11

9,97568* 1
9I9756T1 i

6

PC
PC

<SHR> MS ExT/T SST PASS
«SMR. MS EXT/T SP9-$TL 7P

15786

1ST86

8320

•3Z«

,33

01

»35zZol» «

PC

PLUAtSNAP BUTTON , j/* Dlt HO

034

01

»*37*9„ J

12*

PC

STRIP CONTACT

^

•35

•I

0»O*0Z0* 1

PC

M5HR. NO.Io DISHED LOCK STL

15TB6

83Z«

»37

01

6Zo**Zoo 4

PC

CLAMP<C*BLE XOMESIVE B*CK

• 38

04

9*Z77*00 1

PC

STRAP. C8L Tie TYP-1 To 5/R

1*539

81*3

»3»

»8

Tl*932»* *

PC

SHIELD

1*S3»

•l*3

• 40

OZ

9*952302 1

PC

CLIP CORO TYPE 3 MTLON

P

1*T*ZA

81 3«

•41

•1

I01ZT103 9

PC

MSCR PAN PHL *>*0X.31Z STL ZP

B

1*45*

8»*1

o

62949100 J

7-35 •

»«6e

0*2

•43
044
045
,46
047
•48
•49
•50

u

IV I »

•J I

ASSEMBLY PARTS LIST

t5t3Z5T2 Z

10126400
Tl4»32««
TU»32«7
94A50Tn
•♦2"4u
TJ493954
T1493360
71493364
91976507

FO S8S. MIM4RV 60HZ (TO)

REL

«0I

W$hR« (4) C)tT/7 LK STL Tf

SHIEUO

BOD OPTIC

SC*Lt CASTmAN CL« 1910)

ST(»»P, ML Tir TYP-i TO j-i/*

rail support pc co
8uide-pc conn
scrEk smlor nylon

MSCR PAN SlT H3X10MM NYL NAT
00S3 TOTAL LINES

03-31-63

n.t <nMt»t wo

0001SS12

ITATWf MTI

09.03.SO

fASOlA

KO. mo w

1445*
14454
14591
14591
J4539«
14663
14663
14663
14663

03.31.63

WR W WH OVT I

80*1 j

80*1

8114

8114

8133

ei33

8133
8J33
8133

I

o

z*"-^

w

Q

• 7-36

62949100 J

(

o

Buao «*c 440 ASSEMBLY PARTS LIST

NNHMtl

MOI

PU eiiAMOl M.

03*^)1*13

1

•MISIU

MV

kHMMit MUMNR |»

HV.

Ml».

aneiim«M

■c

IMftll

•TATVI MkTt

■HO Ml*.

ni»**n

••««

1S«32S73 ;

*

D

FO >B>| MIMtRY 50HZ (T*l

•

REL

09>O3>tft

rAB^ii

«301>B3

,L»«

l<

*Mn NWMMt C» |h{ •UAMTin

U/M

R*

KO. HO. W

■CO- MO. OUT

* »/»

w« w

w« ovt

*»1

• 1

61409022

3 1

►C

AC ENTOr. PLC! DISK 59HZ

•02

03
•4

904462S4
••44tST0

l»tPL«CeO ■* 904465T0 15771
CD ASSY 9BC0«3

14ST1
18TT1

15TT1

•US
•314

•314

•03

•3

90444443

PC

PC CO ASSY UPD

1*9«5

•2^9

•04

01

90446143

PC

CO ASfT 9«m0 tACKPLANC

•05

01

71493032

PC

COVEH NCTAL AL

•••

01

Tl493l«S '

PC

PACE PLATE

•07

01

7l4931Sa I

PC

BASE

•08

02

7149329S

PC

TRACK DISK MT6

14539

• 143

•09

•2

71493296 S

PC

SLIOE DISK MT«

14539

•143

• !•

• 1

96637907 ;

PC

CKT smcp HAONETIC 3«0 AMPS

•11

«1

71492955 1

PC

PANEL CABLC SUPPORT

• 12

01

71492966 «

PC

aUIOC CAM

01*
•1*

02
03

71492966 4
61409606 3

PC

PC

BUTTON SMITCH
SKITCH BUTTON ASSY

15(12

tSBlZ

•321

1321

• 15

01

71 493055 «

PC

PANEL SNITCH INO

• U

01

SlaS6600 9

PC

FAN. 50CFM IPH ItSyAC 50/60HZ

• iT

01

•♦3754J1

pc

SgABO, PAN 5o/*,Hz

• 1«

01

T»*i«ooo a

PC

PLEX DISK DRV. 9406 2>SI0E0

• 1»

02

7l4»335, 4

PC

rooT

l*«53

•l4T

C2«

01

91976649 3

PC

MSCn PAN PhL M4X40MH STL ZP

021

01

91975724 5

PC

NUT. HEX HS STL ZP 8

1S7B6

•320

o

i}

I

Bu.LDARc 440 ASSEMBLY PARTS LIST

MMtMn

MM

mi CM**OGI MO 1

Oi-3l>Ba

2

0001S812 j

nv.

LtlCMUT HUMHI | C»

MV

•wro.

MKunieH

«c

tMtWI

tlAtUt MH

■••G, Mtf, Ml» B*TI ■

0860

15632573

H

FO SBS. PRIMARY 50HZ tTA|

e

BEL

09-03-80

FA501B 03-31-B3

t XNPNO

11

rxn NUM.II c

e M{ ouAiwTiTr

U/M

MC

n.

KO. HO. IN

KO. MO. OUT

%m

»<«

IW OUT

021

02

15165001 1

PC

NUT. HEX/FL6-LK MS STL 2P

8

15786

8320

022

01

15164911 e

PC

«SCR HEX/W»LK pL^ M4X8t»* STL

B

.

023
023

01
02

1516*917 S
15164917 5

12

PC
PC

MSCR «EX,*-LK PLN HSXeHM STL
MSCR HEX/«.LK PLN H5XSMH STL

15289

1S289

8238

B23B

02*

01

9I9767S8 8

PC

MSCA PAN PhL MSXlgHM S5T PASS

15289

•238

025

01

91976864 !e

PC

"SCO FLT PHL HSXIOMM STL ZP

026
026

01
02

9197665211
91976652 1

PC
PC

MSCR PAN PhL N5X10MM STL ZP
MSCR PAN PhL MSXtoMM STL ZP

15289

15289

8238

•238

027

01

91975706 I

PC

KSMB. MS LOCK SST PASS

15289

8238

020

01

Tl493o78 1

PC

STANDOFF H£X METRIC CRS

029

03

51918*35 2

PC

EMBLEM. CDC ID '

14742

8136

03l

01

93iq938i S

PC

ST0rF,N0.i/4 .gSjL RO ZINC

032
032

01
02

91975*84 1
91975671 8

PC

PC

WSMR. MS EXT/T SST PASS

*ShR» MS E«T/T SPfl-STL ZP

ISTB6

15786

•320

•32o

»33

01

9352201 8 6

PC

PLUG. SNAP BUTTON i )/4 OIA HO

»34

01

»43749,i, 2

12S

PC

STRIP CONTACT

035

01

. 09040204 1

PC

XSHR. NO. to DISHED LOCK STL

157B6

8320

•3T

01

•2a**2oo ♦

^c

CLAMP-CABLE ADHESIVE BACK

»3«

04

94277400 1

PC

STRAP, CBL TIE TYP-1 TO S/8

14939

8143

03»

•z

7l4932»4 4

PC

SHIELD

,4»39

•l*3

040

•2

•4952302 1

PC

CLIP CORD TYPE 3 MTtON

14T42A

BIM

• 41

• 1

10127I03 9

PC

HSCR PAN PHL 4-40X.3IZ STL ZP

IMS4

•841

62949100 J

7-37 •

eUlLD Mc ♦♦•

ASSEMBLY PARTS LIST

»»»0

•«2
0«3
•M
0*5
0»»
,*T
(48
»♦«

»t3g5T3:C

ItJZMOO
TU«32fr9
TU9329T
»*e50711

T149335*
71493360
TI 493364
919T6S0T

fp SBS» wiw»ry soMy got

001

e

MEL

•SHHt (4) fXT/T LK STL IP

SHIEI.D

BOD OPTIC

SEAL* EASTMAN CLP (91 «)

STPAP, CBL TIE 11P-1 TO j-j/*

rail support pc co

suioe-pc conn

scren shlOr nylon

hscr pan stt m3x10mm ntl nat

0(s3 total lines

03-31-83

q9.t3.eo

144 S4
14454
14591
14591
14539A
14663
14663
14663
14663

oeoiseiz

^ASOIB

KO. HO. OVT

03.31.83

mm tnc ou*

•041
8041
8114
8114
8|33
»133
8133
6133
8133

o

l^^
w

o

♦ 7-38

62949100 J

6

suuoARc 440 ASSEMiLY PARTS LIST

PMRMTI

MM

MiieiuwM ae

tUiutS

1

mlltiz

MV. AtUMHT MWINI ;C»| «V.

•wo.

MKtmieft

«c

tlATUI

IfATUt MM

MM. Hir.

f lU »A1I

•M«

15»3t574i»l «

n *•$• SeCOMAKT MMZ {7«)

•

»EL

e«-e3*to

MBIOA

03-lI'i3

T iiMM

11

»MI MWMtt ' CB

■tj •uMim

urn

iMiHicanwtt

«C

n>

K». NO, IN

KC. HO OVI

l/K ,

mt iM

WK 0U>

•«l

•i

tt4t«021

H

AC innit rut oiw ••>«

••1

•9

PC

PC CO *4SV lAPO

l4t0S

•1*9

•»4

•1

9044«143

n

CD ASST 9M0 MCNPLANC

l»5

• 1

71493032

n

coven •«T*t «L

•••

•1

7l4«31S5

pt

f»Ci: PL»Ti

• 07

• 1

714931W

PC

BASE

•••

•2

714*3299

M

7II4CK DISK HT«

14599

•143

•«9

•2

7149329*

»c

SLloe DISK H7»

14S99

•143

• 10

tl

9«S37907

«

CK7 anKK H«aNC7ic 3.o amps

on

• 1

71492955

»c

P»N€L e»«* tUP^O«T

•It

•Z

7U929M

PC

•UIOC C«ao

IM»*

U04

•1*

01

7t4929*S

PC

BUTTON WITCH

ISBU

8321

•ts

•1

71493054

PC

PANCI. WITCM INDICATOR

•)*

01

5la*6600

PC

FANt SOCPM IPH llSvitC 50/60HZ

• JT

•1

943754,1

PC

SUAPOt FAN 5«/6gMZ

• 1«

01

""I'OOO

PC

PLEX DISK DAVt 94,6 fSTOCD

• 1»

0»

7,49335„

PC

FOOT

14053

•,47

020

01

91976*49

PC

MSCO PAN PHt M4JI40MM STL ZP

• 21
021

01
02

91975724
l!l»5oel

PC
PC

NUT* HEX «S STL ZP

NUT» MEX/FlO-LK «5 STL ZP

tS7«6

iSTBt

•320

•320

022

01

,5,649„

•

4

PC

HSCfl MEX/ti^K PLN M4i(8M« STL

B

o

BuaDAPc 440 ASSiJVttLY PARTS LIST

twm un

PAM m CNMWfl MO.

03>3l-83

2 00015812

»IV.

AlliMKV HWMNt |a NV.

MW.

«c

SMTUl

StATWI Mn

■MC niP PtkM »An

6860

15635574; 8 te

FD SBSt SeCOi^ARY 60HZ fTA)

6

REL

09-03-80

BRSIOA 03-31'-S3

T tmomo

tl

VAITMUNMk 'a

ft| ttuAHmr

y/K

NC

n.

KO. HO- W

KO. MO- OUT

l/H

W« IN

WK OUT

023
023

01
02

1

15164917 5
15164417 S

12

PC

PC

MSCR HEX/V>LK PLN MSXBMM STL
hSCR H€X/(»-lk PlN N5X8tw STi.

8
B

15289

15289

6238

8238

024

01

91976758 2

PC

nscr PAN phl dsmomm sst pass

6

15289

8238

025

01

91976864 •

PC

MSCR FLT Phl NBXIONN STL ZP

B

026
026

01
02

9197665Z 7
9197665217

PC
PC

MSCR PAN Phl M5X10MN STL ZP
XSCB PAN PW. MSXIOMH STL ZP

6
B

15289

IS2B9

8238

8238

027

01

91975706

2

PC

KSHR> MS LOCK SST PASS

15289

8238

02»

01

Tl493,7B

1

PC

STANOofF HCX ttCTRIC CRS

029

03

5191B43S

2

PC

FMBLCMt CDC to

14742

8136

03l

01

93,o938i

9

*

PC

ST0FF,N0.|/4 .25,L «0 ZINC

Sil

SI

91975684
91975671

&

-

PC

PC

•SHR. MS exT/T SST PASS
XSHRf MS EXT/T SPO-STL ZP

19786

l5786

•320

•32,

,33

01

93522oi8

«

PC

PLOGtSNAP BUTTON 5 ,/4 OIA HO

034

01

943749,,

2

125

PC

STRIP CONTACT

035

01

09040204

1

PC

MSHR, NO.lO OlSHEO LOCK STL

157*6

8320

03T

01

62o442„

4

PC

CLAMP^ABLE ADHESIVE BACK

•3B

04

9*277400

>

PC

STRAP, CBL Tie TYP-1 TO 5/A

1*939

8143

• 3«

02

T149329*

♦

PC

SHIELO

1*939

8,43

•40

•2

949S2302

I

PC

CUP CORD TTPE 3 NTLON

P

1*T*2A

<13«

•46

• 1

942774U

B

PC

STRAP, CBL TIE TTP-I TO 1-1/B

B

I4S39A

• 133

©

62949100 J

7-38.1 •

BUILD MC 4*0

ASSEMSLY PARTS LIST

••*«

1561?»T«:«

ro SBs» sccoNOARY toHZ n«)

a RCL

,,4i T O T *l UUtt

«3.il.S3

n9-*3.S0

SfJTSiir

M(l««

(I01-B3

o

O

7-38.2

62949100 J

(

6

o

.uiuD ..e 44* ASSEMILY MRTS LIST

mnMH

MM

PMCHMI*! M.

«S>lft3

I

•••IM"

MV. AlUIHtt MMIHI 1 tS

MV.

•M.

m

HMW

tt«t<l» MH

•M Hir

MiMn

mo

istsz»Ts:s

f#

D

rp,.*.. .teo«>»«Y 9tM it»t

•

PEL

»t.|9.M

M*l»l

«>-Sl-Sl

T >IM(W

•"i,

t ■{ •vMmv

U/M

n»

K*. W. W

KO. no. wi

l/H

<Mt m

M OUT

•*l

• 1

•^•••zz .

«:

AC tNTRTt PLtX BISK HHZ

••>

•1

t|*4tM3 <

w

PC CO ASSY i»ro

1*««S

•t.»

•o«

• 1

«**«tio

K

CO *UV ttHO MCKPLMC

•M

• I

TU«)09Z 1

*t

COVER MCTAL *L

•0*

• 1

Tl«*Ilt5 *

M

P«Ce PL»Tt

•tT

• 1

Tt*«31M 1

PC

•Ate

•»■

•Z

Tl*«3ZtS

M

TMACK DISK MTt

1AS39

BI43

•0*

•z

T1*«3Z«« 1

n

Sltoe OtSK MT«

IAS39

•U3

tit

tl

^Mim :

K

act mm MttNCTic 3.t «*»s

• 11

tl

tl4«Z«SS

PC

PANEL CABLE SUPPORT

•IZ

•z

Tl*»Z9t« 1

PC

•UtOe CARD

!««•«

•ZO*

tl*

•1

Tl4tZ»«l t

PC

BUTTON SklTCH

ISBIZ

•321

tis

•1

T1««3«S4 i

PC

PANEL MtlTCH INDICATOR

•It

•1

SltttMt <

PC

PAN! SBCPN IPN IISVAC S^/*«HZ

•IT

•1

«*3T5*,i ,

PC

•UAROt PAN 9g/»(HZ

tl«

tl

"«1«M. a

PC

PLM DISK ORV< •«,« 2-SIOED

tl»

tz

Tl*t335, 4

PC

fOOT

1«»S3

•,4T

IZ»

•1

9l9TtM« 3

PC

MMR PAN PnL MAXABMN STL ZP

tzt

•21

•1
•z

919rS72« :
I'lMttl 1

PC

PC

NUTi NEX N5 STL ZP

NUT* NCX/PlS>LK NS STL ZP

1STS6

19TB«

•3Zt

•3Z«

«Z2

•1

1»1**»11 •

*

PC

MSCR Mtni'LK PLN N4XBNH STL

B

o

ASSEMBLY PARTS LIST

NMR MH

Moa

rill CHAN6I •»

e3-31-B3

Z

«e9i»et2

•IV.

AIIMMf MIMMM | »

MV.

MM.

MKMmON

HC

STATUS

■MTiH Minr

««. n.r. 1

NU Mn

»*6e

IStSZSTSS

■

FO SBSi SECONDARY 5«HZ <TA>

6

REL

09-93-Se

BHSII

• 1

03-31-B3

T PWVNO

tl

fUn MMM* c

B •( •«»»(«?*

w/«i

MMMWMmeM

■c

n»

KQ. mo. m

KO. HO. OUT

•/»»

•KM

WW OU1

•Z3

•23

• 1

•z

15I649IT !
15t**91T !

12

PC
PC

MSCR HEX/M.LK PLN NSX8HM STL
mSCR MEX/K-l^ PtN N»X«NN STj.

ISZB9

ISZ89

•Z3B

8238

•2*

•1

91976756 i

PC

MSCR PAN PhL M5X1«NN SST I>AS$

15ZB9

aZ38

•2S

•1

9l9T6864|e

4

PC

MSCR FLT PmL MSXIOMM STL ZP

•26
•26

•1

•z

919T6692 1
91976652 7

PC
PC

MSCR PAN PhL M$X16MM STL ZP
MSCR PAN PhL M5X10NH STL ZP

1S2B9

15Z«9

•zsa

BZ38

•2T

«1

919TS706 i

g

PC

MSMRt MS LOCK SST PASS

I5ZB9

•Z38

.2»

•1

7l»93o7« J

PC

sTtNOorr HEX metric crs

• 29

03

51916435 i

PC

EMBLENf CDC to

14742

•136

«3l

• 1

93ij938, 1

2

PC

STOPPfNO.j/4 .iSjL RC ZINC

b3Z

isz

n

9,9T5*t4 1
91975671 1

6

PC
PC

KSHRt MS EXT/T SST PASS
MSmR» MS exT/T SPB-STL ZP

1$786

iSTBt

•3Zt

•320

•3S

•1

•352201 • 6

PC

PLUO»SNAP BUTTON , ,/4 OTA MO

,3*

•t

9*3749„ 2

1Z5

PC

STRIP CONTACT

•35

•1

»9»6«Z0* 1

PC

WSHRf N0.1« DISHED LOCK STL

1STS6

•3Zt

,37

•1

*z,**z«s *

PC

CLAMP-CABLE AOHCSIVE BACK

•3B

•*

•♦ZTT^ee 1

PC

STRAP, CBL Tie TtP-1 TO 5/R

14939

•14)

•3»

•z

7l*»329» A

PC

SHIELD

14S39

•l*S

•*•

•z

969SZ30Z 1

PC

14T4ZA

Bt)6

•*•

•1

942TT611 a

PC

STRAP, CBL Til TYP-1 TO 1-I^B

I4f39A

BIS9

62949100 J

7-38.3

•UILO MC «4C

ASSEMILY FARTS LIST

•MO

l5t3t»T5:S

ro SBSt UCONOilllT 5*NZ IT«)

Hi

,,il TDIIL LIMEI

•3.)U«3

»>>H>«»

•••IHIZ

•nuB

•3«91<»S3

O

• 7-38.4

62949100 J

r
6

o

o

K

cc
<

z .

xp

oc In

in

So

>UJ

Spp

§11

a £L

5 v3v3
O -J-J

PPP ;

9o

o o

a a a

333

Q. O-Q.

•y -J i>>

if?

J -.n

tn —
§5

<>-

rJ ^ O u-

?; •" ;r' . «

0. ■< z:

OCD 3i

5"*
-J

g<]

<^ <]

<^

ii

fii

ii

1*5

»^* iifPifJ^ii Ilia iiiii

I

62949100 J

7-38.5 •

fu

H

Q

-a

[

o

■X2

<1

o . o a o

•^^\.- J

'■4._=P'

O

• 7-38.6

62949100 J

(

6

suuD ARC 44. ASSEMBLY PARTS LIST

MMTtAfI

MM

PHI CHAN«I ((O

•3-11 ••3

1

•••1B(|2

MV

AIUMMV ttWMMI ' Ct

MV.

Hre.

MKwnoii

m

■tMW*

r*iwt »*«

•M. tiir.

tat •An

»»»9

»"??•« 3

B

'OOt CCllo PRIMARY SoHZ (TA)

1

RCL

1»-JB-B1

PASjlO ,

•3>31>t3

T IHMM

H MIT HVMMt ^n

Hj •VAmiTT

u/«

MC

n»

•CO. M0. M

«0. »o. oyt

t/N

«n m

mu OW1

»•>

•1 •{♦••022 3

1

RC

AC ENTMTi rut DISK SOHZ

A

toz

•02

•I «^**639» S
•2 90446ST1 3

RC
RC

RERUACeO By 9«44*97t 1S771
CO ASSY COnT MOO X/fUU MEM

ISTTl

iSTTl

•314

•314

•03

02 9o**«*«3l9

RC

RC CO ASSY lARD

i49as

•20«

•0*

•1 9t4461«3

RC

CO ASSY 9SM0 BACKPLANE

• 05

• 1 TU93032

RC

COVER MCYAi AL

•0*

• t TU93t«S

RC

RACE RtATE

•or

• 1 TU931«a

RC

BASE

•OS

•1 TI49329S

RC

TRACK OISK MT9

•09

• 1 TU93296

RC

SLIDE OISK MTS

• 10

01 9*837907

RC

CKT BRKR M««NCTIC 3.0 AMRS

•u

01 rl4929SS

RC

PANEL CABLE SURRORT

• 12

•1 7l4»296«

RC

euiDE CARD

• 1*

tu

•2 7149296a
•3 6l4«9«06

RC
PC

SUTTON SHITCH
SNITCH BUTTON ASSY

isai2

1SB12

8321

8321

• IS

•1 71*93055

PC

PANEL SMITCH INO

• 16

•1 5laa660«

PC

FAN< SBCFM IRH IISVAC S0/60HZ

• 1^

01 9*3754o,

PC

GUABO, FAN 5j/60MZ

01*

01 T''*1»000

PC

FLEX DISK DRV. •4„6 2>SIDE0

.1'

01 ^1493350

RC

FOOT

•20

01 91976649

RC

MSCR RAN PmL M*X*oMN STL 2P

S

021

•1 9197*724 5

PC

NUTi HEX MS STL 2P

a

15786

8320

o

c

i.

euiLD ARC 440 ASSEMBLY PARTS LIST

nwr Mn

•"*«£ Ml CHAMai NO. 1

03-31-83

2

••01S812

m

15*3Z??2i3

11 Mlt MUlMa* '»

e

FDO

cone PRIMARY 50MZ jta)

a

1.

»EL

ITAfUi «An

12-18-8

_

ntc. H<r

FA5010

PILI DATS

021

02 15165001

1
l7

PC

NUT. HEX/FlG-LK MS STL ZR «

15786

8320

wt: OUT

022

«1 15164911

a

PC

MSCP MEX/V.LK PLh M4X8MM STL 1

023
023

01 15164917

02 1516*917

5

5

PC
PC

MSCH HEX/«-LK RLN M5X8MM STL 1
MSCR HEX/V-LK RLN M5X8MM STL •

IS2B9

15289

8238

8238

024

01 91976758

2

RC

MSCR PAN PhL MSXloMM SST PASS i

152B9

823B

025

•1 91976864

8

PC

MSCR FLT PhL mSXIOmm STL 2P t

026
026

01 91976652

02 91976652

7
T

PC
RC

MSCR PAN PHL M5X10MM STL ZP e
MSCR PAN PhL MSXIOMM STL ZP i

15289

15289

8238

8238

•27

01 91975706

2

RC

«SHR. MS LOCK SST PASS E

15289

8238

02«

01 Tl4»3oT«

1

PC

STANDOFF HEX METRIC CRS P

• 29

01 51918435

2

PC

EMBLEM. CDC 10 P

•31

01 931,938,

9

PC

STOFF.MO.i/* .2$,L m ZINC P

• 32

032

01 9| 975684
« 91975671

i

PC
RC

WSMR, MS EXT/T SST PASS 8
MSHB, MS EXT/T SPB>STL ZP B

15TB6

isrs6

•320

»3Z6

• 33

01 93522 J, 8

6

RC

PLUS.SNAP BUTTON j j/A OIA HO P

»34

•1 •♦3^49,,

2

125

RC

STRIP CONTACT P

•35

•1 •9040204

1

PC

VSHR, NO.le DISHED LOCK STL B

15786

S»e

,36

01 5l«o5^0

5

PC

BUMPER SELF STICKIM9 P

,5«*9

•3»|

•37

01 62S442t<

4

PC

CLAMP-CABLE ADHESIVE BACK B

•SB

•1 94277408

I

PC

STPAPt CBL TIE TYR-1 TO 5/8 B

•39

81 T1493294

4

RC

SHIELD R

•4^

01 94952302

1

PC

CLIP CORD TYRE 3 HYLON P

62949100 J

7-38.7

»UlLO »«C ♦♦O

ASSEMiLY PARTS LIST

•t*0

is»K»»s;^

•42

•"
t*4

•*S

♦♦•
•♦T
•*•

««•

•sc

l»12*M«
7l4»3I*«
Tl4«3Z«T
948S0TI1

Tl4933»4
Tt493M«
Tl4933*4
91«7t50T

root CD118 pm>«*»Y soHt a*)

»ei

MSCO *AH »HL 4-40)1.312 STL IP

•WH. «4) t«T/T t« «Tt Tf

SHIELD

BOO OPTIC

SCALt CASThAN CLA (91 01

STMP. Mt TU TtP-i TO i-j/t

RAIL SUPPORT PC CO

MIDC-PC COMM

SCRCK SMLOR NTLOM

HSCR PAN SlT «3X1»HM NYL NAT

0054 TOTAL LINES

RCL

6>-3t-.i

12-U-Sl

•CO. no. m KO MO. OUT

(itliglS I

FA501D

1 1>3-3»-«3

o

7-38.8

62949100 J

■UILO «hC 4«0

ASSiMBLY rARTS LIST

r

6

»»♦>

•«i

•tt
•«t

ft)

•0)

•»*

MS
•0*
MT
•(S
•09

• I*

• II
•12

• 1*

• 1*

• IS

• t*

• l»
•l»

• l»
•2*

U_

• I

•1
•2

•I
•2

•1

• >
•1

• 1

• I

• 1

• 1

• I

•1

•t
•S

•1

• 1
•1
•1

• I
•1

iB*$t9ta:i| » I p

•l*^9ttl

9»*4«39»
••«*«ST1

••♦♦«2»f

9»4MI*I

n«93t)2

Tl4931tS

TU931«a

TU9)29»

T1493294

9tg3r9ST

Tl4»e9SS

Tl49?9»«

TI4929M
tl4«9696

71493095

SIBSMOS

943TS4JJ

TT«,8,„

7|49335j

919T»649

rD»< cent wimny tMZ at,}

•CL

PC AC CNTRTt rUX OltN ••HI

K Mn.*CCO »y «»44*9T1 15T71
re CO AStT COnT moo V/PULt. MCM

PC »CI»t.«CEO It 9«44««43 |49tS
PC PC CO «SSr 1«PD

PC CO ASSY 9SM) SACKPLANC

PC COWP MtTAl. «t

PC PACE PLATE

PC SASE

PC TPACK DISK NTS

PC SLIDE DISK MTO

PC CKT SMtP MASfNTTIC 3,« AMPS

PC PAMEL CABLe SUPPORT

PC SUIOE CAPO

PC BUTTON SWITCH

PC SWITCH BUTTON ASSY

PC PANEL SHITCN INO

PC FAN* SSCFH IRH IISVAC S»/teHZ

PC SUAPOt FAN S,/»|HZ

PC FLEX DISK OPVt 94,« I-SIOCO

PC FOOT

PC MSCR PAN PhL M4X40MN STL IP

•3«3i>83

i2*iB-ai

K«. no. M KO. MO. OVT l/N Wi H* Wl OUt

HT71
I49BS

nit CHAMM HO.

•••IMlt

FAStlC

15771
I49B5

ISfU

•><*II-B3

•314
•!•«

•314
•2«9

l9Bt2

B3tl

•321

c

ASSEMBLY PARTS LIST

1 MMTMtt

M04

nU CMAitd NO.

1 ,}-3i*B3

i

•••19112

•IV.

AlUMKr HWMtS 1 C»

«v.

Mro.

■ncwinow

MC

ITATUt

ttAtUl .ATI

fMC. mr

nil BAit

••«•

1S632983 : I

«

1

rODt COllO PRlHAPy AtHz (TA)

«

PEL

I2>IS.8t

FASOIC

03-31.83

T FmpMe

u

l>AtT MMUH <

» «( «UANfttT

W/M

rMTMKMnioM

via

■GO. MO. Ml

KO. MO. OUT

t/H

«H HI

Wf CWT

•21
•21

•1

•2

9197S724 !
iSltSOOl ■

! 8

r 8

PC
PC

NUT. HEX N5 STL 2P

WT« HEX/FL8-LK W STL ZP

15T86

15786

8328

8320

,22

• 1

l5,»49i, «

) 4

PC

MSCP MEX/H-LF PLN M4XBMN STL

•23
•23

«1
•2

lSiA49lT !
1SI4491T !

i 4
i 12

PC
PC

MSCR HEX/H«LK PLN N5X8HM STL
NSCR HEX/W-LK PLN M5X8MM STL

19289

19289

8238

•238

•24

Bl

91976758 3

5

PC

MSCR PAN PhL M9X|,MN SST PASS

l92»9

8238

•25

• 1

91976B64 C

1 4

PC

MSCR FLT PmL mSXUMN STL IP

•26
•2*

• 1
•2

91976652 1
91976652 1

r 5
z

PC

PC

NSCR PAN PhL MSXI^MM STL IP
MSCR PAN PHL MSXISNH STL IP

19289

19289

8238

8238

• 27

• 1

91975706 i

Jl

PC

MSHR« MS LOCK SST PASS

19289

•238

•2«

01

7i493o7« 1

*

PC

STANOoPF hex METRIC CRS

•29

• 1

51918435 i

J

PC

EMBLEM. CDC 10

• )1

• 1

•3„»3«, <

2

PC

ST0FF,N0.i/4 .jSjL RO IINC

0S2

• 32

t\

919T56B4 J
91975671 I

A

PC
PC

HSHR. M5 ExT/T fST PASS
WSHR. N9 EXT/T SP8-STL IP

19786

l9786

B32D

•32,

033

• 1

»3522ol« «

PC

PLUOtSNAP BUTTON j |/4 DI« HO

•J*

•1

9*3T49,, 2

U5

PC

STRIP CONTACT

•3S

• 1

•9«482«4 1

PC

aSHRt NO. IB DISNEO LOCK STL

19786

8320

•3*

• I

518,57,, 9

PC

BUMPER SELF STiexiNe

l98«9

•3,1

•31

• 1

62,442,, 4

PC

CLAMP'CABLE ADHESIVE BACK

•3«

• 1

94J774,, 1

PC

STRAP, CBL TIE TYP-1 TO 9/8

•3»

• 1

T149S294 4

PC

SHIELD

•4^

•1

94«9t38i2 1

PC

CLIP CORO TYPE 3 MYLON

c

62949100 J

7-38.9

■UikO ARC mO

ASSiMiLY PARTS LIST

msL

■»»a2T>?;

141

,♦3

•*«
MS

•♦•
•S«

• I

•1

• 1

• 1

• 1

• 1

• 1

0)

ei
«i

ltIZT103
>tlZ6*»«

Tl»»32*«
TU»3Z*7

9*»50ni

T|*»33S*
Tl*»336«
7U933M
919T6S0T

6 I I rOD, C0U8 PHlHOWY 60W «T*»

REL

»•!

MSC" MN ^HC *-«OI(.31Z STL IP

»»H«. I»l eXT/T LK STL ?P

SHtCLO

ROD ORTIC

SEALi C«STm«N CLR <«)«>

STBAP, CBL TIE TV>-, TO i-^/»

RAIL S«>M0RT K CD

eUIOE-PC CONN

SCREW SMLDR NYLON

MSCR RAN SlT M3X10NM NYL NAT

eeSS TOTAL LINES

i5=3i=sr

I»-l>-«l FASOIC

out %m WR M

03*3 t-M

O

\J

7-38.10

62949100 J

r

6

m

ss

rar

11

!i«

ri 9^

- -t p

o

©

a.
z
?

C/

I
t/)

4

5

51

a,, D P a. I- *-

3J O o O w S <

5<! <^<1<^^

\

62949100 J

7-39 •

ASSiMilY PARTS LIST

mmmn

MM

MUOUMH m.

«J^t^3

1

«»«l5Tt«

M»MKV IHMMH ; €• f HV.

tma

m

•MIV*

vnffiamn

-— '■ „

miMtt

,f»*9

*\*mi\M ,J...

D

»C iNTdvf rin DISK ♦•Hi

L.....

«fL

■ce. MO M aco ao- «w f i/h

WIHl WR9Uf

«I

TU92992 •

-1 r-:

1

PC

•KACKCT $l(l7CH/riLTM/XP(m»t

ot

TU929S3 »

1

»c

CO¥e« »«lTcM/riLT|"

01

191**9$* *

t

""C

FK7es «PI

«1

tS012*0B

2

^c

9$MSt SM*P>lKt .too H/H .3*10

el

4**T4g3*

1

PC

COMN pmt* MctPi

•1

1S1»*91T

2

PC

MSCP HCX/M^K PLN MSKSMM S7L

•I

02

9l9T**2S
919T*«2«

*
*

PC

#c

MSCR P*N PhL M3X*MM STL IP
MSCP PAN PhL M3XSMM STl. IP

I9S09

I5S09

•243

•243

01

Sln09l01

020

ri

T»PE-*I«C MAPKIN* CH«P 1

• 1

51*09103

020

n

TAPE-Mlm M*»KIM CH*P 3

0>
02

919TS6«9
919TS*«9

2

*

PC

PC

MSHRt M EXT/T SPe-STL 2P
»SH«t H3 exT/7 »P6-$TL 2P

|SSo9

1S909

•243

•243

• 1

**»T4|,36

3

PC

CONN PWR RECPT

01

SlT«T2ia

3

PC

LUSt 22-»e* SSlO INS^RINO

01
02

9*2774,0
9*277400

1

3

PC
PC

STSAP. CBL TIE TYP-l TO S/«
ST«*Pt C8L TIE TTP-1 TO «/»

ISSSl

15391

•234

•234

01

»19««200

3

PC

CONT. tuT 20-14*1*8 »N STRIP

01

S2*loool

2

•33

F7

<ii) i«a* STPO BRN eoov ul pvc

080

01

52ftl0020

833

P7

#IR 1*6* STRO 6RN/YEL 600V IH.

ozt

• 1

Sl«OA0Sl

1

PC

CONNt PlUe 1 CKT NYL/NAT F-l

•24

01
02

9197572*
lSi«So«l

Z
2

PC

PC

NUT* HEX MS STL IP

NUTt MEX/fLt-LK "5 STL 2P

1STB6

ISTM

•32e

•320

««5

01

91975671

6

PC

HSMSt MS EXT/T SPe-STL IP

B

l57**

•320

o

BUILO ARC 230

ASSEMBLY PARTS LIST

AtHMMT mmmi |»I m\.

siai^

025

026

027

02a

029

030
030

031

032

• 33

• ^■T HlMMSk ' CD Ml

91975671
61*09023
52*10006
930*3004
62201 057

95*43231

9564324*1*

Sle09102
51009104
2452*636

• 3

AC ENTRY* fLEX DISK 60M2

Ptf
2

2

REf

*
4

833

020
020
333

REL

«SHRi MS ExT/T SPe-STL 7P

t</L AC EnTRY 60HZ

HlR 188A STRt) BLU 600V UL PVC

SPLICES 22>1S

SCH 01*6 S0/60HZ

LUS< 0-CONN 22-18*Me Fie s
CONN QUICK CONN 22-1* I<00L

T«PE-«|Rt WABKINS CHAR 2

TAPE-WIRE NAPKINS CHAR 4

TBOi NO. 2 INS BLK Ul PVC

<I033 TOTAL LINES

•3-02-S3

09-B3-«0

J5T86

I9«34

nU CHMfM HO.

OOOlSYt*

r»5oi

1»*34

03-»2-*3

•320

•313

8313

\J

o-

if 7-40

62949100 J

(

6

o

•u,LD »c 23. ASSEMBLY PARTS LIST

nMTHTl

»Mf

MU CMAHM HO.

•3-«|»t3

1

08tlS786

Wv

kUIMKT HUMWI 1 CP

mv.

■¥fO

HKWfTWH

MC

turut

S1ATVS MT(

•tttt. H»r

nu MTi

Mt«

*l*0«022 3

J

AC CNTMYt PLC* DISK S«HZ

A

ntL

0«-t3.*t

FASOIA

. 03>»UB3

T »N»NO

LI

PtkfT fHNMI* ] C

• h] suantitv

U/N

IK

nft

■CO. Ns, m

KO. NO. OVT

•/*•

«nc w

wi Mir

t«l

• 1

7U92M2

1 1

PC

SPtCKCT SVtTCH/riLTeP/XPOPf

*02

• 1

71*t29S3

» 1

PC

COytP »«1TCH/FILT£P

to*

ftl

lSlt43St

k t

PC

FILTJR «FI

fOS

Ot

11012*01

• ?

PC

BSMOi SNaP-IN .500 H/H .3810

tcT

01

«*(T4o3*

2 t

PC

CONN POKCP HCCCPT

t»8

• 1

15U«9IT

i 2

PC

HSCn NCX/k^LK PUN M5XSMM STL

»0»

to*

•2

«1«T«62S
9197»«2«

1 «

1 *

PC
PC

MSCR PAN PhL m3X*MM stl zp
MSC« PAN PhL M3X8MM $Tl 2P

15509

15509

•2*3

82*3

tu

01

S1B0410I

020

r7

tape-hIpc markins Chap i

tti

• 1

Sl«09t03

ftZD

FT

TAPE-MIPC napkins CHAR 3

tu

81

Sl9U7a9

t 1

PC

XPMR STCP DOWN 220/2*0 y

tl3

01

09o*020*

1 4

PC

XSNRt NO.te OlSHEO LOCK STL

15788

e32o

tl4

• t

• 2

9197SM9 ,
«] 9756*9 ,

I 2

I *

PC

PC

■SHRt N3 e«T/T SPS-$TL IP
■ISMR. N3 CXT/T SP6-$TL IP

lSSn9

i*So«

1243

82*3

• 15

• 1

4*67*^36

r 3

PC

CONN P«R RECPT

»I6

• 1

Sl7972ia 1

1 2

PC

LUOi zz-iaeA ssie Ins^rInq

tlT
tl7
tI7

01
02
•3

9*2T7*eO
9«277*00
»*277*«0

' 1

*

PC
PC
PC

STRAP. eSL TIE T»P-1 TO 5/a
STRAP. C8L TIE TVP-l To 5/8
STRAP. C8L TIE TTP-I TO 5/8

1*321
15351

1*321
15351

8t*I
823*

80*1
8234

0I»

01

52gl»,ol '

) 2

rr

KIR laSA STRO BRN «ooV UL P«C

•20

• 1

S2«i0«20 <•

2S0

FT

<|R laSA STRO 6RN/TEL «00V UL

•22

01

5l9ia«»9 (

t

PC

SNITCH »0LTA6f SELECTOR

•23

01

5I<I73600!4

.1

001

02

VARNISH INSUL RED SLPT

ASSEMBLY PARTS LIST

MM1 Mn

P«OI

nUCHAMOl MO.

0J-0i-e3

2

• tt66l5t»6

IHV

AUIMKT nmmi ' »

HV.

MtO.

MftUmOM

*K

•TMUI

tUTUt Mn

•HO. nt:

Mt •*!«

0660

61*09022:3

J

AC EntRT, flex 0I<;K 50H2

A

HEL

09-03-eO

FA501A

03*0l*83

r «»»««)

p*n aiuMMff '

» m| OUAHTfTV

u/«

Mn MtcnmOM

MC

tlB

KO. MO. m

KO. HO. OUT

«/N

WK IN

wt our

02*

01

91975724

5 6

NOT* HEX N5 STL ZP

a

IS 786

8320

02*

02

15I6500I

7 6

NOT. HEX/FL8-LK N5 STL ZP

t)

15786

S320

02S

ni

91975671

8 6

MSHSt N5 ExT/T SP6-STL ZP

8

1&7B«

8320

02S

02

9197S671

H *

KSHR. N5 ExT/T SP6-STL ZP

a

15766

8320

•2*

01

61*o9v2*

9 REF

K/L Ac EnTrY 5oHZ

027

01

52810006J

8 1

166

■IR 186A STRO BLU 600V UL PVC

K

028

01

9308300*

7 2

SPLICES 22-16

a

029

01

51758101

188

INS SLV CLR PVC HEAT SHRINK

8

030

0]

956*3231

* ♦

LUGi O-CONN 22-18AW6 FIS 5

P

15634

8313

030

02

956*32*8

8 *

CONN 80ICK CONN 22-18 l.OOL

P

1563*

6313

031

01

62?010S7

7 REf

PC

SCM DIAS 50/60HZ

D

032

01

5IB0910?

020

rr

TAPE-«IRE MARKIN6 CHAR 2

8

033

01

Sl«0910*

02Q

TAPE-MIRE HARKIN8 CHAR *

8

03*

01

620**200

I

!

* 1

CLAMP-CABLF ADHESIVE BACK
0037 TOTAL LINES

8

©

62949100 J

7-41/7-42

o

c

r

<5

COMMON PARTS DATA APPLICABLE

TO BOTH PRE-PRODUCTION

AND PRODUCTION UNITS

o

©

o

c

o

W^
^

£1^

\l

a 3

I? J!

!^

I

m

III

<1 «^

.1

§* a:
it

UK

2^

-B><t •"

PI

iZ S O < ?

1

a T*io Jl6=S

Ul

i

8lll|s3isiss

(/I

r

..3«S

^saa3

Q I, 9

to I N

5 J

s

ii ^

i

^

3

1_

i/i ^

111'

:l

OTlWW61dV

0— Bs

sMig g^B msM s^i ssn

[X3iSSIO] SMlDi SJm SHE

^MHI

@

^i^s^ii g?^

^ ESOli SSHj

^m EMI SM3i^IE3

gW¥] g ^mm SSISi SZH

^nai gWal

, -G£a-

ssai sua j 5PMgi |

EUSi S^gfgl

E2I1S S5Mi OZSi ^O

EMI

ll -

II

62949100 D

7-43

ASSEMBLY PARTSUST^^^^

BUILD ♦"^ 1*___— ^^ — — r-=rT-=-r»5i55S T 2SJ!!

jpC P» BD 9BE0
,CJ1C UlMO HOlS 90*0 2-lNP
IC 7*LS«* 1**LS TTL HEX JHV
le T*L5»8 SOILS aZIHP »l«0
,C ULSW IMLS TTL SI/P *»**«>
IC T*LSl« 9*3LS TTL 6 M HCW
PcltC T4LS20 M8LS TTL *I/0 "»•«>
PC IC TYPE T*lS*Z

o

IC T»LST* IT5LS r/T DO*L D
IC TM.SH2 2*3tS TTL OU«L F/'
IC 74LS139 538LS OECOOER «'♦
PC IC T*LS»53 TTL OU*L ♦!/■?
PC IC T»LSIM 156LS WIT COUNTER
PC IC 7*LS1T» TTL « BIT J* 'W
PC IC T4LS2** OCT»L tn »-« O"
|PC IC 7*L$2« OCT»L BOS XCEIVES
PcU 7*LS37* OCTAL 0-E06E F-F
IC 74LS37S TTL ♦•*"
IC 7*0* ORVR HEX IW BOFFES
IC 7*S«* 1*»S TTL HEX INVTR
L ,c T*StO U15 TTL 3 3.IH H*HD|p

BUILO »RC 21*

Py BO »S5Y »BED

ASSEMBLY PARTSUST^^^^^S

?*"'K!-^MtL< r- "=si rr»rtT-i(n f»5«i» p

(Ly-

— — — ^ 1 MC I SMfUl . WWK*™ 1 - t ■ ' J

PcilC 74S28 TTL OU*L ♦ W
PC I C 7M7* TTL 00»L
PC IC LH3SBN 3M D0»L OP-*W
PC IC FD17»I

PC FLEXIBLE DISK CODED E-ROM

PC FLEXIBLE DISK COOED E-ROH

PC IC ♦HB MOS 163e*-8IT R*"

PC IC ZBO* MOS 8B1T RBOCESSOR

PC ICZBOA-CTC SILICON BATE NHOS

PC OSCILLATOR TTL 1 P

PC IC AOZ* 582 TTL OL/V CONT HV8

PC I SWITCH OUAL 8P0S .88 FI8 2

RES FH 22 OHM 1/W CARBON

RES FH 220 OHM 1/W C»RBON ]

RES FN I. IK OHN l/*t» CARBON

PC RES FN I9K OHM l/*tl CARBON

PC RES MOO )6 FINS 28 RESISTORS

PC CAP CER F-2 .fllUF ♦8C-20P 2SV

PC CAP FXO TANT 2.2Ur 2«P 35V0C»|P

PC CAP FXO TANT lOUF 20P WVOC- F

PC CAP FXO TANT »7UF 2<lP IBVOC \'

o

62949100 D

7-44

r

6

c

,uuD *Rc fu ASSEMBLY PARTS LIST

— — = — 1—1 — — 1 — 1 — — 1 » 1 «... 1

■wtm

MM

1 MOHMilB. 1

DZ^(S-I1

' In*?!""-"*

>M0

«p4«8ZtO !3

Pf

D

PM 80 »8SY 9BE0 "•^SffMi*

Tt

^,

^ u-n-so

^*SDU

0Z-«S»81

r w»HO

u

MHTHUMNI iS

t l^f liniiiin

W/H

IMI tmmnmi

m

w

W.IIB.W

«ai.N».«fr

>/«

es*

01

(-

T58iT8TT iS

PC

CAP CEP 33PF 5P

»ST

>1

ItlTlZOl |T

PC

LI8HT IND

»S8

•1

S1«0T3«5 il

PC

OtO IN*1*8 10M« MICRO SIL 30V

»S»

•1

5ITl*e00J«

2

PC

XSTR 2N2907 PNP SiL

•6«

•t

519*052* \i

PC

SHITCH PUSH BUTTON RT AKOtC

•«1

•1

5l8*«*0*i3

PC

SOCKCT« IC 2* POS 0-I>L TIN

«»2

»1

Si8*ft4oS!l

PC

SOCKETt IC 28 POS D>I-L T|N

«»3

01

5 I 848*0* i<

PC

SOCKETf IC *o POS D-I-L TIN

»6S

01

8Mll9ooi3

PC

INJECTOR-EjCCTORi NATURAL PCS

0»*

01

93533118 i

PC

ROLLPINf .1250 X .25ol. STL ZP

0*9

01

Z*5o*32oi:

PC

CAP TANT ODCWV 33or 2oP

t7»

01

9*3TSlZ2ii

PC

RES 8SIP NTHK *70Htt 3P

OTt

01

9*TS9Z0S ;!

PC

SWITCH ROTARY PC 10 POS

0T2

01

1S11T*001(

PC

IC TTL 8MUX 2-1 A 1895 Old*

0T3

01

15150*00 I i

PC

IC 93S16 TTL *8IT

0T»

01

151*3*59 :<

PC

IC 9519 INT CONT

0T5

01

9*35*826 13

28

PC

CAP PXO CEP 0.1 our 50V

»TT

01

51918283 1«

PC

OELAY LINE TAP 100 OHM PIO 5

078

01

151*0*00 il

•

PC

IC DM 8097 HEX BUFFER TRI STA

»T«

01

IS 1*7200 ;«

I

PC

IC 7*LSeS COMP TTL ♦ BIT

080

01

151*5200 :«

1

PC

IC 7*LS03 ZOZLS TTL* Z-I NANO

1 1

©

BUILD ARC 21* ASSEMBLY PARTS LIST

._ WMV

•^

maBtmmmg

l«?t

■V

MHMHT mimm ic>.

mf.

MM.

HnamoN

MC

n*Tg»

fTATWMfl

M.liV.

IWMTI

tato

90**6Z60 |3

PI

D

P* 80 ASSY 9HED''^|^JjV*

s

KM^

12-lT-BO

FA501A

OZ-05-81

IMdO,

u

MnwMB jC

» it| mummr

U/M

MC

m

«att.MB.M

•e>.M.«n

l/M

mw

wcour

081

01

518*8*01 ;9

32

PC

SOCKET. IC 16 POS D-i-L TIN

0*2

01

TS73B666 19

PC

RES PAK 10. «K OHM l.So« FI6 Z

083

01

9**021*1 19

PC

RES FM 2*0 OHM !/*« CARBON

085

01

151*3*58 il

PC

IC 9517A HULTINOOE ONA CONT

086

01

151*50*0 i*

PC

IC T*LS02 1*8LS OZINP NOP

087

01

1S1S8780 i3

1

PC

IC TT*S1*0 TTL DUAL * I/P SAT

088

01

8888*5001!

1

PC

IC T*SOO 1*0S TTL 00 2lN NANO

090

01

9**0215* il

PC

RES FN IK OHM l/*t( CARBON

891

01

51903*80:3

2

PC

PIN. .0Z5 IN SO PC MT6 ZA

,9Z

01

776lZ*Z*i!

J

PC

CONNECTOR. JUMPER

,93

01

5l9l8Z8li(

I

PC

DELAY LINE TAP Zoo OHM FIO 3

89*
09*

01
02

90**tlZZi!

9o**625e;i

, REF
REF

PC
PC

SCH DIA6 98E0
SCH DUG 9BE0

14*69

1**69

8103

8103

095

01

1*033200 ia

REF

PC

FABRICATION SPEC 70 PAK

096

01

15163*3* 12

PC

IC T*LS373 OCTAL D LATCH

897

01

9**02168 {2

PC

RES FN 3.3K OHM !/*« CARBON

loz

01

9*227227 '9

PC

CAP 110 PF DIPPED MICA

103

01

15156600 ;5

PC

IC T*S11Z TTL flUAL J-K NET

10*

01

S0Z5*3OO |2

PC

IC T*1Z3 193 TTL Z RET6R NVB

105

01

66299099 \3

PC

IC 7*00 TTL QUAD Z-IN NANO

10*

01

51908710 jo

\

PC

RES CERM VAR ZOK OHM lOP 3/*V

62949100 C

7-45/7-46

o

\^-

c

(

t'

C'

.uuD .Rc 214 ASSEMBLY PARTS LIST

•mnmn

mm

HMOmmm,

12-IS-ll

s

rt»7l""'"*

rs,

mmmimmm ;<».

Wft.

•IM^

MnmioN

Me

twim

fMWtMIt

«•■■».

MIMII

wa«o

9»*4«260 i3

«*/

PM ID ASSY 9«E0 "CtSl' tV

S

3^

12.17^0

FASOIA

02.0ft^l

\m,m.

u

mi m

9 i\ mtmmr

y/»

mtMMiigii

M

VW

■to. MM

•eB.MS.«UI

•/"

MM

WOlft

lOT

»1

51900T09 ii

PC

RES VAN I OK OHM

lOS

• 1

519C8700 ;'

PC

PCS CER lUt 5K OHM lOP SMM

ito

01

S1003092 j

PC

XSTR 2N2222 HI SPEED MPN SIL

Ul

01

943»030* !■

PC

RES 11*0 OHMS 1/*M IP

112

01

•43«0l52 !<

PC

RES 3*Bo OHMS 1/4W IP

»U

01

9**02173 \>

PC

RES FN S.IK OHM I/** CARBON

lU

01

9**021»* ;

PC

RES FM 2.2k ohm 1/*« CARBON

US

01

9*3*0*00 i

PC

RES FXD FM 10, OK WH IP l/*«

11*

01

9**021M 1

PC

RES FM 2.7K OHM l/4» CARBON

117

01

***»2lS8 1

PC

RES FM 1.2K0HM I/** CARBON

lie

01

9**0215*11

PC

RES FN •20 OHM !/*« CARBON

119

01

9**02139:-

PC

RES FN 200 OHM 1/** CARBM

12S

01

9**02161 !

PC

RES FM l.»K OHM 1/*N CARBON

in

01

2*H0l**!

PC

RES FXD COMP 160 OHMS 1/2H 5P

122

01

9*8*215*;

PC

CAP FXD CER .OOlUF lOP lOOO*

12*

01

15101109!

PC

DIO 1MT52A *0OMW ZEN VR 5,*V

125

01

9*227253 j!

PC

CAP 1300 PF DIPPED MICA

126

01

9435*02* If

PC

CAP CER 0.«*7 OF TYPE 1 20P

127

01

9*2*0*23 :1

PC

CAP CER 150PF 50V lOP

129

01

9*2*0*21 j]

PC

CAP CER 82 PF 50¥

130

01

9*35632*19

' 2

PC

INDUCTOR 10 MM

BUILO ARC 214

ASSEMBLY PARTS LIST

M6S.

131
132
133
135

904462611

94402)48
15101108
51850400
51873600

DC

vr-

P» 90 ASSY 9KomuM.Xt.aa4 s

083
015

MtWi 12-17-80

RES FM 4T0 OHM 1/4K CARBON
DIo tNTSlA 400MII ZEN VR 5.1V
CABLE R«0/FRe 266A STRO R6
VARNISH INSUL RED BlPT
0109 TOTAL LINES

8i^«5-Bl

1451*

H» 7I

FA501A

02-05-81

8105

62949100 D

7-47

CP

■f

§§

.. ?I o
U >/ 1

S lie

4

So:

gis;

< z z
icSfc

Sac

£ i

u.

IP;

iL.a:0

32

Oft So

SC

<1 <^

M IS

is

9 SSas^J^"'^'^^ »

tezF ^^ip fellP fezip:

seii ^m ssiii gg^gsi ssai r."!:

Omg^HIi] EJIMDi EMS SilI3i ^SS

ESI

-133-

mssn

1

©___^gj. xj^-a sa g ; I

y^gsHJi SMS

<S)

[=:""

1

^ SEOli gggm

^mi SSE 2M3S 2^11

-cap-

ESDI S^HTfl .SMUi ^H

ssui n.:::: eioii

i sMSii r:::i: i^ui

SsMIli ?g?gJi SHISi

■^zi::!:!

2)

^5

ESmi ffign rr-n l sssra
ESUSi jjggrgl S^Ug EUS g^j pgg^

SMI

^1

O

O

• 7-48

62949100 J

nu CHAItM NO

r

8UIL0 AAC

214

Ma9BlflDLI rMKIi

» Ui

PI 1 03-09-83 1 1 00015771

MV

[ AtlMMV HiHMti 'c'ej nv. 1

«..|

MKMraON

MC ftATVI ItATUI Mr

1 IM. Mt».

> 1 1 1 yf>^4hrB<r Li

l,.F In iREPLtCfn BY ?nt*^«iTn 1S771

H INA U3-0«.a3 1 FA50

^^—

03.99-83

001

01 90«4«25«

S 1

PC PW BD 9Beo P

vn out

00!

01 15144900

6 «

PC IC T*LS00 1*0LS TTL ♦ 2IN HUO P

003

01 15145100

2 6

PC IC 7*LS04 146LS TTL HEX INVTH P

004

01 15145400

6 2

l»C IC 74LS0B 201LS TTL * 2IN «N0 P

OOS

01 15)45600

1 2

»C IC T*LS10 1*!LS TTL 3 3IN WD P

006

01 15148500

1

'C IC 7*LS1* 9*3LS TTL HEX N»ND P

007

01 15145900

5 3

PC IC 74LS2C 208L5 TTL 2 *IN NNO P

000

01 15147600

9 *

PC IC TTPE 7*lS*2 P

00*

01 15146300

r 8

PC IC 7*LS7* iTSLS TTL 2 D F/F P

010

01 15146500

i 1

PC IC 7*t.S112 2«3LS TTL OU»L r/F P

oil

01 15146600

) 1

PC IC 7*1.5139 538LS OecODEB lOF* P

012

01 15148T00 <

i 2

PC tC 7*LS153 TTL OU*L 41/P P

014

01 15146800 <

t Z

PC IC 7*LSl6l 15«L$ TTL *B C«»T« P

016
016

01 15147500 1

02 95965100 1

PC IC 7*LS17* 519LS TTL 6B L«TCM P
PC IC T*LS17* 6SIT LATCH P

15675

15675

8325

8325

OIT

01 15163414 4

PC IC T*LS2** TTL 8 3-ST»Te OI>*M P

018

01 15163324 S

PC IC T*LS245 TTL 8 BUS XCEIVER P

019

01 15)63404 5

P

C IC T*LS3T4 TTL 8 D FLIP/FLOP P

o;o

01 15161232

P

C IC T4LS375 TTL ♦-BIT P

021

01 9674*155 1

P

C IC 7*06 0«VP HEX INV BUFFCR P

023

01 8BRB3700 2

*

P

C IC 7*50* 146S TTL HEX INVTR P

eUlLO MC

AIIUAitT HUMWR ' »

... ACCKAABI V BABVe 8 ■«

MM fWIt MTt

fAM

MuouuiafiiM.

WV

214

itv. m

MO.

*«<*<«Btvu*h 8 rm,mL 1 ui9

1 03-89-83

i

OOCJSTTl

1 1 , taMifH 13,

-L- t

> M.

PL«CEn BY 9a**««Ta 15771

M-M

A 03-»*-8J

FASfl

«

03-89-83

024

01 88884200 2

P

C IC T*S10 1*15 TTL 3 3-IN MNO P

tea. MO. oui

S/M

m m

m wn

025

01 8888S300 9

P

C IC 7*520 2o8S TTL 2 *-IN N4N0 P

026

01 88923000 9

p

C IC 7*57* 1755 TTL 2 D-TYP F-P P

•2«

01 I51S7I00 7

p

C IC LM35SN 3** DUAL OP-AHP P

030

01 1SI63444 1

P

C IC F01791 P

031

01 66312070 7

P

C FLEX DISK COOED E-BOH 6

032

01 663l2b71 5

P

; FLEX DISK COOED E-ROK 6

033

01 ]SlS3821 2

P<

; IC *H« tfOi |«38*oHIT «*« P

034

01 15163201 5

P<

: IC 7B0A xOS •BIT RROCESSOH P

036

01 iSl6«429 1

P<

: IC 780A-CTC SILICON SATE HMOS P

037

01 51904109 9

PC

■ OSCi TTL DIP t6>0O0MHZ 58i)MK P

036

01 15105700 7

P{

IC *02* SB? TTL OL/V CONT MKB P

039

01 83452230 2

PC

5MTCH OitAL e»OS .88 FIB 2 P

041

01 94402116 1

PC

l»ES FXD C FM 22 OHM 5P 1/** P

042

>1 944021*0 1

PC

RES FXD C FH 220 OHM 5P !/*• P

044

>1 94*02157 5

PC

PES FXO C FM l.lK OHM SP l/*« P

047 (

)1 9**02180 7

PC

RES FXO C FM lOK OHM 5P 1/*« P

048 )

)1 9589*500 S

PC

RES MOO 16 PINS 28 RESISTORS P

OSl (

»2 I9I1S*00 ♦

62

PC

CAP FXD CEP .filUF •80-20P SO* P

1*856

(

n*8

053 (

11 2*50*333 6

PC

CAP FXO TAmT 2.2UF 20P 35VDC* P

054 1

1 2*50*369 g

7 k

CAP FXO TAnT loUF 2oP HVOCX P

o

62949100 J

7-48.1

«u,uD »c 21* ASSEMBLY PARTS LIST

imm,in

MM

fUOUMtMO.

03»09'*a3

3

eteisrri

MV.

AtHMKt WIMMI !»

MV.

MM.

■c

n«Tin

ItATWI Mn

•M. «U.

MUMfl

SlUL

•fl4Aft>l>4 H

t

Jl J

e^LACto ir 4a44«iTo istti

N

IN*

03-t4««3

fAStlA

e^ev^ea

K.»

11

Htm NIWMI '<

»H "•«™"

w/«

ttt

nt

.*€«. M. M

■CO. ««. 0«T

«/M

mtm

M««n

•ss

01

t*5043TI i

PC

C*P rXD T*nT 4TUf 20P ISWDCK

P

•s*

01

TSoOTtTT !

fc

CAP CM 33pr 8P

P-

»«T

01

lotnzoi t

PC

LIMT IMO

P

esa

0)

5100T30S

re

010 INOUO SIL NICKO 30V lOH*

P

054

01

SlTIOOOO <

oc

XSTitt ZN290T 8I>P0L*ft PNP SI

P

«*0

01

SlOOOSZO !

•»c

SWITCH PUSH BUTTON RT AMBLE

P

«61

01

5U4S404 :

PC

SOCKCTt IC 24^0$ OIL r-1 St«

•«2

01

sio«a4os 1

PC

SOCKET* IC 28-^OS OIL F-1 SN

»«3

01

Sl«4S406 i

PC

SOCKET 1 IC *0-P0$ OIL F>1 SN

oes

01

•2311900 2

PC

INJECTOM*ejCCTO«i NATURAL PCB

««*

01

*SS33118 1

PC

ROLLPINt .1290 X .2S0L STL ZP

(«9

01

2«50«320 i

PC

CAP PXO TANT 33UF 20P OVOCV

• TO

01

0«3TS122 i

PC

PES 8SIP NTWK 4T0MM 3P

»T2

01

1S11T400

PC

IC TTL 8MUX 2-1 A 1095 niClO

•TJ

01

15150400 e

PC

IC 93S1* TTL 4BIT

P7*

01

lSlt34S9 1

PC

IC 9519 INT CONT

• TS

01

9439402* 3

28

PC

CAP PXD CEP O.IOUF 50V

•TT

01

61910283

PC

OELAY LINE TAP 100 OHM FIB 5

•T«

01

1S140400 1

PC

IC ON BOOT Hex BUFFER TRl STA

»7»

01

IS14T200 b

PC

IC T4LS85 COMP TTL 4 BIT

oe« 01 1

1514S200 »

PC

;C T4LS03 202LS TTL4 2-1 NANO

P

o

BUILD ARC 214 ASSEMBLY PARTS LIST

f«MiMn

fAM

03-09-B3

4

OCOISTTJ

wv.

ABHIMiT MtMMHt ! Ce

■nr.

•WO-

MSONmOM

m

IT*f«

n«nMMTf

tWCMIf.

PKf Mttf

U&iL

QA4aA»A4 !i

f

D

REStACCD BY 90446570 ISTTI

N

INA

03-04-83

rASOlA

03«09-B3

1 'MBPNO

n

PAn NUMMR 'c

P M] OUANIITT

V/U

mc

«■

KO. MO. W

KO MO. DVT

i/H

m w

m ovt

0«1

01

51848401 <

32

PC

SOCKETt IC 16-POS OIL F-I SN

P

|082

01

75738666 S

2

PC

RES 16PI'' DIP lOK R 2P 1,5K 2

P

0H3

01

9*4021*1 «

PC

RES FXO C FN 240 OHM SP 1/4*

P

085

01

151&345« 1

PC

IC 9517A NULTIHOOE ONA CONT

P-

oat

01

15I4S00O A

PC

IC 74LS02 l*8tS TTL * 2IN NOR

P

OBT

01

1S158700 3

PC

IC 7*Sl*0 TTL 2 4 IN NANO BFR

P

080

01

88884500 {5

PC

IC T4S00 140$ TTL 4 2-IN NANO

P

090

01

9*402156 jl

PC

RES FXO C FN l.OK OHN 5P I/4«

P

0«1

01

51903400 3

PC

PIN, ,025 IN SO PC.NT6 2A

P

092

01

77612624 S

PC

CONNECTOR t JUMPER

P

093

01

Sl9l828l

PC

DELAY LINE TAP 200 OHM FIS 3

P

094

0]

90446258 7

REF

PC

SCH OIAB 9rE0

U

095

01

16033200 3

REF

PC

FAB SPEC, MULTI-LAYER PWR

U

I

096

01

1516343* 2

PC

IC T*L$3T3 8 f) XPAHENT LATCH

P

097

01

9*402168 2

PC

RES FXO C FN 3.3K OHM 5P 1/**

P

102

01

94227227 9

PC

CAP 110 PF DIPPED MICA

P

103

01

1515S600 S

PC

IC 745112 243S TTL 2 J-K F/F

P

104

01

5025*300 2

PC

IC 7*123 193 TTL 2 RET6R NVB

P

lOS

01

66299099 3

PC

IC 7*00 TTl OUAD 2-IN NAND

P

106

01

51908710

PC

RES CERM VaR 20K OHM UP 3/**

P

107

01

51908709 2

PC

RES VAR 10k OHM

P

Q_y

^

7-48.2

62949100 J

(

ASSEMBLY PARTS LIST

MHTMn

,»,

MU CttANM MO

03-t9-«3

s

00015771

Wv

AIIHMIT HIHMH \V\ MV

PW«.

MlcumOM

IK

tT*r«i

itAnH Mn

•IM. HtC.

nti *ATt

ABAA

aii4i»ii4 It

f.

REHLtCen RY 9a446«Ta 1S771

N

|NA

03-84.83

FASOIA

o3-o«-0a

T tttkMO

L(

ftktt HVMNI 'C

9 Mj ttUAI*niY

U/M

«t

ni

•CO. MO. M

KO. M. Mr

l/N

<m. m

M« OWT

lOB

»l

5l90a70B!4

1

fc

RES CCR V*R SK OHM IDP 3/411

P

lie

01

51003092 j1

PC

XSTRt 2N2222 MI-SPEEO NPN SI

P

111

01

9*3»e30« 3

£

PC

RtS mo FM llOO OHH IP 1/4*

112

01

9*3«0352 !

PC

RES FXO FM 34R0 OHM IP I/4<i

113

01

94402173 i

PC

RES FXO C FM S.lK OHf* 5P l/4«

114

01

944021*4 1

PC

RES FXO C FM 2.2R OHM SP I/4«

115

01

94360400 V

z

PC

HES FXD FM lO.OK OHM IP l/4(«

11«

01

94*0216t |6

PC

RES FXO C FM 2.7K OHM SP 1/4H

117

01

944021S* 3

I

PC

RES FXD C FM I.2K OHM SP l/4«

118

01

94402154 2

PC

RES FXO C FM 1)20 OHH 5P 1/4K

119

01

94402139 3

1

PC

RES FXO C FM 200 OHM SP 1/4K

120

01

944021A1 7

PC

RES FXO C rM I.6K OMM 5P 1/4*

121

01

24s0ftl44 1

PC

RES FXO COmP 160 OHM 5P 1/2*

122

01

94642154

PC

C*P FXO CEP .OOtuF lOP lOOOV

12*

01

15101109 S

PC

010 1M752* 40(JMI< 2EM VH 5,«»

.

12S

01

94J27253 5

PC

CAP 1300 PF OIPPEO MIC»

12«

01

94354824 8

PC

CAP CER 0.047 OF TYPE 1 20P

12T

01

94^40423 7

PC

CAP FXD CEP ISoPF lOP SOVOCH

129

01

94240421 I

PC

CAP FXD CEr' R2PF lOP SoVDcn

no

01

94356324 7

PC

INDUCTOR lo MH

131

01

94402148 4

2

PC

RES FXO C FM 470 OHM SP l/4«

o

BUIlO arc 2l4

ASSEMBLY PARTS LIST

OBiUl.

132 01

AttMMtV HUM«« ' CD »V.

133
135
136

8e446?a4 '3.

VARI tlllt*lIR * I

PARI tMJMHI

tSionoBi?

i

5te50400 16

I

51873600 ji

I

24501801 5

REPLACgn BY 9044fe'i70 15771

083
015
333

MR DtKlimeH

010 1N751A 400MII ZEN VR S,1V
CABLE RAD/FRO 266* STRD Ra
VARNlSH IMSOt RED 6LPT

«iRr> auss 224*0 sotio cu/sn
oioq total lines

INA

03-09-83

ItATUt BATI

03-04-b:

■CO. NO. m

14965

n* <MA*lOI HO

00015771

FASOIA

•CO. DO out

C3-a9-63

W« OUT

«204

o

62949100 J

7-48.3 »

6

\_J

62949100 J

# 7-48.4

>utLD*..e 216 ASSEMILY FARTS LIST

MWf MTI

MM 1 Mi CHAMM MO. |

or*ti«» j[ i»)w-*» j

•t¥.

AlIIIMIVMIMti ;«

nw.

MM.

MKimMl)

m

■TAnii

ftATM Mtt

nw aw .

HUHUf

tm

»B**t?Tii: f

A

D

CB ASSY «»E0«3

H

«EL

Of-21*a3

FA»«lA

02*ft-t3

T flMHO

11

PAIT NIMtMl ! (■ W eUAMTirv I v/M

urn MKH^rKW

m.

nt

•M. HO. M

•CO. ■». evT

l/tt

OHM

IMC OUT

001

01

90666ZS9

n

PM ID 9BCD

002

ot

1S166900

PC

IC 7*U»00 160LS TTL * ZIN NNO

003

01

1516B100J

*t.

IC 7*|.$e* 166L$ TTl MIX INVT*

0«»

01

1S165600|

PC

IC T6I.S08 ZOILS TTL 6 ZtN AMD

ODS

01

1S169600|

PC

IC T6LS10 141LS TTL 3 3IN NNO

006

01

ISi68500i

f»C

IC T6LS1* 963LS TTL HEX NANO

OCT

01

ISI4S960J

PC

IC T6LSZ0 ZOOLS TTL Z *IN NNO

OOB

01

1S|6T600|

PC

IC TTPC T*L**Z

009

01

1S166300|

PC

IC T6LS76 1T5LS TTL Z D F/r

OiO

01

lSl665»o|

PC

IC T61.8UZ ZA3LS TTL DUAL fft

Oil

01

I5l6«600|

PC

IC T6LS139 S38LS DCCOOEf) lOP*

OIZ

01

1S168T00|

PC

IC T6LS1S3 TTL DUAL *I/P

OU

01

1S166800!

PC

IC 76I.S161 1S8LS TTL 68 CNTR

016

01

9S96S10ft

PC

IC T*L«17* 8817 LATCH

017

01

1516361*

PC

IC 7*L«Z** TTL 8 3-STATE DO**

016

01

1516332* '

PC

IC T6LSZ*5 TTL 8 BUS XCEIVEN

019

01

15163*0* ■

PC

IC T6LS37* TTL 8 Di FLIP/FLOP

OZO

01

15163232

PC

IC T6LS3T5 TTL 6-817

021

01

967** 155

PC

IC 7*0* oRvR HEX iHV wrrtK

023

01

8C8e3700| i

2

PC

IC 76S06 1*65 TTL HEX INVTO

J

02*

01

ee88*soo| i

2

PC

tC 76S10 1*1S 77L 3 3-IN HAND

o

c

BuiLo APC 21* ASSEMBLY PARTS LIST

NMflMn

rAoc

PU COIAIBM »*0

•2'Z8-«3

z

|51SZ«M

OIV.

AtStHUV MUMHI \ CS

HV (

>wc

tfKltniOM

MC

IFAIWI

tlATUl Mrf

IMC. Mil'.

i>iu lAn

0«60

90**657o; 5

A

£>

CO ASSY weo-3

N

BEL

02*2X*«3

FABOIA

0t*2«*B3

T MMONO

tl 1 rtktl MUMMI ' »

mlI ouantiiv

aim

r**r HKIVTIOM

■(

ns

fee. MO- m

KO m. ovt

UH

WR IM

Wt OUT

ozs

8e«853(i0 9

PC

IC 76S20 Z685 TTL 2 4>IN NAND

0Z6

88923000 9

PC

IC 76S76 17SS TTL 2 0-T7P P-F

029

15157100 7

PC

IC LM3S8N 366 DUAL OP>AMP

030

15163*** 1

PC

IC roiToi

031

663IZ070 7

PC

FLEX DISK COOEO E-ROU

032

663IZ071 5

PC

FLEX DISK COOED E-ROU

033

15193821 2

PC

IC 6118 NOS 18386.8IT RAM

03*

15163201 5

PC

IC 280A HOS 8BIT WIOCESSOR

•36

1S16**Z9> 1

PC

IC IBOA-CTC SILICON SATE NNO»

037

01

5190*109! 9

PC

OSCt TTL DIP I6.000NHZ SOOHW

038

l5j,5T»9. 7

PC

IC 68»6 S8Z TTL OL/y C0M7 M»B

039

83*82230 t

PC

SMI7CH DUAL BPOS .88 FIB 2

0*1

96*021 16i 1

PC

PES FXO C FH Zl OHN SP l/6((

0*2

96*0Z168| 1

PC

RES FXO C FM 218 OMN iP l/6«

»«*

96*02157' 5

PC

PES FXD C FN I.IK OHH » 1/6*

0*7

»6*0Zl»ft T

PC

BES FXD C FM 18K OMM 9p I/6V

0*8

9Sr96900| •

PC

RES NOO 16 PINS 26 MSISToBS

8S1

1*115600 6

•2

PC

CAP FRO CEP .OIUF *80>Z0P S0«

053

26S06333 6

PC

C«P F«0 7AN7 t.IUF ZOP S5V0C«

85*

Z6586369!

PC

CAP FRO TAnT UUF 2»P ISVOCO

•55

2650*3711 Z

PC

CAP FRO 7*nT 6TUF »«P ISVOC"*

-.

62949100 J

7-48.5

•uuD .nc ^u ASSiMBLY PARTS LIST

MMTMIf

PM«

moMUMjn

•Ctl"*}

3

llISf*44

MV.

MHIMIT nuiNtt |c>

MV. MM. 1

■IIMIMIW

m

mm

.mnMMTi

•M. tnf.

nuMn ,

JIU

mmmtb; j»

* 1

CD *SSV «•«>•»

M

mO.

tt'tt^i

PASSIA

«i-H-n

I >tH»Ne

tt

■ Mun MHtMa ;c

B m{ ewMniTT

U/M

«u

flcciie. IN

•CO. W. OVT

w

«R W

VMOVT

»«

•1

TSWTtTTi

> )

re

CAP ceK 3ipr 9P

t»T

•i

i*intti t ♦

»e

LIMT IMO

■SI

•1

SI««TM»

K

Die lM*l*t tIL NICPO 30¥ ItfM

IS*

•t

SlT14*««

n

«»TI»» «tlZ»0T BI«POL«P P"P 51

•••

•1

S1*««U«

PC

MITCH PUSH BUTTON HT *M«.E

•*1

tl

51»*8«04

n

SOCKCTt IC Z4-P0S OIL F-1 Vi

•62

•1

SI«48*oS

fC

SOCKCTi IC Z8-P0S OIL fl SH

•»»

si

Sl8*e4o« <

PC

SOCKCTt IC ♦e-PO* OIL F«l »«

•*•

»l

•2311*00 :

PC

IHJtCTOP-tjecTOR. IMTOPUL *C8

«M

«1

«)S>3U^

m:

POLLPtM* .iZSe X .ZSoL STL IP

t»»

«1

z«H*3Zo :

M

CAP f kO TAmT 33UF ZflP 8VDCM

• TV

01

943T4IZZ i

»C

PCS tSIP NT«K *T0HM 3P

•TZ

•1

lSllT*Ot 1

PC

IC ttl tmit z.i * it*B Old*

•T3

et

15l»«*0» 1

»c

IC »Jsi» ttl ♦bit

•T«

01

151*3*5*1 <

PC

IC »51* INT CONT

p

• T5

01

**35*SZ6 3

Z8

PC

CAP FXO CCA O.IOUF SOV

•n

01

51*18283 «

PC

OELAT LINr TAP 100 OHN FIB 5

•Ta

01

1S14048* 1

PC

IC DM BOfT HEX BUFFEP TBI STA

•7«

01

1S14TZ00 8

PC

IC TAL88S COHP TTL ♦ BIT

•no

01

ISI*S200

PC

IC TAL503 ?C2LS TTL* 2-1 NAND

««1

01

5l8*S*0l| 9 32

PC

SOCKET. IC IB-POS OIL F-1 SN

o

BUILD ARC 21* ASSEMBLY PARTS LIST

nHNTMn

MOE

mt CHANM NO.

0Z-ZS»i3

A

15152*44

Mv.

*»»MWV HUMHI ;Ct MU I

iWG

MKMmftN

Me

tT«1U>

nATVt MTt

iMB. MtP.

mil mun

«B6t

•0444570 5 A

CO ASSY WiO»3

M

REL

02^2.S3

FASOIA

02.28.83

I MtUHO

^AtT HUMWa 'CD

1^ QUAPtTtTT

tt/m

raiTMtcwneH

«K

n*

KO. NO. W

•CO. IW. OOT

tm

«M m

WKOUf

082

T5T3e6»6| 9

PC

PES 16PIN DIP lOK R 2P 1>S« 2

P

083

9**021*l| 9

PC

PCS FXD C FN 240 OHM 5P I/4M

fi

085

19J*3*58| 1

PC

IC *5lT* NOLTIHOOC OH* CONT

P

086

01

l5l*S0fl0| *

PC

IC T4LSB2 148LS TTL * 21N NOP

88T

m

ISISSTOOJ 3

PC

IC T*SI*0 TTL 2 ♦IN HAND BFB

088

8888*500

PC

IC T4SB0 1*05 TTL 4 2-lN NAHO

0*0

9**02156

PC

PCS PXD C FM l.BK OHM 5P l/4«

0*1

51*03*00

PC

FINa .025 IN SO PC NTS Za

092

TT6t26Z*

PC

CONNCCTOftt JUHPEP

093

51918281

PC

DELAY LINE TAP ZoO OHM FIB 3

094

904*629*

REF

PC

SCH DIAB *bCD

09S

16*33200

Mf

PC

fit SPEC, hulti-latep P«B

,96

l5| 63*34

PC

IC T*t»STS 8 APAPCnT LATCH

09T

***021*8

PC

PCS rxo C FM 3.3K OHM 8P !/♦«

loz

**Z2T227

PC

CAP 110 PF DIPPED MICA

103

151SA600

PC

IC T4S112 243S TTL 2 J-" F<F

10*

5025*300

PC

IC T«12J 1*3 TTL 2 HETBP M*B

loS

6»2*«0*«

PC

le T488 TTl OUAO 2-|N HANO

106

SUOBTIO

PC

PCS CCPM 9AP 20K OHM lOP i/*»

lOT

S1**ST0*

PC

ACS VAR 10k ohm

108

Sl*t8Te8

PC

PCS CCR ¥AP 5K OHM lOP )/4M

_

o

• 7-48.6

62949100 J

r

6

o

©

ASSEMBLY PARTS LIST

MMi **n

MW

MKIMMM HO

Vf-ll-fS

5

11191»«4

BIV

AIXMItT MUMMI ' Cfr HV

pwe

MKBWnON

MC

•lATUI

SMnil Mtl

fHG. Hftf.

PHI »ATI

0160

«oo*tSTe: 9 *

CD AtlT nto-i

N

ni

0t«II«S3

r«oi*

,0I«««^1

t IM»HO

■t-

PAH HiMM«t ' CD

n^ QttAmirt

U/M »« iiKMrTWII

m

n»

KO. HO. m

KO. wo. OKI

l/N

m m

vnt OUT

no

Sl0030<^ T

I

K

UTPt INZZZZ Mt>*PeCD MPN SI

111

«*3*0304| 3

*

PC

nt mo PM 1100 oh»« IP i/M

III

•4I«0392

2

»

i»e

KCS PXO PM 9400 OMM IP t/*M

113

944021T3

2

z

PC

AM mo C T* 9.1K OHP SP l/4»

11*

9*4021**

1

«

PC

ACS r«o c rn z.Zk »*< »p u*p

1)9

9*3»0*00

9

2

PC

R(S PXD PM 10,0k OMM IP l/4«

11«

«*402U«i *

2

PC

Res F»0 C PH Z,TK OMM SP l/*»

IIT

9**0219*1 3

1

PC

PfS PM C fM l.ZK OMM SP l/*»

lie

9**0219*! 2

1

PC

RIS PID C PM SZO OHM 9P l/*l«

1I«

9**02139; 3

1

PC

P€S PXD C FM ZOO OMM SP 1/4K

120

9**02161

1

PC

RES PXO C PM l.M OHM 9P I/**

121

2*9001**

1

PC

RCS PXO COmP 1*0 OMM SP 1/Z<*

122

9*8*219*

1

PC

C»P PM «R .OOlUP lOP looov

12*

19101109

1

PC

DIO 1N79Z* *00Mt( ICM VR 9.»¥

12S

9*227293

Z

PC

C«P 1300 Pf DIPPED MtC»

126

9*39*02*

2

PC

C«P CER 0.0*7 OP TYPE 1 ZnP

127

9*2*0*23

1

PC

C»P PM CEP I90PP l»P SOVOC*

120

9*2*0*21i 1

1

PC

CAP PM CEB S2PP lop savoc*

130

9*39632*1 7

i

PC

INDUCTOR In MH

131

01

9**02i*8J ♦

2

PC

RES PXO C PM »T0 OMM 9P I/**

132

01

ISloUOOl 7

1

PC

010 1N791A ♦OOMIf ZEN VR 9, IV

BUltO ARC 21*

ASSEMBLY PARTS LIST

133

! 139
136

AllbMHY MUMUft lal »V

0860

9fl**6S7C: 5! A

^ART MUMH* CD

91n5'l*00| 6
I

5l873b00| *
i

2*«;oiBflll S

MlCKimON

CD ASST 9BED-3

REL

!<83
015
333

rART MKMmOM

CABLE RAD/fR(3 266* STRD R6
V*RNISM INsUL RED SLPT
WIRE* BUSS 22AW6 SOLID CU/SN
OUB TOTAL LINES

rma utn
02-28-83

tIATUI »ATt

02-22-83

PH( CHA«C< WO

1 SH 2 -**

FASOl*

02-28-83

W« tM WI

62949100 J

7-48.7 •

DWN

SttiE-

-tut

WfC

-i£EL

W. Clager

^^

^=^

Tint

Udl

coot IDiNT

15920

CARD ASSEMBLY 9BED COST
MODULE W/PULL MEMORY

►wji usep ON

FA501C/D

SHKTWVISION STATUS

I

2 1

£ £ £

A

"BR—
15632982
15832983

DOCUMENT NO

90446396

»6V

c

wen

1 Of 2

»ey

ECO

^ I3tz»^

a c

/SZt.f

/£■?!/

WVISION RECORD

OESCHtPTIOM

KELEASED q .A^fi ^

/fig«/atf^l /^g^ ^<f.

viAintfejdtfUM tfmi^7/

OKFT

^^

l&-/»^l

^dt^m.

s-e- ifj//3 fjfg

:

W/lCTIl/fL

A»P

«^

1^ Mark "Assy 90446396" in area shown

/,\ „ „, - P«' CDC SPEC 10121508.

(f^ Mount F/N 2 In sockets located at A1-A6.C1-C6, .„a D1-D6 on F/N 1.

J

APL 90446396

DETACHED LISTS

o

B^

SONTODIOWA

wtTontmoN .

COOE IDENT
15920

BOCIWENT NO

90445396

c-

NEAR SIDE

c

• 7-48.8

62949100 J

(

BUTLD ARC 214

ASSEMBLY PARTS LIST

6

AAUL

• 01
002
««3

MHMKV NtHMtt | »

90446?8* i3

I

lSlEi3«ZI |2
10121508 15

REP L«efn BY »94*6<T1 15TT1

1

24

H( tTATUt

PAffT MKRiraOM

REPLACED BY <>a4*«ST0 15T71
IC 4116 «0S 163S4.BIT RAM
MARKINGS INK STP-STENCIt«S/C
0003 TOTAL %.lHtS

INA.

03-0<>-«3

■TAIUI MTi

13-04.83

Wil tWAWtfl WO.

000I57T1

fA SCK/O

■CO. HO. OUT

oj-0»-«3

m WR OUT

o

CJ'

V.

62949100 J

7-48.9 •

'"" CARD ASSEMBLY COSTROLLER
MODULE W/FULL MEMORY

PDEFIX
A

DOCUMENT NO.

90446571

NOTES

A Mark "Assy »044657l" In area shown per CDC SPEC 10121508.

7A Mount F/N 2 In sockets located at A1-A6. C1-C6 and D1-D6 on F/H 1.

APL 90446571

DETACHED LISTS

o

miNTKO IN »•«■'

0DNt1<pt.D«IA

conTcwnoN .

coot lOtKT
15920

IMJET 2

DKUMEHT NO

90446571

iie».

A

,^^'
'%^

'|\ NEAR S\DE

miNTCtt mu.i.k

o

• 7-48.10

62949100 J

r
6

BUILD «rC 21*

ASSEMtLY PARTS LIST

mo

• 01
•02

ASMawiT NUIMIt jCB

»iiM»?n; ?,

•04465T0
1SJS38Z1

M tT flHIAMTin

CO *SST COMT MOD «i/rULL mCm

2*

"Ct.

rAcr MKtimoM

CD ASSY •BCO-l

IC 4116 HOS ]63a*-B!T MM

0002 TOT*L LINES

»>.»»««

n'tt'ti

KO. MO. M

nUOUMM NO.

rut\e/o

02-2«-»3

o

©

62949100 J

7-48.11 •

/"

o

c

o

7-48.12

62949100 J

\J

Brno ARC 210 ASSEMBLY PARTS LIST

MMTMII

>«.

PKJOUMMMO

le-oi-ai

>

00014638

nv

UtiMltYMlMin its.

tlv.

SWO.

HMUMKM

MC

SIAIIIl

ITATM MTI

wo HO

niMK

0860

9a*461*(l :T

E

D

REPLACED BY 9n»46?90 14838

A

INA

09-23-8

FASnlA/B

ID-Ol

-»1

r MONO

u

»MTNUM«W |C

D *\ OUAHTITy

U/K

rUI BtlCHPTIOM

MC

VID

KQ. NO.W

•Oe.HO.OUT

»/N

WKM

WROUT

001

01

9^**6139 is

PC

PW BD 9BKD PWP SPLY

p

002

oi

?f»»n599 \^

PC

TRANSFORMER FLYBACK 25KHZ

003

01

5\9»a59eiS

PC

TRANSFORMER FLYBACK 2SKH2

00*

01

51918111 is

PC

XSTR NPN 4oOV 8A TO Z2o

005

01

51681100;!

PC

XSTR 2N5l8» NPN SIL

006

01

51003092 1

PC

KSTR 2N2222 HI SPEED NPN SIL

OCT

oi

siTi»cooi

PC

«STR 2N290T PMP SIL

008

01

9'!63T3'>*il

14

PC

BIO 1*14004 400R1V SIL I.IV/IA

009

01

9S691S00i.

PC

RECT, 1NS615 F>R SIL 1 AMP

010

01

77835261;'

PC

POKER DIOOe FAST RECOVER

Oil

01

19171201 i

PC

LI6HT INO

012

01

ISlolllOi-

'•

PC

010 iN753A 4nOMK ZEN »R 6,2V

013

01

15l65538ii

PC

ISOLATOR OBTICAUY COUPLED

01*

01

Sl7l94C0if

PC

IC 723C 334 VOLTAOE RESULATOH

<•

015

01

5<po7385i

PC

BIO IN4l4e loMA MICRO SIL 30V

*

016

01

l-tUS^OS;!

PC

IC I.M317 AdJ »V RSLTR TO-220

OlT

01

I'SISUOO;

PC

IC U*T»00-5 3S6A NE6 V R8LTR

018

oi

51918616 il

PC

INDUCTOR

019

01

5i918617ii

PC

INDUCTOR

020

01

51918627 ;<

^ 2

PC

CAP ALUM Elect soouf zsov isR

021

01

2tS0*bl6il

J 1

£~

PC

CAP FXO mYl .33UF lOP lOOVDC*

ASSEMBLY PARTS LIST

HUNT lUTI tkOt

10-01-81 2

0001*838

nv

UUMKy HUWMS iCD.

»v

0NO.

BaoHmON

«c

STATUf

wiirus MTt

■MO.B

A

KtOATt

0860

90446140 ;7

e

REPLACED By 90446290 14838

A

INA

09-23-B!

FASei

ft lo-el-Bi

'•""»

u

PMTNUHMB |C

D h| OUURITV

W"

nUTBSCMmOH

MC

VIA

wo. NO. IN

•co.No.om

l/N

WKW

tWKOUt

022

oi

36180753 io

2

PC

CAP FXO MYL .OOlMFD 600V

023
023

Ol
02

51839147 i
51839147 ;S

PC
PC

CAP FXO CEft .lOOUF lOP lOOVOC
CAP FXD CER .lOOUF 10^ lOOVDC

1*523

1*523

BU«

B106

024

01

9«i«91l33i3

PC

CAP ELEC 2T0UF -10*100? 25VDC

025

01

R<842l6ei«

PC

CAP FXD CER .o633UF GMV lOOOV

026

01

94397161 ;«

PC

CAP AL ELECT 560UF OHM T5V

027

oi

943971621!

PC

CAP AL ELECT 560auF OHM 12V

028

01

51001120 ;«

PC

CAP CER F-2 .OIUF *80-20P 2SV

029

01

9»«42145ij

> 2

PC

CAP FXO CEr SnoRF 20P IK

031

01

2*5n4333i(

g

PC

CAP FXD TAmT 2.2UF 20R SSVDC"

033

01

94360236 il

PC

RES FXD FM 237 OHM IP 1/4W

034

01

24507181 i«

2

PC

RES FXD COM? 5600 OHM SR IN

835

ci

95>i96S{i3;:

PC

RES FXO ** 4«3 OHM loR SMATT

036

oi

9559«526 i 1

r 2

PC

RES FXO *«i «00 OHM lOP BwATT

037

01

6Scl9Sl8:3

PC

RES CARB COMP 1/2K 1.3 OHMS

038

01

95596511 ;«

I

PC

RES FXO •>* 43 OHM loP 5«*TT

039

01

04402159 ;1

T

PC

RES Fm 1.3r ohm 1/4 ii CARBON

040

oi

94402172 4

PC

RES FM 4,Tk ohm 1/4W CAR BOM

0*1

01

944021*8 14

PC

RES FM 4TP OHM 1/4'' CARBON

042

02

94402166 it

1

PC

RES FM 2.Tk Omm 1/4« CARBOm

043

CI

94492220 ; I

2

PC

RES Fm 470K OHM 1/4K CARRON

62949100 F

7-49

BUILD tAC 210

ASSEMBLY PARTS LIST

aifit,

0*5 01

0*6
((♦T
0*8
8*»
OBO
OS]
OSZ
053
OS*
056
OST

05a

0*0
0*1
062
0*3
0»*
0*5
0««
067

on«**i*nlT

«4*0ZltO 19

»**ozuoi»

«*3*0331 i*
2*50*639:2
9**fl2l7»;5
9**02167 I*
519188*6 in
9**02155;*
9**0?l*5ie

z*5Aoi*eiz

9**n2ieo;7
51918101 ;li
9**o21T9 J9
5)003962: I
lM27l03i9
1C12«*00;
>CU5103;1
l>il*3**3;3
9**0212219
9**0213218
9*360100:5]

BEPl«CED b y «>fl**6?ttll l«8»g

001

l>C RES FM I.Sk Ohm 1/«M CAABON
PC PES FH 12 OHM i/*H CARBON
PC PCS ftO fM 210(1 OHM IP 1/411
fC RES rxo COmP ISO OHM 9P ?W*TT
PC RES FM 6.BK OHM I/** C«RROM
PC RES FM SK OHM t/*H CARBOM
PC RES VAR CEP IK OMM ZoP l/2»
PC RES FM 9100HM lAW CARBON
PC RES F«a 2.*K OHM 1/4K CARBON
PC RES FXD COmP 2*0 OHM 5P 1/2K
PC RES FM loK OHM I/AW CARBON
PC MT/SK PLSTc SEMl FlSl ANn2
PC RES FM 9.1k OHM 1/4N CARBON
01 PASTE, MEAT XFR CmPO NON-CONO
PC MSCR PAN Pml ♦-♦OX.318 STl 2P
PC #SHR« NO.* EXT/T lk STl EP
PC NUTi HEX ♦-*o MSCR STL »
PC JC LMSllN VOLT COMP HI IMP
PC PCS Fm 390HM i/Ak CARBON
PC RES Fm 100 OHM IMK CARBON
PC I PES FXQ FM 1(1 OMH If J/4H

INA.

to«oi.ai

t»-|3-g

M61683B

y«»fll A/B

■00.MO0W1

Ut-tL

IslV-

O

o

BiHLO ARC

210 ASSEMBLY PARTS LIST

nmriMn

MM

nuouMHtw.

lO-Ol-Bl

4

00034838

wv.

nve

tmammt

MC

fKntt

tlAnSMTI

mm mf

oe«0

»?♦»*}♦« i'^ 1,

E

D (

UPLACED BY 9o**6z9o 1*638

A

INA

09-23-81

fA501*/B

J 9-8

-•I

0*8

01

IB10ll(|7i9

PC

DIO 1N750A *00MW ZEN VR «.7V

■n. NO. OUT

>/N

WRH

WKOUI

069

01

1600*500 i9

REf

PC

FABRICATION SPECIFICATION

070

01

9*3*0262 is

PC

RES FXO FM *«t OHM IP l/»t(

671

oi

5T<»O3O0li9

PC

RES FXD W» ,0? OHM SP 2WATT

072

01

95691135 18

PC

CAP ELEC *TOUF -10»100P 2SV0C

073

01

17720519i2

PC

RES FXO COmP 6,2mE6 .SM 5P

075

«i

9r)**«i38:l

REF

PC

SCH DIAS 9BW PM SPLV

076

01

8?3ll9oo;3

PC

INJECTOR-EjECTOR* NATURAL PCB

077

oi

91533118:1

PC

ROLLPlNi .1250 X .ZSOL STL ZP

078

01

2*500131:8

PC

RES FXO COmP *7 OHM 5P l/2w

079

01

9**021** :3

PC

RES FM 330 0mm 1/*H CARBON

080

oi

95691506:0

PC

PECTt 1N5*16 F>R SIL 3 AMP

08)

01

5171 9600 i2

PC

HEAT S1N< ELCTRN cOMP FAN TOP

082

01

51797*18;*

FT

TB6 INS .059 DfA T/k

083

083

01
02

9*85d716;5
6?C1990C li

oSo

05o

OZ
OZ

SEALt 3m (**ao)

EPOXy, 2-PtRT 5-MlNOTE CLEAR

1*279

1*279

00*0

•0*0

08*

01

12081500:*

PC

010 Sit SCHOTTKY PKR ,55v/lA

085

01

5183912* ib

PC

CAP FXO CEP loOOPF lOP lOOVDC

086

01

5r90660li3

PC

HT SINK, Semi F1« 3 ALUM 8LK

087

01

95596512;*

PC

RES FxO P« 51 OHM loP 5W

088

01

9*8*?lB*i7

2

PC

CAP FXO CEP ,6zOF •80-20P IK

o

7-50

62949100 F

(
6

o

8'iILO »RC 2Jo

ASSEMBLY PARTS IIST ! ,,ZZ

£l£iL

0B9

01

9lH*61*<l!T

M «MNim

2*50*343 !5

BCPL«CED gY ta*»*y90 1*838

PC

MC tiAivB n«n»Mn

C«P FXD UmT tSUF 2oP 3SVDC*
^OeS TOT*L LIWS

IM

8*-8 ?-»t

0001*838

r*8B U/8 Il0.0l.81

o

V

62949100 F

7-51

o

o

o

7-52

62949100 G

r

6

o

ASSEMBLY PARTS LIST

MMTIAn

PJWf

IKI CMAMM MO. 1

01-13.M

1

0001 4*(9

Ot*u »0**659tlm

,H,.,

D

HtPL*CrD By 9n44«*'i3 1*98!

A

rf

Ol-0»-»»

P*80

»

01 -ll-*'

t >INBH0

1*

(lAn HUMMK C»

UJ OUAMTItr

U/M

Ml* MtOmtOtt

MC

nt

fco. m. iw

KO. HA our

»/M

HK IN

MI evi

00 1

01

02

9o*'»*289 2
«0<»*i332

PC

PC

RCpUACED Br «0446]32 14TT8
PK BO l»ro PW »Pi.Y

i4T7«

t4TT«

•1*1

SlO

00^

01

5l9»c»»» T

»c

tpansfcRhcr Flyback zskhz

00»

01

S19*(-99« 9

^c

TRiNSroRniR plyback iskmz

j

00*

01

5i9igin 9

FC

XITR NPN 400V «A TO 220

00»

01

S168H00 T

PC

X$TR IN?189 NPN SIL

00*

01

51JO3092 T

K

XSTR ZNZ222 HI SPCCD NPN SIU

00'

01

51T1*UOO

PC

XSTR ZN290T PNP 51L

oo*

01

•S*373o4 T

1*

PC

DtO tN4004 400PIV SIL l.tV/lA

OOV

01

95691500 3

PC

RECTt INgtiS r*R SIL J AMP

010

01

TTesszei T

PC

POWER DlQDE FAST RECOVER

oil

01

l91Tl2nl 7

PC

LI8NT IND

0»

01

502*ClCi 6

PC

DIODE SIU ZtS ».2V INT53A

Oi»

01

9ST91300 T

PC

OPTICAL IfOLATOR

o»»

01

5iri8*oo a

PC

IC T23C 334 VOLTAW REOOLATOR

01»

01

SlooTStS 1

PC

010 1N4148 lOMA MICRO SIL 30V

01*

01

15163403 T

PC

le LMllT ADJ 'V rbltr TO-zao

OIT

01

15lSl*o6 1

PC

IC UAT906«9 356 A NES V RSLTR

01*

01

519U«16 T

PC

INDUCTOR

01«

01

S191861T 5

PC

INDUCTOR

OM

01

9l9l«MT ♦

2

PC

CAP ALUM fLECT 3o5ur MOV 15P

o

"■ ."

BUILD ARC 2,0 ASSEMiLY PARTS LIST

MiHT»*n

PAM

1 PU CMUtOI MO. 1

0lM3.Bt

1 1 ooet^MB 1

WV. [ AIIMWiT ttyliWI ;«j HV,

MVOv

MMWmON

MC

trATUI

t*«TUI »*«

tma. mtf. \

nUMn 1

of*o !

9o*4629o' o! H

D

1

tfjSiACCD Bv 90446M3 149«S

A

TnA

0t.08«8t

F*BO!

* !

01*1

Mt

r »MeNo

U

FAIT tHMIMI CB

J OVMfftTV

U/M

rAflT HKWmOM

MC

n»

aco. HO. M

KO. NO. OUT

>/H

MM m

M 0«t

oil

01

l*906»16 »

2

PC

CAP PXD MVL .33UF lOP lOOVDCw

•

ou

01

3frl90TS3

PC

CAP rxO MTL •OOlMPO 660V

MI

01

0*2*0^1 4

PC

CAP CCR lOOOOOPr 90V lOP

M*

01

*f 691 133 3

PC

CAP CLE? ZTOUr •>10«>00P I9VDC

0*»

01
02

«*»42I68

SlOOlZt* «

PC
PC

CAP rxD CER .0033UP tMV tOOOV

Cap fxd CER .ooSur zop SoooV

16TC2

'♦»«!

•itT

•l«T

M*

01

♦439T16J 4

PC

CAP Al ClCCT 960UF ONM r9V

OIT

01

•439TU2 2

PC

CAP AL CLfCT S600Ur OHM IIV

9t»

01
02

91001 Uoi«
l*1194ooj4

pC
PC

CAP CER r.x .01 ur **0^0P ZSy

CAR PxC CER .OlMF ••o*IOP 9oV

1*«B6

t*M6

•»♦•

•!♦•

oz«

01

94e*2l45| 8

PC

CAP PxD CER 900W lOP IK

oil

031

01
02

9*400611
•4400612

-

PC

PC

CAP PxD AL »9gr *tOO-lOR *9V
CA^ PXO AL ISUF •ldO»10P ZOV

l*tT4

1*TT*

• 133

•m

031

01

94360236

PC

RES PXO FM 23T OHM IP 1/4M

03*

01

Z4S0T1BI

PC

RES FXD COmP 9600 ONM 9P IK

OM

01

•9596903

PC

RES FXO W 4.3 OHM iQP 9MATT

03*

01

•959*920

PC

RES FXO NW 600 OHM lOP SWATT

93?

01

6901«516

PC

RES CAR! COMP 1/tM 1.3 OHMS

OM

01

•999*511

PC

REs FXO WW 43 OHM tOP 9WATT

«S«

01

•440219*

PC

RES FM t.3K OHM t/4 N CARBON

0*0

01

•44021 T2

PC

RES Fm 4.TK OHM 1/4W CARBON

0*4

01

•4402148

PC

RES FM *T0 OHM 1/4H CARSON

62949100 H

7-53

euiu ARC 2,0 ASSEMBLY PARTS LIST

fWRMII

MOI

miCHAMOIMO.

0k«l3.»»

9

000149H

MV

MUMM* NWMf > ; CB

MV.

Mm.

Mtonw.

MC

*tArvi

ff*nnMn

MM. nw.

Ml Mn

0«*u

»o**«29.i:.-,

rtP

L*CKD »v ^♦♦•♦♦S 14»85

A

tnA

oi«o«»at

fASOlA

01*IS.II

I 'IMHO

t<

**IT mMM* <

» Hj •WAMTtrr

U/K

MBIMKIVTIOM

iK

n>

•n. MO. M

Kft. MO. out

*/u

Xi«*

M Out

««<

01

«4*0216«

PC

RES r>* 2.TK OHM !/♦» CANBON

044

01

«*40Z22o

PC

RES rn ♦TDK OHM !/♦» CARSON

]«*•

Ul

•♦•02160

PC

HCS fH l.BK OH^- 1/4W CARBON

»*•

01

♦♦•o?Mo

PC

RES Fm 12 OHM 1/AW CMBON

!

0*T

01

•♦360331

PC

RES rxo PH 2100 OHM IP IMX

VHt

01

{♦S04B3«

PC

RES 'XO COHP 100 OHM SP 2HATT

u««

01

•♦♦021 T6

PC

RES PM t.SK 0»#< !/♦» CARBON

i

0>U

01

*U021«T

PC

RES 'H IK OMH l/trn CAPBON

Ml

01

Sl91««««

PC

RES VAR CER IK OHM 2oP l/ZM

OM

01

•♦♦02155

PC

RES I'M •lOOHH 1/Aw CAPBON

os»

01

•♦♦02165

PC

RES PM 2,«K OHM I/4W CARBON

(»•

01

2^5O0l^» '

PC

RES rxD COMP 240 OHM BP 1/2W

OS*

01

•♦♦021110

PC

RES PM loK OHM 1/AW CARBON

OST

01

Bintldl

PC

MT/SR PLSTC SEMI PISl AN02

0«»

01

•♦♦021T4 i

PC

RES PM 9,1IC OHM IMM CARBON

OM

01

S1003««2 1

001

02

PASTE, MEAT XPR CMPD NON-CONO

Ott

01

lOllTloS 1

PC

MSCR Pan PhL ♦•♦0X.SI2 STL ZP

0*X

01

10I26^00

PC

WSHR. NO,^ EXT/T UK STL 2P

0*3

01

10>251o3 1

PC

NUTi HEX ♦•♦0 MSCR STL ZP

0*«

01

IS1*3^^3 3

PC

IC LM311N VOLT COMP HI IMP

0«»

01

•♦♦02122 «

PC

RES PM 3«0HM l/^m CARBON

■

o

BUILD A«c 2,c ASSEMBLY PARTS LIST

MMTMTff

moi

mucNMiai NO.

01't»>B2

4

000I4MI

wv.

U»«MMT MUMMI ; Ct>

■WV. 1 1

NRU,

MK«me«

UK

ftATM

«1A?WI Mtl

«K. Mir.

Mil Mil

flffu,,

„. «MMZ?n; n

,,,H 1

REP

LACED By 9.>A^6^^3 i*9BS

A

TnA

ftl«-0«»«t

PAifttA

Al^l^t

r •HWSM)

LI

Mtr wtMNii .,■ '<

» ll| aU*tlTtTT

ii/«

n.

KO. MO. IN

KO HO. OOT

VH

Wl IN WK OUT

o«*

01

•♦♦02132

PC

RES 'H too OHM >/♦« CARBON

06T

01

•♦3»0106

RC

RES rxo PM 10 OHM IP I/4W

O**

01

»O24Oi09

PC

OIODE SiL ZEN AaTv

Oft*

01

l»0O«»00

9 «r

PC

PABRICaTION SPECiriCATION

oro

01

•♦3*0262

PC

RES r*0 PM **t OHM »P 1/4M

'

on

01

91903001

PC

RES FXD NW ,02 OHM SP 2HATT

0T8

01

•969 11 35

PC

CAP ELEC *TOUr 'lOtlOOP t9VDC

OT,

01

lTT2c9l»

PC

RES rtO COMP OfZHCa .SW 9P

ow

01

•O^^eZBB

* Mf

PC

SCH OIAB lAPO IPFOS PWR SUP)

OT*

01

B13H«00

PC

INJECTOR^CJECTORi NATURAL PCB

07T

01

•39331 IB

PC

ROLLRIN. .1290 X .290L STU ZP

OTO

01

2^900131

PC

RES r*0 COMP AT OHM 9P I/2W

0T»

01

•♦♦021^^

PC

RES PM 330 OHM l^AW CARBON

0»U

01

•9691906 (

PC

RECTI 1N5A16 P.R siL 3 AMP

eat

01

91T19600

PC

HEAT SINK ELCTRN COMP PAN TOP

«B2

01

9ir9T^l» '

PT

TBs INS .059 DIA T/K

0B3

01

62019900 <

090

OZ

EPOXY. 8-PART 9-MINUTE CLEAR

OB^

01

12001900 <

'C

DIO SIL SChOTTKY PWR ,99V/1A

«•»

01

9424o^0l 3

PC

CAP CCN lOOOPP 50V »0P

OS*

01

9j9o66ci 3

PC

HT SINK. SEMI' Pie 3 ALUM tLK

OBT

01

•9596512 *

\

PC

RES FXO WW SI OHM loP 5W

w

c

7-54

62949100 H

r

BUILO MC tlO

ASSEMBLY PARTS LIST

S^bL

on

■*i>»'>tt*ii:p

94*006 1*
M40ZITT

M4O0*03

Rt^LtCfD ty »n*»*»*3 1*»>S

mi

cAi> rxp ceo .otur ••o.top ik
CAP ti.ec ».«avoc

MS rn T.SK OHM 1/«M CARBON
RLATO rU.% DISK SUflSTS
CAp FXD ALUM 3.3gF Sov
00*0 TOTAL LINES

m.

Ol«l)«S>

>ii j C |> t*«*«M we

POOIMiS

01-M.»t

IAT»*
l*TT»

y»aoiA

Loi'll"*!

SIM

6

©

\

62949100 H

7-55

iirr

il

5*

li

s ft?
<

|5

(g^^

^ ^^

I

m

i

■I

f

3

-!2^'

!>

ii

W3T»»Ofe -Vltf

^MZB-

<1

-i

rSz

S?

P8

s-.-

3a

o

c

o

• 7-56

62949100 K

r

c

auuo *»c 220 ASSEMBLY PARTS LIST

MMfTMTI

l»«

j Mt CKMHH mo j

li*if«ia 1 1 1 viievts* 1

•fV AHIMWr NUMHI [tp] MV

•wo

MKummi

«c

ITATUf

BMTVB Mtf

•MC- tttP

nU MlTt

0060

90**04*3 S 1 D

D

PC CO «SST t*Fo

A

Ret

01*M»a2

FASOIV&

••^*«S3

1 IIMCHO

„

^^.K^ nummi 'cb

iJ OUAlUfT* ^

„,.

Hmmiamiam

MC

n»

KO. MO. m

KO, no. OVI

%/U

«■ m

Mour

00>

01

90**6332

PC

PH BD UPD PMR SPLY

•oz

01

519*0599

PC

THJINSFORMEP PLVBACK 2SKHZ

003

01

519*0590

PC

T««M5r(»«eR FLVBACIC 28KMZ

to*

01

51918UI

PC

XSTr NPN *00V tk TO 220

COS

01

51681100

PC

XSm 2NSIt9 NPN Stk

006

01

51003092

PC

KST« 2N22Z2 HI-SPEED NPN $IL

OOT

01

51TI*000

9

PC

XSTPf ZN2»0T ei-POL»R PNP SI

00*

01

9563T30*

1*

PC

RCCT» SIL I«*M* 1* ♦OO* ••i"

009

01

9S6«t500

PC

RECTI SIU 1N5«15 1* 200V r-R

010

01

TT835261 T

PC

DIO HRB21 P»R RECT lOOKtV SIO

OU

01

191T120I T

PC

LI8MT IND

012

01

502*0108 6

PC

DIO 1NTS3* ZEN 6.2V 5P 20MA

013

01

95T91300 T

PC

OPTICAL IS01.»T0R

01*

01

51T18*00|8

PC

IC T23C 33* VOLTAGE REBULATOR

OIS

01

5I00T38S11

PC

010 lN*l*t SIL MICRO 30V lOMA

016

01

15163*03 T

PC

IC LM31T 3lT ADJ POS V R8LTR

017

01

15151*0017

PC

IC UAT90S 356* NEB V R6LTR

oie

01

5191861617

PC

IND» RF-CWKE lOOUH l.SA f-l

019

01

51918617 5

PC

INOt Rr-CMOKE TOOH 7* F-l

020

01

51918627 ♦

PC

CAP AlUm E|.ECT 300UF 250V 19P

021

01

2*506616 8

2

PC

CAP FXO mTl .33UF lOP lOOVOCW

©

BUILD ARC 220 ASSEMBLY PARTS LIST

MMTMn

fAtU

MU CHAMSI ItO.

**o89>Bl

2

0*U**SA

MV

AtUMHV IMMMil ; C»

MV

MMO.

MSCMmOM

NK

(TAVUI

ITATUt •*?!

iito. ntp

nti Mit

0B60

90H6443!5

D

PC CO *ssr ufd

A

BEL

01>*t-82

FASatA/D

08-t«<B3

I 'IHfiNO

u

f UT MUMH 1 ' U

t^ QUANTtTT

um

MatMKIHTimt

MC

ns

KOMOO. m

KO. «M. OUT

tm

im tM

WK OUT

022

361807531

PC

CAP MTL FN .OOIUF lOP 600VOCM

023

9*2*0**8l*

PC

CAP FXO CER lOOKPF lOP SOVDCH

02*

95691 133 ,'3

CAP ELECT 2T00F -10«100P 25V

025

5100121*19

CAP FXO CER .005UF 20P SOOOV

026

9*397161 1 4

CAP AL CLEC 560UF-10»100P T5V

027

9*397162 1 2

CAP AL ELEc 5600UF-10«100 12V

026

19115400 |4

CAP FXO CER .OiUF «80-20P SOV

029

94842 145 is

CAP FXO CER 500PF 20P IK

031

94*0061211

CAP AL CLEC 15UF>10*100P 25V

033

9436023617

RES FXO FM 237 OHM IP I/4H

03*

24507181 !»

RES FXO COMP 5600 ONK SP IM

**

035

9559650313

RES FXO «« 4.3 ONN lOP SMaTT

036

9559652017

RE* FXO MM too OHM loP SHATT

03T

eSol95tSl3

RES CARS CONP 1/2M t.3 OHMS

038

95596511 |6

1

RES FXO MM 43 OHM loP SMATT

039

94*02159 |1

PC

RES FXO C FM U3K OHM SP I/4M

0*0

94*g2lT2'|4

PC

RES fXO C FN 4.TK OHM »P IMM

0*1

94*021481*

PC

RES FXO C FH *To OHM SP |/*W

0*2

*44o2lM'{*

PC

RES FXO C FN 2.TR OHM SP I/4M

8*1

94482228 U

PC

RES FIO e FN 4TtK OHM SP t/*M

•*5

94*021*0 1 9

PC

RES FU C FN t*** OHM SP t/4«

V.

62949100 K

7-57 •

•uico *»c *«» ASSiMBLY PARTS LIST

..^..KT.W

fM*

MuoMWwae.

.3

•ViVftSA

"•• . „•«■,]..

m

tBAWI

n«fMMn

MA. MV.

nu MtTf

•MO

••4*«4*3!9

«>

K CO «t>r ufo

A

HL

tuas^t

Msat Ayt>

r >iMM

l> rAIT MMMt ^

» ij flwumn

vm

K *W

wo. HO. W

KO.IW. evr

vm

•nM

wi evT

t*«

•1 •**«2II^

4 2

n

nt% Fxe e fm iz ohm sf i/4h t

•*T
•*T

•t •*3*033i
•I **3»t33^

;?

ws riD Fm 2i«« ohh if t/4« 1
net r«e ph tosa ohm if mit i

IMtt

!••••

•33a

•338

•*a

•t 2«S»««3* 1

►c

FCS rxO COMP Ut OMH SF t»«TT 1

•♦♦

•1 «4*^21Tt

^c

W* FRO C PM •••K OHM SP 1/4* 1

•»•

•1 •«««tiir

w

KtS FKD e FM ].«K ONM SF 1/4H 1

•81

•1 St«|«***

#c

WS VU CRm IN R 2^P t/2H 1 1

•St

•I ••♦•21S(

PC

WS FXO C FM «I« OHM SF 1/4* 1

•93

•1 ••4«2I*9

fC

RCS FXO C FM Z.4K OHM SP 1/4* 1

•»♦

•1 2«S»0l«« <

«

PCS FXO COmP Z4« ohm SP 1/ZH f

•St

•1 *«*^21St

M

RES FXO C FN lOK OHH SP 1/4I« 1

•8T

•1 Sl«|tltl

PC

HT/9K« SCMICNDCT Fia>|B AL/SL •

•»«

t> •♦♦c2lT» 1

FC

ACS FXO C FM 9.|K OHM SF i/4« '

•••

•1 Sle*3*«2

••1

OZ

PASTE t HEAT XFR CmPO NON«CONO E

••)
••1

•l l*|2Ti«] 1
•2 t«i2Tioi <

PC
FC

MSCR PAN FhL *-40X.3iZ STL ZF I
MSCR FAN PmL 4.4ax.3iz STL IF B

ittas

jt^tS

B358

8350

t«2

•I 1«I2»«»« C

Ft

KSHRt 14) EXT/T LR STL ZF e

•63

•1 I0129t«3 1

FC

NUT, HEX 4.4 C MSCR STL ZF 1

••♦

• 1 lSl»JM3 3

FC

tC LRSllN 31 t VOLT COMPARATOR F

••S

• > •^•2122 1

FC

RES FXO C FM 3« OHM SP I/4V F

•••

• 1 VM^ZISZ 1

FC

RES FXO C FM lot OHM 5P 1/4H F

•«T

•1 *«3*01^C|9

FC

RES FXO FM to OHM IF l/4(( F

tuiLo «**c 22> ASSEMBLY PARTS LIST

Ptmn Mil

»*«

nU OtAIMW NO.

tt-t«««j

4

e«ue«SA

••6«

MHiMtT NUMMI | C» t MV. 1 •

wa.

ac

n*fu*

■Mftft Mn

mo «(ir

«U kAH

••♦♦•♦♦3:s

" 1

9 )

»C CO 4SSY 1»Fd

A f

ICL

oiwa.az

FASOIA/D

oa.»«.B3

••■

•1 SC240199 i

r 1

FC

010 INTSOA ZEN 4.TV SF SOMA «

KO. MO. m

KO. tM. OUT

»/K

w% m

•m OUT

•*«

• 1 US^tM^ «

> MF

FC

FABRICATION SPECIFICATION {

tit

•i •«3»0262 3

I

FC

RES FXO FM 442 OHM IP 1/AK t

•Tl

• 1 S1M3^(1 %

1

FC

RES FXO NK ttZ OHM SP 2WATT f

•T2

•t «5«9n3S (

2

FC

CAP ELECT 4T0UF olft^UOP 2S» »

•T3

• 1 ITTZOSH i

FC

RES FXO COmF O.ZMEO .Sm SP F

•TS

•1 90*4«2ta 4

REF

PC

SCH pua lAFD (FFDS PVR SUPi C

•76

•I •231I9»^ 3

z

FC

INJECTOR-EjECTOR, NATURAL FCa F

• TT

•j 9353311* 1

FC

ROLLPIN, (iZSD X .ZSOL STL ZP •

• ?•

•1 2*S^0131 «

2

PC

RES FXO COkP ♦? OHM SP 1/Z» F

•T»

• 1 «44«ZU4 3

8

PC

RES FXO C FM 330 OHM SP I/4K F

•••

•1 •569IS0«ia

FC

RECTt SIL INStIt 3A ItOV F>R F

••l

•l 5lTi9*^« Z

2

PC

HEAT SINK ELCTRN CONP FAN TOP F

••2

•1 SlT9T4ta 4

0»2

FT

T8« InS .Ost OtA T/K B

•13

•1 •Z8199ft« •

•»•

oz

EPOXY, Z-PaRT 5-MJNUTE CLEAR B

tttts

BSSP

••«

•1 iztaisoa •

2

PC

010 SIL SChOTTKY PHR .SSV/IA F

••S

•i 94Z40401 3

2

PC

CAP FXO CEr l8«tPF igP SoVOCH F

•••
••«

•1 5>«»4«Ct 3
•2 SI«^«*»4 t

2
2

PC
PC

HT/SKf SEMICNOCT Fie-l AL/8LK F
HT/SK, SEMICnDCT Fle-l AL/BLK F

it»as

Ittas

asse

83Se

••T

•1 «9SMS12 4

I

FC

RES FXO nm Si OHM I«P SWATT P

•••

•1 «4B42ia4 T

2

PC

CAP FXO CCR ,tz» *aa*zap i^ p

o

^^"

• 7-58

62949100 K

r

BUUD *NC 220

ASSEMBLY PARTS LIST

o

»e*o

•••

••(

Oft

o«a

••>

OM

0»»
0»»
•»T

AIIIMMT HUMWt !»

»tu***i:»

rMt HIHMitt

9*«006l«)*

*M»21TTlj

t
IiO*20«S|2

«Moooos!o
***ooo«ol*

f40**M*l«

1

MaMt*5|*

2*S2B*30
•*2TT*00

PC CO *»ST ttrp

t

2
REF

I
I

4
»♦

J»*

RCL

CAP «L CLEC »UF>10*tOOI> ISV

KEs r«o e FM T.w ON" si' »'♦•

H*TO FLEK DISK SUBSYS

C*r AL et.EC 3.3UF«10*100» SOV

CAP At. ELEC UOUF.tO*IOOP *3V

SPACERtNYUON .400

SrAeENt NYLON ,»go

TM( S2 3^0 INSUt. BLK (M. #VC

itHA^. ML Tie TYP-l To »/»

oo«* TOTAL Lines

tl>««>ll

PKI tH*HM NO

— IflilVSA

0l»0»-02 iFASO/iA/P |0»»0»-03

IM*t

lM4S

tOMS*

IMBSA

Ko. MO. OUT »/H mm wn mil

•SIS
•12S
•»•

'0-

62949100 K

7-59 *

I

OS

o

0>

VO

VO
t-'
O
O

O

n-

O"

6

©

©

^

ASSEAABLY PARTS LIST

mm •An

*MI

mauHMHO.

0«*U*83

!

Ot«1591T

•IV.

UHMiV mNKMk ; CB MV

»•»

m

>UTWI

n»nn mti

■M. M».

MU MTI

ii86n

9n44614i: I

CO »SSY 9eM0 B»CKPL*NE

A

HL

OT-l»-«o

r»5«i*

«6-l4-a3

I flMBHO

*JkU MUMMt 'c

i MJ ttUMRITr

U/H

MC

vu

KO. NO. M

KO. HO. 9WI

I/N

■■ IN'

KKOUI

«01

01

«0446l42i

i t

•»C

PH BD 9BMD SACKPLANC

002

01

51940558

i 1

pC

CqNNi pC BrD edge BpIN UL

•

003

01

51940578

t 1

PC

CONN, PC BAD EDGE 30PIN

004

01

31906101

k 1

PC

CONw. PC-HTD 3 PIN NYL/SN P-l

005

01

Tl493i6l

i 1

PC

CHtNNELt EXTRUDED PLASTIC

88?

n

a346SBg3
101296*0

\ \

CONNtPLUe FEMALE

CONN RCPTf So SKT HSe PC-MTB

14203

l*«03

S04T

8,4T

00*

01

61408892

i I

CABLE SIGNAL PLATO FO

009
009

01

02

•3434704
10129648

» 2
I 2

CONN 25 PIN

CONN PLUG, 25 PIN HS6 PC-NTB

1*203

14203

8047

804T

010

01

61408891

i I

CABLE AC PLATO FO SUBSYSTEM

Oil

01

61408890

^ 1

CABLE OC PLATO FO SUBSYSTEM

012

01

24501808

>

250

HlPCt BUSS 20AW6 SOLID CU/SN

lit
016

81

04

65642201

i {
1 1

CORO« »4.51N FEH-RCPT j-CNDCT
CABLE tsSY AC MUFFIN FIN
CORnt 24.5IN FEM-RCPT 2-CNDCT

15294
1591 T

i5294

8312
B33T

tm

OlT

01

51863202

I 1

CONN* 6o''OS BD-ED6E FIG-j AU

8ii

g^

irntm .

i 6
k »

LK6 OE»ICE, CONN TYP 4 X/TYPs
SCB.LOCK. CONNECTOR C0NFI6-8

14453

14453

8051

Bo5l

019

01

Tl493o9l '

k I

PC

PLATE, I/O CONNECTOR

020

01

24528645 ■

i

3T5

FT

TBG, NO. 4 INS CLR UL PVC

iS'lT

«33T

021

01

94z774oo

I i

PC

STRAPt CBL TIE TYP-j TO 5/8

B

l59iT

8337

BUILD ARC 230

ASSEMBLY PARTS LIST

ASM

9n44fcl43; ^

r*« NUMMt

:d ASSY 9BM0 Backplane

MRF MKMfTWH

0022 TOTAL LINES

HEL

96>14-B3

mniB MTf

OT-16-Bp

00015917

EAifil* 1 0*- t* -« 3

KO. no. OUT

62949100 K

7-61

A

6

WIRE LISTS

No wire lists are contained in this manual. The following wire
list document numbers are provided for reference purposes if
needed.

Document Number

Title

60-Hz AC Entry Panel Wiring
50-Hz AC Entry Panel Wiring
DC Cable Wiring (Backpanel)
AC Cable Wiring (Backpanel)
Signal Cable Wiring (Backpanel)

Preproduction
Units

61408888
€1408889
61408890
€1408891
61408892

Production
Units

€1409023
€1409024
€1408890
€1408891
€1408892

e

€2949100

8-1
A

## Notes

- 自動収集された未処理ノート。notes/ フォルダへの統合前に内容と出典を確認する。
