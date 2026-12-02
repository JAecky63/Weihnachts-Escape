# Operation Weihnachtsstern – Die weihnachtliche Geheimakte (Version 6.1)

Interaktives Escape Game zu **Codierung und Kryptologie** für die Sekundarstufe I (insbesondere Klassen 7–10). Unverbindlicher Zeitrahmen: 45–60 Minuten, abhängig von Vorwissen, Arbeitsform und Unterstützungsbedarf. Stand: 02.12.2026.

## Starten und veröffentlichen

Auf der Startseite und im Schreibtischbereich gibt es einen Link „Spiel für die Offline-Nutzung herunterladen“. Beim Aufruf über GitHub Pages speichert dieser Link die aktuell geöffnete `index.html` als `Operation_Weihnachtsstern_Offline.html`. Diese Datei enthält HTML, CSS, JavaScript und die erforderlichen Lizenzhinweise einschließlich des MIT-Lizenztexts. Die Datei kann anschließend ohne Internetverbindung im Browser geöffnet werden. Für den Download vom Webserver ist eine Internetverbindung erforderlich. Beim Öffnen einer bereits lokal gespeicherten Datei kann der Link eine weitere lokale Kopie speichern.

## Geschichte und Interaktion

Die Weihnachtswerkstatt hat ihre Auslieferung gestoppt. Niko, ein Wichtel der IT-Abteilung, wollte verhindern, dass Pakete vor Weihnachten versehentlich ausgeliefert werden. Deshalb veränderte er die Lieferangaben ohne vorherigen Test direkt im laufenden Liefersystem, um sie unlesbar zu machen. Dadurch kann das System die Angaben nicht mehr lesen. Es braucht das Verladetor, den Aufbewahrungsort der blauen und roten Pakete sowie die Kennzeichnung einer Versandkiste.

Die Lernenden öffnen die Tür zur IT-Werkstatt und lesen die Einsatzakte. Auf einem Schreibtisch liegen vier Fundstücke, die in beliebiger Reihenfolge untersucht werden können:

1. **Lochstreifen:** Binärdarstellung von ASCII-Zeichen. Ein Beispiel wird erklärt; alle übrigen Zeichen werden selbst entschlüsselt. Die ASCII-Tabelle ist bereits beim Beispiel gut erkennbar aufrufbar. Eingaben bleiben erhalten.
2. **Chiffrierrad:** Interaktives Caesar-Rad mit farblich erkennbarer Zuordnung von Geheimtext- und Klartextbuchstaben und ausdrücklich benannter Rückverschiebung.
3. **Geheimbrief:** Monoalphabetische Substitution mit eigener Entschlüsselungstafel, Vorschau und optionaler Häufigkeitsanalyse. Drei Klartextbuchstaben werden in getrennten Feldern eingegeben; Groß- und Kleinschreibung spielen keine Rolle.
4. **Zerrissene Versandliste:** Transposition. Nach einem vorgerechneten Beispiel werden Papierstreifen durch Ziehen oder mit Pfeiltasten geordnet und die gesuchte Kiste ermittelt.

**Seit V4:** Vor jedem Rätsel wird erklärt, welche konkrete Information in der Weihnachtswerkstatt fehlt und warum Niko sie benötigt. Seine Randnotizen benennen die verwendeten Verfahren und zeigen seine fehlerhaften Sicherheitsannahmen. Der Text verwendet überwiegend einfache, für die Zielgruppe gut verständliche Formulierungen.

## Finale: Tresor und Prüfblatt

Nach dem Lösen aller vier Fundstücke können die Ortskarten anhand von drei Hinweisen in die richtige Reihenfolge gebracht werden. Ihre Ziffern ergeben den Code für den Freigabetresor.

**Prüfblatt (seit V5):** Hinter dem Tresor wartet ein interaktives Prüfblatt, das die bisherige Auswahl allgemeiner Sicherheitsmaßnahmen ersetzt:

- Jedes der vier Fundstücke muss als **Codierung** oder **Verschlüsselung** eingeordnet werden.
- Vier Aussagen zur Sicherheit von Informationen und Verschlüsselungsverfahren werden als Mehrfachauswahl beurteilt. Die Zuordnung aus Teil 1 wird dabei nicht vorweggenommen.
- Eine Auswertung erfolgt erst nach Klick auf die Prüfschaltfläche. Bei Fehlern erhalten die Lernenden eine kurze fachliche Erklärung, ohne dass die richtigen Kästchen markiert werden. Anschließend können sie ihre Auswahl verbessern und erneut prüfen. Die Geschichte wird erst nach richtiger Bearbeitung aufgelöst.

Die Schlussseite nennt die konkreten Verfahren und erklärt, weshalb die Weihnachtswerkstatt trotz der Verschlüsselungen nicht ausreichend geschützt war. Es gibt **keinen gesonderten Ergebnisbericht**. Die vier Fundstücke, der Tresor und das Prüfblatt können später noch einmal angesehen werden.

## Spielstand, Vorversionen und Datenschutz

Das Spiel speichert den Fortschritt nach Möglichkeit nur lokal im Browser (`localStorage`). Eine JSON-Sicherungsdatei kann exportiert und wieder geladen werden. Die Datei wird nur auf Wunsch der spielenden Person erstellt; es gibt keine Konten, Trackingdienste oder Datenübertragung an einen Server durch die Anwendung. Bei lokal geöffneten HTML-Dateien kann die Browserspeicherung je nach Browser eingeschränkt sein – deshalb ist die JSON-Sicherung sinnvoll.

## Fachlicher Hinweis

Der Lochstreifen zeigt **ASCII-Codierung mit Binärdarstellung**; die anderen Fundstücke verwenden drei historische **Verschlüsselungsverfahren**: Caesar, monoalphabetische Substitution und einfache Transposition. Die klassischen Verfahren sind in den gezeigten Formen leicht zu brechen und eignen sich nicht zum Schutz vertraulicher Daten. Der Systemausfall entsteht, weil Niko im Versuch, eine vorzeitige Auslieferung zu verhindern, die in der Liefersoftware benötigten lesbaren Ortsangaben verändert hat, ohne die Verarbeitung anzupassen oder vorher zu testen und zu sichern.

Hinweise sind freiwillig und ohne Punktabzug. Vor einem Unterrichtseinsatz sollte das Spiel auf den jeweiligen Schulgeräten überprüft werden.

## Herkunft und Lizenzierung

**Idee, Anforderungen, didaktische Konzeption, redaktionelle Bearbeitung und Prüfung:** Jutta Aeckersberg. **Textentwürfe und Programmcode:** KI-generiert mit ChatGPT.

Die herunterladbare Einzeldatei enthält ebenfalls den vollständigen MIT-Lizenztext als Kommentar sowie den CC-BY-SA-Lizenzhinweis.
