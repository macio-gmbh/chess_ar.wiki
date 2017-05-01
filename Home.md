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

