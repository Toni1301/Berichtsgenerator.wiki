# Verkehrsberichtsgenerator

## Beschreibung
Der Verkehrsberichtsgenerator ist ein Python-basiertes Programm, das speziell für die Verarbeitung und Analyse von Blitzerfotos entwickelt wurde. Es ermöglicht die Extraktion relevanter Informationen wie Geschwindigkeit und Kennzeichen aus Bildern und erstellt automatisch detaillierte Berichte. Das Programm kann direkt auf die Zwischenablage zugreifen, um dort gespeicherte Bilder zu analysieren.

## Voraussetzungen
Das Programm verwendet Tesseract-OCR, eine Open-Source-OCR (Optical Character Recognition) Software, um Text in Bildern zu erkennen. Tesseract muss auf dem System installiert sein, und die Sprachdatei **_deu.traineddata_** wird benötigt, um deutsche Texte zu erkennen.

### Installation von Tesseract
1. Download: Tesseract kann von [UB Mannheim’s Tesseract-Seite](https://github.com/UB-Mannheim/tesseract/wiki) heruntergeladen werden.

1. Installation: Nach der Installation sollte sichergestellt werden, dass tesseract.exe im Program Files-Verzeichnis verfügbar ist. Hierbei spielt es keine Rolle ob 32 oder 64 Bit.

1. Sprachdatei hinzufügen: Die Sprachdatei deu.traineddata für deutsche Texte kann [hier](https://github.com/tesseract-ocr/tessdata/blob/main/deu.traineddata) heruntergeladen und in den tessdata-Ordner kopiert werden.

## Verwendung
Nach dem Start des Programms werden fehlende Installationen automatisch erkannt und bei Bedarf Download-Links bereitgestellt. Wenn Tesseract und die Sprachdatei vorhanden sind, kann das Programm Blitzerfotos gegebenenfalls analysieren, Texte erkennen und Berichte erstellen. Der Hintergrund darf jedoch nicht auf weiß gestellt werden. Es wird empfohlen die PIP-Grafik zu deaktivieren, andernfalls kann es auch ohne die Erkennung manuell eingetragen werden.

Das Programm speichert die letzten drei Eingaben für bestimmte Felder wie Ort, Fahrtrichtung und Fahrzeugtyp und überschreibt automatisch die älteste Auswahl, wenn eine neue hinzugefügt wird.