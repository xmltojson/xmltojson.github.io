**Liebe Community,**

die Rechnung, neu gedacht – als strukturierte Daten. 🧾✨

Ich freue mich, **E-Rechnung** vorzustellen: eine interaktive Web-App, mit der ihr E-Rechnungen an deutsche Unternehmen erstellen, empfangen, prüfen und unverändert archivieren könnt.

In drei Wochen ist es so weit: Ab dem 1. Januar 2027 muss jedes Unternehmen mit mehr als 800.000 € Vorjahresumsatz Rechnungen an andere deutsche Unternehmen als E-Rechnung ausstellen. Eine E-Rechnung ist eine XML-Datei. Oft steckt ein PDF darin, damit man etwas zum Lesen hat. Doch wenn beide voneinander abweichen, gilt die XML. Und genau diese XML muss acht Jahre lang unverändert aufbewahrt werden.

Ich sehe das von der Hofseite: Höfe werden oft per Gutschrift ihrer Abnehmer bezahlt, und dann zählt der Umsatz des Abnehmers. Ab Januar bekommt also auch ein kleiner Hof seine Gutschriften als XML. Jahrelang haben Entwickler Summen mit OCR und Regex aus PDFs herausgelesen. Ab Januar kommen diese Daten strukturiert an.

🧭 **VIER BEREICHE:**

📊 Übersicht: Live-Countdown bis zum Stichtag und eure persönliche Pflicht auf einen Blick
✍️ Erstellen: Rechnung, Gutschrift oder Rechnungskorrektur, mit Live-Prüfung der Pflichtangaben
📥 Empfangen: XML oder ZUGFeRD-PDF ablegen, Summen und Steuern werden automatisch nachgerechnet
🔒 Archiv: Originale unverändert gespeichert, mit SHA-256-Fingerabdruck und Aufbewahrungsfrist

🎁 **WAS DRINSTECKT:**

🧾 XRechnung 3.0 (CII) nach EN 16931, per Knopfdruck erzeugt
🥛 Gutschriftsverfahren (Typ 389), ideal für Höfe, Molkereien und Landhandel
📎 Liest die eingebettete XML aus ZUGFeRD- und Factur-X-PDFs
🧮 Prüft Positionssummen, Steuer je Satz und Gesamtbetrag
🔐 Integritätsprüfung per Fingerabdruck: Jede Änderung fällt auf
🖨️ Lesbare Rechnungsansicht zum Drucken
👥 Geschäftspartner-Verwaltung mit Prüfung von IBAN und USt-IdNr.
💾 Automatisch gespeicherte Daten, dazu Export und Import als JSON
🌍 Drei Sprachen: Deutsch, English, Українська

🖥️ **MIT FOKUS AUF EINFACHHEIT GEBAUT:**

✓ Reines HTML, CSS und JavaScript: eine einzige Datei, keine Abhängigkeiten
✓ Alle Daten bleiben lokal in eurem Browser
✓ XML-Erzeugung und -Analyse direkt im Browser, ohne Server
✓ Aufgeräumtes Desktop-Layout mit Seitenleiste
✓ Responsives Mobil-Design im Hoch- und Querformat
✓ Drag & Drop für XML- und PDF-Dateien

Ob ihr euch gerade auf den Stichtag vorbereitet, Gutschriften für euren Hof prüfen wollt oder einfach neugierig seid, wie eine E-Rechnung von innen aussieht: Ich hoffe, diese kleine App macht den Umstieg etwas leichter.

🔗 Hier ausprobieren: https://erechnungj.github.io

Kein Download. Keine Anmeldung. Einfach strukturierte Rechnungen.

Wie bereitet ihr euch auf den 1. Januar vor: XRechnung, ZUGFeRD oder noch ganz am Anfang? 👇

Herzliche Grüße
Yuliya Kolesnikova 🧾

P.S. Probiert den Button „Beispiel: Milchgeld-Gutschrift einer Molkerei laden“ im Bereich „Empfangen“ aus. So seht ihr sofort, wie eine geprüfte E-Rechnung aussieht. „Senden“ lädt die XML herunter und öffnet euer E-Mail-Programm, die Datei hängt ihr bitte selbst an. Für den Echtbetrieb gilt: Prüft eure Rechnungen mit dem offiziellen KoSIT-Validator und legt die Originale in einem GoBD-konformen Archiv ab. ✅

#ERechnung #XRechnung #ZUGFeRD #Landwirtschaft #WebDevelopment #JavaScript #Digitalisierung
