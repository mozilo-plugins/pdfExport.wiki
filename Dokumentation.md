# pdfExport
Inhaltsseiten von moziloCMS als PDF

## Funktionalität
Das pdfExport Plugin realisiert mit Hilfe des Webdienstes pdfmyurl.com das Streamen einer Inhaltsseite in eine PDF Datei.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das pdfExport Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[pdfExport-master.zip](https://github.com/devmount-mozilo/pdfExport/archive/master.zip) [~91 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte pdfExport Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner pdfExport in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte pdfExport Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {pdfExport}

Gibt den pdfExport Link zurück.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Link
- _Inhalt des pdfExport Links:_: Hier kann der zu verlinkende Inhalt angegeben werden (z.B. "Seite als PDF exportieren". Es kann HTML verwendet werden.
- _Seitenorientierung_: Hier wird bestimmt, ob Seiten im Hoch- oder Querformat ausgegeben werden sollen.

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das Plugin basiert auf einer Idee von Arvid Zimmerman. Zugehöriger Beitrag im Mozilo-Forum:  
http://www.mozilo.de/forum/index.php/topic,1405.msg9296.html

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>