Eine neue Firmware der go DMD Clock kann mit Hilfe eines USB Kabels und dem Programm pic32prog vom PC aus geflashed werden.

Das pic32prog Programm für Windows kann als Binary (EXE) direkt von der Seite http://go-dmd.de/tools/ herunter geladen werden.

Die Firmware liegt als HEX File vor und hier direkt bei GITHUB herunter geladen werden.

Linux Nutzer finden sicherlich selbst heraus wie pic32prog zu installieren ist.

Bevor man den Pinguino per USB mit dem Rechner zum Flashen verbindet, muss man den Button 1 (siehe Bild) drücken und halten solange bis das USB Kabel eingesteckt ist.

Der Pinguino geht dadurch in den Bootloader-Flash Modus und nur dann kann man wirklich eine neue Firmware flashen. Ob das geklappt hat, kann man an den beiden abwechseln blinkenden LEDs erkennen (grün und gelb).

Wenn man den Pinguino mit einem USB Kabel mit dem Rechner verbindet, wird ein neues HID Device gemeldet. Einen zusätzlichen Treiber braucht man nicht.

Das Flashen der Firmware erledigt dann der Aufruf:

`pic32prog -p go-dmd-firmware-v1.0.hex`

Sollte dieser Aufruf den Fehler "No target found" liefern, so hat das mit dem Button drücken nicht geklappt. In diesem Fall nochmal abstöpseln, Button drücken und halten und wieder anstöpseln.
