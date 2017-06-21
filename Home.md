# Einleitung
Im Zuge der Projektarbeit soll eine Software erstellt werden, die Kameraeingaben eines Schachspiels auf einem Raspberry Pi verarbeitet und dann dem Spielstand entsprechende Zugvorschläge ausgibt.

## Zur Verfügung gestellte Materialien
Die Macio GmbH stellte folgende Materialien für die Durchführung des Projektes zur Verfügung.
* Raspberry Pi 3 – Model B
* Raspberry Pi Universal Power Supply 2.5A, 5.1V Mirco USB B 1,5m Kabel
* Pre Installed Raspbian
* Gehäuse für den Raspberry
* HDMI-Kabel
* LifeCam HD3000 von Microsoft 

# Terminplan
| Datum         | Thema         |
| ------------- |:-------------:|
| 13.03.2017    | Vorbesprechung |
| 28.03.2017    | Kick-Off     |
| 19.04.2017    | Analyse    |
| 10.05.2017    | Entwurf |
| 30.05.2017    | Implementierung / Test|
| 21.06.2017    | Ergebnisse |
| 19.07.2017    | Präsentation|

# Analyse

## Zur Verfügung gestellte Materialien
Für die Projektarbeit wird von der Firma Macio die Hardware und ein Repository zur Verfügung gestellt. Zur Hardware gehören ein Raspberry Pi, eine Kamera für die Bilderkennung und pro Teammitglied ein Schachbrett. Das zur Verfügung gestellte Repository befindet sich auf Github und gehört der Firma Macio. 

## Entwicklungsanforderungen
In der Analysephase haben wir uns dazu entschieden, dass das Projekt in C++ geschrieben werden soll. Für die Bilderkennung auf dem RaspberryPi soll  unter anderem die OpenSource Bibliothek OpenCV verwendet werden. Die Bilderkennung soll das Schachbrett aus einer zunächst fixen Position unter festen Lichtverhältnissen erkennen. Hierzu besteht bereits ein erster Prototyp mit einer Simulation am Computer. Für die Dokumentation soll Doxygen verwendet werden. Desweitern soll während der Projektarbeit mit cmake gearbeitet werden und ein entsprechendes Buildscript bereit gestellt werden. Desweiteren sollen alle Ausgaben des Programmes zunächst nur auf der Konsole dargestellt werden. Mögliche Zugvorschläge oder Weitere Visualisierungen sollen Xboard von Gnu verwenden. Insbesondere ist hierbei das Chess Engine Communication Protocol (CECP) interessant. Dieses Protokoll kann dafür verwendet werden Zugvorschläge von einem externen Server zu beziehen.

## Komponenten
Im Verlauf der Analyse konnten wir folgende Komponenten des Projekts ausmachen.
* Computer Vision
  *  Komponente für die Eingaben und Verarbeitung der Kameraeingaben
* Schachserver
  *  Komponente zur internen Repräsentation des Schachbrettes auf Basis der Bilderkennung
* Zugvorschlagsserver
  *  Externen Server der über Xboard Zugevorschläge zum momentanen Spielstand macht
* Visualisierung
  *  Veranschaulichung des Momentanen Spielstandes inklusive Zugvorschläge
     *  Konsole
     *  UI Ebene, die den aktuellen Spielstand auf der XBoard Ui anzeigt, inklusive Zugvorschläge (optional)
     *  UI Ebene, die das Kamerabild inklusive eingeblendeter Zugvorschläge wieder gibt (optional)

Für die Kommunikation zwischen den einzelnen Komponenten scheint sich ein MessageBroker in der Art von RabbitMQ oder ROS (Robot Operating System) anzubieten.

# Entwurf
Während der Entwurfsphase wurde entschieden, die in der Analyse festgestellten Komponenten weitgehend zu erhalten.  Hinzugekommen ist noch ein weiteres Modul zum Loggen. Desweiteren wurde Clion als Entwicklungsumgebung und Git zur Versionsverwaltung festgelegt.

## Architektur
Die einzelnen Module existieren unabhängig  voneinander und sind über einen Message Broker (RabbitMQ) mit einander verbunden. Dadurch wird erreicht, dass einzelne Module ausgetauscht werden können, ohne dass die anderen Module geändert werden müssen. Um sicherzustellen, dass diese Eigenschaft erhalten bleibt wurden die einzelnen Schnittstellen zwischen den Modulen vordefiniert.
![](http://i.imgur.com/BuSyghv.png)

## Übergreifende Bibliothek
Damit einige Klassen nicht doppelt implementiert werden müssen gibt es eine Statische Bibliothek, welche die gemeinsamen Klassen aller Module (ChessBoard, RabbitMQ API usw.) enthält. 

### Modul ChessAREye
Bei dem Modul ChessAREye handelt es sich um die Komponente, die die Bilderkennung realisiert. Sie wertet die von der Kamera aufgenommenen Bilder mit Hilfe von OpenCV aus um das Schachbrett und die aktuelle Figuren-Konfiguration zu erkennen. Dazu werden Linien im Bild gesucht und deren Schnittpunkte berechnet, woraus Rechtecke erstellt werden. Ziel ist es, das ganze Schachbrett als Rechteck zu erkennen um dann mit Hilfe einer perfektivischen Transformation ggf. vorhandene Rotationen der Kamera zu korrigieren. Dadurch liegt das Bild vom Schachbrett in einer exakten Vogelperspektive vor, was das finden einzelner Schach-Felder sehr vereinfacht. Jedes Feld wird dann einzeln betrachtet und mit Hilfe eines Klassifikators (vermutlich mit einem Machine Learning Ansatz) Figuren und leere Felder erkannt. Mit allen erkannten Figuren ist damit auch die aktuelle Schach-Konfiguration bekannt. Evtl. vorhandene Fehler (Figuren gar nicht erkannt, Felder nicht erkannt) müssen interpoliert werden.

### Modul ChessARController
Der ChessARController speichert den aktuellen  Spielstand und nimmt eine Vermittelnde Rolle zwischen den einzelnen Modulen ein. Er nimmt Nachrichten des Moduls ChessAREye entgegen und parst die Nachricht um daraus eine aktuelle Darstellung des Spielbrettes zu generieren. Diese wird dann genutzt um bei einer festgestellten Änderung Zugvorschläge vom Zugvorschlagsserver zu erfragen und eine neue Darstellung auf der GUI zu erzeugen.

### Modul Zugvorschlagsserver 
Das Modul Zugvorschlagsserver ist eine Externe Komponente. Diese Komponente kann beliebig ausgetauscht werden. Die einzigen Anforderungen sind, dass der Server das CECP Protokoll verwendet und Zugvorschläge bereitstellen kann. 

### Modul GUI
Das Modul GUI dient dazu alle bekannten Informationen auszugeben. Das schließt den aktuellen Aufbau des Spielbrettes  und den aktuellen Zugvorschlag mit ein.  

### Modul Log
Bei dem Log handelt es sich um eine Textdatei,welche aus dem ChessARController heraus erstellt wird.  Es werden der Aktuelle Spieler und der Brettzustand gespeichert um ein Spiel wieder herstellen zu können.

### Schnittstelle ChessAREye mit ChessARController
Die Kommunikation zwischen dem Modul ChessAREye und dem ChessARController funktioniert über Channel. Dazu wird der Message Broker RabbitMQ verwendet. ChessAREye publiziert über einen Channel das aktuell erkannte Schachbrett als JASON String.  In diesem JASON wird der aktuelle Spielaufbau in der [FEN Notation](https://de.wikipedia.org/wiki/Forsyth-Edwards-Notation) und einem zugehörigen Hashwert gespeichert. Als Hash-Funktion wird das [Zobrist Hashing](https://en.wikipedia.org/wiki/Zobrist_hashing) verwendet. 
Der ChessARController abonniert diesen Channel und liest alle empfangenen Nachrichten ein. Dabei speichert er immer den letzten Hashwert und verwirft Nachrichten mit identischem  Hashwert. Nur dann wenn der Hashwert sich ändert wird die komplette Nachricht ausgelesen und weiterverarbeitet.

### Schnittstelle ChessARController mit dem Zugvorschlagsserver 
Der ChessARController fordert über das CECP Protokoll einen Zugvorschlag vom Zugvorschlagsserver an. 

### Schnittstelle ChessARController mit GUI
Der ChessARController überliefert den aktuellen Status des Spiels über eine CECP Nachricht an die Ausgabe.  Das Modul GUI liefert keine Antwort zurück.  

### Schnittstelle ChessARController mit Log
Das Logging erfolgt innerhalb des ChessARControllers. Dabei handelt es sich um einen Stringstream in eine Textdatei. 

# Implementierung der Module
In der Implementierungsphase wurden alle grundlegenden Module in ihrer Grundfunktionalität erfolgreich umgesetzt. So steht am Ende dieser Phase ein erster Prototyp, der eben diese Funktionalitäten abdeckt.
Ein wichtiger Aspekt war die sprechende Benennung der Variablen, Methoden, Klassen und Channel. So werden zum Beispiel RabbitMQ-Channel zwischen verschiedenen Komponenten wie folgt im Camelcase benannt ControllerToGui oder  ('Sendende-Komponente To (zu Deutsch: nach) Empfangende-Komponente').
Neben der Implementierung der allerersten Version werden in diesem Kapitel auch die Stellen des Programmes aufgezeigt, die in Zukunft weiter Ausbau fähig sind. Außerdem werden eventuelle Risiken und neue Fragestellungen aufgestellt, die es bei der weiteren Entwicklung zu berücksichtigen gilt.

## Umsetzung  der übergreifenden Bibliothek (SharedLib)
Die Statische Bibliothek wurde gemäß des Konzeptes umgesetzt. Sie enhält neben Schach spezifischen Klassen auch Klassen die die Vorarbeit für die RabbitMQ-Kommunikation zwischen den einzelnen Modulen kapselt. 

### Schach spezifische Klassen
#### Chessboard
Ist die Klasse, mit der sich ein Schachbrett darstellen lässt. Sie verfügt über mehrere Konstruktoren, damit das Spielbrett auf unterschiedliche Arten initialisiert werden kann.
* Ein Default Konstruktor, der es ermöglicht alle Werte und vorallem das FeldArray nach Bedarf zu setzen.
* Ein Konstruktor, der einen FEN String als Parameter benötigt und diesen Ensprechend in eine fertige Konfiguration umwandelt.
* Ein Konstruktor, mit dem man alle Werte Manuell setzen kann.

Ansonsten verfügt diese Klasse über eine `toString`-Methode, mit der sich ein passender FEN-String zu dem Brett generieren lässt.

#### Die Zobrist- Klasse
[Zobrist Hashing](https://en.wikipedia.org/wiki/Zobrist_hashing) erlaubt es eine Schachbrett Konfiguration in einer 64-Bit Zahl darzustellen. Dabei werden vordefinierte Hash Werte für jede Figur auf jeder Position verwendet. Diese Hashwerte werden [Zobrist Schlüssel Werte](  https://github.com/albertoruibal/carballo/blob/master/core/src/main/java/com/alonsoruibal/chess/hash/ZobristKey.java) genannt. Der Zobrist HAsh wird aus diesen Schlüsselwerten mit XOR-Operationen  aus einem FEN-String erzeugt. 

## Umsetzung des Moduls GUI
Das Modul der GUI ist Momentan als eigenes Teilprojekt umgesetzt. Es handelt sich dabei um eine Klasse die an einer RabbitMQ Schnittstelle mit dem ChessArController verbunden ist. Der Entsprechende Channel wird über einen Provider, einen Port sowie einen Namen eindeutig identifiziert. 
In der aktuellen Version findet die Ausgabe des Spielstatuses noch auf der Konsole statt. Die Ausgabe findet in einer PrettyPrinter Methode 'printBoard' statt. Bei der Erstellung dieser Funktion wurde vor allem darauf geachtet, dass die Schachbrett Konventionen eingehalten sind. Das Lesen des Schachbrettes soll durch die entsprechende Benennung der Spalten mit Buchstaben und der Zeilen mit Zahlen erleichtert werden. Außerdem wird es einem potentiellen Nutzer so leichter fallen einen Zugvorschlag zu interpretieren. 
Durch die Art der Buchstaben innerhalb des Schachbrettes werden die Figuren des schwarzen Spielers (Kleinbuchstaben) von denen des weißen Spielers (Großbuchstaben) unterschieden. 
Zusammen mit dem Spielbrett werden auch der Spieler der gerade an der Reihe ist und ein Zugvorschlag ausgegeben. 

Die Guikomponente erhält ihre Eingaben nur durch die Verbindung zum ChessArController. Somit ist die Ausgabe nur eine Digitalisierung des realen Schachbrettes. 

`--------------- This is a test output---------------`

 `############  Current game status is:  ############`

`rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1 bestmove a2a3 ponder (none)\012`

               A   B   C   D   E   F   G   H
         8   | r | n | b | q | k | b | n | r |
             ---------------------------------
         7   | p | p | p | p | p | p | p | p | 
             ---------------------------------
         6   | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
             ---------------------------------
         5   | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
             ---------------------------------
         4   | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 
             ---------------------------------
         3   | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 
             ---------------------------------
         2   | P | P | P | P | P | P | P | P | 
             ---------------------------------
         1   | R | N | B | Q | K | B | N | R | 

`Current player to move is:  WHITE `

`Next recommened move is:  a2a3 `


Die Beispiel Ausgabe ist in diesem Fall wie folgt zu interpretieren:
In der dritten Zeile sieht man die Nachricht, die die GUI-Komponente erhält, eine Spielbrettkonfiguration und eine UCI Ausgabe mit dem nächstmöglichen Zug. 
Dannach folgt die leserlich Aubereitete Version des Spielbrettes und der Spieler, der als nächstes An der Reihe ist. Der Zugforschlag `a2a3` bedeutet, dass der Spieler mit der Farbe Weiß überlegen sollte seine Figur auf dem Feld A2 auf das Feld A3 zu setzen. 

### Ausblicke in die Zukunft
Auf Lange Sicht wäre es von Interesse die Konsolenausgabe durch eine richtige Grafische Benutzeroberfläche anzustreben. Dabei würde es sich anbieten Die eingehende Nachricht in UCI-Mitteilungen oder wahlweise CECP-Mitteilungen umzuwandeln. Dabei wäre es empfehlenswert sich auf das UCI-Protokoll festzulegen, da es sich bei diesem Protokoll um ein neueres handelt, welches von den meisten bestehenden Grafischenoberflächen verstanden wird und ebenso für den Meschen leicht zu lesen ist. Dazu müsste auch überprüft werden auf welche Art und Weise die grafischen Oberflächen genau auf die Ausgaben von Chess Engines zugreifen.


## Umsetzung des Moduls ChessArController
In der momentanen Umsetzung ist der Controller vor allem eine Komponente, die den Informationsfluss verwaltet. Konkret bedeutet das, dass der Controller mit  drei anderen Komponenten kommuniziert. Das sind zum einen die Computervision-Komponente chessEye und zum anderen die Ausgabe-Komponente chessGui und eine externe ChessEngine, die als KI verwendet wird. Die Kommunikation mit den internen Komponenten läuft dabei über RabbitMQ Channel.
* Channel von der Computervision-Komponente zum Controller
  * Name: `EyeToController`
  * Übermittelt einen fen String von der ComputerVision zum Controller. Dieser String muss nur eine korrekte Feldkonfirguration beinhalten. Die Restliche Logik. Erkennen von Rochaden, Schlagen im vorrüber Gehen wird vom Controller berechnet. 
*  Channel vom Controller zur Gui-Komponente
   * Name: `ControllerToGui`
   * Übermittelt einen String, der sich aus der aktuellen Spielbrettkonfiguration und einem Zugforschlag zusammensetzt.
     * `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1 bestmove a2a3 ponder (none)\012`
### ChessEngineCommunicator
Die Klasse ChessEnigeCommunicator kapselt die Kommunikation zu der ChessEngine, die als KI verwendet wird. 
Die Kommunikation erfolgt über Inter Process Communication. Sie dient dazu einen Zugvorschlag  für die aktuelle Spielsituation zu bekommen. Dabei wird in der aktuellen Version der Software die Stockfish Engine als Kindprozess des Controllers gestartet und bekommt dabei kurzes Skript aus UCI- Befehlen mit.

    `std::string cmd = "stockfish << EOF\n";`

    `cmd += "setoption name Hash value 128\n";`

    `cmd += "setoption name threads value 1\n";`

    `cmd += "setoption name Contempt Factor value 50\n";`

    `cmd += "position fen ";`

    `cmd += fen;`

    `cmd += "\n";`

    `cmd += "go depth 4\n";`

    `cmd += "EOF";`


In diesem Skript wird Stockfish dazu veranlasst einen besten Zug bis zu einer Berechnungstiefe von vier zu berechnen. Die Berechnungstiefe wird deswegen begrenzt, da der Aufwand für eine solche Berechnung mit größer werdender Tiefe exponentiell steigt, entsprechend würde sich die Komplexität auch auf die Berechnungsdauer auswirken.  

### main
Der Ablauf im Controller sieht wie folgt aus zunächst werden alle notwendigen Werte vorinitialisiert. In einer Endlosschleife wird dann auf eine neue Eingabe von der ComputerVision gewartet. Dabei blockiert der Receiver solange bis er eine neue Nachricht vom `EyeToController`-Channel erhält. Diese Nachricht wird dann über einen `Zobrist`-Hash mit dem aktuellen Spielbrett verglichen und verworfen, wenn es sich dabei um das Gleiche handelt. Wichtig zu Beachten bei diesem Zobrist Hash ist, dass der für den Zobrist verwendete FEN-String nur eine konkrete Brett darstellung beinhaltet, da das Computer Vision Modul keine Schachlogik erkennt. Entsprechend darf der Zobrist Hash nicht neu berechnet werden, wenn die Schachlogik auf das neu erkannte Spielbrett angewendet worden ist. Wird das trotzdem getan, wird in jeder eingehenden Nachricht ein neuer Zug erkannt. 

Dann muss der aktuelle Spieler bestimmt werden. Das wird so umgesetzt, dass bei Erkennen der Startkonfiguration Weiß als aktueller Spieler gesetzt wird. Bei jeder neu erkannten Spielbrett Konfiguration wird der Spieler angepasst und bei jedem zweiten Mal der Halbzug um eins erhöht. 
Im folgenden werden dann neben der Aufstellung und dem Spieler noch die Werte wie ganzer Zug Rochaderchte etc berechnet. Diese Werte und Rechte werden dann auch dem Spielbrett-Objekt entsprechend gesetzt, damit ein korrekter FEN-String aus dem Brett erzeugt werden kann.
Erst wenn das neue Spielbrett fertig konfiguriert ist, wird die ChessEngine über den `ChessEngineCommunicater` gestartet um den Besten zu  genererieren.
Ist dies geschehen wird das Ergebnis über den `ControllerToGui`-Channel an die Gui gesendet.

### Offene Punkte und Ausblick
Folgende Punkte konnten durch den durch die unten erläuterten Probleme entstandenen Zeitmangel nicht mehr Umgesetzt werden. Sämmtliche dieser Punkte gehören in die main-Methode des Controllers und würden dazu dienen die Bilderkennung zu überprüfen.

* Eine Überprüfung ob es sich um ein richtig konfiguriertes Spielbrett handelt. Dazu müssten mehrere Dinge mit der alten Konfiguration überprüft werden.
 * Es dürfen sich maximal so viele Spielfiguren im Feld befinden wie in der letzten Konfiguration. Dabei ist auch darauf zu achten, dass der Typ der Spielfiguren berücksichtig ist. Außerdem darf es maximal eine Figur weniger geben, da maximal eine Figur in einem Zug geschlagen werden kann.

* Es muss im Controller überprüft werden, ob Sonderregeln beim Schach zum tragen kommen. 
  * Darunter fallen auch die Rochaden. Diese dürfen nur dann ausgeführt werden, wenn weder der König noch der entsprechende Turm bewegt worden sind. Das könnte damit umgesetzt werden, dass die Figuren in jedem Zug überprüft werden und abgespeichert wird, wenn ein oder Beide Rochade Rechte verwirkt sind.
  * Außerdem gibt es das "Schlagen im Vorrübergehen". Diese Regel kommt zum Tragen, wenn ein Spieler einen Bauern zwei Felder nach vorne verschiebt. Nur im nächsten Zug hat der Gegner das Recht mit seinem Bauern den anderen zu schlagen. Erkennen könnte man das, indem man alle Positionen der Bauern des zuletzt dran gewesenen Spielers mit einander vergleicht. Hat sich ein Bauer mehr als 2 Felder begwegt, steht dem aktuellen Spieler dieser Zug zu.
 

### Probleme in der Umsetzung

* Das UCI (Universial Chess Interface) ist genau wie CECP ein Protokoll, das von ChessEngines verwendet wird um mit graphischen Oberflächen zu interagieren. Der Vorteil an UCI ist, das es sich um eine neuere Entwicklung handelt, die weitverbreitet und auch für Menschen gut leserlich ist. Die in userem Fall benötigten Befehle lassen sich leicht zu einem kurzen Skript zusammenfassen.


* Die Kommunikation zur Strockfish Engine stellte sich in der Umsetzung als schwierig herraus. Das lag daran, dass die Stockfish Engine über keine stadartisierte Console verfügt. Dies führt zu mehreren Problemen, wenn man damit kommunizieren will. 
 Öffnet man die Engine in einem Kindprozess des Controllers blockiert die Stockfish Engine die std::in und std::out Befehle, da sie auf eine Eingaben wartet. Gleichzeitig nimmt die Stockfish Engine beim Start nicht mehr als einen UCI Befehl an. Diese in einer Befehlspipline anzugeben ist nicht möglich, da alle weiteren Befehle nach dem erste UCI Befehl ignoriert werden. Die Lösung des Problems bestand darin die Befehle in einem String zu konkatenieren, der eine Datei simuliert (siehe Code-Beispiel). Dies Hat zur Folge, dass Die Stockfish Engine bei jedem Aufruf der 
`askStockfishForBestMove`-Methode des EngineCommunicator neu gestartet und terminiert wird.
(Quellen: [Stockfish Pipe](https://stackoverflow.com/questions/32301415/interfacing-with-stockfish-shell-using-c),
 [Stockfisch mehrere Befehle aufzwingen](http://support.stockfishchess.org/discussions/questions/615-how-to-run-multiple-commands-to-stockfish-from-command-line-linux) )


## Umsetzung des Moduls ChessAREye
Vor der eigentlichen Umsetzung wurde zuerst in der 3D-Engine Unity3D und der auf C# portierten OpenCV Bibliothek OpenCVSharp eine virtuelle 3D-Schachszene nachgebaut, um sich näher mit den Funktionen und ggf. Lösungen als Prototyp auseinander zu setzten. Die Erkennung wurde allerdings nur bis zur Felder-Erkennung entwickelt, da in OpenCVSharp viele Funktionen fehlen oder Fehlerhaft sind (SVMs z.B.) Im Anschluss wurde mit der Webcam ein reelles Bild aufgenommen und in Unity geladen, um die Parameter auf das echte Schachbrett abstimmen zu könnnen. 

![](http://i.imgur.com/f9UbvwRh.png)
_Protyp in Unity und geladenes reelles Schachbrett_

Die Komponente ChessAREye wurde ebenfalls wie die anderen Module als eigenständiges Programm umgesetzt, welcher jedoch über den Message Broker RabbitMQ über den Kanal "EyeToController" mit dem Controller kommuniziert und ihm die aktuelle Konfiguration des Schachbretts, kodiert als FEN-String schickt. Dazu nutzt das Modul die Computer Vision Bibliothek OpenCV. Das Modul kann mit Hilfe einer externen Config-Datei `eye.ini` Im Ordner `config\` konfiguriert werden. Hier kann unter anderem das Statische Bild (falls keine Kamera zur Verfügung steht), die Kamera Kalibrierungsmatrix und CameraIndex (bei einer angeschlossenen Kamera 0, bei weiteren dann 1 .. N, -1 für keine Kamera) konfiguriert werden. Desweiteren können die Parameter für die weiteren Erkennung feingetunt werden, falls z.B. eine andere Kamera genutzt wird.
Vor dem Modul werden noch trainierte SVM (Support Vektor Maschinen) benötigt, damit Figuren usw. erkannt werden können. 

Zum Trainieren wurde eine extra Anwendungen in der Datei `train.cpp` erstellt. In dieser werden alle Bilder aus den jeweiligen Ordner im Ordner `train\ChessBoard\` eingelesen. Zum trainieren müssen vorher Features aus den Bilder extrahiert werden, sogenannte Deskriptoren . Diese Deskriptoren werden dann zum trainieren der SVM genutzt. 
Die Funktionen für die Deskriptoren und zum erstellen eines Binär-Bildes sind in die Datei EyeUtils.h ausgelagert, sodass sowhl das Eye-Modul, also auch die Trainings-Anwendung die selben Funktionen ohne Copy und Paste verwenden können. Verwendet werden hierfür HOG (Histogram of Oriented Gradients)-Deskriptoren ([http://docs.opencv.org/3.0-beta/modules/cuda/doc/object_detection.html](http://docs.opencv.org/3.0-beta/modules/cuda/doc/object_detection.html)

![](http://i.imgur.com/X5aKy16.png)
_Auszug aus einem Trainings-Set für Bauern_


Die aktuellen Trainings-Daten ergeben beim Durchlauf folgende Genauigkeit (Trainings Daten werden in der Hälfte aufgeteilt und in Trainings- und Testdaten verteilt):
```
king.yml: the accuracy is :99.095
queen.yml: the accuracy is :99.095
rook.yml: the accuracy is :80.0905
bishop.yml: the accuracy is :78.8839
knight.yml: the accuracy is :91.5535
pawn.yml: the accuracy is :77.8281
black.yml: the accuracy is :100
```
### Main
Nachdem das Programm gestartet, die Config- und Trainingsdateien eingelesen wurden, wird die Hauptschleife des Programms gestartet, welche folgenden Funktionen übernimmt:

### Bild einlesen und vor verarbeiten
Hier wird zunächst das aktuelle Bild der angeschlossenen Kamera eingelesen, sollte keine Kamera vorhanden sein, wird ein zuvor aufgenommenes Test-Bild verwendet. Das Bild wird ein ein Grau-Bild umgewandelt, da die meisten Funktionen von OpenCV direkt ein Graubild benötigen. Zusätzlich wird das Bild entzerrt und mit Hilfe der Kamera-Matrix kalibriert.

### Schachbrett Erkennung
Damit immer ein ähnlicher Bildausschnitt betrachtet wird, wird mit der Funktion `FindChessboard()` die Außenkanten des Schachbretts gesucht und das Bild auf das Schachbrett zugeschnitten. Dieser Zuschnitt wird dann für die weiteren Funktionen verwendet. Diese Funktion wurde jedoch auskommentiert, da sie nur im Standbild sauber funkioniert hat und das Bild ansonsten zu stark verzerrt hat. Die Funktion `GetChessboardCorners()` von OpenCV kann hier leider nicht verwendet werden, da sie nur bei leeren und sehr gerade aufgenommenen Schachbrettern funktioniert.

### Felder Erkennung
Für diesen Schnitt wird die Funktion `GetChessQuads()` aufgerufen. Im Bild wird nun zunächst das Schachbrett selbst und anschließend dessen Felder erkannt. Dazu werden mit Hilfe der OpenCV-Funktion `Canny()` Kanten und `HoughLines()` Linien in den Kanten detektiert. Zu Erkennung der Felder werden Konturen in den Linien gesucht, was nur Vierecken entsprechen kann.
Die Konturen der Vierecke werden Aprroxmiert (`approxPolyDP`, Konturen sind keine Rechtecke). Falls das Approximierte Elemenmt 4 Punkte und gewissen Größen-Vorgaben (`maxPeri` und `minPeri`) entsprecht, wird es als Feld erkannt und gespeichert. Die Felder werden nach X- und Y-Koordinaten sortiert, sodass vom Feld auf die genaue Brett-Position zurück geschlossen werden kann. 

![](http://i.imgur.com/jk7dYG8m.png)

_Erkannte Linien des Schachbretts (selbes Bild wie oben beim Prototyp)_


### Figuren Erkennung
Nun wird jedes Feld einzeln betrachtet und versucht, eine Figur auf dem Feld zu erkennen. Hierfür werden zuvor trainierte Suppor-Vektor-Maschinenen (SVM) genutzt. Bei der Implementierung wurde zunächst nur eine SVM für alle Figuren-Klassen erstellt, dies hat sich doch als ungenau herausgestellt, weswegen nun jede Klasse ihre eigene SVM besitzt (One vs All Konfiguration).  Falls eine Figur erkannt wird, wird für die Figur noch mit einer extra SVM die Farbe erkannt.

Für die Erkennung der jeweiligen Figuren-Farbe wird vom eigentlichen Feld kleiner runder Ausschnitt in der Mitte des Feldes genommen und ein Histogramm dieses Ausschnittes gebildet, welches für das trainieren der Farb-SVM benutzt wird. 
Sofern eine Figur und Farbe erkannt wurde, wird diese dem `std::vector board` hinzugefügt, welches später in ein `ChessBoard`-Objekt gepackt.

![](http://i.imgur.com/1l1pmtGl.png)
_Erkannte Felder (Vierecke) und Figuren inkl. Farben ins Bild geschrieben_

### Versenden und ggf. speichern der Daten
Das erkannte Sachbrett wird via RabbitMQ an den Controller verschickt. Das aktuelle Bild kann mit der Taste "C" gespeichert werden, die einzelnen Felder werden mit der Taste "F" gespeichert. Dies wurde zum erstellen der Trainingsbilder genutzt und händisch die jeweiligen Figuren der Klassen in einen separaten Ordner geschoben. 

### Probleme bei der Umsetzung 
Leider lief bei der Umsetzung des Moduls ChessAREye nicht alles wie geplant. 

* Es konnte zuerst leider nicht alles im Prototyp umgesetzt werden da (wie bereits oben erwähnte) viele tiefere Funktionen nicht richtig in OpenCVSharp funktionieren, weswegen schon recht früh dann alles neu in C++ reimplementiert werden musste.

* Die bereitgestellte Kamera `LifeCam HD3000` von Microsoft hatte leider keine Möglichkeit, sie an einem Stativ zu befestigen und lieferte auch bei HD-Auflösung nur sehr verwaschene Bilder, weswegen auf die bereits vorhandene Webcam Logitech C920 umgestiegen.

* Damit die Webcam keine Verzerrungen enthalten, sollte diese vorher kalibiriert werden. Die Kalibrierung konnte allerdings nicht zufriedenstellend implementiert werden. Weder die eigene Kalibrierung, noch eine aus dem Internet (für die richtige Kamera) heruntergeladene Kalibrierungsdatei konnte vernünftige Bilder produzieren. Die Verwendung von einer externen Kalibrierungsdatei wurde zwar vollständig implementiert, es konnte jedoch für die Erkennung nicht eingesetzt werden. ![](http://i.imgur.com/fZmBOhO.png)
_Kalibrierung der Kamera mit dem Schachbrett und angewandte KalibrierungsMatrix_

* Die Erkennung des eigentlichen Schachbretts funktioniert über die Linien Erkennung leider nur relativ schlecht. Bei einem Standbild ist dieser Fehler nicht merkbar, bei einem Livebild bekommt man dadurch jedoch keine gute Permanente Erkennung hin (jedenfalls nicht, wenn die Kamera und alles andere 100% fest ist). Ein Versuch, nur die Außenecken des Schachsbretts zu erkennen, es Perspektivisch zu verzerren sodass das Schachbrett immer im gleichen Ausschnitt zu sehen ist, konnte leider nicht zufriedenstellend implementiert werden. Hier wäre sicherlich ein kleines trainiertes Neuronales Netz oder ein anderes Machine-Learning Verfahren angebracht, welches nur die Ecken des Schachbretts erkennt. Eine solche Verfahren konnte jedoch in der geringen Zeit nicht noch zusätzlich implementiert werden.
werden. Ein Video zu der Problematik kann hier betrachtet werden: 
[http://i.imgur.com/3WYon2z.gifv](http://i.imgur.com/3WYon2z.gifv). 
Die Erkennung der Felder ist momentan auch noch recht kompliziert gestaltet und könnte sicher etwas vereinfacht werden. Wenn man das Transformierte (Homographie) Schachbrett hat, gibt es sicherlich einfachere Methoden, Vierecke zu erkennen, ich konnte während der Arbeit aber keine wirklich funktionierende Alternative finden.

* Ursprünglich sollte das Modul sich an diesem [Paper](https://web.stanford.edu/class/ee368/Project_Spring_1415/Reports/Danner_Kafafy.pdf) orientieren. Leider wurde jedoch kein Code bereitgesellt, wodurch von der Implementierung abgewichen wurde. Es sollten aber zumindst die im Paper genannten Deskriptoren (FourierDescriptor) verwendet werden. Es gab jedoch nirgends eine vernünftig funktionierende Bibliothek dazu und eine eigene Implementierung ist leider auch schief gegangen, weswegen zur Zeit HOG-Deskriptoren anhand dieses [Tutorials](http://www.learnopencv.com/image-recognition-and-object-detection-part1/). Diese funktionieren jedoch nicht 100%, da der HOG-Deskriptor nicht Rotations- oder Skalierungs-Invarient ist. Desweiteren werden wahrscheinlich wesentlich mehr Trainings Dateien benötigt, wozu man händisch viele verschiedene Positionen auf dem Brett nachstellen, aufnehmen und die Figuren händisch den Klassen zuweisen, was  zusätzliche Zeit und arbeit kostet. Es wurde auch versucht, Googles Tensorflow zu verwenden, welches ein fertig trainiertes Neuronales Netz liefert, wobei man nur die letzte Stufe neu trainieren und ihm so Klassen beibringen kann. Die Erkennungsrate ist hier sehr hoch, jeder einzelne Durchgang dauert doch selbst auf einem relativ guten Rechner einige Sekunden, was bei 64 Aufrufen für das ganze Schachbrett leider nicht schnell genug ist.

* Es finden momentan keine näheren Checks des erkannten Schachbrett ab. Diese konnte schlicht aus zeitlichen Gründen nicht mehr implementiert werden. Das erkannte Schachbrett wird zurzeit einfach per RabbitMQ weiter versand. Hier müsste man noch eine Logik einbauen, welche tiefes Wissen in die Funktionsweise von Schach hat, sich die vorherigen Schachkonfigurationen merkt und falsch / nicht erkannte Figuren korrigiert.

* Der Raspberry Pi 3 hat leider trot Kühlkörper Hitzeprobleme. Beim normalen Betrieb scheint es zu funktionieren, sobald man aber mit make -j2 Code bauen möchte, kann es sein (vorallem wenn es über 30°C Außentemperatur hat) das er abstürtzt. Man sollte wohl besser noch einen Lüfter nachrüsten. Dieses Hitzeproblem scheinen aber alle Raspberry Pi 3er zu haben.


## Umsetzung des Moduls Log
Das Modul Log wurde wg. Komplikationen in den anderen Modulen bei der Umsetzung und der kurzen verbleibenden Zeit für das erste Release nicht umgesetzt.

# Fazit
In Summe lief das Projekt sehr gut. Auch wenn am Ende noch einige Punkte in der Implementierung nicht umgesetzt werden konnten. Das ist allerdings vorallem der Tatsache geschuldet, dass das Projekt ursprünglich auf vier Teilnehmer ausgelegt war und nicht auf zwei. Die im Verlauf des Projektes aufgetretenen Komplikationen konnten in den Meisten Fällen gut gelöst werden. Interessant war, dass vorallem an Stellen Kommplikationen auftraten, mit denen wir nicht gerechnet hatten. Darauß ist zu schließen, dass man grundsätzlich mehr zeit für eine Aufgabe einplanen sollte als man zunächst vermutet.
Insbesondere positiv ist, dass die Architektur aus der Planungsphase genau umgesetzt werden konnte. 


