**Liebe Community,**

die Rechnung, neu gedacht – als strukturierte Daten. 🧾✨

Ich freue mich, **E-Rechnung** vorzustellen: eine interaktive Web-App, mit der ihr E-Rechnungen an deutsche Unternehmen erstellen, empfangen, prüfen und unverändert archivieren könnt.

In gut zwei Wochen ist es so weit: Ab dem 1. Januar 2027 muss jedes Unternehmen mit mehr als 800.000 € Vorjahresumsatz Rechnungen an andere deutsche Unternehmen als E-Rechnung ausstellen. Eine E-Rechnung ist eine XML-Datei. Oft steckt ein PDF zum Lesen darin, doch bei Abweichungen gilt die XML. Und genau diese XML muss acht Jahre lang unverändert aufbewahrt werden.

Ich sehe das von der Hofseite: Höfe werden oft per Gutschrift ihrer Abnehmer bezahlt, und dann zählt der Umsatz des Abnehmers. Ab Januar bekommt also auch ein kleiner Hof seine Gutschriften als XML. Statt OCR und Regex auf PDFs kommen die Daten dann strukturiert an.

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
✓ Responsives Mobil-Design im Hoch- und Querformat
✓ Drag & Drop für XML- und PDF-Dateien

Ob ihr euch auf den Stichtag vorbereitet oder einfach neugierig seid, wie eine E-Rechnung von innen aussieht: Ich hoffe, die App macht den Umstieg etwas leichter.

🔗 Hier ausprobieren: erechnungj.github.io

Kein Download. Keine Anmeldung. Einfach strukturierte Rechnungen.

Wie bereitet ihr euch auf den 1. Januar vor: XRechnung, ZUGFeRD oder noch ganz am Anfang? 👇

Herzliche Grüße
Yuliya Kolesnikova 🧾

P.S. Probiert im Bereich „Empfangen“ die Beispiel-Gutschrift einer Molkerei aus, dann seht ihr sofort eine geprüfte E-Rechnung. „Senden“ lädt die XML herunter und öffnet euer E-Mail-Programm, die Datei hängt ihr selbst an. Für den Echtbetrieb: Rechnungen mit dem KoSIT-Validator prüfen und Originale GoBD-konform archivieren. ✅

#ERechnung #XRechnung #Landwirtschaft #Digitalisierung #JavaScript
