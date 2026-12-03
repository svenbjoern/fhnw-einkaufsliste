# Projektkonzept – Digitale Einkaufsliste – Projektgruppe C

## Projektidee und früher Entwurf

Im FHNW-Modul Webbasierte Anwendungen (HS2026) entstand die Idee einer einfachen lokalen Webanwendung für Einkaufslisten. Artikel sollten sich mit optionaler Menge und Einheit erfassen, abhaken und dauerhaft speichern lassen. Das [ursprüngliche GUI-Mockup](GUI-Mockup.png) zeigt den frühen Entwurf. Kategorien und Filter nach Status oder Kategorie waren als optionale Erweiterungen vorgesehen und wurden nicht implementiert.

## Umgesetzter Funktionsumfang

- Einkaufslisten und Artikel erstellen, anzeigen, bearbeiten und löschen. Beim Löschen einer Liste werden ihre Artikel mitgelöscht.
- Artikel abhaken oder wieder öffnen. Der Fortschritt pro Liste zählt vollständig gekaufte Artikel.
- Zwischen heller und dunkler Darstellung wechseln. Der Browser speichert die Auswahl.

Der Schwerpunkt der finalen Anwendung liegt auf **Teileinkäufen**. Wer beim Einkauf nur einen Teil der geplanten Menge findet, erfasst die zusätzlich gekaufte Menge. Beim nächsten Einkauf ist die offene Restmenge auf derselben Liste sichtbar.

## Projektdateien

Das [finale ER-Modell](ER-Modell_final.png) zeigt die 1:n-Beziehung zwischen Einkaufslisten und Artikeln. Im Code sind die optionale Planmenge und die gekaufte Menge als `float` umgesetzt. Die optionale Einheit ist Text, und `gekauft` ist ein Boolean für den vollständigen Kauf.

Die [README](../README.md) enthält die Start- und Testbefehle sowie die Übersicht der vier Layer. Die [FHNW-Aufgabenstellung](Projektarbeit_py.pdf) beschreibt die Anforderungen an das Semesterprojekt.
