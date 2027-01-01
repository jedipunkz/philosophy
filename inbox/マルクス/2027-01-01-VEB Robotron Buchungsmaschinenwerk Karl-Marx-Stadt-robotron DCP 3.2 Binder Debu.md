---
source: "https://archive.org/details/mkl-20250402-04-mkl-DCP-3.2-Binder-Debugger-Make-Anleitung-Assemblerprogrammierer-Teil-II-Heft-2"
title: "robotron DCP 3.2 Binder Debugger Make Anleitung für den Assemblerprogrammierer Teil II Heft 2"
author: "VEB Robotron Buchungsmaschinenwerk Karl-Marx-Stadt"
year: "1987"
captured_at: "2027-01-01T06:31:02Z"
updated_at: "2027-01-01T06:31:02Z"
capture_tool: "scrapem-book"
source_name: "archive"
keyword: "マルクス"
query: "Karl Marx"
plain_text_url: "https://archive.org/download/mkl-20250402-04-mkl-DCP-3.2-Binder-Debugger-Make-Anleitung-Assemblerprogrammierer-Teil-II-Heft-2/DCP 3.2 Binder Debugger Make Anleitung für den Assemblerprogrammierer Teil II Heft 2_djvu.txt"
public_domain: true
subjects:
tags:
  - "近代哲学"
  - "社会思想"
  - "唯物論"
status: raw
---

# robotron DCP 3.2 Binder Debugger Make Anleitung für den Assemblerprogrammierer Teil II Heft 2

- 著者: VEB Robotron Buchungsmaschinenwerk Karl-Marx-Stadt
- 初版: 1987
- 情報源: [archive](https://archive.org/details/mkl-20250402-04-mkl-DCP-3.2-Binder-Debugger-Make-Anleitung-Assemblerprogrammierer-Teil-II-Heft-2)
- パブリックドメイン: ✓

## Obsidian Links

- キーワード: [[マルクス]]
- 研究動向: [[マルクス-現代研究動向]]

## Full Text

robotron

DCP

SOFTWARE

Dokumentation

z £

Anleitung für den Assemblerprogrammierer.
Teil,II — Heft 2

Stand Anwenderdokumentation System
6/87 DcP 3.2

Anleitung
fuer
den Assemblerprogramni

Teil 2 - Heft 2 I

|
|
I
|
|
|
|
|
|

VEB Robotren Buchungsmaschinenwerk
Karl-Marx-Stadt, 1987

Die vorliegende 1. Auflage der Dokumentation "Anleitung fuer den
Assemblerprogrammierer" unter DCP 3.2 entspricht dem Stand vom
30.6.87 und unterliegt nicht dem Aenderungsdienst.

Nachdruck, jegliche Vervielfaeltigung oder Auszuege daraus sind
unzulaessig.

Die Dokumentation wurde durch ein Kollektiv des
VEB Robatran Buchungsmaschinenwerk Karl-Marx-Stadt

erarbeitet. .
Bitte senden Sie uns Ihre Hinweise, Kritiken, Wuensche oder
Forderungen zur Dokumentation zu.

VER Robotron Buchungsmaschinenwerk
Karl-Marx-Stadt

FSF 1297

Karl-Marn-Stadt

9210

Die "Anleitung fuer den Assemblerprogrammierer" besteht aus zwe

Teilen
Teil 1 enthaelt:

I. CPU - Befehlsbeschreibung
II. Assembler (MASM)

Teil 2 enthaelt:

ııt. Editoren (EDLIN, BE)
Iv. Bibliotheksverwalter (LIB
v. Binder (LINK)

VI. Debugger (SYMDEB)

VII. MAKE

Heft
Heft

Heft
Heft
Heft
Heft
Heft

NNONer

##* ANLEITUNG FUER DEN ASSEMBLERPROBRAMMIERER #*# |

INHALTSVERZEICHNIS

Seite j
v. BINDER LINK & |
Y Einleitung 6 |
|
2. Bedienung von LINK & |
2.1. Nutzung der Bedienerfuehrung durch das Programm & |
2.2. Verwendung der Befehlszeile zum Spezifizieren
der LINK-Dateien a |
Verwendung einer Antwortdatei zum Spezifizieren
der LINK-Dateien 10
Suchpfade in Bibliotheken 12
Die Listdatei 13
Die temporaere Diskettendatei VN.TMP 14
Verwendung der LINK-Schalter 15
Anzeigen der Schalterliste 16
Pause zum Wechseln von Disketten 17
Packen der ausfuehrbaren Datei 17
Erstellen der Liste aller Eintrittspunkte 18
Kopieren der Zeilennummern in die Listdatei 18
Unterscheiden Gross- und Kleinbuchstaben 19
Ignorieren von Standardbibliotheken 20
Setzen der Stackgroesse 20
Setzen der maximalen Anzahl von Leerzeichen 21 N
Setzen einer hohen Startadresse zı |
Zuweisung einer Datengruppe 22
Entfernen von Gruppen aus einem Programm 22 |
Setzen Ueberlagerungsinterrupt 23 |
Setzen der Maximalzahl von Segmenten 23 |
Verwenden der DEP-Segmentordnung 24 |
Arbeitsweise von LINK 24 |
Reihenfolge der Segmente 25
Rahmennummer 25 |
Anordnung der Segmente 25 |
Kombinierte Segnente 26
Gruppen 26 |
Finden nicht aufgeloester Bezugnahmen 27 |
5. Fehlermeldungen von LINK 28
v1. DERUGGER SYMDEB 36 |
1. Einfuehrung 36
2. Symbolisches Testen 36 |
3. MAPSYM 36 |
a. Start von SYMDEB 37

REDE

*#* ANLEITUNG FUER DEN ASSEMBLERPROGRAMMIERER ###

Start mit nur einer ausfuehrbaren Datei
Start fuer symbolisches Testen

Programmargumente
Start ohne Datei

SYMDEB-Optionen

Interaktive Unterbrechungstaste
Bildschirm-Anzeigewechsel

Start Kommandos

Kommando-Parameter
Symbole

Zahlen

Adressen
Adress-Bereiche
Objekt-Bereiche
Zeichenfolgen
Ausdruecke

SYMDEB-Kommandos
Assenblieren
Unterbrechungspunkte
Unterbrechungspunkte
Unterbrechungspunkte
Unterbrechungspunkte
Unterbrechungspunkte

setzen
loeschen
entaktivieren
aktivieren

Unterbrechungspunkte listen
Kommentar

Vergleichen

Anzeige

Speicheranzeige
Speicheranzeige Byte
Speicheranzeige ASCII
Speicheranzeige Worte
Speicheranzeige Doppelworte
Speicheranzeige Gleitkommazahlen
Tastatureingabe

Eingabe Byte

Eingabe ASCII

Eingabe Wort

Eingabe Doppelwort

Eingabe Gleitkommazahl
Anzeige Symboltabelle
Fuellen

Echtzeitabarbeitung

Hexa

Port-Eingabe

Laden

Transport

Name

Eroeffnen Symboltabelle
Fort-Ausgabe

PTrace

s2

55

5

62

65

7.19.
7.20.
7.21.
7.22,
7.23.
7.24.
7.28,
7.26.
7.27.
7.28.
7.29.

### ANLEITUNG FUER DEN ASSEMBLERPROGRAMMIERER #*%*

Beenden
Umlenkung
Register
Anzeigewechsel
Suchen

Shell Escape
Stack Trace
Setzen Symbolwert
Trace
Reassemblieren
Schreiben

ANHANG Test von Quellprogrammen mit SYMDEB

vu.

MAKE
Einleitung

Anwenden von MAKE

Erstellen einer MAKE-Beschreibungsdatei
Starten von MAKE

MAKE-Optionen

Anwenden von Makro-Definitionen
Verschachtelung von Makro-Definitionen
Anwendung spezieller Makros
Standardregeln

Beispiel fuer das Pflegen eines Programmes
Fehleranzeigen

Exit-Codes

“ur LINK #0

Vz _BINDER_ LINK

4. „Einleitung

Der Binder (LINK) erstellt ausfuehrbare Programme, die in
Objektmoduln, generiert durch den Makroassembler MASM oder durch
hoehere Frogrammiersprachen, vorliegen muessen. Das Frogramm
LINK liefert als Ergebnis eine ausfuehrbare Datei mit der Datei,
erweiterung .EXE. -

Diese Datei kann in der DEP-Befehlszeile durch Eingabe des
Dateinamens aufgerufen und abgearbeitet werden.

Un das Programm LINK verwenden zu koennen, muessen vorher ein
oder ‚mehrere Objektmoduln erstellt werden. Diese Moduln koennen
auch in speziellen Bibliotheken, die mit dem Programm LIB er-
zeugt wurden, enthalten sein. LINK verbindet Kode und Daten in
den Objektmoduln und durchsucht die angegebenen Bibliotheken, um
externe Bezugnahmen in Routinen aufzulaesen.

Durch Erzeugung von Verschiebeinformationen kann DCFX das Fro-
gramm an jede geeignete Speicherposition laden und abarbeiten.
LINK kann Programme bis zu 1 MByte binden.

2.-Bediedung_von_LINK

In diesem Kapitel werden die unterschiedlichen Moeglichkeiten
der Bedienung des Programmes naeher erlaeutert.
Es werden 3 Moeglichkeiten in der Bedienung unterschieden:

- durch Beantworten einer Serie von Anzeigen auf dem Bildschirm
WBedienerfuehrung durch das Programm)

- in einer Befehlszeile von DEP

- dureh Nutzung einer vorbereiteten Antwortdatei

Alle 3 Methoden koennen auch kombiniert angewendet werden. Der
Binder kann waehrend der Arbeit jederzeit durch das Eingeben von
CTRL-C verlassen werden.

2.1. _Nutzung_der Bediener fuehrung_durch_des_Progcamn

In der Befehlszeile von DEP wird LINK <ENTER> eingegeben. Damit
wird das Programm in den Speicher geladen. Es erfolgt die Anzei-
ge aller notwendigen Informationen auf dem Bildschirm.
Folgende Schritte sind durch den Bediener auszufuehren:

- Object Modules [.0BJ3:

Diese Anzeige fordert zur Eingabe der Objektmoduln auf. Es
erfolgt die Eingabe der Dateibezeichnungen der zu bindenden
Moduln. Wird keine Dateierweiterung mit eingegeben, so verwendet
LINK die Standarddateierweiterung .OBJ.

Sind mehrere Moduln zu binden,“ so sind sie mit Leerzeichen oder
dem Zeichen "+" zu trennen.

Wird zur Eingabe der Moduln mehr als eine Zeile benoetigt, dann
muss als letztes Zeichen in der Zeile ein "+" stehen. Anschlie-
ssend wird <ENTER> betaetigt. Die Anzeige "Objekt Modules

LINK #0#

L.OBJlı * erscheint erneut und es koennen weitere Moduln einge-
geben werden.

Sind alle Objektmoduln eingegeben, dann ist die Eingabe mit
<ENTER> abzuschliessen.

Auf dem Bildschirm erscheint die naechste Anzeige.

- Run File [filename.EXEl:
Es gibt zwei Antwortmoeglichkeiten:

a) Eingabe von <ENTER>:
Als Dateiname wird der Name des ersten Objektmoduls verwendet
und die Dateierweiterung .EXE eingefuegt.

b) Eingabe Dateiname und <ENTER>:
Die ausfuehrbare Datei erhaelt diesen Namen und die Erwei-
terung ‚EXE.

- Es folgt die Anzeige:
List File [NUL.MAPJ:

Soll eine Listdatei erstellt werden, ist der Name der
einzugeben und <ENTER> zu bedienen. LINK erzeugt standardm:
die Dateierweiterung „MAP.

Wird keine Listdatei gewuenscht, so wird die Anzeige nur
<ENTER> quittiert.

- Die naechste Anzeige lautet:

Libraries [.LIBJ:

Es sind die Namen der Bbliotheken einzugeben, die zum Erstellen
der ausfuehrbaren Datei notwendig sind. Wird mehr als ein Name
eingegeben, sind diese durch Leerzeichen oder Flus (+) zu tren-
nen. Wird keine Dateierweiterung angegeben, so setzt der Bin-
der .LIB als Standard voraus. Sollen mehr Bibliotheken eingege-
ben werden, als in eine Zeile passen, ist als letztes Zeichen
der Zeile ein Plus (+) einzugeben und <ENTER> zu betaetigen.
Damit erscheint die Anzeige "Libraries [.LIBl:" auf der naech-
sten Zeile noch einmal, und es koennen weitere Bibliotheken
eingegeben werden. Werden fuer den Bindelauf keine Bibliotheken
benoetigt, dann ist die Anzeige nur mit <ENTER> zu quittieren.
Danach erstellt LINK die ausfuehrbare Datei.

Bei der Eingabe der Dateinamen ist zu beachten, dass fuer jede
Datei, die eich nicht im aktuellen Laufwerk und im aktuellen
Verzeichnis befindet, ein Pfad einzugeben ist. Die LINK-Schalter
koennen nach den Dateibezeichnungen nach jeder Anzeige eingege-
ben werden.

Findet der Binder einen Objektmodul nicht, so gibt er eine
Fehlermeldung aus und wartet, dass die Diskette gewechselt wird,
+alls dies notwendig ist. Nach jeder Anzeige ist es moeglich,
die fehlenden Dateibezeichnungen in Form einer Befehlszeile
einzugeben, wie es im Punkt 2.2. beschrieben wird. Weiterhin
kann durch die Eingabe eines Semikolon (5) nach einer beliebigen

Be

“ee LINK ne

Anzeige LINK veranlasst werden, fuer alle uebrigen Eingaben die
Standardantworten zu generieren. Wird ein Semikolan nach der
Anzeige "Object Modules" eingegeben, muss vorher mindestens eine
Objektmodulbezeichnung eingegeben worden sein. Erkennt der Bin-
der ein Semikolon, dann erzeugt er selbst die Standardantworten
und Dateien ohne Anzeige auf dem Bildschirm. Weiterhin ist die
Eingabe von Kommas (,) moeglich, um verschiedene Dateien zu
erstellen.

Beispieli

LINK

Object Modules [.OBJJı modi+mad2+madS
Object Modules L.0OBJJ: mod4+modup/PAUSE
Run File Cmodi ei ı

List File CNUL.MAPI ı listdat
Libraries C.LIBI ı br\bib\updat

Dieses Beispiel bindet die Objektmoduln modi.obj, maod2.obj,
mod3.ob3, mod4.obj und modup.obj. Es wird die Bibliothek
updat.lib im Laufwerk B und dem Verzeichnis bib nach Routinen
und Daten durchsucht, die im Programm verwendet werden.
Anschliessend werden die ausfuehrbare Datei modi.exe, sowie die
Listdatei listdat.map erstellt und auf der Diskette im äktuellen
Laufwerk abgespeichert.

Der Schalter /PAUSE in der Zeile der Objektmoduln veranlasst den
Binder anzuhalten, weil Disketten gewechselt werden sollen.
Danach wird die ausfuehrbare Datei erstellt (siehe Punkt 3.2.).

2.2. Vauandung.dec -Aufehlszeile_zuo_Bnezifiziecen_der_LINK-
Deteien

Die ausfuehrbare Datei kann auch durch Eingabe in der Befehls-
zeile erstellt werden.
Die Befehlszeile besitzt folgende allgemeine Form:

LINK <objektmodulbezeichnungen>L;L<bezeichnung der ausfuehrbaren
datei>lt , IXlistdateibezeichnung>) [, I[<bibliotheksdateibe-
zeichnungen>] ] I ] [</schalter>] [53

= <objektmodulbezeichnungen>t

Sie enthalten den oder die Namen der Objektmaduln, die eingege-
ben werden sollen. Sie muessen durch MASM oder Compiler hoeherer
Programmiersprachen erstellt worden sein.

Der Binder fordert als Eingabe mindestens einen Objektmadul
Wird keine bateierweiterung angegeben, setzt LINK standard-
maessig .OBJ ein.

Alle folgenden Eingaben sind optional.
- <bezeichnung der ausfuehrbaren datei>:

Es kann hier eine Dateibezeichnung fuer die ausfuehrbare Datei

-B-

w. LINK ne

eingegeben werden. Wird die Eingabe freigelassen, so erhaelt die
ausfuehı oare Datei den Namen des ersten in der Liste stehenden
Objektmoduls und die Dateierweiterung .EXE.

- <listdateibezeichnung>:

Eine Eingabe einer Dateibezeichnung ist nur notwendig, wenn eine
entsprechende Listdatei durch den Binder erzeugt werden. soll.
Mit dem Schalter /MAP oder /LINENUMBERS kann ebenfalls eine
Listdatei erzeugt werden, ohne dass in der Befehlszeile eine
derartige Datei spezifiziert wurde.

— <bibliotheksdateibezeichnungen>:

Wenn Bibliotheken zum Binden verwendet werden sollen, so muessen
die Dateibezeichnungen an dieser Stelle eingegeben werden. Wird
keine Dateierweiterung angegeben, so wird von LINK standard-
maessig .LIB verwendet. Die Eingabe ist nur notwendig, wenn
Bibliotheken fuer den Bindelauf benoetigt werden.

- </schalter>ı

Die Schalter steuern die Operationen des Binders. Sie sind im
Gliederungspunkt 3.3. aufgefuehrt. Sie koennen an jeder belie-
bigen Stelle innerhalb der Befehlszeile stehen.

Die Kommas werden zur Trennung der einzelnen unterschiedlichen
Dateien gesetzt. Sie werden auch an den Stellen gefordert, wo
kein Dateiname eingegeben wurde. Semikolon Kann nach der Eingabe
der Objektmoduln eingegeben werden, um die Befehlszeile vor-
zeitig zu beenden.

Wird Senikolon gleich nach den Objektmoduln geschrieben, dann
setzt LINK standardmaessig den Namen des ersten Moduls fuer die
ausfuehrbare Datei ein, es wird keine Listdatei erstellt und
keine Bibliothekdatei verwendet.

Wenn nicht alle Eingaben in der Befehlszeile getaetigt wurden
und sie nicht mit Semikolan abgeschlossen wurden, dann bringt
der Binder die weiteren Anzeigen, wie im Gliederungspunkt 2.1.
beschrieben.

soll ‘mehr als ein Objektmodul oder Bibliothek gebunden werden,
sind sie mit Leerzeichen oder Plus (+) zu trennen. Die entspre-
chende Datei wird dem aktuellen Laufwerk und Verzeichnis zuge-
wiesen, falls kein Laufwerk oder Verzeichnis spezifiziert wurde.
Das zugewiesene Laufwerk pder Verzeichnis gilt dabei immer nur
+uer die darauffolgende Datei. Die Position jeder Datei muss
extra spezifiziert werden.

Weiterhin ist zu beachten, wenn Objektmoduln, die mit einem
Compiler von hoeheren Programmiersprachen erzeugt wurden, Ueber-
lagerungsstrukturen enthalten, dann muessen die Ueberlagerungs-
moduln in runde Klammern geschrieben werden. MASM kann keine
solche Ueberlagerungsmoduln erzeugen.

Beispiele:

= LINK dateiil.obj, dateii. dateii.map, upbib.lib

“er LINK er

Dieses Beispiel hat die gleiche Wirkung wie die folgende Zeile:
LINK dateii,,,upbib

Der Dateiname des Objektmoduls dateil wird verwendet, um die
ausfuehrbare Datei dateil.exe zu erstellen. LINK durchsucht die
Bibliothek upbib nach Routinen und Variablen, die im Programm
verwendet werden. Weiterhin wird die Listdatei dateil.map er-
stellt, deren Inhalt eine Liste der Segmente und Gruppen des
Programms enthaelt.

- LINK datmodi + pragi,bıprogi,\map\pragis

Der Binder nimmt die Objektmoduln datmodi.obj und progi.obj vom
aktuellen Laufwerk und erstellt auf der Diskette im Laufwerk B
die ausfuehrbare Datei progi.exe. Die Listdatei progl.map wird
im aktuellen Laufwerk im Verzeichnis map abgelegt. Die Kammando-
zeile wird mit Semikolon abgebrochen, d.h. es werden keine
Bibliotheken fuer den Bindelauf verwendet.

= LINK modi maod2 mod3 modup/PAUSE, ‚list,bebib\upbib

Es werden die Objektmoduln modi.obj, mad2.obj,mod3.obj und
modup.obj gebunden. Weiterhin durchsucht LINK die Bibliothek
upbib.lib im Laufwerk B, Verzeichnis bib nach Routinen und
Daten, die im Programm benoetigt werden. Sie werden mit einge-
bunden. Anschliessend veranlasst der Schalter /PAUSE den Binder
zu einem Halt. Damit ist das Wechseln der Diskette moeglich,
bevor die ausfuehrbare Datei ausgegeben wird (siehe Gliederungs-
punkt 3.2.). Danach wird die ausfuehrbare Datei modi.exe und die
Listdatei List. map ausgegeben.

2.3._Verwendung.eioer -Bntvertdetei_zun_-Boezifizieren.der_LINK-
Dateien

Die Antwortdatei ist eine Datei, die alle notwendigen Eingaben
*uer den Bindelauf enthaelt. Sie muss vorher erzeugt werden. Der
einfachste Weg, eine Antwortdatei zu verwenden, besteht in einer
Befehlszeile in der Formı

LINK @Cantwortdatei>

Eine Antwortdatei kann auch nach jeder Anzeige oder in jeder
Position in der Befehlszeile aufgerufen werden. Die Antwort:
von der Antwortdatei muessen exakt so sein, als wuerden sie bei
jeder Anzeige oder in der Befehlezeile eingegeben. Soll eine
Antwortdatei aufgerufen werden, dann mu: der Dateiname mit dem
Zeichen @ beginnen. Befindet sich die Datei in einem anderen
Laufwerk oder Verzeichnis, so muss der entsprechende Pfad mit
eingegeben werden.

Der Name der Antwortdatei ist dem Nutzer ueberlassen.

Eine Antwortdatei hat folgende allgemeine Form:

Cbezeichnung der zu bindenden abjektmoduln!
tbezeichnung der ausfushrbaren datei]

- 10 -

wer LINK un

Ldateibezeichnung der listdatei]
fdateibezeichnung der bibliotheken]

Elemente, die bereits auf Anzeigen oder in der Befehlszeile
eingegeben wurden, koennen weggelassen werden.

Jede Gruppe von Dateibezeichnungen muss in einer separaten Zeile
beginnen. Sind mehr Dateibezeichnungen vorhanden, als in eine
Zeile passen, dann koennen weitere Dateibezeichnungen in der
naechsten Zeile eingegeben werden, wenn in der vorherigen Zeile
als letztes Zeichen ein Plus (+) eingegeben wurde.

Soll fuer eine Gruppe keine Dateibezeichnung eingegeben werden,
dann ist eine Leerzeile einzugeben. Die Eingabe von Schaltern
ist in jeder Zeile moeglich. Ein Semikolon ist in jeder Zeile
der Antwortdatei moeglich. Erkennt LINK das Semikolon, werden
automatisch die .Standarddateibezeichnungen fuer alle Dateien
erzeugt, die nicht in der Antwortdatei benannt wurden.

Der Rest der Antwortdatei (nach dem Semikolon) wird dann durch
den Binder ignoriert.

Wird eine ausfuehrbare Datei mit einer Antwortdatei erstellt,
zeigt der Binder jede Antwort von der Datei auf dem Bildschirm
an. Sind in der Antwortdatei die notwendigen Dateien nicht
enthalten, wartet LINK auf die manuelle Eingabe dieser Dateibe-
zeichnungen.

Eine Antwortdatei ist immer mit Semikolon oder <ENTER> abzu-
schliessen. Fehlt das letzte <ENTER> am Ende der Antwortdatei,
zeigt der Binder die letzte Zeile dieser Datei auf dem Bild-
schirm an und wartet, dass <ENTER> betaetigt wird.

Beispieler
- Antwortdatei ANTW

modi mod2 madS mad4/PAU:

listdat
bı \bib\upprag

Diese Antwortdatei fordert’den Binder auf, die Objektmoduln
modi, mad2, madS und mod4 zu binden. Danach haelt der Binder an,
um einen Diskettenwechsel zu ermoeglichen, bevor die ausfuehr-
bare Datei modi.exe erzeugt wird.

Weiterhin erstellt LINK die Listdatei listdat.map und durchsucht
die Bibliotheken upprog.lib im Laufwerk B im Verzeichnis \bib.
Aufruf der Antwortdatei erfolgt mit: LINK @antw

- In diesen Beispiel werder alle 3 Moeglichkeiten kombiniert
angewendet. Dazu existiert die Antwortdatei bibl, die folgende
Zeile enthaeltı

bibi+bib2+bib3+bib4
Nun wird LINK mit einem Teil der Befehlszeile gestartet:

oa LINK omadi omad2

Se

se LINK ns

Der Binder nimmt die Objektmoduln omodi.obj und omad2.obj3 an
und .bringt die Anzeige fuer die naechste Datei, da die Be-
fehlszeile nicht mit Semikolon beendet wurdes

"Run File Comodi.exe
List File [NUL.MAPI:
Libraries [.LIBJ ı @bibl

e
Durch die Eingabe von aprog wird die ausfuehrbare Datei
aprog.exe erzeugt. Fuer die Listdatei wurde nur <ENTER> ein-
gegeben, so dass diese Datei nicht erzeugt wird. Die Eingabe
@bibl veranlasst den Binder, die Antwortdatei bibl abzuarbei-
ten und die dort enthaltenen Bibliotheken in den Bindevorgang
mit einzubeziehen.

prog

2.4. .Suchnfede_in_Biblintheken

Mit ‚dem Programm LINK ist es moeglich Verzeichnisse und Laufwer-
ke #uer Bibliotheken zu suchen, die in einem Befehl in Such-
pfaden mit Bibliotheksnamen spezifiziert wurden bzw. durch Zu-
weisung von Suchpfaden in der Umgebungsvariablen LIB, bevor LINK
aktiviert wird. Umgebungsvariable sind unter dem Kommando SET im
DCP-Handbuch erklaert.

Ein Suchpfad ist eine Pfadspezifizierung ei Verzeichnis
oder eines Laufwerkes. Suchpfade koennen gemeinsam mit dem
Bibliotheksnamen in der LINK-Befehlszeile oder als Antwort zu
der "Librari Anzeige eingegeben werden.

Es koennen maximal 16 Suchpfade spezifiziert werden. Suchpfade
koennen ebenfalls zur LIB-Umgebungsvariablen zugewiesen werden.
Dazu muss das DOPX-Kommando SET verwendet werden. Die Suchpfade
sind durch Semikolon zu trennen.

Wenn ein Laufwerks- oder Verzeichnisname in der Dateibezeichnung
fuer eine Bibliothek in der LINK-Befehlszeile enthalten ist,
sucht der Binder nur nach diesem. Wurde kein Laufwerks- oder
Verzeichnisname eingegeben, sucht LINK in der folgenden Reihen-
folge nach den Bibliotheksdateien:

1. Der Binder durchsucht das aktuelle Laufwerk und Verzeichnis

2. Wird die Bibliothek nicht gefunden, sind aber ein oder mehre:
re Suchpfade in der Befehlszeile angegeben, durchsucht der
Binder die spezifizierten Pfade in der angegebenen Reihenfol-
e.

3. et die Bibliothek immer nach nicht gefunden und ein Suchpfad
ist mit ter LIB-Umgebüngsvariablen vorgegeben, durchsucht
ihn der Binder.

4. Wurde die Bibliothek immer noch nicht gefunden, so wird eine
Fehlermeldung ausgegeben.

‚datei ‚A: \altbib\upprog.LIB+common+Bı +Da \neubib\

Der Binder durchsucht nur das Verzeichnis altbib im Läufwerk A,
um die Bibliothek upprog.LIB zu finden. Bei common.LIB wird das

-12 -

we LINK te

aktuelle Verzeichnis im aktuellen Laufwerk, sowie das aktuelle
Verzeichnis im Laufwerk B und zuletzt das Verzeichnis neubib im
Laufwerk D durchsucht.

- SET LIBeCı\l1b;Dısystemlib
LINK datei ‚‚datei.map upprog+upmath

Der Binder durchsucht das aktuelle Verzeichnis, das Verzeichnis
\lib aim Laufwerk C und das Verzeichnis \system\lib im Laufwerk
D, um die Bibliotheken upprog.1ib und upmath.lib zu finden.

2.9... Listdatei

Die Listdatei mit der Dateierweiterung .MAP, listet alle Namen,
Ladeadressen und Laengen aller Segmente eines Programmes auf. "Es
werden die Namen und Ladeadressen von Gruppen im Programm, die
Startadresse und Fehlermitteilungen, sofern sie auftreten, auf-
gelistet... Bei Anwendung des Schalters /MAP in der LINK-Befehls-
zeile werden die Namen und Adressen aller Eintritts-(Public-)
Symbole aufgelistet.

Die Segmentinformation hat folgende Form:

Start Stop Length Nane
anaaeH QL165CH QL6SCH TEXT
@1660H @1799H OBIS9H DATA

Die Start- und Stop-Spalten zeigen die 2B-Bit-Adr
zimal) des ersten und letzten Bytes in jedem Segment. Diese
Adressen werden relativ zum Beginn des Lademoduls, der mit der

legt die Startadrı nn das
Programm geladen wird.

Die Spalte Length gibt die Groesse des Segments in Byte
(hexadezimal) an, waehrend die Spalte Name den Namen des
Segments angibt. Die Spalte Class enthaelt den Kl nnamen di

Segments.

dann fest, w

Die Gruppeninformation hat folgende Form:

Origin Group
aaaaı 2 CBROUP
B166:8 DSROUP

In diesem Beispiel ist CGROUP der Name einer Kodegruppe und
DGROUP ist der Name einer Datengruppe.

Am Ende der Listdatei teilt der Binder den Programmein-
trittspunkt mit. Wurde in der LINK-Befehlszeile der Schalter
/MAP eingegeben, dann haengt der Binder eine Liste aller PUBLIC-
Symbole an.

-13-

#8 LINK #88

Die Symbole werden zweimal aufgelistet:

a) in alphabetischer Reihenfolge
b) in der Reihenfolge ihrer Adressen

Die Form der Liste wird im folgenden Beispiel anschaulich
gemacht,

Address Publics by Name
2000: 160A BPOINT

aaadı BıAac CALLUP1

2008: 12C1 CLERR

BaRa: 16FC cmoD1

Q153: 0081 FMUL

Address’ Publics by Value
aaa: Blac CALLUPL

aaa: 12C1 CLERR

aaaa: 160A BPOINT

Daadı 16FC cMmoD1

@153: 0081 FMUL

Die Adressen der Eintrittssymbole sind im Segment:Offset-Format
dargestellt. Sie zeigen die Positionen relativ zum Beginn des
Lademoduls, der auf die Adr COOL: OODD festgelegt ist.

Wenn die Schalter /HIGH und /DSALLOCATE (Punkt 3.10 und 3.11)
verwendet wurden und das Programm, Kode und Daten zusammen nicht
64 KByte ueberschreiten, dann zeigt die Listdatei die Symbole
mit ungewoehnlich grossen Segmentadressen an. Di Adressen
zeigen auf ein "Symbol, dessen Position unterhalb der
Startadresse des Frogrammkodes und der -daten liegt.

Beispiel:
EEEB:@A20 PROGI

PROGI ist in diesem Beispiel unterhalb des Frogrammstarts posi-
tioniert. Damit ergibt sich die 2@-Bit-Adresse von PROB1:
00920H.

Gt. .Me_tennecamen Dinkettandatei_VUM.INE

LINK nutzt fuer den Bindevorgang normalerweise den zur Verfue-
gung stehenden Speicherplatz. Wird jedoch mehr Speicherplatz
benoetigt, dann erstellt der Binder die temporaere Datei VM.TMF
im aktuellen Verzeichnis. Sobald diese Datei eroeffnet wird,
erscheint auf dem Bildschirm folgende Anzeige:

VM.TMP has bean created
Do nat change diskette in drive X

= 14.2

wu8 LINK wur

Xı Laufwerksbuchstabe

Die Ausschrift lautet: VM.TMP wurde eroeffnet. Die Diskette im
Laufwerk X darf nicht gewechselt werden, solange der Bindevor-
gang nicht beendet ist.

Der Schalter /PAUSE kann nicht genutzt werden, wenn diese
tenporaere Datei eroeffnet wurde. Diese Datei wird automatisch
geloescht, wenn LINK mit der Ausgabe der ausfuehrbaren Datei
begonnen hat.

Es ist grundsaetzlich zu beachten, dass die Dateibezeichnung
VM.TMP nie fuer Nutzerdateien verwendet werden darf! Eroeffnet
‚der Binder die temporaere Datei, werden alle Informationen der
Datei gleichen Namens geloescht.

3. .Verwenduna_der_LINK-Bchalter

Die Schalter des Binders spezifieren und steuern bestimmte Ab-
schnitte des Bindelaufes. Alle Schalter beginnen mit Schraeg-
strich (/). Die Schalter koennen an beliebiger Stelle in einer
LINK-Befehlszeile verwendet werden.

Kurz-
schreibweise

Schalter

Bedeutung

Alle Schalter werden an-
gezeigt

! im LINK-Lauf zum
! Wechsel Diskette, bevor
I die ausfuehrbare Datei
I geschrieben wird.

/PAUSE

JE I Packt (verdichtet) die

J/EXEPACK

ausfuehrbare Datei.
/MAR m I Auflisten .aller Ein-
I trittspunkte (Public-
\ I Symbole).

/LINENUMBERS 1 zLı ! Kopiert Zeilennummern in
! I die Listdatei. Wirkung
\ I nur auf Listdatei.

ra _

/NOIGNORECASE 1 /N0I I Interpretiert Gross- uni

' i Kleinbuchstaben in Sym-
bölen als unterschiedli-
che Buchstaben.

/NODEFAULTLIRFARYSEARCHI /NOD

Ignoriert alle Biblio-

Jektmoduln auftreten.
Angabe nur explizit ue-
ber Befehlszeile moeg-

1
!
\
1
\ I theksnamen, die in Ob-
'
'
'
I lich.

-15-

Kurz-

Schalter

/STACK: <zahl>

den im Schalter vorgeg
benen hexadezimalen po-
' I sitiven Zahlenuert.

ı
!
1
/8T: <zahl> ! Setzt Stackgroesse auf
!
!

ICPARMAXALLOC ı sc | Setzen der maximalen An-
ı I zahl van 16-Byte-Para-
' { graphen.

= 2
HIGH » IH ! Setzt hoachstmoegliche
! | Ladeadresse fuer das
ı I Programm im Speicher.
Ze
! Daten werden im Spei-
I chersegment so hach wie
I moeglich eingeschrieben.
! Wird meist in Verbindung
I mit /HIGH genutzt.

7 DSALLOCATE

/NOGROUPASSOC 1ATION

/NOG | Ignorieren von Gruppen
I in einem Programm,

1
\
f
'
f
f
!
ı
/OVERLAYINTERRUPTS I /O:<zahl> I Setzt Interruptnumm
<zahl> ı I ‚der Ueberlagerungsrouti-
!
\
'
!
!
!
ı
ı
'

I ne auf die eingegebene
I Zahl.

/SEGMENTSı <zahl> /SEı<zahl> | Setzt Maximalzahl von
. I Segmenten auf die einge-

I gebene Zahl.

/DOSSEB Do ! Ordnen der Segmente ge-

der DEPX

I maes jagnent-

Die Schalter koennen sowohl in voller Schreibweise, als auch in
der Kurzschreibweise eingegeben werden.
Viele der Schalter setzen Werte im DEPX-Programmkopf (header).

Deshalb werden di
vorhanden ist, w

e Schalter besser verstanden, wenn das Wissen
dieser Kopf aufgebaut ist.

Sı4._Anzeigen_der_Schelterliste
Syntax:

/HELP Kurzschreibweise: /HE
Der Schalter veranlasst den Binder, eine Liste aller moeglichen
Schalter auf dem Bildschirm anzuzeigen. Es muss auch vorher
keine Dateibezeichnung eingegeben zu werden, wenn dieser Schal-

ter verwendet werden soll.
Beispielt LINK/HELP

Zur

wer LINK wu

Iı2._Eaune_-zue_kacbsela_ven_ Disketten

Syntaxı

/PAUSE Kurzschreibw

© /P

Der Schalter /P veranlasst den Binder, den Bindelauf vor der
Ausgabe der ausfuehrbaren Datei (.EXE) zu unterbrechen, um Dis-
ketten wechseln zu koennen. Dabei erscheint auf dem Bildschirm
folgende Anzeiger

About to ganerate .EXE file
Change diskette in drive x and press <ENTER>

X ist der Laufwerksname. Die Anzeige erscheint, nachdem der
Binder alle Daten von den Objektmoduln und Bibliotheken eingele-
sen und, wenn spezifiziert, die Listdatei ausgegeben hat .LINK
setzt die Arbeit fort, n die Taste <ENTER> bedient wurde.
Nachdem der Binder die ausfuehrbare Datei auf die Diskette ge-
schrieben hat, kommt die Aufforderung, dass die vorhergehende
Diskette wieder in das Laufwerk x einzulegen istı

Please replace original diskette
in drive x and press <ENTER>

Beim Anwenden des Schalters /P ist Folgendes zu beachten:

- Es darf keine Diskette gewechselt werden, wenn der Binder be-
reits die temporaere Datei VM. TMP eroeffnet hat.

- Erscheint die Anzeige zum Erstellen von VM.TMP auf dem Bild-
schirm und es war der Schalter /P spezifiert, muss CTRL-C
bedient werden, um den Bindelauf abzubrechen.

Die Diskette muss so regeneriert werden, dass sowohl die
temporaere Datei als auch die zu erstellende Datei auf die
gleiche Diskette passen.

Danach kann der LINK-Lauf erneut gestartet werden.

Beispiele

LINK progi/PAUBE,prag, ‚\bib\upprag <ENTER>
Das Kommando /PAUSE veranlasst den Binder zu einem Halt, bevor
die ausfuehrbare Datei prog.exe generiert wird. Nach der Ge-

nerierung dieser Datei haelt LINK erneut an, damit die Original-
diskette wieder eingelegt werden kann.

#3. _Pasken_der_ausfuebrbaren Datei
Syntaxı
/EXEPACK Kurzschreibweise: /E
Der Schalter /EXEPACK veranlasst den Binder, Folgen sich wieder-

holender Bytes (meistens Nullen) zu annullieren und die Lade-
zeit-Verschiebungs-Tabelle zu optimieren, bevor die ausfuehrbare

-17.=

#er LINK se.

Datei erzeugt wird. Die ausfuehrbaren Dateien werden dadurch
kuerzer und sind somit auch schneller zu laden. Der symbolische
Debugger (SYMDEB) kann aber fuer gepackte Dateien nicht verwen-
det werden.

Der Schalter /E fuehrt jedoch nicht immer zu mehr Platz auf der
Diskette. Manchmal kann sich die Datei auch vergroessern. Pro-
gramme, die eine grosse Zahl Ladezeit-Verschiebungen (etwa 500
und mehr) und viele sich wiederholende Zeichen haben, koennen
kuerzer sein, als die gepackten.

Um herauszufinden, cab das Programm den Schalter /E benoetigt,
ist es guenstig, beide Varianten (mit und ohne /E-Schalter) zu
probieren und die Resultate zu vergleichen.

LINK programm /Er

Das Beispiel generiert eine gepackte Version der Datei
programm. exe.

3.4. _Erstellen_der_Liste_eller_Eiotrittsnunkte
Syntaxı
/MAP Kurzschreibweise: /M

Der Schalter /MAP veranlasst den Binder die Liste aller Ein-
trittspunkte (PUBLIC-Symbole), die im Programm definiert wurden,
auszugeben. Die Liste wird auf die Datei mit der Dateierweit.
rung .MAP geschrieben, die der Binder erstellt. Das Format
Listdatei wurde im Gliederungspunkt 2.5. beschrieben.

Der Schalter /M ist fuer das Testen mit dem Programm SYMDEB
notwendig (siehe unter 2. in der Beschreibung von SYMDEB).

Wurde keine Listdatei im LINK-Befehl spezifiert, kann mit dem
Schalter /M eine solche erstellt werden. Der Binder gibt der
Listdatei dann den Namen des ersten Objektmoduls und die Stan-
darddateierweiterung .MAP.

jar

Beispiel:
LINK datei ,„/MAPy

Dieses Kommando erzeugt die Listdatei datei.map, die alle Ein-
trittspunkte des Programms enthaelt.

3.3._Konieren_der_Zeilennussern_in_die_Lintdetet
Syntaxı
/LINENUMBERS Kurzschreibweiser /LI
Der Schalter /LI veranlasst den Binder, die Startadresse jeder

Programmquellzeile in die Listdatei zu uebernehmen. Die Start-
adresse ist die Adresse des ersten Befehls, der in der entspri

-18 -

wer LINK sur

chenden Quellzeile steht.

Das Programm MAPSYM kopiert Zeilennummern zu einer ‘ Symboldatei,
die mit SYMDEB verwendet werden kann.

Der Binder kopiert diese Zeilennummern nur, wenn eine Listdatei
in der LINK-Befehlszeile angegeben wurde und wenn d angege-
bene üObjektmadul Informationen ueber Zeilennummern  enthaelt.
Diese Zeilennummern sind in einigen Compilern haeherer Program-
miersprachen enthalten. MASM uebernimmt keine Informationen
ueber Zeilennummern in den Objektmoduln. Besitzt ein Objektmodul
keine Zeilennummerninformation, ignoriert der Binder den Schal-
ter /LI. Eine Anwendung beim Binden von Objektmoduln, die aus-
schliesslich von MASM erzeugt werden, ist sinnlos.

Wird im LINK-Befehl keine Listdatei spezifiert, kann der
Schalter /LI zum Erstellen einer Listdatei genutzt werden. Der
Schalter muss an oder vor der Listdateiposition stehen. LINK
gibt dieser Listdatei den Namen des Objektmoduls und fuagt die
Standarddateierweiterung .MAP an.

Beisolel:

LINK datei/LI,,dati + bibn
Dieses Beispiel kopiert die Zeilennummern im Objektmodul
datei.obj in die Listdatei datei.map.
3.4. Woterscheiden_Gron!
Syntaxı

wad_Kleiobuchstehan

/NOIGNORECASE Kurzschreibweise: /NDI

Der Schalter /NOI veranlasst den Binder Gros;
ben in Symbolen als unterschiedliche Buchstaben zu betrachten.
Normalerweise betrachtet der Binder Gross- und Kleinbuchstaben
als gleich. .

Beispielsweise werden die Namen MARKE, marke und Marke durch den
Binder standardmaessig als gleiche Symbole bewertet. Beim Anwen-
den von /NOI werden diese Symbole als drei verschiedene inter-
pretiert.

Der Schalter /NOI wird meist in Verbindung mit Objektmoduln ver-
wendet, die mit Compilern hoeherer Programmiersprachen erstellt
wurden. Einige dieser Compiler interpretieren Gross- und Klein-
buchstaben als unterschiedliche Buchstaben und verlangen vom
Binder eine gleichartige Interpretation. Fuer das ‚Binden von
Moduln, die mit MASM erstellt werden, hat der Schalter nur dann
Bedeutung, wenn in MASM die Schalter /ML oder /MX verwendet und
sie mit Moduln hoeherer Sprachen gebunden werden. Dann ist der
Schalter /NOI notwendig.

und Kleinbuchsta-

Beispiel:

LINK dateii + datei2/NOI,,, di + bibi
Dieses Kommando veranlasst den Binder, Gross- und Kleinbuchsta-
ben als verschiedene Buchstaben in Symbolen zu betrachten.

-19-

wer LINK ses

3.7. _Igneriecen_von_Btandardbibliotheken
Syntaxı

/NODEFAULTLIBRARYSEARCH Kurzschreibweise: /NOD
Dieser Schalter veranlasst den Binder, alle Bibliotheksnamen zu
ignorieren, die er in einem Objektmodul findet. Ein Compiler
hosherer Programmiersprachen kann Bibliotheksnamen zu einem Ob-
jektmodul hinzufuegen, um zu sichern, dass ein standardmaessiges
Binden mit dem Programm erfolgt.

Wird dieser Schalter benutzt, dann werden diese Standardbiblio-
theken uebergangen, und es koennen explizit die gewuenschten
Bibliotheken in der LINK-Befehlszeile eingegeben werden.

Beispiel:

LINK prog + datei/NOD,,, di + biba + bibe

Dieses Beispiel bindet die Objektmoduln prog.obj und datei.obj
mit Routinen der Bibliotheken di, biba und bibe. Alle Standard-
bibliotheken, die in prog.obj oder datei.cobj vorkommen, werden
ignoriert.

3.8. .Setzen_der _Stackaronase
Syntaxı
/STACK: <zahl> Kurzschreibweise: /STı<zahl>

Der /STACK-Schalter setzt den Programmstack auf die Zahl Bytes,
die fuer <zahl> eingegeben werden. Der Binder berechnet die Pro-
grammstackgroesse, auf der Grundlage der einzelnen Stacksegnen-
te, die in den Objektmoduln definiert werden, unterschiedlich.
Wird der Schalter /8T verwendet, setzt der Binder die hier
eingegebene Zahl von Bytes als Stackgroesse ein. Der errechnete
Wert wird ignoriert. Fuer <zahl> kann jeder positive ganzzahlige
Wert zwischen 1 und 65 535 eingegeben werden. Der Wert kann
dezimal, cktal oder hexadezimal eingegeben werden. Oktalzahlen
muessen mit einer Null beginnen, Hexadezimalzahlen dagegen mit
einer fuehrenden Null und einem kleinen X (Bspl.@x1B).

Beispiele:
- LINK datei/STACKı 512, ,5
Dieses Beispiel setzt den Stack auf 512 Byte.
- LINK madi + modb,prog/STı@«FF,di,\bib\uprogs
Die Stackgroesse wird auf 255 (OFFH) Byte gesetzt.
- LINK beg + datei/ST:030, ,;

Die Stackgroesse wird auf 24 (38 oktal) Byte gesetzt.

- 20 -

“ur LINK sun

3.7._Bntzen_der_maximelen_Anzahl_ven_ Leerzeichen
Syntax:
/CPARMAXALLOC:<zahl > Kurzschreibweise: /Cı<zahl>

Der /C-Schalter setzt die maximale Anzahl von i16-RByte-Paragra-
phen, die vom Frogramm benoetigt werden, um es in den Speicher
zu laden.

Die <zahl> wird durch das Betriebssystem genutzt, wenn die Zu-
weisung von Leerzeichen vorher notwendig ist, um das Programm
laden zu koennen.

LINK setzt normalerweise das Maximum von Paragraphen auf 45 535.
Das Betriebssystem erkennt diese Forderung nicht an und zeigt
auf den groessten angrenzenden Speicherblock, den es finden
kann. Die Zahl 65 535 Paragraphen bedeutet den ganzen adres-
sierbaren Speicher.

Wenn der Schalter /C verwendet wird, fuegt das Betriebssystem
nicht mehr Leerzeichen ein, als bei dem Schalter bei <«zahl>
eingegeben wurde. Das bedeutet, dass im Speicher mehr Platz fuer
andere Programme entsteht. <«zahl> kann ein ganzzahliger Wert im
Bereich von 1 bis 65 535 sein. Sie kann dezimal, oktal oder
hexadezimal eingegeben werden. Die Schreibweise ist im Gliede-
rungspunkt 3.8. beschrieben.

Ist <zahl> kleiner als die Minimalzahl von Paragraphen, die im
Frogramm benoetigt werden, ignoriert LINK die Eingabe und setzt
den Maximalwert gleich dem Minimalwert, der benoetigt wird. Die
Minimalzahl von Paragraphen, die durch das Programm benoetigt
werden, ist nie kleiner als die Zahl der Paragraphen von Kode
und Daten im Programm.

Der Schalter /C kann zum Binden von Dateien verwendet werden,
bevor der Debugger verwendet wird. Damit kann in SYMDEB das
Shell-Kommando verwendet werden (siehe SYMDEB).

Beispielei

= LINK“ datei/Cı15,,3
Dieses Beispiel setzt die Maximalzahl auf 15 Paragraphen.

- LINK modi+mod2+prog/Cı@XFF ‚abs
Die Maximalzahl wird auf 255 Paragraphen (BFFH) gesetzt.
£)

- LINK progst+datei ‚/Cı@30,3
Die Maximalzahl wird auf 24 (30 oktal) Paragraphen gesetzt.
3.19, _Setzen_einer_hohen_Startadresse
Syntaxı

/HIGH Kurzschreibweise: /H
Der Schalter /HIGH setzt die Programmstartadresse an die
hoechstmoegliche Adresse im freien Speicher. Wird der Schalter

nicht verwendet, dann wird die Startadresse an die niedrigste
Stelle im freien Speicher gesetzt.

-21-

#8 LINK #0

LINK startp+datei/H,

Dieses Beispiel setzt die Startadresse des Programmes startp.exe
an die hoechstmoegliche Adresse im freien Speicheradressraum.

3.41. _Zuweisung_einer Detengruene
Syntax:
/DSALLOCATE Kurzschreibweise:. /D

Der Schalter /D veranlasst den Binder entgegengesetzt seiner
normalen Arbeitsweise zu arbeiten, wenn Adressen bezueglich der
Gruppe mit Namen DEROUP zugewiesen werden sollen. Normalerweise
weisst LINK den Offset dem niedrigsten Byte einer Gruppe zu.
Wird /D verwendet, weisst LINK den Offset FFFFH den hoechsten
Byte in der Gruppe zu. Das Resultat ist, dass die Daten, die
geladen werden sollen, so hach wie moeglich in dem Speicher-
segment, das DGRÜUP enthaelt, eingeschrieben werden.

Werden sowohl /H als auch /D eingegeben, kann der untere Teil
des DGROUP-Bereichs dynamisch von einem Anwenderprogramm durch
dasselbe Segmentregister adressiert werden, wie die anderen
Daten (ist nur bei Assemblerprogrammen sinnvoll).

Um die Gruppe verwenden zu koennen, muss ein Segmentregister auf
die Startadresse von DGROUP gesetzt werden (mit Pseudoanweisung
ASSUME in MASM).

Beispiel:
LINK pstart+datei /HIGH/DSALLOCATE, ‚„bibi+bibup

Dieses Beispiel veranlasst den Binder, das Programm so hoch wie
moeglich in den Speicher zu laden und anschliessend die Offsets
aller Dateibezeichnungen in DGRÜUP einzuordnen, so dass sie so
hoch wie moeglich innerhalb der Gruppe geladen werden.

3.12. _Eotfecnen_von_Gcunpen_aus_eiosn_Programn
Syntaxı
/NOGROUPASSOCIATION Kurzschreibweises /NOG

Der Schalter /NOG veranlasst den Binder Gruppenverbaende zu ig-
norieren, wenn Adressen zu Daten und Kode zugewiesen werden.

Dieser Schalter existiert hauptsaechlich fuer die Kompatibili-
taet mit aelteren Versionen der Compiler. Er darf nur dann
verwendet werden, wenn solche Objektmoduln gebunden werden sal-
len, die mit diesen Compilern erstellt oder mit Laufzeitbiblio-
theken, die diese alten Compiler enthalten, gearbeitet wird.

22 =

“ee LINK su.

Yıllı_Betzen_Veberlagsrungsiotercunt
Syntaxı
/OVERLAYINTERRUPT: <zahl?  Kurzschreibweise: /0:<zahl>

Der Schalter /0 setzt die Interruptnummer der Ueberlagerungsrou-
tine auf die eingegebene <zahl>. Der Schalter ueberschreibt die
normale Ueberlagerungsinterruptnumner (®SFH).Die <zahl> kann ein
ganzzahliger Wert im Bereich von ® bis 255 sein. Sie muss eine
Dezimal-, Oktal- oder Hexadezimalzahl sein. Die Schreibweise ist
im Gliederungspunkt 3.8. beschrieben. ‘

MASM besitzt keinen Ueberlagerungsmanäger. Deshalb kann dieser
Schalter nur verwendet werden, wenn Moduln von einem Sprachcom-
piler gebunden werden sollen, der Ueberlagerungsstrukturen
schaffen kann. E

Deshalb ist vorher die entsprechende Compilerdokumentation zu
ueberpruefen, ob der Compiler diese Moeglichkeit besitzt, sonst
ist dieser Schalter ungeeignet. Es duerfen auch keine Interrupt-
nummern vergeben werden, die in Konflikt mit den DCPX-Standard-
interrupts geraten koennen.

Beispiele:

= LINK datei/01255,,, bibi+bib2

Die Ueberlagerungsnummer ist auf 255 gesetzt.

- LINK modi+mod2,prog/OVERLAY: Oxff,list.map,bibi+bib2
Die Ueberlagerungsnummer wird ebenfalls auf 255 (OFFH) gesetzt.

- LINK startp+datei 1/0:8377,, bibi+bib2

Die Ueberlagerungsnummer wurde oktal (0377) eingegeben und ent-
spricht dezimal 255.

„der _Maximalzab I_von_Segoenten

/SEGMENTS: <zahl> Kurzschreibweise: /SE: <zahl>

Der Segmentschalter veranlasst den Binder, nicht mehr als die
eingegebene <zahl> von Segmenten im Bindelauf zu erlauben. Tre-
ten mehr Segmente auf, dann zeigt der Binder eine entsprechende
Fehlermeldung an und unterbricht den Bindelauf.
Der Schalter wird verwendet, wenn das Standardlimit von 128 Seg-
menten ueberschrieben werden soll.
Falls der Schalter nicht angegeben wurde, hat der Binder nur
soviel freien Speicherplatz zur Verfuegung, um maximal 128 Seg-
mente verarbeiten zu koennen. Besitzt das zu bindende Programm
jedoch mehr als 128 Segmente, wird der Schalter /SE unbedingt
benoetigt, damit der Binder mehr als 128 Seumente verarbeiten
kann.
Wird der Fehler

Segment limit set too high

- 23 -

“#2 LINK #0

angezeigt, ist im Schalter das Segmentlimit zu verringern. Die
<zahl> kann jeden ganzzahligen Wert im Bereich von

1 bis 1924 annehmen. Sie muss eine Dezimal-, Oktal- oder Hexade-
zimalzahl sein. Die Schreibweise ist im Gliederungspunkt 3.8.
beschrieben. ö

Beispiel

- LINK datei/8E:192,,5
Dieses Beispiel setzt das Segmentlimit auf maximal 192 Segmente.

- LINK modi+mod2,prog/SEGMENTSı@xff, bibi+bib2
Das Segmentlimit wird auf maximal 255 (@OFFH) Segmente heraufge-
setzt.

3.19. _Verwenden_der_DEP-Segnentarduung
Syntaxı
/DOssEs Kurzschreibweise: /DO

Der Schalter /DOSSEG veranlasst den Binder, alle Segmente in der
ausfuehrbaren Datei gemaess der Segmentanordnungskonvention zu
ordnen. Diese Konvention beinhaltet folgende Festlegungen:

1. Alle Segmente, die den Klassennamen 'CODE' besitzen, werden
an den Beginn der ausfuehrbaren Datei platziert.

2. Alle anderen Segmente, das betrifft nicht die Gruppe, die den
Namen DGROUP besitzt, werden sofort nach den "CODE '-Segmenten
abgelegt.

3. Alle Segmente, die in DEROUP zusammengefasst sind, werden an
das Ende der Datei platziert.

Die normale Segmentordnung, wenn der Schalter /DD nicht verwen-
det wird, ist im Gliederungspunkt 4.3. erklaert.

Beispiel:

LINK stprog*datei /DOSSEI bibi+bib2

Diese Befehlszeile veranlasst den Binder, eine ausfuehrbare Da-
tei mit dem Namen stprog.exe zu generieren, deren Segmente in
Vebereinstimmung mit der DEPX-Segmentanordnungskonvention ge-
bracht wurden.

4._Arbeitsweiss_von_LINK

LINK erstellt eine ausfuehrbare Datei durch das Verketten von
Programmkode und Datensegmenten gemaess den Befehlen und Pseuda-
operationen in der Quelldatei. Diese verketteten Segmente bilden
ein sogenanntes "ausfuehrbares Abbild", das direkt in den Spei-
cher uebernommen wird, soll das Programm zur Abarbeitung ge-
bracht werden. Folglich definieren Anordnung sowie Art und Wei-
se, in der der Binder die Segmente in die ausfuehrbare Datei

- 24 -

wen LINK a0

kopiert, auch Anordnung und Art und Weise, in der die Segmente
in den Speicher gebracht werden.

Dem Binder kann durch Uebergeben von Segmentattributen mit einer
Segmentpseudooperation oder durch Verwenden der GROUP-Pseudoope-
ration zum Bilden van Segmentgruppen, mitgeteilt werden, wie er
die Segmente eines Programms binden soll.

Diese Pseudooperationen definieren Gruppenverbaende, Klassen und
die Typen 'Align‘ und ‘Combine’‘, die die Rangfolge und die rela-
tiven Startadressen aller Segmente im Programm definieren.

4.1. _Reitenfalge_der_Segnente

Der Binder verwendet einen Typ der Segmentreihenfolge, um die
Stertadressen fuer das Segment festzulegen. Dieser Typ kann
byte, word, para oder page sein. Das bedeutet, dass die Start-
adressen an einer Byte-, Wort-, Paragraphen- oder Seitengrenze
festgelegt wird (diese sind ein Vielfaches von: Byte=1, Word=2,
Paragraph=16 und Seite=256 Bytegrenze).

Der Standardtyp ist "para", d.h. an jeder 16-Byte-Grenze kann
ein neues Segment beginnen.

Findet der Binder ein Segment, prueft er den Typ der Segmentrei-
henfolge, bevor er das Segment in die ausfuehrbare Datei einord-
net. Ist der Typ "word", "para" oder "page", prueft der Binder,
ob das letzte uebernommene Byte an solch einer Grenze steht. Ist
das nicht der Fall, dann fuellt der Binder die Bytes bis zur
entsprechenden Grenze mit ® auf.

4.2. _Bahgennunner

Der Binder erstellt eine Startadresse fuer jedes Segment in
einem Programm. Die Startadresse basiert auf dem Segmentreihen-
#olgetyp und der Groesse der Segmente, die bereits in die aus-
+uehrbare Datei kopiert wurden. Die Adresse besteht aus einem
Offset und aus einer speziellen Rahmennummer. Diese Rahnennummer
spezifiert die Adresse des ersten Paragraphen im Speicher, der
ein oder mehrere Bytes des Segmentes enthaelt. Die Rahmennummer
ist immer ein Mehrfaches von 16 (eine Paragraphenadresse). Der
Offset ist die Zahl der Bytes vom Start des Faragraphen zum
ersten Byte in dem Segment. Fuer Byte- und Worttypen kann der
Offset auch nicht Null sein. Er ist immer Null fuer para- und
page-Typen. Die Rahmennummer eines Segmentes kann von einer
LINK-Datei erhalten werden. Es sind die ersten 5 Hexastellen der
Startadresse, die fuer das Segment spezifiert werden.

4.3. .Anerdaunga_der Segmente

LINK kopiert die Segmente in der gleichen Reihenfolge, wie sie
in den Objektmoduln stehen, in die ausfuehrbare Datei. Diese
Anordnung wird im Programm aufrechterhalten, wenn der Binder auf
zwei oder mehrere Segmente trifft, die den gleichen Klassennamen
besitzen. Segmente, die identische Klassennamen in Bezug auf den
gleichen Klassentyp haben, werden in die ausfuehrbare Datei als

-25 -

“LINK

benachbarte Bloecke kopiert.
4.4._kombinierte_Segnente

Die entsprechenden Typen, die entscheiden, ob zwei oder mehrere
Segmente mit gleichen Segmentnamen in einem einzelnen grossen
Segment abgelegt (kombiniert) werden, sind: public, stack, com-
mon, memory, at und private.

Hat ein Segment den Typ "public", dann kombiniert der Binder
automatisch dieses Segment mit allen anderen Segmenten, die den
gleichen Segmentnamen haben und der gleichen Klasse angehoeren.
Konbiniert der Binder Segmente, sichert er, dass die Segmente
aufeinanderfolgen und dass auf alle Adressen in den Segmenten
weber einen Offset von der Anfangsadresse zugegriffen werden
kann. Das Resultat ist das Gleiche, als waeren die Segmente als
Ganzes in der Quelldatei definiert worden. Der Binder bewahrt
somit jeden individuellen Segmentreihenfolgetyp.

Die Segmente werden lediglich zu einem grossen Segment zusammen-
gefasst, der Kode und die Daten in den Segmenten behalten ihren
originalen Reihenfolgetyp. Ueberschreitet ein solches kanbinier-
tes Segment 64 KByte, dann zeigt LINK eine Fehlermeldung an.

Hat ein Segment den Typ "stack", fuehrt der.Binder die gleiche
Operation aus, wie fuer Segmente mit "public". Der einzige
Unterschied ist, dass die Stacksegmente den Binder veranlassen,
einen Stackpointeranfangswert in die ausfuehrbare Datei zu
kopieren. Dieser Stackpointerwert ist der Offset bis zum Ende
des ersten Stacksegments. Beim Verwenden des Types "stack" fuer
Stacksegmente sind keine Befehle zum Laden des Segments in das
SS-Register notwendig.

Hat ein Segment den Typ "common", kombiniert der Binder dieses
Segment automatisch mit allen anderen Segmenten, die den glei-
chen Namen und die gleiche Klasse haben. Werden LINK "Common"
Segmente kombiniert, tzt er die Startadresse eines jeden Seg-
mentes auf die gleiche Adresse und erzeugt damit eine Serie von
sich ueberlappenden Segmenten. Das Ergebnis ist ein Segment, das
nicht groesser als das groesste Segment der kombinierten Segmen-
te ist.

Die Segmente mit dem Typ "memory" werden vom Binder wie Segmente
des Types "public" behandelt.

Ein Segment hat den Typ "private", wenn kein anderer Typ in der
Quelldatei definiert wurd:

4.85._Grunpen

Gruppen erlauben nur das Adressieren benachbarter Segmente,
gleicher Klasse, relativ zur Anfangsadresse des ersten Segmen-
tes. Erkennt der Binder eine, Gruppe, ordnet er alle Speicherbe-
zugnahmen zu Ausdruecken in der Gruppe so, dass sie relativ zur
Anfangsadresse stehen. Segmente in einer Gruppe brauchen nicht
aufeinanderfolgen und nicht die gleiche Klasse und Typ zu be-
sitzen. Die einzige Bedingung ist, dass alle Segmente einer
Gruppe zusammen nicht mehr als 64 KByte Speicherplatz belegen
duerfen.

Gruppen beeinflussen nicht die Reihenfolge, in der die Segmente
geladen werden. Werden jedoch Klassennamen verwendet und die

- 26 -

wer LINK wa

Objektmoduln in der richtigen Reihenfolge eingegeben, ist das
keine Garantie dafuer, dass die Segmente aufeinanderfolgend
geladen werden. Daraus ergibt sich, dass der Binder auch Segmen-
te, die nicht zur Gruppe gehoeren, in die gleichen, 64 KByte
Speicherplatz einordnet.

Er ueberprueft nicht, ‘ob alle Segmente einen 64 KByte Speicher-
platz fuellen, er bringt lediglich den Fehler "fixup-overflow",
wenn diese Forderung nicht erfuellt wird.

Die Erklaerung ueber Gruppen erfolgt in der Beschreibung MASM.

4.6. _Einden_nicht_aufgelgester _Bezuganahsen

Sobald die Startadressen eines jeden Segments ermittelt und alle
Segmentkombinationen und Gruppen eingeordnet sind, kann der
Binder alle nicht aufgeloesten Bezugsnahmen zu Marken und Vari-
ablen finden. Um diese Bezugsnahmen festzustellen, berechnet
LINK ein entsprechendes Offset und eine Segmentadresse und er-
setzt die vorlaeufigen Werte, die durch den Assembler generiert
wurden, durch die neuen Werte.
LINK berechnet die Bezugsnahmen durch 4 verschiedene Moeglich-
keiten:

. Kurzdistanz (short)

. im Segment selbst relativ (near self-relative)

. im Segment relativ (near segment-relative)

. Langdistanz, ueber die Segmentgrenze hinaus (long)

Die Groesse des errechneten Wertes, ist abhaengig vom Typ der
Bezugsnahme. Findet der Binder einen Fehler in der Groesse
einer Bezugsnahme, zeigt er den Fehler "fixup-overflow" an.
Dieser Fehler kann auftreten, wenn in einem Programm mit einem
16-Bit-Offset versucht wird, einen Befehl in einem anderen Seg
ment (ueber die Segmentgrenze hinaus) zu erreichen. Passen alle
Segmente einer Gruppe nicht in einen 64 KByte Speicherblock,
wird der Fehler ebenfalls angezeigt.

Eine Kurzdistanzbezugnahme kommt in Sprungbefehlen und Schlei-
fenbefehlen vor. Der Zielbefehl darf nicht mehr als 128 Byte von
der Bezugnahme entfernt sein. Der Binder erzeugt fuer diese Be-
zugnahme eine vorzeichenbehaftete 8-Bit-Zahl. Es wird eine
Fehlermeldung angezeigt, wenn sich der Zielbefehl in einem ande-
ren Segment oder in einer anderen Gruppe befindet, oder wenn er
mehr als 128 Byte (Distanz) entfernt ist.

Eine "im Segnent selbst relative Bezugnahme" kommt bei Befehlen
vor, deren Batenzugriff relativ zum gleichen Segment oder der
gleichen Gruppe durchgefuehrt wird. Der Binder erzeugt einen 16-
Bit Offset fuer diese Bezugnahme.

Befinden sich die entsprechenden Daten nicht im gleichen Segment
oder der gleichen Gruppe, erfolgt durch LINK eine Fehleranzeige.
Eine "im Segment relative Bezugnahme" kommt bei Befehlen vor,
die auf Daten in einem spezifierten Segment, einer Gruppe oder
relativ zu einem spezifierten Segmentregister zugreifen. Der
Binder erzeugt einen i6-Bit-Offset fuer diese Bezugnahme. Es
wird eine Fehlermeldung angezeigt, wenn der Zieloffset groesser
als 64 KByte oder kleiner als Null oder das Ziel nicht adres-
sierbar ist.

Eine "Langdistanzbezugnahme" kommt bei CALL- und JMP-Befehlen

-27-

wur LINK au

vor, die auf einen Befehl in einem anderen Segment oder einer
anderen Gruppe zugreifen. Der Binder erzeugt eine 16-Bit-An-
+angsadresse (fuer das entsprechende Segment) und einen 16-Bit-
Offset fuer die Bezugnahme. LINK meldet einen Fehler, wenn der
Offset groesser als 64 KByte oder kleiner als Null bzw. der
Zielbefehl nicht adressierbar ist.

5._Eebleresldungen_von_LINK

In diesem Kapitel sind alle Fehlermeldungen aufgefuehrt, die
beim Binden von Objektmoduln auftreten koennen. Die Meldungen
sind alphabetisch geordnet.

- Ambiguos switch error: "schalter"

Es wurde keine oder nur eine unvollstaendige Bezeichnung eines
Schalters nach dem Schraegstrich eingegeben.

Beispiels LINK /N progs

Der Fehler wird angezeigt, weil der Binder nicht weiss, wel-
cher der drei moeglichen Schalter, die mit "N" beginnen, ver-
wendet werden soll.

- Array element size mismatch

Dieser Fehler kann nur auftreten, wenn die Objektmoduln mit
Compilern erzeugt wurden, die gemeinsame Felder enthalten. Der
Fehler kann bei Objektmoduln, die mit MASM erstellt wurden,
nicht auftreten.

Das Feld wurde einmal als Zeichenkettenfeld und ein
‚weiteres Mal als numerisches Feld deklariert.

- Attempt to put segment <name> in more than one group in file
<dateiname>

Ein Segment wurde als Bestandteil von zwei verschiedenen Gruh-
pen definiert. Das Quellprogramm muss korrigiert und ein
neuer Objektmodul erstellt werden.

- Bad’ value for CparMaxAlloc

Die beim Schalter /CPARMAXALLOC spezifierte Zahl ist nicht im
Bereich von 1 bis 65 535.

- Cannot find library: dateiname,lib Enter new file specı
Der Binder kann den eingegebenen Bibliotheksnamen (datei-
name.lib) nicht finden. Der Nutzer wird aufgefordert, eine
neue Dateibezeichnung fuer. die Bibliothek einzugeben.

- Cannot open list file

Die Diskette oder das Stammverzeichnis ist voll. Es muessen

- 28 -

er LINK 0

Dateien gelosscht oder eine neue Diskette verwendet werden.
Cannot open response file

Der Binder kann die Antwortdatei, die durch den Nutzer spezi-
fiert wurde, nicht finden. Wahrscheinlich liegt hier meist ein
Eingabefehler vor.

Cannot nest response files

Eine Antwortdatei in einer Antwortdatei darf nicht verwenden
werden (keine Verschachtelung!).

Cannot open run file

Die Diskette oder das Stammverzeichnis ist voll. Es muessen
Dateien geloescht oder eine neue Diskette eingelegt werden.

Cannot open temporary file

Die Diskette oder das Stammverzeichnis ist voll. Es muessen
Dateien geloescht oder eine neue Diskette eingelegt werden.

Cannot reopen list file

Die Originaldiskette wurde trotz Aufforderung nicht wieder
eingelegt. Der Bindelauf ist von vorn zu beginnen.

Common area larger than 65 535 bytes

Das Nutzerprogramm hat mehr als 64 KByte gemeinsame Variablen.
Dieser Fehler kann bei Objektmoduln, die durch MASM generiert
wurden, nicht auftreten. Er ist nur moeglich, wenn zum Ge-
nerieren der Objektmoduln Compiler hoeherer Programnierspra-
chen verwendet wurden, die gemeinsame Variablen erlauben.

Data record too large

Der LEDATA-Satz (in einem Objektmodul) enthaelt mehr als 1024
Byte Daten. Dies ist ein Uebersetzungsfehler. Es ist zu beach-
ten, dass der Uebersetzer (Compiler oder Assembler) den nicht
korrekten Objektmodul und damit den Fehler produziert hat. LE-
DATA ist ein DEP-Ausdruck.

Dup record too large
Der LIDATA-Satz (in eiriem Objektmodul) enthaelt mehr als 512
Bytes Daten. Das geschieht, wenn ein Assemblermodul eine
Strukturdefinition enthaelt, die sehr komplex ist und eine Se-
rie von verschachtelten DUP-Operatoren enthaelt.

Beispiels FELD DB 1@MDUPCLIDUP(12DUPCISDUPL...))))

Die Beseitigung ist nur durch Entflechten und Vereinfachen in

der Quelldatei moeglich. Anschliessend muss neu assenbliert
werden. LIDATA ist ein DEP-Ausdruck.

-29-

wur LINK #88

- Filename is not a valid library

Die 'spetifierte Datei als Bibliotheksdatei ist falsch. Der
Binder bricht ab.

- Fixup overflow near number in Segment name in filename offset
number

Dieser Fehler tritt in folgenden Faellen auf:

1. Eine Gruppe ist groasser als 64 KByte.

2. Das Nutzerprogramm enthaelt einen kurzen Sprung oder UP-
Aufruf in ein anderes Segment.

3. Der Nutzer hat in einem Objektmodul einen Datenausdruck,
dessen Name mit einem Unterprogrammnamen in Konflikt ge-
raet, der zum Binden mit genutzt wird.

4. Es wurde eine EXTRN-Pseudooperation innerhalb der Grenzen
eines Segmentes spezifiert.

CODE SEGMENT PUBLIC CODE’
EXTRN HAUPT: FAR
BEG PROC FAR
CALL HAUPT
RET
BEG ENDP

CODE ENDS

Richtig muesste die Programmstueck lauten:

EXTRN HAUPT: FAR
CODE SEGMENT PUBLIC CODE‘
BEG PROC FAR

»

RET
BEG ENDP

CODE ENDS

Der Fehler muss in der Quelldatei korrigiert werden. Danach
ist neu zu uebersetzen.

- Incorrect DCPX version, use DEP 2.0 or later
Der Binder laeuft nur ab Betriebssystemversion 2.8 und hoeher.
Es muss ein geeignetes Betriebssystem geladen und der Lauf
wiederholt werden.

- Insufficient stack space

Es ist nicht mehr genug Speicherplatz vorhanden, um den Binde-
lauf durchfuehren zu koennen.

- 30 -

wer LINK 8%

- Interrupt number exceeds 255
Es wurde eine Zahl groesser 255 als Wert beim Schalter /OVER-
LAYINTERRUPT eingegeben. Der Lauf muss mit einem Wert im Be-
reich von @ bis 255 wiederholt werden.

- Invalid numeric switch specification

Es wurde ein unkorrekter Wert fuer einen der Schalter des Bin-
ders eingegeben.

Beispiel:

Eingabe eines Zeichens, der Schalter erwartet einen numeri-
schen Wert.

- Invalid object module
Einer der Objektmoduln in der Liste ist nicht korrekt.

= NEAR/HUGE conflict

Widersprueche bei gemeinsamen Variablen bei "nahen" und "gro-
s Definitionen sind vorhanden. Dieser Fehler kann bei
Obsjektmoduln, die mit MASM generiert wurden, nicht auftre
ten. Er kann nur bei Moduln auftreten, die mit Compilern
hoeherer Programmiersprachen erstellt wurden, die gemeinsane
Variablen erlauben.

- Nested left parentheses

Es tritt ein Eingabefehler waehrend des Spezifizierens einer
Ueberlagerung in der Befehlszeile auf. Deshalb ist guen
stig, bei diesem Fehler im entsprechenden Compilerhandbuch
nachzul wie Ueberlagerungen fuer den Binder erstellt
werden n. Beim Binden von Objektmoduln, die mit MASM
generiert wurden, kann dieser Fehler nicht auftret.

- No object module specified

In der Befehlszeile ist mindestens ein Objektmodul einzugeben.

- Out of space on list file

Die Diskette, auf der die Listdatei geschrieben werden soll),
ist voll. Es muss Platz auf der Diskette geschaffen (loeschen
von Dateien) oder eine neue Diskette eingelegt werden. An-
schliessend wird der Lauf wiederholt.

= Qut of space on run file
Die Diskette, auf der die ausfuehrbare Datei geschrieben wer-

den soll, ist voll. Die Fehlerbeseitigung erfolgt wie beim
vorherigen Fehler.

- 31 -

ee,

“er LINK #0

- Out of space on scratch file

Dei Diskette im Standardlaufwerk ist voll. Fehlerbeseitigung
erfolgt analog dem Fehler "Qut of space on list file".

- Overlay manager symbol already defined: name

Es wurde ein Symbolname definiert, der sich mit einem Spezi-
alueberlagerungsmanagernamen widerspricht. Der unkorrekte
Name ist auszutauschen und der Bindelauf zu wiederholen.

MASM besitzt keinen Ueberlagerungsmanager. Dieser Fehler kann
nur auftreten, wenn eine Bibliothek, die mit Compilern hoe-
herer Programmiersprachen (die Ueberlagerungen erlauben) er-
stellt wurde, mit eingebunden wird.

- Relocation table overflow

Im Programm sind mehr als 32 768 UP-Aufrufe und Spruenge in
andere Segmente (long call, long jump) oder andere Zeiger in
solche Segmente enthalten. Das Programm muss neu gestaltet
werden und solche "langen Bezugnahmen", wenn moeglich, durch
Kurze zu ersetzen. Dann kann ein neuer Objektmodul erstellt
werden.

Es muss weiterhin beachtet werden, d
Nutzer zuerst den Testschalter einschalten mu

PASCAL- und FORTRAN-
ten.

- Segment limit set too high

Das Limit der maximalen Anzahl der Segmente im Programm wurde
beim Schalter /SEGMENTS zu hoch gesetzt (ueber 1024).

- Segment limit too high

Fuer den Binden ist nicht mehr genug Speicherplatz vorhan-
den, um die Tabellen zu durchlaufen, die die Anzahl der Seg-
mente fordert (Standard ist 128 oder es wurde mit /SEGMENTS
ein neuer Wert eingegeben). Es muss mit dem Schalter /SEGMENTS
eine kleinere Zahl angegeben oder freier Speicherplatz durch
das Loeschen von residenten Programmen oder Shells geschaffen
werden. Anschliessend ist der Bindelauf zu wiederholen.

- Segment size exceeds 64 K

Der Nutzer hat ein kleines Modellprogramm mit mehr als 64
KByte Kode oder ein mittleres Modellprogramm mit mehr als 64
Keyte Daten. Es muss versucht werden ein mittleres oder gro-
sses Modellprogramm zu compilieren und zu binden.

- Stack size exceeds 65 536 byte

Die Stackgroesse, durch den Schalter /STACK festgelegt, ist
groesser als 65 536 Byte. Es muss mit Stack eine erlaubte
Groesse eingegeben werden.

- 322 -

wu LINK m

- Symbol table overflow

Symboltabellenueberl auf

Das Nutzerprogramm hat mehr als 256 KByte symbolische Informa-
tionen (Eintrittspunkte, externe Bezugsnahmen, Gruppen, Klas-
sen, Dateien usw.). Zur Fehlerbeseitigung muessen Moduln oder
Segmente kombiniert oder so viele Symbole wie moeglich, elemi-
niert werden. Anschliessend sind neue Objektmoduln zu erstel-
len und der Bindelauf kann wiederholt werden.

- Terminated by user

Der Bediener hat TTRL-C betaetigt, was zum Abbruch des Binde-
laufes fuehrt. \

- Too many external symbols in one module

Es wurden mehr als 1024 externe Symbole in einem Modul spezi-
tiert.

- Too many group-, segment- and class-names in one module
Das Programm enthaelt in einem Modul zu viele Gruppen-, Seg-

ment- und Klassennamen. Die Anzahl dieser Namen ist zu redu-
zieren und anschliessend kann der Bindelauf wiederholt werden.

- Too many groups

Es wurden mehr als 9 Gruppen im Programm definiert. Die Anzahl
der Gruppen muss reduziert werden.

- Too many GRPDEFS in one module
LINK stellt mehr als 9 Gruppendefinitionen in einem einezel-
nen Modul fest. Zur Fehlerbeseitigung ist die Gruppenanzahl zu
verringern oder der Modul zu teilen.

- Too many libraries
Es wurde versucht mehr als 16 Bibliotheken zu binden. Zur
Fehlerbeseitigung muessen die Bibliotheken kombiniert oder Mo-
duln veraendert werden, damit weniger Bibliotheken notwendig
sind.

- Too many overlays
Es wurden mehr als 63 Ueberlagerungen definiert. Die Anzahl
der Ueberlagerungen muss reduziert werden. Bei mit MASM er-
stellten Moduln kann dieser Fehler nicht auftreten.

- Too many segments
Das Programm hat mehr Segmente, als erlaubt sind (standardnae-

ssig 128). Der Bindelauf ist mit dem Schalter /SEGMENTS, der
eine hoehere Anzahl von Segmenten gestattet, zu wiederholen.

- 33 -

we LINK ae

Too many segments in one module

Ein Objektmodul hat mehr als 255 Segmente. Zur Fehlerbeseiti-
gung muss der Modul geteilt oder Segmente kombiniert werden.

Too many TYFDEFs

Ein Modul enthaelt zu viele TYFDEF-Saetze. Diese Saetze be-
schreiben gemeinsame Variablen. Dieser Fehler tritt bei Mo-
duln, die mit MASM generiert wurden, nicht auf. Er kann nur
bei Programmen auftreten, die durch Compiler hoeherer Program-
miersprachen, die gemeinsame Variablen erlauben, generiert
wurden.

Unexpected end-of-file on scratch file

Die Diskette mit der Datei VM.TMP wurde aus dem Laufwerk ent-
nommen (siehe Punkt 2.6).

Unmatched left parenthesis

Der Inhalt einer Ueberlagerung wurde in der Befehlszeile spe-
zifiert. Es muss im jeweiligen Compilerhandbuch nachgelesen
werden, wie solche Ueberlagerungen fuer LINK spezifiert werden
muessen.

MASM enthaelt keinen Ueberlagerungsmanager, so dass dieses
Problem nur beim Einbinden von Bibliotheken haeherer Program-
miersprachen auftreten kann.

Unmatched right parenthesis

Fehlerart und Auftreten, wie beim Fehler "Unmatched left par-
enthesis".

Unrecognized switch error: "schalter"

Es wurden nach dem Schraegstrich Buchstaben eingegeben, diese
sind keine gueltigen Schalter.

Beispiels LINK /XYZ mainz
Unresolved externals

Ein Symbol wurde in einem Modul als extern deklariert, jedoch
in dem definierten Modul nicht als "PUBLIC".

Ein solches Symbol muss mit der Fseudooperation "PUBLIC" in
dem Modul deklariert werden, wo es definiert wird, bevor es
als externes Symbol in anderen Moduln mit der Fseudooperation
"EXTRN" verwendet werden kann.

VM.TMP is an illegal file name and has been ignored
Der nichterlaubte Modulname VM.TMP wurde vergeben. Dieser

Modul ist umzubenennen und der Bindelauf kann wiederholt wer-
den.

34 -

wur LINK ame

- Warning: no stack segment

Das Programm enthaelt kein Stacksegment, das durch den Typ
"stack" definiert wurde. Diese Meldung kann jedoch ignoriert
werden, wenn ein Stack ohne diesen "Stack"-Typ definiert wurde
oder eine besondere Programmversion vorliegt.

- Warning: too many public symbols

Der Schalter /MAP wurde verwendet, um eine sortierte Liste
aller Public-Symbole in der Listdatei aufzustellen. Das Fro-
gramm enthaelt aber zu viele Symbole fuer die Sortierung.
Der Binder erzeugt in diesem Falle eine unsortierte Liste die-
ser Symbole.

-35-

*#%# SYMDEB sur

Y1._DEBUGGER__SYMDEB

Einfuehkung

SYMDEB ist ein Dienstprogramm zum Testen von ausfuehrbaren
Dateien. Das Anzeigen und Ausfuehren von Instruktionen, das
Setzen von Unterbrechungspunkten und das Anzeigen und Aendern
von Werten im Speicher sind einige Funktionen von SYMDER.

SYMDEB kann auf Programmpunkte durch Adressen oder globale
Symbole Bezug nehmen.

Bei der Syntaxbeschreibung gilt folgende Notation:

BE Grossbuchstabe fuer Schluesselwoerter

<bereich> Kleinbuchstaben in spitze Klammern einge-
schlossen fuer zu ersetzende Begriffe

[Set | wahlweise Angabe

ü alternative Angabe

2. _Syobolisches_Tenten

Um die Moeglichkeit des symbolischen Testens von SYMDEB nutzen
zu koennen, muss eine spezielle Symboldatei erzeugt werden. Dies
geschieht in folgenden Schritten:

a) Alle Symbole, die in SYMDEB benutzt werden sollen,
muessen als PUBLIC deklariert werden( Segment- und
Gruppennamen gelten automatisch als PUBLIC).

b) Das Quellprogramm wird mit dem Assembler MASM
uebersetzt. Zweckmaessigerweise erstellt man zur
Testerleichterung eine Vebersetzungsliste, z.B.

MASM test „,5
c) Durch den Bindelauf wird eine ausfuehrbare Version
des Programmes erzeugt. Es muessen eine MAP-Datei ge-
bildet und die IMAP-Option in der Link-Kommandozeile
benutzt werden, z.B.:
LINK test „, /MAP}

d) Das Programm MAPSYM liefert eine von SYMDEB verar-
beitbare Symboldateit

MAPSYM test

3. _MARBYM

Symboi tateien, die Daten fuer den symbolischen Test enthalten,
werden mit dem Programm MAPSYM erstellt. Das Programm wandelt
den Inhalt der MAP-Symboldatei in die von SYMDEB benoetigte Form
um. Die.erzeugte Symboldatei kann bis zu 12 @@Q Symbole je Seg-
ment enthalten und so viele Segmente, wie es der verfuegbare

- 3 -

#0 SYMDEB sr

Speicherplatz der Anlage erlaubt. Das entsprechende Quellpro-
gramm darf jedoch nicht mehr als 12 802 Quellzeilen besitzen.

Die MAPSYM-Kommandozeile hat die Form:
MAPSYM L/LI-LI<mapdateiname>

Der <mapdateiname> ist der Dateiname (wahlweise auch Pfadname)
einer Symboldatei (.MAP), die durch den Binder erzeugt wurde.
Ist keine Erweiterung angegeben, wird .MAP angenommen. Es ist
zu beachten, dass beim Binden die /MAP-Option angenommen werden
muss.

Die /L-Option bei MAPSYM bewirkt die Anzeige der Gruppennamen,
der Programn-Startadresse, der Anzahl der Segmente und der
Synbole je Segment auf dem Bildschirm. Die /L-Option kann auch
als -L, 1 oder -1 angegeben werden.

Beisnlel:
MAPBYM /L datei
MAPSYM wandelt die in datei.map enthaltenen Daten um und erzeugt

die Datei datei.sym, dabei erfolgt eine Anzeige von
Informationen auf dem Bildschirm.

Beachter

Die Symboldatei (.SYM) wird stets im aktuellen Laufwerk und
aktuellen Verzeichnis erzeugt. Man kann in der Kommandozeile we-
der ein Ziel-Laufwerk noch ein Verzeichnis angeben.

Soll zum Beispiel test.sym auf Laufwerk B erzeugt werden, MAPSYM
steht in Laufwerk A zur Verfuegung und test.map in Laufwerk B,
so muessen

A>B
B>ALMAPEYM test

eingegeben werden.

4._Btert_von_BYMDER
Die SYMDEB-Kommandozeile hat die allgemeine Form:

SYMDEB L<option>If<symboldateien>Il<ausfuehrbares programm>]
L<argumente>]

Als «option? koennen eine oder mehrere angegeben werden,
<symboldateien> sind die Namen von Symboldateien und <aus-
+uehrbares Frogramm> der Name einer COM- oder EXE-Datei. Die
<argumente> sind Parameter des ausfuehrbaren Programms. Nach dem

-37-

##* SYMDEB #r

Start erfolgt eine Frogrammanzeige, und das Fromptzeichen (-)
kennzeichnet die Bereitschaft zur Kommandoeingabe.

drl. _Btart_nit_nur_einer_ausfuehrbaren Datei

Man kann eine ausfuehrbare Datei (.COM, .EXE) durch Angabe ihres
Namens in der SYMDEB-Kommandazeile laden.

Nach di Laden einer ausfuehrbaren Datei bildet SYMDEB einen
256-Byte-Kennsatz im niedrigsten verfuegbaren Speichersegment
und kopiert den Dateiinhalt unmittelbar nach dem Kennsatz in den
Speicher. Die Dateilaenge (in Bytes) wird im BXıCX-Registerpaar
tin CX niederwertiger Teil) abgelegt und entsprechend dem Datei-
inhalt Segment- und andere Register initialisiert.

Beachtı
Ist die Datei eine EXE-Datei, so wird der in der Datei enthal-
tene Kennsatz von SYMDEB zwar ausgewertet, aber nicht mit in den
Speicher uebernommen. Daher stimmt die in BX:CX angegebene
Laenge nicht mit der Gesamt-Dateilaenge ueberein.

4.2. _Start_fuer_syabolischt

Beim Entwickeln und Testen von Programmen ist es meist bequemer ,
auf Daten und Instruktionen durch Namen als durch Adressen zur
zugrei Das erfordert aber die Angabe einer oder mehrerer
Symboldateien zusammen mit einer ausfuehrbaren Datei in der
Kommandozeile. B

Die Angabe nicht nur einer, sondern mehrerer Symboldateien ist
typisch fuer Programme, die aus mehreren ausfuehrbaren Dateien
bestehen (z.B. Programme, die andere Programme aufrufen oder
Geraetetreiber verwenden). Die Namen aller Symboldateien muessen
vor dem Namen der ausfuehrbaren Datei angegeben werden.

Werden mehrere Symboldateien geladen, so wird nur eine als Sym-
boltabelle eroeffnet, besitzt eine der Symboldateien den glei-
chen Namen wie die ausfuehrbare Datei, dann diese. Sanst wird
die erste in der Kommandozeile angegebene Symboldatei eroeffnet.

Waehrend eines SYMDEB-Laufes kann mit einem Kommando (XD) eine
andere Symboldatei (Symboltabelle) eroeffnet werden, die vorher
eroeffnete Symboldatei wird geschlossen, weil nur jeweils eine
aktiviert werden kann,

Man braucht nicht unbedingt eine ausfuehrbare Datei zusammen mit
Symboldateien zu laden, z.B. wenn das zu lesende Programm
bereits im Speicher resident ist oder spaeter waehrend des
SYMDEB-Laufes mit den Kommandos N und L geladen werden soll.

-38-

Aa SYMDEB #r#

Beachtes

\

Um eine falsche Adresszuordnung zu vermeiden,‘ sollten Symbolda-

teien vor dem Laden nicht umbenannt werden.

Beispiel:
SYMDER teati.aym test.sym test.axe

. SYMDEB laedt die Symboldateien testi.sym und test.sym, erzeugt
einen Kennsatz im Speicher und laedt danach test.exe. Die
Symbaldatei (Symboltabelle) test.sym wird anstelle testi.sym er-
oeffnet, da sie den gleichen Namen wie die ausfuehrbare Datei
hat.

4.3. _Erogcannargunente

Man kann durch Angabe unmittelbar nach dem Programnnamen in der
Kommandozeile das Programm mit Argumenten versehen. Diese Argu-
mente werden in der eingegebenen Form in den Programm-Kennsatz
uebernommen.

Beispieli

SVYMDEB test.exe parami param2 paramS param4

-DSd 9

2689: 0050 se 41 52
PAR

268910040 41 4D 31 20 20 20 20 20 om ou au na au 50 41 52

AN PAR

2689:0070 Ai AD 32 28 20 28 20 20 08 DB OD au Da aa aa on

an2

2689:Q080 IC 20 70 61 72 61 6D Si 20 78 61 72 61 6D 32 20
paranl paran2

2689:0090 70 61 72 61 6D 33 28 78 61 72 61 6D 54 DD @a 08
"paran$ parant

Im Beispiel wurde das D-Kommando benutzt, um den Inhalt des.Pro-
gramm-Kennsatzes nach dem Laden zu zeigen. Die ersten beiden
Argumente werden als Dateinamen in die Standard-Dateisteuer-
bloecke eingetragen. Diese Bloecke beginnen ab Byte SDh und &Dh
des Programn-Kennsatzes. Die Laenge der Argumenten-Liste
enthaelt das Byte an 8@h, eine genaue Kopie der Liste beginnt ab
Byte 8ih des Kennsatzes (weitere Details ueber den Programn-
Kennsatz siehe N-Kommando) .

3-

se SYMDEB #0

4,.4._Stert_ohne_Datei

Beim Start von SYMDEB ohne Dateinamen in der Kommandozeile
wird ebenfalls ein Programm-Kennsatz im Speicher erzeugt. Man
kann dann entweder ein Programm mit dem A- oder E-Kommando
erzeugen oder mit dem Kommando N und L eine beliebige Datei
nachladen.

Beim Start von SYMDEB ohne Datei werden die Segment-Register auf
die Anfangsadresse des freien Speicherbereiches gesetzt, der
Befehlszaehler (IP) enthaelt den Wert B10@h, alle Flags werden
geloescht und die restlichen Register enthalten den Wert ®.

Beispiel:
SYMDEB
00 BX=BBUB CK SP=FFEE Bi ST=0008
[1
D8=26B2 EG=26B2 56=26B2 (5=2652 IP=BiOD NV UP DI PL NZ NA

po nc .

Im Beispiel wurde näch dem Laden das R-Kommando eingegeben, um
die Register-Initialisierung anzuzeigen.

9. _BYMDEB-Ontionen

Folgende Optionen koennen in der SYMDER-Kommandozeile angegeben
werden:

IK I Unterbrechungstaste
+8 I Bildschirm-Anzeigewechsel
/"<kommandos>" |  Startkommandos

Als Kennzeichen koennen zusaetzlich Schraegstrich (/) oder
Minuszeichen eingegeben werden, die Buchstaben koennen Grass-
oder Kleinbuchstaben sein.

Beachte:

Dateien, deren Name ein Minuszeichen enthaelt, muessen vor dem
Benutzen durch SYMDEB umbenannt werden, weil das , Minuszeichen
als Kennzeichen fuer eine Option interpretiert wird.

$. 1. .Intecaktive_Unterbrechungstaste
Syntax:
IKK

- 40 -

#6# SYMDEB ###

Die /K-Operation bewirkt, dass die SCROLL-LOCK-Taste als inter-
aktive Unterbrechungstaste genutzt werden kann. Damit kann durch
ihre Betaetigung die Programmausfuehrung unterbrochen werden
beispielsweise bei Endlos-Schleifen, die mit dem Kommando 6 ge-
startet werden.

Wartet allerdings das Programm auf eine Eingabe, kann durch
CONTROL-C stets (auch ohne /K-Option) die Programmausfuehrung
unterbrochen werden.

Beisoieli
SYMDER /K test.sym test.exe

Die /S-Option erlaubt das Umschalten zwischen der Anzeige von
SYMDEB und der An: zu testenden Programms. Diese Moeg-
lichkeit ist besonders nuetzlich bei Grafikprogrammen und
solchen, die viele Daten auf dem Bildschirm anzeigen.

Jedoch belegt die /S-Option einen Speicherbereich von 32 KByte.
Sie kann nicht bei einem Grafikmodus ‘rerwendet werden, der mehr
als 52 KByte benutzt.

Beispieli
SYMDER /8 test.

‚ym tast.exe

9.3._Startkommandos
Syntaxı

+"<kommados>" I-"<kommandos>"

Die Startkommando-Option veranlasst SYMDEB zur automatischen
Ausfuehrung der zwischen den Anfuehrungszeichen stehenden
Kommandos unmittelbar nach dem Start. Die Moeglichkeit kann zum
Beispiel beim Start von SYMDEB von einer Stapelverarbeitungs-
Datei (.BAT) genutzt werden. Ein Semikolon (5) trennt die
einzelnen Kommandos in der Liste.

Beisniel:

SYMDEB /"d8WU;r" test.

### SYMDER ##*

SYMDEB laedt test.exe, zeigt den Speicherinhalt ab &@h an,
reassembliert. die ersten fuenf 'Instruktionen und zeigt den
Inhalt der Register an.

&..Kommando-Baraneter

SYMDEB-Kommandos haben folgende allgemeine Form:
<kommandoname> <parameter>

<kommandoname> besteht aus einem oder zwei Buchstaben und <para-
meter? sind Zahlen, Symbole oder Ausdruecke, die Werte oder
Adressen darstellen. Die Eingabe des Kommandos kann in einer
beliebigen Kombination von Gross- und Kleinbuchstaben erfolgen.
In den meisten Faellen kann der erste Parameter ohne Leerzeichen
unmittelbar nach dem Kommandonamen folgen. z

Die Anzahl der Parameter ist abhaengig vom speziellen Kommando.

Benoetigt ein Kommando zwei oder mehr Parameter, muessen sie
durch Komma (,) oder Leerzeichen getrennt werden.

$.1._Syobole
Syntax:

<name>

Ein Symbol ist ein <name>, der ein Register, einen Absolutwert, '
eine Segmentadresse oder einen Segment-Offset repraesentiert.
Ein Symbol besteht aus einem oder mehreren Zeichen, beginnend
mit einem Buchstaben, einem Unterstreichnungsstrich (_), einen
Fragezeichen (7), einem kommerziellen a (@) oder einem Waeh-
rungszeichen (®).

Symbole sind nur fuer den Test verfuegbar, nn die Symboldatei
geladen wurde, in der ihre Namen und Werte definiert sind.

SYMDEB interpretiert die entsprechenden Gross- und Kleinbuchsta-
ben als gleiche Buchstaben. Symbole, die sich durch Gross- oder
Kleinschreibung unterscheiden, werden als gleich angesehen.
Symbole mit gleichem Namen wie Register, Instruktionen oder
Zahlen in hexadezimaler Darstellung werden ignoriert.

Beispiele:
„sumne
wert_1
start

Diese Symbole sind zulaessig, dagegen folgende nicht:

-42 -

»#% SYMDER #8

ax 3} Register-Name
afte } Hexadezimalzahl
add 3 Instruktionsname

6.2_Zahlen
Syntax:

<ziffern> Y
<ziffern> 0
<ziffern> @
<ziffern> T
<ziffern> H

Eine Zahl repraesentiert einen ganzzahligen Wert (integer) und
besteht aus einer Kombination von binaeren, oktalen, dezimalen
oder hexadezimalen Ziffern und einer wahlfreien Basis. Wenn
keine Basis angegeben ist, wird H (hexadezimal) angenommen. Die
Basisangabe kann in Gross- oder Kleinbuchstaben erfolgen.

Die folgende Uebersicht zeigt die Ziffern, die bei der entspre-
chenden Basis benutzt werden koennen:

hexadezimal

Hexadezimalzahlen haben den Vorrang vor Symbolen. So wird EFA
stets als Hexadezimalzahl interpretiert.
Beispiele:

@1Blallly 1270 6St BiHah rail

6:3. _Adressen

Syntaxı

<segment >ı<offset>
Eine Adresse ist eine Kombination von zwei 16-Bit-Werten, einer
repraasentiert die. Segmentadresse, der andere den Segment-
Offset. *

Eine vollstaendige Adresse besteht aus beiden, amentadresse
und Offset, getrennt durch einen Doppelpunkt (z).Eine Teil-

- 43 -

#*0# SYMDEB ##

adresse besteht nur aus dem Offset.

In beiden Faellen kann <segment> oder <offset> eine beliebige
Zahl, ein Registername oder ein Symbol sein. Fuer die meisten
Kommandos ist die Standard-Segmentadresse der aktuelle Inhalt
des DS-Registers.Fuer die Kommandos A, 6, L,; P, T, Uund W
hingegen ist dies der Inhalt des CS-Registers.

Adressen koennen als positiver oder negativer Offset eines Sym-
bols angegeben werden.

Beispiele:

C8:91008
DS: summe
puffer +8

Syntaxı
<anfangsadresse> <endadresse>

Ein Adress-Bereich ist ein Adresspaar, das einen zusammenhaen-
genden Speicherbereich begrenzt, einschliesslich <anfangs-
adresse> und <endadresse>.

Fordert ein Kommando eine Bereichsangabe und wird die zweite
Adresse aber nicht eingegeben, so nimmt SYMDEB einen Bereich von
128 Byte an. Folgt nach dem Bereich ein weiterer Farameter, so
muss stets die zweite Adrı eingegeben werden.

Beispiele:
summe " summe + 18
DS: 208 212
wert_1-28 wert_i
24a halt

6.3. _Objekt

Syntax:
<anfangsadresse> L <anzahl>

Ein Objekt-Bereich ist eine Kombination aus Speicheradresse und
einer Anzahl von "Objekten", die einen susammenhaengenden Be-
reich von Byte, Worten, Instruktionen oder anderen Objekten im
Speicher bezeichnet. Die <anfangsadresse> spezifiert die Adresse
des ersten Objektes und L <anzahl> dessen Anzahl.

e

Ein Objekt-Bereich kann nur in den Kommandos D, F, 8, und U

-44 -

##* SYMDEB #0

verwendet werden. Jedes Kommando legt die Groesse und die Art
der Objekte fest:

DB hat Byte, Di hat Worte, U hat Instruktionen als Ob-
jekte und so weiter.

Beispiel:
segnıtabellei L 18

Wird obiger Bereich im DB-Kommando angegeben, werden die ersten
16 (10h) Byte ab Adresse segm:tabellei angezeigt, der gleiche
Bereich im U-Kommando bewirkt die Anzeige von 16 Instruktionen
ab dieser Adresse.

6.&_Zeichenfolgen
Syntax:

‘<zeichen>‘
"zeichen?"

Eine Zeichenfolge besteht aus ASCII-Zeichen und kann eine
beliebige Kombination aus Zeichen sein, die in einfachen (')
oder doppelten (") Anfuehrungszeichen eingeschlossen ist.
Antangs- und Ende-Begrenzungszeichen muessen gleich sein. Ein in
der Zeichenfolge enthaltenes Begrenzungszeichen muss zweimal
angegeben werden.

Beispiel

aut ist notwendig.

" ist notwendig.’
Test"" ist notwendig."

&.7._Ausdruscke

Ein Ausdruck ist eine Kombination aus Parametern und Operatoren
und repraesentiert einen 8-, 16-, oder 32-Bit-Wert. Ausdruecke
koennen als Werte in Kommandos benutzt werden. Ein Ausdruck kann
Symbole, Zahlen oder Adressen mit einem unaeren oder binaeren
Operator kombinieren. Unaere Adress-Operatoren nehmen DS als
Standärd-Segment bei Adressen an, den Registern BP und SP ist
jedoch SS als Segment standardmaessig zugeordnet. Ausdruecke
werden entsprechend der Prioritaet der Operatoren berechnet, bei
gleicher Prioritaet von links nach rechts. Durch die Verwendung
von Klammern kann diese Reihenfolge geaendert werden.

-1-

Unaere Operatoren

Operator Bedeutung Prioritaet
+ unaeres Plus hoechste
- unaeres Minus

Nor 1’er-Komplement

SEG Segmentadresse eines Operanden

OFF Offset-Adresse eines Operanden

BY Byte an Adresse

wo Wort an Adresse

DW Doppelwort an Adresse

POI Zeiger an Adresse (wie DW)

PORT 1 Byte von einem Port

WPORT 1 Wort von einem Port niedrigste

Binaere Operatoren

Operator Bedeutung E Prioritaet

* Multiplikation hoechste
7% ganzzahlige Division
t

Man Divisionsr‘

i Segmentadresse

+ Addition

- Subtraktion

AND logisches UND

XOR Exklusi v-ODER

[3 logisches ODER niedrigste

Beispiele:
Snad3 ı=2
EIZ] yei
weg 2000: 10® ;=2000
3+(405) 4=23 (17h)
2. -SYMDER-Komnandon

Die folgende Tabelle gibt eine Uebersicht ueber die beschrie-
benen Kommandos:

Kommando Bedeutung

? Anzeige
! Shell Escape

a ren

*## SYMDEB ###

Umlenkung Eingabe
Unlenkung Ausgabe
Umlenkung Eingabe/Ausgabe

Anzeigewechsel

* Kommentar

a Assemblieren (Assemble)

BC Loeschen Unterbrechungspunkt (Breakpoint Clear)
BD Unterbrechungspunkt entaktivieren (Breakpoint Disable)
BE Unterbrechungspunkt aktivieren (Breakpoint enable)
BL Unterbrechungspunkte listen (Breakpoint list)

BP Unterbrechungspunkt setzen (Breakpoint Set)

[ Vergleichen

D Speicheranzeige Dump)

E Tastatureingabe (Enter)

F Fuellen (Fill)

[ Echtzeitabarbeitung (60)

H Hexa (Hex)

1 Fort-Eingabe Input)

K Stack-Trace (Stack-Trace)

L Laden (Load)

m Transport (Move)

N Nane (Name)

0 Port-Ausgabe (Output)

P Pfrace (PTrace)

a “Quite)

R (Register)

8 (Search)

T (Trace)

u (Unassemble)

w Schreiben (ürite)

x Anzeige Symboltabelle (Examine Symbol Map)
xo Eroeffnen Symboltabelle (Open Symbol Map)

z Setzen Symbolwert (Set Symbol Value)

Bei der Eingabe der SYMDEB-Kommandos koennen die speziellen

Editor-Tasten benutzt werden. Mit CONTROL-C kann die Ausfuehrung
eines SYMDEB-Kommandos abgebro-chen und mit CONTROL-5 unter-
brochen werden. CONTROL-C und CONTROL-S wirken waehrend der
Ausfuehrung des G-Kammandos nur bei einer Ein- oder Ausgabe im
zu testenden Programm, sonst ist ein Abbruch nur mit einer
Unterbrechungstaste (s. /K) moeglich.

Zıi._Aesenbliecen
Syntaxı
Alkadresse>l

Das Assembler-Kommando (A) uebersetzt Instruktionen kompatibel
den Instruktionen der 8086-Familie (8086, 8087, EM&8, AD1B6,
80287, 8B286-ungeschuetzt) und legt den entstandenen Instruk-
tionscodg ab der angegebenen <adresse> ab. Ist keine (adfesse>
angegeben, wird als Anfangsadresse der aktuelle Inhalt der Re-
gister CS und IP genommen.

7 -

### SYMDEB #4

Vor der Eingabe der Instruktionsmnemonik wird die jeweilige
Speicheradresse angezeigt. Die Instruktionen koennen beliebig in
Gross- oder/und Kleinschreibung eingegeben werden (die Beispiele
verwenden Kleinbuchstaben fuer Instruktionen und Daten und
Grossbuchstaben fuer reservierte Woerter).

Um eine neu® Instruktion zu uebersetzen, gibt man die gewuensch-
te Mnemonik ein und bestaetigt die ENTER-Taste. SYMDEB ueber-
setzt die Instruktion in den Speicher und zeigt die naechste
verfuegbare Adresse an. Ein Betaetigen nur der ENTER-Taste be-
endet das Kommando.

Enthaelt die eingegebene Instruktion einen Syntaxfehler, so
zeigt SYMDEB die Meldung ERROR an, wiederholt die aktuelle
Assemblier-Adresse und erwartet die Eingabe einer korrekten
Instruktion.

Folgende Regeln sind bei.der Eingabe von Instruktionen zu beach-
tenı

1. Die Mnendnik bei Rueckkehr aus einem Unterprogramm in
einem anderen Codesegment (far return) ist RETF.

2. Die Mnemonik der Instruktionen zur Manipulation von
Zeichenfolgen muss explizit eine Groessenangabe enthal-
ten: z.B. MOSV fuer Wort-Zeichenfolge und MOSB fuer
Byte-Zeichenfolgen. ‘

3. SYMDEB uebersetzt automatisch Spruenge ueber kurze Dis-
tanzen (short), innerhalb eines Segments (near) und in

Dies kann durch Angabe eines Praefix NEAR oder FAR ge-

aendert werden, z.B.:

Jmp 388
3mp NEAR 3QA
Jmp FAR 318

Der NEAR-Praefix kann mit NE abgekuerzt werden, der FAR-
Praefix muss vollstaendig angegeben werden.

4. SYMDEB kann nicht unterscheiden, ob sich bestimmte
Operanden auf Worte oder Byte beziehen. In diesen
Faellen muessen explizit die Praefixe WORD PTR (abge-
kuerzt: WO) und BYTE PTR (BY) angegeben werden.

Beispiele:

mov WORD PTRLbPI,2
move Byte PTRISi-2],werti

5. SYMDEB kann nicht unterscheiden, ob ein Operand eine
Speicheradresse oder ein Direktwert ist. Deshalb werden
bei SYMDER Operanden, die sich auf Speicherplaetze be-
ziehen, in eckige Klammern eingeschlossen.

-48 -

8

### SYMDEB ###

move ax,i2 sWert 12h wird nach AX transportiert
move ax,[i2] ;Inhalt des Wortes ab 12h wird nach
AX transportiert

Durch die (Pseudo-) Instruktion DB werden Byte-Werte
direkt in den Speicher uebersetzt, durch DW Wort-Werte.

Beispiel:

DB 1,2,3,"

DW 1008,2000
SYMDER akzeptiert alle Darstellungsarten der Register-
Indirekt-Adressierung, z-B.:

ispiel"
t*

add bx ,42Cbp+31.181_23
pop Cbp+dil
push [11

Alle synonymen Operationsmnemaniks werden von SYMDEB
akzeptiert, z.B.

loopz 288

ja 300
jnbe 300

Beispiel

144710180 mov ah,2
144740182 mov da,7

144

104 int 21

144710186 mov ah,4c
144710108 int 21

14471010A

-9-

### SVMDEB ###

712. _Unterbrachungsaunkt:

SYMDEB erlaubt das Setzen und Benutzen von "staendigen" Unter-
brechungspunkten. Die fuenf folgenden Kommandos ermoeglichen
eine Unterbrechungspunkt-Manipulation:

Kommando Nane

BP Unterbrechungspunkt setzen

„BC Unterbrechungspunkt loeschen

BD Unterbrechungspunkt entaktivieren
BE Unterbrechungspunkt aktivieren
BL Unterbrechungspunkte listen

Zr@n kr Votechrashungenunkte_setzen
Syntaxı
BPL<zahl>IKadresse>L<zaehler>]L"<kommandos>"]

Mit dem BP-Kommando wird ein "staendiger” Unterbrechungspunkt an
adresse definiert. Wird dieser Punkt waehrend der Programmaus-
#ushrung erreicht, so stoppt SYMDEB die Programmausfuehrung und
zeigt den aktuellen Wert der Register und die Flageinstellungen
im gleichen Format wie das Kommando R an.

Staendige Unterbrachungspunkte, im Gegensatz zu temporaeren
Unterbrechungspunkten beim G-Kommando, bleiben so lange wirksam,
bis sie entweder geloescht (BC) oder entaktiviert (BE) werden.

Es koennen bis zu 18 Unterbrechungspunkte (@ bis 9 definiert
werden. Die <zahl> definiert die Nummer des Unterbrechungspunk-
tes. Leerzeichen zwischen BP und <zahl> sind nicht erlaubt. Wird
<zahl> nicht angegeben, wird die erste verfuegbare Nummer zuge-
ordnet. Die Adresse kann eine beliebige Instruktionsadresse sein
(d.h. die Adresse des 1.Bytes des Operationscodes der Instruk-
tion).

Der Wert von <zaehler> gibt an, wievielmal der Unterbrechungs-
punkt beim Erreichen ignoriert wird. Er kann ein beliebiger 16-
Bit Wert sein.

Die Kommandos sind eine Folge von SYMDEB-Kommandos, die bei je-
dem wirksamen Unterbrechungspunkt ausgefuehrt werden. Sie

koennen Parameter enthalten und werden durch ein Semikolon (5)
getrennt. Die Zeichenanzahl darf 29 nicht uebersteigen.

Beispiele:
-BP fehler

Es wird ein Unterbrechungspunkt an der Adresse fehler
gesetzt.

- 50 -

#04 SYMDEB wur

-BP2 sub

Es wird ein Unterbrechungspunkt 2 an Adresse sub gesetzt.

200 4
Es wird ein Unterbrechungspunkt an Adresse 208 in aktuel-
len CS-Segment gesetzt. Der Unterbrechungspunkt wird 4-mal
vor Wirksamwerden ignoriert.

-BP 287114309 "db summe sunne +35g"

Wird die Adresse 2871:4309 erreicht, werden der Inhalt der

ersten vier Bytes ab Adresse summe angezeigt und die Pro-
grammausfuehrung fortgesetzt.

712.2. _Unterbrecebungsaunkte_loeschen
Syntaxı

BC <liste>i#
Das BC-Kommando loescht einen oder mehrere vorher gesetzte
Unterbrechungspunkte. Ist <liste> eingegeben, so werden die in
der Liste enthaltenen Unterbrechungspunkte geloescht (ganz-
zahlige Werte zwischen ® und 9.

Bei Angabe von * erfolgt das Loeschen aller Unterbrechungs-
punkte.

Beispiel:
-I6 134

Es werden die Unterbrechungspunkte 1, 3 und 4 geloescht.

712.3. Unterbrechungsaunkte_entaktivieren
Syntaxı .

BD <listesi#
Das BD-Kommando macht einen oder mehrere Unterbrechungspunkte
eines Programms zeitweise unwirksam. Diese Unterbrechungspunkte
sind nicht geloescht und koennen mit dem BE-Kommando zu jeder
Zeit wieder aktiviert werden.

<liste> enthaelt eine Aufzaehlung von Unterbrechungspunkten (@
bis 9), bei * werden alle Unterbrechungspunkte entaktiviert.

- 51 -

*e* SVMDEB #u#

Beispiel:
-BD *

Alle Unterbrechungspunkte werden zeitweise unwirksam.

7.2.4._Unterbrechungseunkte aktivieren
Syntaxı
BE <liste>i#

Das BE-Kommanso macht einen oder mehrere durch das BD-Kommando
zeitweise nicht wirkenden Unterbrechungspunkte wieder wirksam.

Bei Angabe von <liste> werden die enthaltenen Unterbrechungs-
punkte (® bis 9) aktiviert, bei * alle.

Beispiels

-BE SA

Die Unterbrechungspunkte 3 und 4 werden wieder wirksam.

7.2.9. „Untecbrechungseunkte_listen
Syntaxı
BL

Das BL-Kommando listet aktuelle Informationen ueber alle durch
das BP-Kommando gesetzten Unterbrechungspunkte.

Das BL-Kommando zeigt die Nummer des Unterbrechungspunktes an,
seinen aktuellen Status, die Adresse, den aktuellen Zaehlerstand
und den Anfangszaehlerstand (in runden Klammern).

Der Status kann entweder e fuer aktiviert, a fuer entaktiviert
oder v fuer virtuell sein. Ein virtueller Unterbrechungspunkt
ist ein durch ein Symbol gesetzter Unterbrechungspunkt, dessen
EXE-Datei noch nicht geladen wurde.

Sind keine Unterbrechungspunkte gesetzt, erfolgt keine Anzeige.

Beispiel:
-BL
4 e 4711:ı0100 Qaas (@aBS>
6 d 471115473 0002 (BOBA) "DB 10m 19256"
Unterbrechungspunkt 4 auf Adresse 4711:0100 ist aktiviert
und wurde zweimal durchlaufen (Anfangszaehlerstand: 3).

- 52 -

#e#* SYMDEB #0

Der Unterbrechungspunkt & auf 4711:5473 ist zeitweilig
nicht wirksam, er wurde 8-mal durchlaufen und bei seinem
Erreichen wurde der Speicherinhalt von 1@@h bis 102h ange-
zeigt und die Abarbeitung fortgesetzt.

7.3. .Komnentar.
Syntaxı
* <kommentar >

Das Kommentar-Kommando besteht aus einem Stern (*), dem der
Kommentar-Text folgt. SYMDEB wiederholt den Kommentar-Text auf
dem Bildschirm oder einem anderen Ausgabegeraet. Dieses Kommando
kann in Verbindung mit den Umlenkungs-Kommandos zum Abspeichern
oder Drucken eines SYMDEB-Laufes verwendet werden.

Beispiels

-R DX 100
-# Inhalt von DX auf 198
Inhalt von DX auf 100 gesetzt

tzt

7.4. Vergleichen
Syntaxı

C <bereich> <adresse>

Das C-Kommando vergleicht byteweise den Inhalt des durch
<bereich> definierten Speicherbereiches mit dem bei <adresse>
beginnenden Speicherbereich. Stimmen alle entsprechenden Bytes
ueberein, erfolgt keine Anzeige. Bei Nichtuebereinstimmung wer-
den die entsprechenden Bytes paarweise angezeigt.

Beispiel:

-C 108,118 200
4270101 Si 00 4270:201
4270:108 OA 10 4270:208

Hier wird der Bereich von 1@@h bis 110h mit dem Speicher-

bereich 2@@h bis 21@h verglichen. Das zweite und neunte
Byte besitzen in beiden Bereichen unterschiedliche Werte.

ne

*## SYMDEB ### '

7.8. „Anzeige
Syntaxı
? Sausdruck>

Das Anzeige-Kommando (7?) berechnet den Wert von <ausdruck> und
zeigt ihn in verschiedenen entsprechenden Formaten anı als voll-
staendige Adresse, als 16- oder 32-Bit-Hexadezimalzähl, als De-
zimalzahl (eingeschlossen in runden Klammern) und einen Zeichen-
folgewert (eingeschlossen in doppelten Anfuehrungszeichen) ,
wobei Zeichen mit einem Wert kleiner als 2@h oder groesser als
7Eh als Punkt erscheinen.

Der <ausdruck? kann eine beliebige Kombination aus Zahlen,
Symbolen, Adressen und Operatoren. sein.

spiel

-? 786
aa2ah mamaaaza 142) "#"
Der Wert des Ausdrucks 7 * 6 wird angezeigt.

-? DS: summe

42D4:10102h WOBHZE42 (273986) "8"

Der Wert der symbolischen Adresse DS:summe wird angezeigt.
-? wo einswerti

31S0h @BAOSIS® (12624) "ip"

Hier wird das Wort an der symbolischen Adresse eintwerti
angezeigt.

Die Eingabe nur des Fragezeichens (7) bringt als Hilfsmenue eine
Uebersicht ueber die Syntax aller Kommandos.

7.6. _Speicheranzeige
Syntaxı
Di<typ>3 [Xadresse>i<bereich>l

Das Kommando bewirkt eine Anzeige des Speicherinhaltes auf dem
Bildschirm (oder die Ausgabe auf ein anderes Geraet).

Der <typ> legt das Anzeigeformat festı

typ Format
B Byte

A ASCII

w Worte

-5-

### SYMDEB #0

s kurze Gleitkommazahlen
L lange Bleitkommazahlen
7 10-Byte-Gleitkommazahlen

Wird <typ> bei der Kommandoeingabe weggelassen, so erfolgt, die
Anzeige im Format des zuletzt abgearbeiteten Speicheranzeige-
Kommandos. Wurde kein solches Kommando abgearbeitet, erfolgt die
Anzeige im Byte-Format (DB). Der Speicherinhalt wird abhaengig
von <adresse> oder <bereich> in einer oder mehreren Zeilen ange-
zeigt, am Zeilenanfang stets mit der entsprechenden Speicher-
adresse,

Werden weder <adresse> oder <bereich> angegeben, so beginnt die
Anzeige mit dem Byte, das dem letzten Byte des zuletzt abgear-
beiteten Speicheranzeige-Kommandos unmittelbar folgt. Wurde
vorher kein Speicheranzeige-Kommando ausgefuehrt, so beginnt die
Anzeige mit dem Byte, dessen Adresse dem aktuellen Inhalt von
DS: IP entspricht.

Wurde einem vorherigen Speicheranzeige-Kommando kein Segment
spezifiert, wird der Inhalt des DS-Registers als Segmentadresse
genommen.

Bei der Eingabe des Kommandos ist zu beachten, das D und <typ>
unmittelbar ohne Leerzeichen dazwischen aufeinander folgen
muessen, dass aber zwischen D[<typ>] und den weiteren Farametern
mindestens ein Leerzeichen stehen muss.

Z:&:1._Bpeicheranzeige_Byte

Die Werte des spezifierten Speicherbereiches werden als Hexazah-
len und ASCII-Zeichen angezeigt. Dabei werden maximal 16 Hexa-
werte und die entsprechenden ASCII-Zeichen in einer Zeile
angezeigt. Die Hexawerte werden ausser dem achten und neunten
Wert, zwischen denen ein Minuszeichen (-) als Trennzeichen ange-
zeigt wird, durch je ein Leerzeichen getrennt. Die entsprechen-
den ASCII-Zeichen folgen lueckenlos aufeinander, dabei werden
Bytewerte kleiner als 2@h oder groesser als 7Eh als Punkt (.)
dargestellt.

Das Kommando (DB) zeigt Werte und Zeichen bis zum Ende von <be-
reich> an oder 128 Bytes, wenn <bereich> nicht angegeben ist.

Beispiels

-DB DS: 100 1908
144718100 SD 02 08 74 2A SD 85 88-74 n..tem..t

Zur. _Sneicheranzeige_AECII

Die Anzeige des Inhaltes des angegebenen Speicherbereiches
erfolgt in ASCII-Zeichen. In einer Zeile koennen bis zu 48 Zei-
chen angezeigt werden. Bytes, deren Wert kleiner als 20h oder
graesser als 7Eh ist, werden als Punkt (.) dargestellt.

### SYMDEB #8#

Ist <adresse> angegeben, erfolgt die Anzeige ab <adresse> bis
zum Erreichen eines Bytes mit dem Wert @@h, jedoch nicht mehr
als 128 Zeichen. Ist <bereich> angegeben, erfolgt die
vollstaendige Anzeige des Inhaltes des Speicherbereiches.

Sind weder <adresse> nach <bereich> angegeben, erfolgt die An-
zeige ebenfalls entweder bis zum ersten Bytewert Q@h oder von
128 Zeichen, wenn unter ihnen kein solcher Wert auftritt.

-DA DS: 109 108
144710100 = „.tet=..t

-DL2
144710109 PK

216.3. _Bneicheranzeige_Worte

Das Kommando (DW) zeigt die hexadezimalen Werte der Worte (2-
Byte- Werte) ab <adresse> oder in dem angegebenen <bereich> an,
dabei werden maximal 8 Worte in einer Zeile angezeigt, die durch
je ein Leerzeichen getrennt werden.

Ist <bereich> nicht angegeben, werden 64 Worte angezeigt.

Beispiels

-DW D8:100 108
144710100 023D 7400 SDZA B003 5074

Zrbr4. Somicheranzeige_Dopneluorte

Das Kommando (DD) zeigt den Speicherinhalt ab <adresse> oder im
<bereich? als Doppelworte (4-Byte-Werte) hexadezimal an. In
einer Zeile werden maximal 4 Doppelworte angezeigt, jeweils
durch ein Leerzeichen getrennt. Zwischen den beiden Worten eines
Doppelwortes erfolgt die Anzeige eines Doppelpunktes (1).

Ist <bereich> angegeben, werden 32 Doppelworte angezeigt.

Beispiele:

-DD DS:1189 LS
144710100 7408:0235D 08035: 3D2A BFEB:S874
Hier besteht <bereich> aus drei Doppelworten.

-35-

#44 SVMDEB Wr

7.6.3. _Speicheranzeige_Sleitkommazahlen

Die Anzeige des Speicherinhaltes hexadezimal und dezimal als
Gleitkommazahl erfolgt mit den Kommandos DS (4 Byte), DL (8
Byte) und DT (1Q Byte).

DerDezimalwert hat die Form
+1- @.<dezimalziffern>E +1- <mantisse>

Das der Null folgende Zeichen ist der Dezimalpunkt (.). Daran
schliessen sich maximal 16 Dezimalziffern an (beim Kommando DS
sind davon nur 7 signifikant). Die Mantisse beginnt mit dem
Buchstaben E, efolgt vom Vorzeichen und den Ziffern
(<mantisse?).

Je Zeile wird ein Gleitkomma angezeigt, wird kein <bereich> im
Kommando angegeben, erfolgt die Anzeige von genau einer Zahl.

-D8 DS:1900 108

144710100 SD 02 @8 74 +0.405675900652819E+32
144710104 2A SD 03 08 +8.29744801982835716E-39
144710108 74 50 EB OF +0.2320377850737863E-28

-DL D8:0100 198
144710100 SD 92 0B 74 2A SD 05 00 +0. 45042852009464B4E-308
144710108 74 50 EB OF E& SS DD AS -0.6279456170415646E-135

-DT DS: 100 108
144710100 SD 02 00 74 ZA SD 05 OB 74 50 +0.0801715233419558
E+1268

-D

1447: B10A EB OF EB 35 DD AS 12 20 BB CO -0.1026530011769433
Er4

717. .Tastatureingabe
Syntaxı

El<typ>l <adresse> [Xliste>l<wert>l
Das Kommando ermoeglicht die Eingabe von Werten in verschiedenen
Formaten von der Tastatur (oder einem anderen Eingabegeraet) in
den Speicher.
Das Format der Eingabewerte wird von <typ> festgelegt und
entspricht dem der Speicheranzeige (D). Erfolgt keine Angabe von

<typ?, wird das Format im zuletzt ausgefuehrten Eingabebefehl
angenommen bzw. EB beim ersten Eingabebefehl.

-37 -

“es SYMDEB ar

Durch eine syntaktisch fehlerhafte Eingabe wird der Speicherin-
halt nicht veraendert.

Eine Eingabe von <liste> ist nur bei EB und EA moeglich.

Erfolgt keine Angabe von Werten (<liste> bzw. <wert?), so werden
Adresse <adresse> und aktueller Wert gefolgt von einem Punkt an-
gezeigt. Danach kann die Eingabe eines neuen Wertes im entspre-
chenden Format erfolgen oder das Kommando durch Druecken von
ENTER ohne Werteingabe beendet werden.

ZrZel._Eingabe_Byte

Mit EB werden ein oder mehrere Bytewerte ab <adresse> in den
Speicher geschrieben. Wurden weder <liste> noch <wert> einge-
geben, koennen byteweise ein neuer Wert eingegeben, zum
naechsten Byte ohne Eingabe uebergegeangen oder zu einem vorher-
gehenden Byte zurueckgekehrt werden.

- Die Eingabe d
aktuellen Werte:

neuen Wertes erfolgt nach der Anzeige des

- Durch Betaetigen der LEER-Taste erfolgt der Uebergang zum
naechsten Byte. Nach jeweils 8 Byte erfolgt die
Fortsetzung der Anzeige auf der naechsten Bildschirmzei-
le.

- Zu einem vorhergehenden Wert kann durch Eingabe des
Minuszeichens (-) zurueckgekehrt werden.

Beispieler

-EB D8:1108 12 34
@DB DS: 100 L 2
144710108 12 34 .4

Es werden zwei Byte in den Speicher eingegeben und der
betreffende Speicherbereich mit DB angezeigt.

-EB D8: 189
1447101088 31.45 32. 0@0.-
144710101 32.67 00.

-DB DS: 100 L 35
1447:ı0108 45 67 088 Eg.

Im zweiten Beispiel wird der Wert des ersten Bytes ge-
aendert, däs zweite Byte durch Betaetigen der LEER-Taste
unveraendert gelassen. Durch die Eingabe des Minus-Zeichens
wird zum vorhergehenden Byte zurueckgekehrt, der Wert ge-
aendert und das Kommando beendet.

“a SYMDEB

ZuZı2. Eingabe _ASGIIl

Das EA-Kömmando ist identisch mit dem EB-Kommando.

Beispiel:

-EA DS:100 "AB
-DB DS: 180 L 2
144710108 41 42 AB

-EA DS: 108
144710108 41. 42.43 00.

-DB DBI10Q LS
1447180108 41 43 00 ac.

ZıZıS. _Eiogabe_Wart

Das EW-Kommando schreibt einen Wort-Wert in den Speicher. Der
wahlweise angebbare <wert> besteht aus einem Wort.

Wird <wert> nicht angegeben, zeigt das Kommando den aktuellen
Wert des Wortes ab <adresse> an. Es koennen ein neuer Wert ein-
gegeben und zum naechsten Wort uebergegangen oder mit ENTER die
Kommandoausfuehrung beendet werden.

Beispiels
-EW DB1100 1234
144710102 0090.5678
144710104 0000.

-DB DE:10R L 4
144710100 34 12 78 56

2rZ24r.Eingabe_Dopnelvort

Das Kommando ED wirkt wie EW, die beiden Worte eines Doppelwar-
tes sind durch einen Doppelpunkt zu trennen.

Beispiele
-ED DS: 100
14471 0100 56781 1234. 987615432
144710104 0000: 0000.
-DB NS:100 L &
1447: 0100 32 54 76 98 ziv.

-59-

### SYMDEB *##

2.7.9. _Eingabe_Gleitkommazahlen

Die als Dezimalzahlen eingegebenen Werte werden in 4 Byte (EB),
8 Byte (EL) oder 1@® Byte (ET) in den Speicher geschrieben. ‘Die
Anzeige des aktuellen Inhalts erfolgt hexadezimal und dezimal in
Gleitkommadarstellung.

Beisolele:

-ES DS:108 3.14
-DS D8: 100
144710108 CS FS 48 40 +0.5140000104904175E+1

-ET D8:10@ 1.23456789e-1
-DT D5:1198
144710100 89 F9 1A CB B9 E9 D& FC FB SF +0.1234564789E+0

7.8. _Anzeige_Synboltabelle
Syntax:

XE#]
X?[<tabellenname>!] [<segmentname>:] [<symbolname>]

Das Kommando X bzw. X? zeigt die Namen und Adressen der Symbole
der Symboltabellen an. SYMDEB bildet eine Symboltabelle fuer
jede Symboldatei, deren Name in der SYMDEB-Kommandozeile angege-
ben und geladen ist.

X zeigt Namen und Segmentadressen der Segmente d aktuellen
teroeffneten) Symboltabelle an, bei X* von allen gebildeten
Symboltabellen.

X? zeigt Namen und Adressen eines oder mehrerer Symbole der
aktuellen Symboltabelle an bzw. bei <tabellenname>! die der an-
gegebenen Tabelle. Der <tabellenname> muss der Name einer ge-
ladenen Symboldatei (ohne Erweiterung) sein. Dem Namen folgt ein
Ausrufezeichen (!).

Ist <segmentname>: angegeben, werden Name und Adresse dieses
Segmentes angezeigt, das entweder in der aktuellen oder explizit
angegebenen Symboltabelle liegen muss. Dem Segmentnamen muss ein
Doppelpunkt (1) folgen.

Wird ein <symbolname> angegeben, werden Segmentadresse und Off-
set dieses Symbols, das im spezifierten Segment existieren muss,
angezeigt.

Sollen Informationen ueber mehr als ein Segment oder Symbol an-
gezeigt werden, kann ein Teil eines Segment- oder Symbolnamens,
gefolgt van einem Stern (*) bzw. nur ein Stern eingegeben
werden.

- 60 -

**%* SYMDEB ##*

Fuer die nachfolgenden Beispiele wird vorausgesetzt, dass zwei
Symboldateien mit der SYMDEB-Kommandozeile

SYMDER testi.sym test.sym test.exe

geladen wurden.

13942 TESTI
3982 DATEN
L39D6 CODEI

ei |

Hier werden der Name der aktuellen Symboltabelle und die

Namen und Segmentadressen der Segmente in dieser Tabelle

angezeigt. Die Klammern zeigen an, dass eine Tabelle oder

ein Segment eroeffnet ist.

Ein eroeffnetes Segment wird bei einem SYMDEB-Kommando, das |
ein Symbol enthaelt, zuerst nach diesem Symbol durchsucht |
und ermoeglicht so einen schnellen Zugriff.

X?testi!
2448 TESTI

Die Segmentadresse der Tabelle TESTI wird angezeigt.

-X?test !datenısur
DATEN: (3952)
3961 SUMME 3984 SUCHB

Die Adressen aller mit SU beginnenden Symbole im Segment
DATEN der Tabelle TEST werden angezeigt.

6.2

#*#* SYMDER ###

7.2._Euellen
Syntaxı
Febereich> <liste>
Das Kommando schreibt die in <liste> angegebenen Werte solange

in den durch <bereich> definierten Speicherbereich, bis dieser
gefuellt ist.

Beispi

-F DS: 100 L 5 31 32
-DB DE: 100 L 6
1447:0108 31 32 31 32 31 08 12121.

7.10. Echtzeitaberbeitung
Syntax:

Gl=<startadresse>]L<stoppunkte>]

Das G-Kommando startet die Abarbeitung des zu testenden Pro-
grammes ab der angegebenen <startadresse>, ist diese nicht
explizit angegeben, bei der Adresse entsprechend dem aktuellen
Inhalt der Register CS und IP. Die Abarbeitung wird beendet,
wenn entweder das Programmende oder einer der angegebenen <stop-
punkte? erreicht ist.

Beim Erreichen eines der durch das Kommando BP gesetzten und ak-
tivierten Unterbrechungspunkte wird ebenfalls die Abarbeitung
unterbrochen und damit die Kommandoausfuehrung beendet.

Die Stoppunkte beim S-Kommando sind temporaere Unterbrechungs-
punkte, d.h. sie sind nur wirksam waehrend der Ausfuehrung des
G-Kommandos, in dem sie definiert wurden. Man kann bis zu 10
Stoppunkte in beliebiger Reihenfolge im Kommando angeben.

Ist ein Stoppunkt erreicht, werden die aktuellen Inhalte der
Register und ‚Flags entsprechend dem R-Kommando angezeigt.

SYMDEB benutzt bei Ausfuehrung des G-Kommandos eine IRET-
Instruktion. Deshalb werden der Inhalt des Flag-Registers und
der der Register CS und IP in den Anwender-Stack gerettet. Sind
dort nicht mindestens & Bytes verfuegbar, erfolgt ein Systemab-
sturz. SYMDEB schreibt eine INT-Instruktion (Interrupt mit dem
Code @CCh) an jede Stoppunkt-Adresse und ersetzt nach dem Errei-
chen eines Unterbrechungspunktes diese durch die vorherigen
Werte. Dies erfolgt nicht, wenn das Programmende vor einem ge-

- 62 -

##% SYMDEB #*#*

setzten Unterbrechungspunkt erreicht wird. Daher sollte vor
Testfortsetzungen mit den Kommandos N und L das zu testende Pro-
gramm wieder geladen werden.

SYMDEB zeigt "Program terminated normally" an, wenn waehrend der
Abarbeitung das Programmende erreicht wurde. Die Abarbeitung
wird beendet und die aktuellen Flag- und Registerwerte ange-
zeigt.

Beispiel:
-8 = anfang druck
SYMDEB startet die Frogrammausfuehrung mit der an der syn-
bolischen Adresse anfang beginnenden Instruktion und been-
det das Kommando nach dem Erreichen des Programmendes oder
der bei Adresse druck beginnenden Instruktion oder eines
durch BF gesetzten Unterbrechungspunktes.

Zeil. .Hexa
Syntaxı
H <werti> <wert2>
Das H-Kommando zeigt die Summe <werti> + <wert2> und die

Differenz <werti> - <wert2> zweier Hexadezimalzahlen an.

Beispiel:

Hab 34
@AB7 BAAF

7.42. .Port-Eingabe

Syntaxı
I<port>

Das Kommando liest ein Byte vom angegebenen port (beliebige 16-
Bit-Portadresse) und zeigt seinen Wert an.

-63 -

Bogen 5

#08 SYMDEB sur

7.13._Leden
Syntaxs
Li<adresse>l<laufwerk> <satz> <anzahl>J1
Das Kommando kopiert den Inhalt einer Datei oder einer be-

stimmten Anzahl von logischen Saetzen ab <adresse> oder, wenn
keine Adresse angegeben ist, ab CS:182 in den Speicher.

Das Registerpaar BX:CX enthaelt die Anzahl der kopierten Bytes.

Vor dem Laden einer Datei muss ihr Name festgelegt werden. Das
kann mit dem N-Kommando oder als Argument beim Laden von SYMDEB
erfolgen. Wurde auf diese Weise kein Name festgelegt, so nimmt
SYMDEB den aktuellen Inhalt des Standard-Dateikennblockes ab
DS:SC als Name. Das Lesen von logischen Saetzen von einer Dis-
kette erfordert die Angabe von Laufwerk <laufwerk>, Satz-Nummer
<satz> und Anzahl der logischen Saetze (anzahl). ‘

Das <laufwerk> ist eine Zahl im Bereich ® bis 5, die das Lauf--
werk A(D), Bt1), Ct2) ‚oder D(3) repraesentiert.

<satz> und <anzahl> sind jeweils 1- bis 4-stellige Hexadezimal-

Beachte:

Hat die geladenen Datei die Erweiterung .EXE, kopiert das L-
Kommando die Datei ab der im Dateikennsatz spezifierten Lade-
adrı . Eine Angabe von <adresse> wird ignoriert.

Beispiels:

N test.exe

-L

Die Laenge der Datei test.exe (minus Laenge des Dateikenn-
satzes) wird von SYMDEB in das Registerpaar BX:CX eingetra-
gen.

-L menue 1 12H
Vier logische Saetze von der Diskette in Laufwerk B, begin-

nend ab logischer Satznummer 12h werden in den Speicher ab
der symbolischen Adresse menue geladen.

-64 -

#0%* SYMDEB wur

Zı14._Tcangeert
Syntaxı

M <bereich> <adresse>
Das Kommando transportiert den durch <bereich> spezifierten zu-
sammenhaengenden Speicherbereich in den bei <adresse> beginnen-
den Speicherbereich.

Der Zielbereich ist stets eine vollstaendige Kopie des Quellbe-
reichs, auch bei Ueberlagerung beider Bereiche.

81109 197 dsı204
umme 1 8 wumme + 20

7.15..Naoe
Syntaxı
N L<dateiname?Il<argumente>]

Mit dem N-Kommando werden ein Dateiname fuer ein nachfolgendes
L- oder W-Kommando und Argumente fuer die Ausfuehrung eines ge-
ladenen Programms gesetzt.

Ist <dateiname> 'angegeben, benutzen alle nachfolgenden L- und W-
Kommandos diesen Namen beim Disketten-Zugriff.

Werden <argumente> spezifiert, kopiert das Kommando alle Argu-
mente einschliesslich Leerzeichen in den bei DS:81 beginnenden
Speicherbereich und traegt in DS:8@ die Anzahl der kopierten
Zeichen ein. Die Argumente stehen dann dem zu testenden Programm
zur Verfuegung.

Beacht

Sind die ersten beiden <argumente> ebenfalls Dateinamen, erzeugt
das Kommando Dateisteuerbloecke (FCB's) ab DS:SC und DS:6C und
kopiert die Namen in diese Bloecke. Die Dateisteuerbloecke
koennen dann vom zu testenden Programm benutzt werden.

Das N-Kommando behandelt auch <dateiname> als Argument, kopiert
ihn ab DS:81 und erzeugt einen Dateisteuerblock ab 18:50.
Deswegen loescht das Definieren eines neuen Dateinamens fuer die
L- und W-Kommandos vorher angegebene Programmargumente.

Jedes N-Kommando aendert einen oder mehrere der folgenden
Speicherbereiche:

-65-

### SYMDEB #0

Inhalt

Dateisteuerblock fuer Datei 1
Dateisteuerblock fuer Datei 2
Zeichenanzahl

eingegebene Zeichen

Beispiel:

-N test
-D 80 8a
Ab62ı 0080 09 20 74 45 73 74 ZE 65 78 65

7.16. _Ergeffnen_Symboltabelle
Syntanxı
X0 L<tabellenname>!IL<segmentname>I

Das XO-Kommando setzt (eroeffnet) die aktuelle Symboltabelle
und/oder das aktuelle Segment.

Ist <tabellenname> angegeben, eroeffnet SYMDEB die angegebene
Tabelle. <tabellenname> muss der Name (ohne Erweiterung) einer
in der SYMDEB-Kommandozeile angegebenen Symboldatei sein.

<segmentnane> muss der Name eines Segments in der aktuellen Sym-
boltabelle sein. Alle Segmente der Symboltabelle sind natuerlich
verfuegbar, das aktuelle Segment wird aber zuers' nach einem
Symbol durchsucht.

SYMDEB testi.sym test.sym tast.exe
x#
2448 TESTI
2458 DATEN
2662 CODE
13942 TESTI
3952 DATEN
13906 CODEI
-X0 testi!daten
x*
[2448 TEST]
12458 DATEN]
2662 CODE
3942 TEST
3952 DATEN
39D& CODE

he

### SYMDEB ##+*

Zz

Bort-Ausa

Syntaxı
0 <part> <byte>

Das angegebene <byte> wird zum festgelegten <part> (16-Bit-Port-
Adresse) gegeben.

spiel:
-0 28 4

7.18. .EIcace
Syntaxı

Pl=<startadresse>l[<anzahl>]

Das P-Kommando fuehrt die an (startadresse> beginnenden In-
struktionen aus und zeigt dann die aktuellen Werte aller
Speicher und Flags an. Die Anzeige erfolgt im gleichen Format
wie beim R-Kommando.

Ist keine <startadresse> angegeben, wird der aktuelle Inhalt der
Register CS und IP genommen.

Ist <anzahl> spezifiert, fuehrt SYMDEB vor einem Stop die ent-
sprechende Anzahl von Instruktionen aı die Anzeige der ak-
tuellen Register- und Flagwerte erfolgt nach jeder Instruktions-
ausfuehrung.

Beachte:

s PTrace-Kommando (P) wirkt wie das Trace-Kommando (T), ausser
ss es beim Erreichen von Unterprogramm-Aufrufen (call) oder
Software-Interrupts diese bis zur Rueckkehr in das aufrufende
Programm im Echtzeitbetrieb abarbeitet, waehrend das T-Kommando
di Programmzeile ebenfalls schrittweise ausfuehrt.

Aber weder das P- noch das T-Kommando erlauben die schrittweise
Abarbeitung des Interrupts 2ih (Betriebssystem-Funktionsrufe).

-P = druck
AX=B40B BX=BBRS CX=B408 DX=BBIA SP=BIFE BP=BBBD SI=-@B18
DI=9998

-67 -

### SYMDEB

DS=1447 ES=1447 55=1862 C5=1447 IP=B1@B NV UP EI PL NZ NA
PE NC
144718108 3745 MOV BH,45 F 5 s’E'

Es wird die bei der Adresse druck beginnende Instruktion
ausgefuehrt und die nach der Ausfuehrung aktuellen Regis-
terwerte und Flageinstellungen sowie Adresse, Code und

Memonik der naechsten auszufuehrenden Instruktian an-
gezeigt.

7.17. _Beanden
Syntax:

a

Das Q-Kommando beendet SYMDEB und kehrt ‚zum Betriebssystem zu-
ruack.

7.20. .Unlenkung
Syntaxı

tename>

<x<g
> <geraetename>
= <geraetename>
{
>

<geraetename>
<geraetename>
<geraetename>

Die Umlenkungs-Kommandos bewirken, gJass sowohl die SYMDEB-
Kommandoein- und -ausgabe als auch die EIN- und Ausgaben im zu
testenden Programm von dem bzw. auf das als <geraetename> spezi-
#ierte Geraet erfolgen:

Ausgabe
Ein- und Ausgabe

uvaAa

!
ı
j
Eingabe ı
ı
\
{

<geraetename> kann ein beliebiger DCP-Geraetename oder Dateiname
sein. Ein typischer Anwendungsfall der Umlenkungs-Kommandos ist
der Test von Programmen, die viele Bildschirmausgaben besitzen.
50 kann man z.B. die Ausgaben des zu testenden Programmes auf
einen Farbgrafik-Monitor umlenken, waehrend die Kommando-Anzeige
auf einem Schwarz-Weiss-Monitor erfolgt.

ET

### SYMDEB sur

Beachter

Werden die Eingaben auf COM1 oder COM2 umgelenkt, sind die
Tastenkombinationen CONTROL-S (Unterbrechung Kommando) und
CONTROL-C (Abbruch Kommando) unwirksam,

-< aymkdo. txt
Die Kommandoeingabe erfolgt nicht mehr ueber die Tastatur,
sondern von der Datei symkdo.txt. Enthaelt diese Datei eine
Folge von SYMDEB-Kommandos (durch @Dhı tcarriage return))
getrennt, fuehrt SYMDEB diese Kommandos bis zum Dateiende
aus. Die letzten Kommandos in dieser Datei sollten @ oder
<CON sein, , da sonst keine Moeglichkeit besteht, SYMDEB das
Ende des Testlaufes' mitzuteilen.

Zı21. Register
Syntaxı
Rl<registername>CL=I<wert>2J

Das Register-Kommando R zeigt die Inhalte der CPU (Central Pro-
cessing Unit)-Register an und ermoeglicht ihre Aenderung.

Wird ein <registername> angegeben, zeigt das Kommando die Werte
aller Register und Flags und die Instruktion an, deren Adresse
dem Inhalt von CS und IP entspricht.

Das Trace (T)- und das PTrace (P)-Kommando zeigen die Register
im gleichen Format wie das R-Kommando an.

Wird <registername> spezifiert, zeigt das Kommando den aktuellen
Registerwert an und erwartet nach der Anzeige eines Doppel-
Punktes (1) die Eingabe eines neuen Wert Soll der Wert
unveraendert bleiben, muss die ENTER-Taste gedrueckt werden.
Sind <registername> und <wert> angegeben wird der Register-
inhalt auf den spezifierten Wert geaendert.

Als  <registername> kann einer der folgenden Namen angegeben
werden: AX, BX, CX, DX, CS, DS, 85, ES, SP, BP, SI, DI, IP, PC
oder F.

IF und PC bezeichnen das gleiche Register: den Befehlszaehler
Instruction Pointer).

F ist der Name des Flag-Registers. Die anderen Registernamen
entsprechen denen der vom Assembler verwendeten.

Bei Angabe eines ungueltigen Registernamens erfolgt die Aus-
schrift "Bad Register!" durch SYMDEB.

-89-

#0 SYNDEB ##

Um einen .Flag-Wert zu aendern, gibt man den Registernamen F ein
und erhaelt die Anzeige der aktuellen Werte als Name:

ı ı

ı ı

\ '

Ueberlauf (Overflaw) ı ı

Richtung I DN (abwaerts) | UP (aufwaerts)

Interrupt 2 I EI (moeglich)! DI (nicht moeglich)
Vorzeichen (Sign) ING (negativ) | PL (positiv)
Null (Zero) ı ı
Hilfsuebertrag (Auxiliary | !
Carry ) 1 !
Paritaet (Parity) ı ı
Vebertrag (Carry) ! !
{ '

PE (gerade)

PO (ungerade)

Am Ende der Liste zeigt das Kommando ein Minuszeichen (-) an und
die Eingabe der neuen Werte kann erfolgen. Die Werte koennen in
beliebiger Reihenfolge eingegeben werden, Leerzeichen zwischen
ihnen sind nicht erforderlich. Die Eingabe wird durch die ENTER-
Taste beendet. Werden fuer ein Flag zwei Werte eingegeben (z.B.
0V NV), erfolgt die Fehleranzeige "Double Flag!" und bei einer
ungueltigen Wertebezeichnung "Bad Flag!". In beiden Faellen
werden nur die Flagwerte geaendert, die bis zum Fehler einge-
geben wurden.

'n Wert erhaelt BX 008S5h.

-RF

NV UP EI NZ NA PD NE - pecy

-R

Ake1234 2XeBOBS CX=Bl 8 SIeB808

NV UP EI PL
ADD LBX+SII,AL  DSr

Bei der Anzeige des naechsten Befehls wird der dem Ope-
randen entsprechende Speicherwert angezeigt, d.h. der Spei-
cherplatz BX+SI als Offset des DS-Segmentes enthaelt den
Wert AGh.

- 70 -

### SYMDER wu

7.22._Anzeigewechsel
Syntax:
\

Das Anzeigewechsel-Kommando (\) erlaubt den Wechsel der Anzeige
(screen swap) von SYMDEB auf die des zu testenden Programmes.
Durch Betaetigung einer beliebigen Taste wird zur SYMDER-Anzeige
zurueckgekehrt.

Diese Moeglichkeit ist besonders beim Test von anzeigeintensiven
Programmen, zum Beispiel Grafik-Programmen, von Bedeutung.

Das Kommando ist nur wirksam, wenn die /S-Option beim Aufruf von
SYMDER angegeben wurde.

2.23. _Suchen
Syntaxı

S&<bereich> <liste>

Das Such-Kommando (8) durchsucht den als <bereich> angegebenen
Speicherbereich nach den in <liste> angegebenen Werten. Werden
die entsprechenden Werte im Speicher gefunden, erfolgt die An-
zeige ihrer Speicheradres ansonsten wird nichts angezeigt.
<liste> kann eine beliebige Zahl von Bytes enthalten, die durch
ein Leerzeichen oder Komma getrennt sind. Bei mehr als einem
Byte wird der Speicher nach dem Auftreten der angegebenen Byte-
#olge lueckenlos und in gleicher Anordnung durchsucht.

Beispiele:

-8 text 1 100 "Bild"
144710632
144718708

Ab Adresse text werden 256 Bytes (1@@h) nach der
Zeichenfolge "Bild" durchsucht. Die Speicheradressen, an
denen diese Zeichenfolge im durchsuchten Speicherbereich
auftritt, werden angezeigt.

-8 csı108 17f 1a
144710142

Ab CS:0100 werden 128 Byte nach dem Codezeichen IAh durch-
sucht und an Adresse (8:0142 gefunden.

- N1-

### SYMDEB ##*

7.24_Shell_Escane
Syntaxı
!<kommando>]

Das Shell-Escape-Kommando (!) ermoeglicht das Ausfuehren von
COMMAND.COM und DEP-Kommandos innerhalb von SYMDEB. Das Shell-
Kommando ! allein fuehrt COMMAND.COM ohne Argumente aus, die
aktuellen Werte des zu testenden Programmes werden gerettet.
Nach Ausfuehrung der gewuenschten DCF-Kommandos kann mit dem
DEP-Kommando EXIT an die Stelle in SYMDEB nach Eingabe des
Shell-Escape-Kommandos zurueckgekehrt werden.

Zusaetzlich kann ein DCP-Kommando oder der Name eines Programmes
direkt nach der Kommando-Bezeichnung ! angegeben werden. Das
Kommando wird automatisch ausgefuehrt und nach Beenden zu SYMDEB
zurueckgekehrt.

Beachte

Um das Shell-Escape-Kommando benutzen zu koennen, muss das zu
testende Programm den nicht benoetigten Speicherplatz freigeben.
Ein Frogramm kann dies durch den DCP-Funktionsaufruf (INT 21h)
4Ah (Modify Allocate Memory). Damit steht DEP Speicherbereich
zum Laden der neuen Datei COMMAND.COM zur Verfuegung. Das
Gleiche kann durch die /CPARMAXALLOC-Option beim LINK-Lauf
erreicht werden.

Wurde kein Speicherbereich freigegeben, so zeigt SYMDEB durch
die Ausschrift "Not enough memory" an, dass das Shell-Escape-
Kommando nichr ausgefuehrt werden kann.

Der gesamte Text nach der Shell-Escape-Kommandobezeichnung (!)
wird als DCP-Kommandozeile interpretiert.

SYMDEB benutzt zum Abspeichern einer Kopie von CODMAND.COM die
Umgebungs (Environment)-Variable COMSPEC.

ir artestS.*
t/Platte in Laufwerk A hat keinen Namen
Verzeichnis von Ar \WORK

TESTS.CRF 67 18.05.87 7.18
TESTS. ASM s84 18.05.87 8.30
2 Datei (en) 131072 Byte frei

Das interne DCP-Kommando DIR wird ausgefuehrt, seine
Ausgabe erfolgt auf dem Bildschirm und die Steuerung wird
an SYMDEB zurueckgegeben.

-72-

#at SYMDEB

7.29. _Stack_Icace
Syntax:
KL<anzahl >]

Das Stack-Trace-Kommando (K) ermoeglicht die Anzeige der
aktuellen Stack-Struktur. Die erste Anzeigezeile enthaelt den

Namen der aktuellen Prozedur und den Namen der die Prozedur

aufrufenden Prozedur. Die folgenden Zeilen, falls vorhanden,

tracenıden Aufruf. So enthaelt z.B. die naechste Zeile Namen und :

Argumente der die aktuelle Prozedur aufrufenden Prozedur usf.

SYMDEB zeigt die Argumente einer Prozedur nur an, wenn ihre
Anzahl bekannt ist. Das kann explizit durch die Angabe von <an-
zahl> erfolgen, die die Argumentanzahl als Anzahl von Werten
festlegt.

Beachte

Das Stack-Trace-Kommando ist nur bei solchen Assenblerprogrammen
anwendbar, deren Prozedur-Aufruf bestimmten Regeln yenuegt, d.
sind Regeln, die bei hosheren Programmsprachen zur Anwendung
kommen (Parameteruebergabe im Stack). Ein Beispiel zeigt einen
solchen Prozedur-Aufruf: '

push ax 3 2. Argument
push bx 3 1. Argument
call bap ; Aufruf Prozedur
add sp,H ; Ruecksetzen Stackpointer
PROC near
push bp
mov bp
mav an ,tbp+Hl ; Laden 1. Argument
mov bx,[bp+6] ; Laden 2. Argument
pop bp
ret

bep ENDP

r

2
Testı Ai (0802,8801)

-73-

##% SYMDEB #0#

Al wird mit zwei Argumenten, die die aktuellen Werte 2 und
1 besitzen, aufgerufen.

1.26. _Setzen_Synbolwert
Syntax:
Z<symbol> <wert>

Das Z-Kommando setzt die aktuelle Adresse des angegebenen Syn-
bols auf den spezifierten Wert. *

Beispiel:

-Z summe 94

Die Adresse des Symbols summe erhaelt den Wert #Dh.

Zı2Z._Icace °
Syntax:
Tl=<startadresse>lf<anzahl >]

Das Trace-Kommando wirkt wie das PTrace-Kommando (P), nur werden
beim T-Kommando durch CALL aufgerufene Unterprogramme und Inter-
rupts ebenfalls schrittweise abgearbeitet, ausser DLP-Funktions-
rufe (INT 2ih). Das Trace-Kommando benutzt den Hardware-Trace-
Modus des Prozessors, daher koennen auch im ROM (Read-Onl y-Memo-
ry) gespeicherte Instruktionen mit dem Kommando abgearbeitet
werden.

2.28. _Reassenblieren
Syntaxı

UL<bereich>]

Das Reassemblier-Kommando U zeigt die Instruktionen des zu
testenden Programmes im angegebenen Bereich an.

Ist kein <bereich> spezifiert, werden beginnend an der aktuellen
Reassemblier-Adresse acht Instruktionen angezeigt. Die aktuelle
Reassemblier-Adresse ist die Adresse des Bytes, das dem zuletzt
angezeigten Byte des vorhergehenden U-Kommandos unmittelbar
#olgt.

SYMDEB zeigt sowohl den Hexadezimalwert (als Teil der Instruk-

tion) als auch die ASCII-Darstellung (als Kommentar nach einem
Semikolan) von 8-Bit-Direktwert (immediate)-Operanden an.

za

### SYMDEB ###

-U 108 108

144510102 B492 MOV AH,@Z

1445: 0102 B207 MOV DL,87

144510104 CD21 INT 21

1445: 0106 BA4C MOV AH,AC L

144510108 CD21 INT 21

2.22. .Schreiben
Syntax:
We<adresse>L<laufwerk> <satz> <anzahl>1]

Das W-Kommando schreibt den Inhalt eines Speicherbereiches als
Datei oder logischen Satz auf Diskette.

Beim Schreiben als Datei muessen der Name der Datei mit einem N-
Kommando festgelegt worden sein und das Registerpaar BX:CX die
Anzahl der auszugebenden Bytes enthalten.

Die Anfangsadresse des auszugebenden Speicherbereiches wird
explizit als <adresse> angegeben, ansonsten wird (S:100 als
Adresse angenommen, wobei [8 der aktuelle Inhalt des S-
Registers ist.

Erfolgt die, Ausgabe in logischen Saetzen, muessen Adresse,
Laufwerk (Am, B=1, C=2, D=3), Nummer des ersten logischen
Satzes (1- bis 4-stellige Hexadezimalzahl) und Anzahl der
logischen Saetze (1-. bis 4-stellige Hexadezimalzahl) angegeben
werden.

Ab Adresse 20Gh werden 18 Byte (12h) als Datei TEST.COM
auf die sich im Laufwerk B befindliche Diskette geschrie-
ben.

U texti 0 27 2
Der Inhalt des bei Adresse texti beginnenden Speicherbe-

reichs wird in zwei logischen Saetzen ab Satznummer 27h auf
die sich im Laufwerk A befindliche Diskette ‘geschrieben.

-75-

### SYMDEB — ANHANG wur
ANHANG

Iast_ven_Quelleregrannen_nit_SYUDERB

Mit SYMDEB ist es moeglich, in hoeheren Programmiersprachen ge-
schriebene Programme auf Quellprogramm-Ebene zu testen.
Voraussetzung dafuer ist ein Compiler, der die benoetigten
Quellzeilen-Informationen fuer MAPSYM und SYMDEB erzeugen kann.

Man kann die Quellanweisungen eines Programms, den reassemblier-
ten Maschinencode oder eine Kombination aus beiden zur Anzeige
bringen. SYMDEB akzeptiert Quellzeilennummern als Kommando-Argu-
mente fuer die Anzeige und das Aendern von Daten, beim Setzen
von Unterbrechungspunkten und dem schrittweise Abarbeiten der
Programme.

1._Vorbereiten_des_Testes

Steht fuer ein in einer hoeheren Programmiersprache geschriebe-
nes Programm ein zu SYMDEB kompatibler Compiler zur Verfuegung,
erfolgt die Programmentwicklung, verbunden mit der Vorbereitung
des symbolischen Testes, in folgenden Schritten:

a) Uebersetzen des Quellprogramms mit dem Compiler. Kann
der Compiler Informationen ueber die Quellzeilennumnern
in die Objektdatei schreiben, besteht die Moeglichkeit
der Quellzeilen-Anzeige und der Verwendung von Quell-
zeilen als Kommando-Argumente beim spaeteren Test.

b) Erzeugen einer ausfuehrbaren Version des Programmes mit
dem Programmverbinder LINK.

Fuer das symbolische Testen ist die Angabe der /MAP-
Option und fuer die Quellzeilen-Anzeige die /LINENUM-
BERS-Option erforderlich.

LINK programm ,,/MAP/LINE}

©) Erzeugen Symboldatei mit MAPSYM
MAPEYM, programm

d) Start SYMDEB fuer d
Assembler-Programmen.

symbolischen Test wie bei

e) Man beginnt den Test zweckmaessigerweise mit dem G-
Kommando, um die bei hoeheren Programmiersprachen
uebliche Startroutine, die aus der Standard-Bibliothek
dem Programm vorangestellt wird und die Initialisierung
ausfuehrt, abzuarbeiten und zur ersten Prozedur oder
Funktion des eigentlichen Programmes zu gelangen (z.B.
main() bei ©).

ST =

### SYMDEB — ANHANG ###

2. -Zeilennunaern
Syntax:

.+<zahl>I-<zahl>
. [<dateiname?ı Kzahl>
„<symbol >L+<zahl >1-<zahl>]

Eine Zeilennummer ist eine Kombination von Dezimalzahlen, Datei-
namen und Symbolen und bezeichnet eine Textzeile in einem Quell-
programm. Sie beginnt stets mit einem Punkt (.) und kann nur
benutzt werden, wenn der Compiler entsprechende Informationen in
die Objektdatei schreibt. Programme, die mit dem Assembler
(MASM) entwickelt wurden, koennen keine Zeilennummern verwenden.

Die erste Form der Syntaxdarstellunng spezifiert eine relative
Zeilennummer. <zahl> ist ein Offset (in Zeilen) von der
aktuellen Quellzeile zur neuen Zeile, in Vorwaertsrichtung zum
Programmende (+) oder Rueckwaertsrichtung zum Programmanfang
.

Existiert die spezifierte Zeilennummer nicht oder ist keine
aktuelle Zeilennummer vorhanden, so zeigt SYMDEB eine ent-
sprechende Fehlermeldung an.

Die zweite in der Syntaxdarstellung spezifierte Form bezeichnet
eine absolute Zeilennummer. Ist <dateiname> angegeben, wird
angenommen, dass die Zeilennummer in dem Quellprogramm axi-
stiert, dem die Symboldatei mit dem Namen <dateiname> ent-
spricht.

Ist <dateiname> nicht angegeben, bestimmt die aktuelle Instruk-
tionsadresse (die aktuellen Werte der Register CS und IP),
welches Quellprogramm diese Zeile enthaelt.

Existieren <dateiname> oder spezifierte Quellzeilen nicht,
zeigt SYMDEB eine Fehlermeldung an.

Die dritte Form stellt eine symbolische Zeilennummer dar. Das
Symbol kann eine symbolische Adresse (Label) einer Instruktion
oder Prozedur sein. <zahl> bezeichnet einen Offset (in Zeilen)
zur spezifierten Adresse oder zum Prozedurnamen.

Auch hier bringt SYMDER eine Fehlernachricht, wenn Symbol oder
spezifierte Quellzeile nicht existieren.

Beispiele:
“+3 sdritte Zahl nach der aktuellen Zeile
.3 sdritte Zeile im aktuellen Quellprogramm
„materialıS ;dritte Zeile im QAuellprogramm MATERIAL.
“summe jerste Zeile in der Routine summe
„summe+s dritte Zeile in der Routine summe

Ein Symbol wie summe kann also auch zum Spezifieren einer Zei-

- 7-

###* SYMDEB - ANHANG ##*

lennummer verwendet werden. Das Symbol summe ist aequivalent
.summe, aber summe+3 bezeichnet eine Adresse. die 3 Bytes von
summe entfernt liegt, waehrend ‚summet3 eine Quellzeile spe-
zitiert, die 3 Zeilen von summe entfernt ist.

3.__ Speziell
3:1. _Anzeigemodus

Kommandos

Syntaxı
S-I1&1+

Mit diesem Kommando wird festgelegt, wie in den jeweiligen
Kommandos der Instruktionscode angezeigt wird. Wird das Plus-
Zeichen angegeben (+), zeigt SYMDEB die der aktuellen Instruk-
tion entsprechende Quellzeile an. Beim Minus-Zeichen (-) zeigt
SYMDEB den reassemblierten Maschinencode an und beim Ampersand
(%) sowohl Quellzeile als auch den entsprechenden reassenbl ier-
ten Code.

Standardmaessig wird S& angenommen.

Beim Test von Programmen, die mit dem Assembler (MASM) oder
einem nicht kompatiblen Compiler entwickelt wurden, wirken alle
drei Anzeigearten wie S-.

Wurde keine Symboldatei geladen oder die geladene Symboldatei
enthaelt keine Zeilennummer-Informationen, ignoriert SYMDEB
nachfolgend Anforderungen zur Anzeige von Quellzeilen. Nach dem
St-Kommando zeigt SYMDEB Quellzeilen nur an, wenn die durch
CS: IP spezifierte Instruktionsadresse einer Zeilennummer
entspricht.

Beim Reassemblier-Kommando (U) wird nach S- nur der reassem-
blierte Maschinencode angezeigt, bei S+ oder 5% werden‘reassen-
blierter Maschinencode und Quellprogrammzeilen gemischt dar-
gestellt.

Der Anzeigemodus wirkt auch auf das Register (R)-, Trace (T)-
und PTrace (P)-Kommando. Im S+ -Modus verarbeiten die Kommandos
zu einem Zeitpunkt stets eine Quellprogrammzeile, auch wenn mehr
als eine reassemblierte Instruktion dieser Zeile entspricht.

Im 5- -Modus werden die reassemblierten Instruktionen angezeigt,
aber keine Quellprogrammzeilen. Im S%-Modus werden die reassem-
blierten Instruktionen und die Quellprogrammzeilen angezeigt.
Quellprogramnzeilen haben die Form:

<zei lennummer dı<text>
Quellprogrammzeilen werden stets vor den reassemblierten In-

struktionen angezeigt. Muss SYMDER das aktuelle Quellprogramm
wechseln um eine geforderte Zeile anzuzeigen, wird vor der

270

##* SYMDEB — ANHANG ##*

Quellprogrammzeile der Name des neuen Quellprogramns angezeigt.

Wenn SYMDER zum ersten Mal auf ein Quellprogramm zugreifen muss,
sucht es im aktuellen Verzeichnis nach einer Datei mit dem
gleichen Namen wie die Symboldatei. Wird dort keine solche Datei
gefunden, fordert SYMDEB durch die Ausschrift:

Source file name for <dateiname> (cr for none)?

die explizite Eingabe des Quellprogramm-Namens. <dateiname>
ist dabei der Name der Symboldatei. Die Eingabe des Quell-
programm-Namens muss mit der Erweiterung erfolgen. Kann SYMDEB
diese Datei nicht finden, wird ein neuer Name angefordert. Wird
nur die ENTER-Taste bei dieser Eingabe gedrueckt, zeigt SYMDER
statt der kompletten Quellprogrammzeile nur die Zeilennummer an.
Anstelle des Quellprogramm-Namens wird der Name der Symbol-
tabelle angezeigt.

Beispiele:

-8%

-5-
3.2..Anzeige Quellpregramnzeile
Syntax:

Ein einzelner Funkt (.) zeigt die aktuelle Quellprogrammzeile
unabhaengig vom aktuellen Anzeigemodus (S-,5% oder S+) an.

While ti<ENDE)

3.3_Anzeige_Quellprogrann
Syntaxı

V <adresı

Das Kommando zeigt das Quellprogramm ab der angegebenen
<adresse> an. Die Symboldatei muss Zeilennummer-Informationen

-9-

*#* SYMDEB — ANHANG #**

ueber die anzuzeigenden Quellprogrammzeilen enthalten.

Die Anzeige erfolgt unabhaengig vom aktuellen Anzeigemodus.

9 tor (i=Bzi<ENDE,i++)
{

it ketexttid;

12: if (k<20)

13: k+=25

Es werden 8 Quellzeilen beginnend bei Adresse druck ange-
zeigt.

-82-

###+ MAKE Wr

YII._MAKE
4._Einleitung

MAKE automatisiert den Frozess der Wartung von Assemblerprogram-
men und Programmen, die in einer hoeheren Programmiersprache
geschrieben sind. MAKE fuehrt automatisch alle notwendigen
Schritte zum Aktualisieren eines Programmes durch, nachdem eine
oder mehrere Quelldateien geaendert wurden.

Im Gegensatz zu anderen Batchprozess-Programmen vergleicht MAKE
das letzte Aenderungsdatum der zu aktualisierenden Datei (en) mit
dem Aenderungsdatum der davon abgeleiteten Dateien. MAKE fuehrt
nur dann die spezifizierten Schritte aus, wenn die Zieldatei
veraltet ist. Das Assenblieren und Binden zum Beispiel wird bei
aktuellen Dateien nicht ausgefuehrt* Das kann bei Programmen,
die aus vielen Quelldateien bestehen und mehrere Schritte zur
Komplettierung erfordern, viel Zeit sparen.

2. „Auwenden_ven_MAKE

Um mit MAKE zu arbeiten, ist eine MAKE-Beschreibungsdatei zu
erstellen, die alle auszufuehrenden Aufgaben definiert und die
abzuleiteten Dateien festlegt.

Wenn einmal die Beschreibungsdatei existiert, kann MAKE aufgeru-
fen und der Dateiname wie ein Parameter ergaenzt werden. MAKE
liest dann den Inhalt dieser Datei und fuehrt die erforderlichen
Aufgaben aus.

2.1. _Erstellen_einer_MAkE-Beschreibungsdatei

Eine MAKE-Beschreibungsdatei kann mit einem Texteditor erstellt
werden. Sie enthaelt eine oder mehrere zielabhaengige Beschrei-
bungen. Jede Beschreibung hat folgende allgemeine Form:

<zieldatei> : <quelldatei>

<kommando1>
[<kommando2>]

ist der Name der zu aktualierenden Datei.

ist der Name der Datei, von der die Zieldatei
abgeleitet ist.

<komnandas> sind die Namen der ausfuehrbaren Programme oder
der internen Kommandos.

<zieldatei> und <quelldatei> muessen queltige Dateinamen sein.
Ein Ffadname ist anzugeben, wenn sich eine Datei nicht im aktu-
ellen Laufwerk bzw. Verzeichnis befindet.

Es koennen beliebig viele Quelldateien, aber nur eine Zieldatei
angegeben werden. Quelldateinamen muessen durch mindestens ein

-81 -

wet MAKE ae

Leerzeichen voneinander getrennt werden. Sind mehr Quelldateien
notwendig als auf eine Zeile passen, koennen die Namen auf der
naechsten Zeile fortgesetzt werden, vorher ist jedoch die Zeile
mit einen inversen Schraegstrich (\) und einer Zeilenschaltung
abzuschliessen.

Ein Kommando kann eine beliebig gueltige Befehlszeile sein, die
aus einem internen DCP-Kommando oder einer ausfuehrbaren Datei
besteht. Es kann eine beliebige Anzahl von Kommandos angegeben
werden, aber jedes Kommando muss auf einer neuen Zeile beginnen.
Es muss ein TAB vorausgehen oder mindestens ein Leerzeichen. Die
Kommandos werden nur dann ausgefuehrt, wenn seit dem Erstellen
der Zieldatei ein oder mehrere Quelldateien geaendert wurden.

In einer Beschreibungsdatei koennen beliebig viele zielab-
haengige Beschreibungen angegeben werden. Zu beachten ist je-
doch, dass die letzte Zeile in einer Beschreibung von der ersten
Zeile der naechsten durch mindestens eine Leerzeile getrennt
wird.

Das Nummernzeichen (#) ist ein Kommentarzeichen. Alle Zeichen
nach dem Kommentarzeichen auf der gleichen Zeile werden igno-
riert. Erscheinen Kommentare in einem Kommandoabschnitt, muss
das Kommentarzeichen das erste Zeichen auf der Zeile sein (ahne
#uehrende Leerzeichen). Auf anderen Zeilen kann dieses Zeichen
an beliebiger Stelle erscheinen.

Zu beachten istı

Die Anordnung der zielabhaengigen Beschreibungen ist wichtig.
MAKE prueft jede Beschreibung der Reihe nach und entscheidet das
Ausfuehren der spezifizierten Aufgaben vom aktuellen Aenderungs-
datum. Hat ein Kommando in einer Beschreibungsdatei einmal eine
Datei modifiziert, kann MAKE nicht wieder zum vorhergehenden
Stand zurueckkehren.

seieli

test.objı

druck.objı druck.asm
MASM druck,druck,druck,druck

druck.refı druck.ert
CREF druck ‚druck

druck.exe test.obj druck.obj \lib\rech.lib
LINK test+druck ‚druck ‚druck/map, \lib\rechj

druck. symı druck.map #Symboldatei fuer Debugger
#1-Option zum Druck der Informationen
MAPSYM -1 druck.map

Dieses Beispiel zeigt die Schritte, die zum Erstellen von fuenf
Zieldateien notwendig sind. Jede Datei hat mindestens eine
Quelldatei und ein auszufuehrendes Kommando. Die Zielbeschrei-
bungen werden in der Anordnung aufgestellt, in der die Zielda-
teien geschaffen werden. So sind test.obj und druck.ob) vor

- 82 -

### MAKE

druck.exe erstellt worden. Auf der Zeile der Zielbeschreibung
fuer druck.sym steht ein Kommentar. Im Kommandezeilenabschnitt
erscheint er jedoch auf einer separaten Zeile, das Kommentarzei-
chen (#) muss aber das erste Zeichen der Zeile sein.

2.2._Starten_ven_MAKE

MAKE muss mit einer Befehlszeile gestartet werden. Prompts koen-
nen nicht verwendet werden.

Die MAKE-Befehlszeile hat folgende Form:
MAKE [<optionen?] [<makrodefinitionen>] <dateiname>

Die <optionen> werden im Funkt 2.3. beschrieben, die <makrodefi-
nitionen? im Punkt 2.4. Der <dateiname> ist der Name der MAKE-
Beschreibungsdatei .

Eine MAKE-Beschreibungsdatei soll sinnvollerweise den gleichen
Namen (aber ohne Erweiterung) haben wie das Programm, das es
beschreibt. Obwnll beliebige Dateinamen verwendet werden koen-
nen, ist ein Name, der dem Inhalt entspricht, vorzuziehen.

Beim Starten von MAKE wird jede Zielbeschreibung der Reihe nach
geprueft. Ist eine Zieldatei gegenueber der Quelldatei nicht
mehr aktuell oder die Zieldatei existiert nicht, fuehrt MAKE das
oder die angegebenen Kommandos aus. Anderenfalls geht es zur
naechsten Zielbeschreibung ueber.

Findet MAKE eine veraltete abgeleitete Datei, werden die Komman-
dos der zielabhaengigen Beschreibung angezeigt und dann ausge-
fuehrt. Wird die spezifizierte Datei nicht gefunden, zeigt MAKE
eine entsprechende Nachricht an. Ist die fehlende Datei die
Zieldatei, setzt MAKE die Ausfuehrung fort, da diese Datei durch
nachfolgende Befehle erstellt werden kann.

Fehlen Quelldatei oder Befehlsdatei, stoppt MAKE das Ausfuehren
der Beschreibungsdatei. MAKE stoppt auch die Abarbeitung und
zeigt den Exit-Code an, wenn das Kommando einen Fehler meldet.
Beim Ausfuehren eines Kommandos verwendet MAKE die gleiche Umge-
bung wie beim Aufrufen von MAKE. Sao sind auch Variable wie PATH
fuer Kommandos anwendbar.

2.3. _MAKE-Optionen

Die queltigen Optionen des MAKE-Befehles modifizieren sein Funk-
tion wie falgtı

Option I Wirkung '

Diese Option veranlasst MAKE, das letzte Aende-

Datei geprueft wird.

\
\
!
!
ID
j
!
{

ı
'
rungsdatum jeder Datei anzuzeigen, waehrend die |
Ih
j

-85 -

*#% MAKE #8

MAKE ignoriert den Exit-Code (auch Rueckkehr-
oder "errorlevel"-Code genannt). Dieser Code wird

nen Programmen zurueckgegeben. MAKE setzt das
Ausfuehren der naechsten Zeilen der Beschrei-
bungsdatei trotz Fehler fort.

!

ı

!

{

!

I von den in den MAKE-Beschreibungsdatei aufgerufe-
!

ı

!

ji

Bei dieser Option zeigt MAKE die. auszufuehrenden
Kommandos der Beschreibungsdatei an, aber es
fuehrt sie nicht wirklich aus.

‚s

MAKE wird im "silent"-Mode (stummen Modus) ausge-

fuehrt, d.h. die Zeilen der Beschreibungsdatei
werden beim Ausfuehren nicht angezeigt.

Beispiele:
MAKE /N rech

Die Befehle der MAKE-Beschreibungsdatei mit dem Namen rech
werden angezeigt, aber nicht ausgefuehrt.

MAKE /D rech
MAKE wird angewiesen, die Befehle der Datei rech auszufuehren,

das letzte Aenderungsdatum jeder Datei wird waehrend der Prue-
fung angezeigt.

2.4. _Anwenden_von_Makre-Definitionen
Makro-Definitionen lassen das Verbinden eines symbolischen Na-
mens mit einem Teilwert zu. Durch Verwenden von Makro-Definitio-
nen koennen die in einer Beschreibungsdatei verwendeten Werte
geaendert werden, ohne dass jeder Zeile ein individueller Wert
zugewiesen werden muss.
Form einer Makro-Definition:

<name>=<wert>
Anwenden der festgelegten Makro-Definition:

8(<name>)
Kommt $(<name>) in einer Beschreibungsdatei vor, wird der spezi-

#izierte Wert eingesetzt. <name> wird in Grossbuchstaben gewan-

-84 -

### MAKE wer

delt, so sind test und TEST gleichbedeutend. Wird ein Makronane
definiert aber kein <wert> angegeben, nimmt MAKE eine Null-
Zeichenkette als <wert> an.

Makro-Definitionen koennen in der MAKE-Beschreibungsdatei oder
in der MAKE-Befehlszeile angegeben werden. <name> gilt auch als
definiert, wenn er eine Definition in der aktuellen Umgebung
hat. Wird beispielsweise die Variable PATH in der aktuellen
Umgebung definiert, werden die Ereignisse der S(PATH) in der
Beschreibungsdatei durch den PATH-Wert ersetzt. k
In der MAKE-Beschreibungsdatei muss jede Makro-Definition auf
einer separaten Zeile stehen. Leerstellen (Tab- und Leerzeichen)
zwischen <name> und dem Gleichheitszeichen (=), oder zwischen dem
= und <«wert> werden ignoriert. Andere Leerstellen werden als
Teil des <wert> betrachtet. Enthaelt eine Makro-Definition auf
einer Befehlszeile Leerstellen, ist die gesamte Definition in
Anfuehrungsstriche (") einzuschliessen.

Wird der gleiche Name an mehreren Stellen definiert, ist folgen-
de Rangordnung queltig:

1. Befehlszeilen-Definition
2. Dateibeschreibungsdefinition
3. Umgebungsdefinition

Beispiel:

bapnzei
Puf=/P63

®(bsp) .objı Btbsp) .anm
MAEM S(bap) Stpuf) ‚Bibap) ‚B(bap) ‚S(bep)

(bsp).obj \lib\math.1ib

Bibap).exaı
‘bap) ‚S(bsp) /map,\lib\math

LINK S(bap)

Die MAKE-Beschreibungsdatei zeigt Makro-Definitionen fuer die
Namen bsp und puf. MAKE ersetzt jedes vorhandene $(bsp) mit zei.
Folgender Befehl kann mit der program genannten Beschreibungsda-
tei eingegeben werden:

MAKE bep=neu program

Diese Befehlszeile macht die Definition von bsp in der Beschrei-
bungsdatei ungueltig, neu wird anstelle von zei assembliert und
gebunden.

Soll nicht die 63K-Puffergroesse, die durch den Makro puf in der
MAKE-Beschreibung spezifiziert wurde, sondern der MASM-Standard-
puffer von 32K verwendet werden, kann MAKE mit folgender Be-
fehlszeile gestartet werden:

MAKE puf= program

Wird der Wert fuer puf weggelassen, nimmt MAKE eine Null-Zei-
chenkette an. Gibt man jedoch die Null-Zeichenkette in der Be
fehlzeile, die Vorrang vor der Definition in der Beschreibungs-
datei hat, an, wird puf zu einer Null-Zeichenkette. In der MASM-
Befehlszeile wird keine Option weitergegeben.

Zain

we MAKE Me

2.9. _Verschaehtelung_von_Makro-Definitionen

Makro-Definitionen koennen verschachtelt werden, d.h. eine Mak-
ro-Definition kann andere Makro-Definitionen enthalten.

Beispiel:
SUM=S (ABUM) \math.1ib SCASUM) \zeich.lib

MAKE kann mit folgender Befehlszeile gestartet werden:
MAKE ABUM=dı \lib

Jeder Makro SUM wird erweitert zu:
di \lib\math.1ib dr \lib\zeich.lib

Endlose wiederkehrende Makros sind zu vermeiden wie z.B.:
A=8(B)

B=8(C)
c=6 (A)

2:@._Anwendung_spezieller_Makcos

MAKE erkennt drei spezielle Makronamen und substituiert automa-
tisch fuer jeden einen Wert.

' |! Name | Substituierter Wert j

Is=un=2 |nunnnsnnnsneeonnenmennnnnuunnunnennnn

1 8% I Basisname Teil des Zieles (ohne Erweiterung) |
! ! !
1 8@ 1 Kompletter Zielname \
\ ! !
1 8%* I Komplette Liste der Abhaengigkeiten '
\ ' \

Diese Makronamen koennen in den Beschreibungsdateien verwendet
werden.

liste.exer listi.obj list2.obj list3.ob3
link S#+, 84;
mapsym 8%*

Dieses Beispiel ist dem folgenden aequi valent:

list: eı listi.obj list2.obj list3.0bj
link listi.obj list2.obj list3.obj, liste.exe;

mapsym liste

=

### MAKE

2:7. _Standard-Regeln
MAKE gestattet es, Standardregeln zu erstellen, die Kommandos
fuer zielabhaengige Beschreibungen dann spezifizieren, wenn in
der MAKE-Beschreibungsdatei explizit kein Kommando existiert.
Eine Standardregel ist ein Weg, MAKE anzuweisen, wie eine Datei
mit einem Typ einer Erweiterung aus einer Datei mit dem gleichen
Basisnamen aber einer anderen Dateierweiterung zu erstellen ist.
Soll zum Beispiel eine Regel zum Erstellen von .OBJ-Dateien aus
„ASM-Dateien definiert werden, muessen die aktuellen Kommandos
in der Beschreibungsdatei nicht fuer jede zielabhaengige Be-
schreibung wiederholt werden. Standardregeln haben folgende
Formt
»<quellerweiterung?.<zielerweiterung>:
<kommandoi>
L<Kommando2>]

Fuer Zeilen, die kein bestimmtes Kommando enthalten, sucht MAKE
nach einer Standardregel, die beiden entspricht, der <zielerwei-
terung> und der <quellerweiterung>. MAKE prueft zuerst die Re-
geln in der aktuellen Beschreibungsdatei. Wird eine solche Regel
gefunden, wandelt MAKE die gegebenen Kommandos um.

Beispiels

‚asm.objt
MASM S#.aum, ,;

progi.objt pragi.

prog2.objı prog2.asm
MASM prog2.aumy

In der ersten Zeile wurde eine ableitbare Regel definiert. Der
Dateiname wird durch den Spezialmakroname $* spezifiziert, so
dass ein beliebiger Basisname verwendet werden kann.

Trifft  MAKE auf Ableitungen zu den Dateien prog.asm und
pragi.obj3 wird zuerst nach Kommandos der naechsten Zeile ge-
sucht, Werden keine gefunden, sucht MAKE nach einer Regel, die
verwendet werden kann und findet die definierte Regel in der
ersten Zeile der Beschreibungsdatei. MAKE wendet die Regel an,
inden es beim Ausfuehren des Kommandos den Makro $* durch progi
ersetzt.

MASM progi.asm, ,3
MAKE erreicht danach die Abhaengigkeiten zu prog2-Dateien, es

sucht nicht nach einer Ableit-Regel, da ein Kommando fuer diese
zielabhaengige Beschreibung explizit festgelegt wurde.

-87 -

“##* MAKE se

3..Beispiel_fuer_das_Pflegen_seines_Pregrann:

MAKE ist speziell fuer in Entwicklung befindliche Programme
anwendbar. Mit Hilfe von MAKE kann ein geaendertes Programm auf
schnelle Art und Weise neu erstellt werden.

Beispielsweise sei test.asm ein Testprogramn, das zur Fehlersu-
che der Routine math.lib in einer Bibliothek verwendet werden
soll. Der Zweck des test.asm ist es, eine oder mehrere Routinen
in der Bibliothek aufzurufen, um das Zusammenwirken zu untersu-
chen. Jedesmal wird test.asm geaendert, assembliert, eine Cross-
Referenz-Liste erstellt, die assemblierte Datei mit Hilfe der
Bibliothek gebunden und schliesslich eine Symboldatei erstellt,
die SYMDEB verwenden kann.

Die folgende zielabhaengige Beschreibung mit dem Namen test
#uehrt diese Aufgaben aus:

test.obJı test.asm
MASM test ,test,test,test

test.rafı
CREF t

test.axeı test.obj \lib\math.lib

t,test/map,\lib\math -

t.map
t.map

e Zeilen definieren die Schritte, die zum Erstellen der vier
Zieldateien (test.obj, test.ref, test.exe und test.sym) ausge-
#uehrt werden. Jede Datei hat mindestens eine Quelldatei und ein
Kommando. Die zielabhaengigen Beschreibungen werden in der Rei-
henfolge angegeben, in der die Zieldateien erstellt werden. 50
wird test.sym von test.map (durch LINK erstellt), test.exe von
test.ob5 (durch MASM erstellt) und test.ref von test.crf (von
MASM erstellt) abgeleitet.
Sind die Beschreibungsdatei und test.asm mit einem Texteditor
erfasst, kann MAKE zum Erstellen aller anderen notwendigen Da-
teien aufgerufen werden.

Die Kommandozeile hat folgende Forms

MAKE test
MAKE fuehrt folgende Schritte aus:
1. MAKE vergleicht das Aenderungsdatum von test.asm mit dem von
test.obj. Ist test.obj nicht aktuell oder existiert nicht,
fuehrt MAKE das folgende Kommando aus:

MABM test,t

t,test,test

Anderenfalls geht es zur naechsten Zielbeschreibung.

-88 -

#*e# MAKE Wr

2. MAKE vergleicht das Datum von test.ref mit dem von test.crf.
Ist test.ref nicht mehr aktuell, wird folgendes Kommando
ausgefuehr‘

CREF tı

t,test

3. MAKE vergleicht test.exe mit dem Datum von test.obj und di
Bibliotheksdatei math.lib. Ist test.exe gegenueber den ande-
ren Dateien nicht mehr aktuell, #fuehrt MAKE das folgende
Kommando aus:

LINK test ,test,test/map, \lib\math.1ib

4. MAKE vergleicht das Datum von test.sym mit dem von test.map.
Ist test.sym nicht aktuell, fuehrt MAKE das Kommando aus:

MAPSYM /L test.map

Zu Beginn, wenn test.asm erstellt wurde, fuehrt MAKE alle Kom-
mandos aus, da keine der Zieldateien existiert. Ruft man MAKE
erneut auf ohne eine der Quelldateien zu veraendern, werden alle
Kommandos uebersprungen. Wird nur die Bibliotheksdatei ge-
aendert, #fuehrt MAKE das LINK-Kommando aus, da test.exe nun in
seiner Beziehung zu math.lib nicht mehr aktuell ist. Es wird
auch MAFSYM ausgefuehrt, weil test.map durch LINK neu erstellt
wurde.

4..Eahleranzeigen

Die meisten von MAKE gemeldeten Fehleranzeigen haben folgend:
Format:
<dateiname> (<zeilennummar>)ı <meldung>

<dateiname> ist die MAKE-Beschreibungsdatei und <zeilennumner >
die Zeile, in der der Fehler auftrat. Ereignet sich ein Fehler,
nachdem MAKE das Lesen der Datei beendet hat, wird <zeilennum-
mer> als "i" angezeigt, selbst wenn das nicht die richtige
Zeilennummen ist. <meldung> ist eine der Fehleranzeigen, die
nachfolgend aufgefuehrt sind:

exec not available on DEP 1.x
Ungueltige Betriebssystenversion.

expansion too big
Eine Zeile mit Makros ist laenger als 512 Bytes. Die
MAKE-Datei ist so zu schreiben, dass zwei kurze statt einer
langen Zeile verwendet werden.

line too long
Eine Zeile in der MAKE-Datei ist laenger als 128 Zeichen.
Die MAKE-Datei ist so zu schreiben, dass zwei kurze Zeilen
statt einer langen verwendet werden.

-89-

### MAKE

makeı <befehl> - error <code>
Eines der in der MAKE-Datei aufgerufe Programme oder
Befehle wurde nicht korrekt ausgefuehrt. MAKE beendet den
Befehl und zeigt ihn und den Fehlercode, der zum Abbruch
fuehrte, an.

makeı colon missing in <dateiname>
In der zielabhangigen Zeile fehlt ein Doppelpunkt, der die
Trennung zwischen Ziel und Quelle angibt. MAKE erwartet
nach einer zielabhaengigen Zeile eine Leerzeile.

makeı dependent <dateiname> does not exist,

target <dateiname> not built
MAKE konnte nicht fortgesetzt werden, weil die erforderli-
che Quelldatei nicht existiert. Es ist abzusichern, dass
alle bezeichneten Dateien auch vorhanden sind und dass sie
in der MAKE-Beschreibungsdatei richtig bezeichnet sind.

make: infinitely recursive macro
Eine endlose Kette von Makros wurde definiert. Zum Beispiel
A=5(B)
B=8(C)
c=s(A).

make: multiple sources
Eine Standardregel wurde mehrmals definiert.

make: out of memory
MAKE befindet sich beim Verarbeiten der MAKE-Datei ausser-
halb des Speichers. Der Bereich der MAKE-Datei ist durch
Umorganisieren oder Teilen zu reduzieren.

make: out of space
MAKE befindet sich beim Verarbeiten der MAKE-Datei ausser-
halb des Speichers. Der Bereich der MAKE-Datei ist durch
Umorganisieren oder Teilen zu reduzieren.

make: syntax error
In der MAKE-Datei befindet sich eine Zeile, die mit einen
Gleichheitszeichen (=) beginnt.

make: target does not exist <dateinam
Dies ist keine Fehlermeldung; es wird gewarnt, dass die
Zieldatei nicht existiert. MAKE fuehrt die in der Ziel/
Quellbeschreibung angegebenen Befehle aus. Die Zieldatei
kann durch nachfolgende Befehle der MAKE-Beschreibungsdatei
erstellt werden.

stack overflow
Wiederkehrende Makros haben allen verfuegbaren Speicher
belegt. Die verschachtelten Makros sind zu reduzieren.

usuage: make [L/nI D/d] L/il [L/sI Iname=value ...] file

MAKE wurde nicht korrekt aufgerufen. Die Befehlszeile ist
erneut in der angezeigten Syntax einzugeben.

- 98 -

### MAKE

m

Er

Der Exit-Code, auch "errorlevel"-Code’genannt, kann mit Hilfe
von Batch-Dateien abgefragt werden (siehe "Anleitung fuer den
Bediener" 14. Stapelverarbeitung). Bei fehlerhafter Abarbeitung
van MAKE wird der Code 1 gesetzt, es erfolgt eine entsprechende

Anzeige.

\ ı
I Code | Bedeutung !
|eueneunn | unsemnuemen: !
1,0 I kein Fehler \
! \ !
[ae : I, beliebiger MAKE-Fehler \
{ \

- 91 -

720329 III/29/1 5.000 Kv 1933/87

1.62. 548311.6.D

## Notes

- 自動収集された未処理ノート。notes/ フォルダへの統合前に内容と出典を確認する。
