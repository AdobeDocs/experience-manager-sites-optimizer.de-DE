---
title: Versionshinweise
description: Erfahren Sie mehr über die neuesten Funktionen, Verbesserungen und Fehlerbehebungen in Adobe Experience Manager Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 82dab18ce2ef5c3886ef134ad93f639a9c99c9ae
workflow-type: tm+mt
source-wordcount: '6715'
ht-degree: 1%
---

# Versionshinweise

Auf dieser Seite werden die neuesten Aktualisierungen, neuen Funktionen und Verbesserungen in Adobe Experience Manager Sites Optimizer dokumentiert.

Mit **(Early Access)** gekennzeichnete Funktionen sind auf Anfrage verfügbar. Wenden Sie sich an Ihr Account Team oder Ihren Customer Success Engineer, um sie für Ihr Unternehmen zu aktivieren.

## &#x200B;7. bis 9. Dezember 2026 {#december-7-9-2026}

### Verbesserungen

- **Problemklassifizierung aufgrund der Barrierefreiheit** - Ermitteln Sie Best-Practice-Ergebnisse und -Probleme, die manuell überprüft werden müssen, wenn diese Ergebnisse verfügbar sind. Verwenden Sie dazu konsistente Beschriftungen in Problemdetails, Berichten und Exporten.
- **Details zur Validierung von ARIA-Kennzeichnungen** — Prüfen Sie vor der Bereitstellung, wann vorgeschlagene Kennzeichnungen auf Ihrer Site überprüft wurden, ohne sie zu ändern, anstatt auf einer Kopie.
- **Personal Agent Traffic Coverage (Early Access)** — Überprüfen Sie den Claude Agent Traffic, sofern verfügbar, und sehen Sie, wann die Zählung begonnen hat, ohne frühere nicht gemessene Tage als Null-Traffic zu behandeln.
- **Personal Agent Protocol Traffic Accounting (Early Access)** - Traffic-Summen, Erfolgsraten und Diagrammdetails enthalten jetzt Protokolldateiprüfungen von Agenten, wenn diese Anfragen gezählt werden, mit Erläuterungen, wenn nur die Prüfungen einiger Agenten einen Beitrag leisten.

### Fehlerbehebungen

- **Aktionen für Inhaltssicherheitsrichtlinie, Website-Berechtigungen, Website-Sicherheitslücken und Site-übergreifende Skripterstellung anzeigen**, wiederhergestellt.
- Berechtigungsergebnisse für Insights-Berichte zeigen jetzt betroffene Benutzende, Pfade und empfohlene Berechtigungen an, und die Ergebnisse von Content Security Policy und Core Web Vitals zeigen klarere Empfehlungen an.
- Projekte, die nur Sites enthalten, auf die Sie nicht mehr zugreifen können, werden jetzt ausgeblendet, bevor Sie die Projektauswahl öffnen oder ein Standard ausgewählt wird.
- Ein temporärer Verbindungs- oder Server-Fehler entfernt kein verfügbares Navigationselement für die Optimierung des Personal Agents für den Rest der Sitzung mehr.
- Die Bereitschaft des persönlichen Agenten behält Prüfungen bei, wenn eine Website nicht erreichbar ist, und unterscheidet Verbindungs- oder Zertifikatsprobleme von Zeitüberschreitungen und blockierten Anfragen.
- Personal Agent Readiness zeigt keine unbestätigten Termine für den nächsten Test mehr an oder verspricht einen wöchentlichen Testplan.
- Die Personal Agent Optimization blendet den Traffic aus, wenn keine unterstützte Aktivität verfügbar ist, und zeigt dessen Registerkarten an, ohne die Auswahl nach dem Laden zu ändern. Aufgabenansichten, Filter und Bereitstellungsdetails verursachen keine Seitensprünge mehr und keine großen leeren Lücken.
- Überschriften und Zählungen der blockierten Prüfungen von Personal Agent Sites bleiben jetzt in engen Breiten lesbar.
- Der Personal Agent Traffic behält jetzt den vollen verfügbaren Protokollzeitraum bei, wenn eine Stichprobenquelle keine gemessenen Agenten hinzufügt, anstatt das Reporting-Fenster unnötig zu verkürzen.

## &#x200B;30. November bis 6. Dezember 2026 {#november-30-december-6-2026}

### Neue Funktionen

- **Vorschau des Sites Optimizer Insights-Berichts (frühzeitiger Zugriff)** - Testbenutzer können von der Startseite aus einen Bericht öffnen, um zusätzliche Optimierungsmöglichkeiten zu überprüfen, die nach dem prognostizierten Jahreswert mit klaren Prioritätsindikatoren und kompakten Wertzusammenfassungen sortiert sind.
- **Inhalt frisch** - Original-Inhalt mit empfohlenen Aktualisierungen vergleichen, den Ersatztext bearbeiten und geeignete Aktualisierungen nach einer Überprüfung des Bearbeitungszugriffs bereitstellen. Überprüfen Sie übersprungene Vorschläge und bereitgestellte Aktualisierungen auf speziellen Registerkarten.
- **Verfolgung des Problemfortschritts (frühzeitiger Zugriff)** - Verfolgen Sie verbleibende und gelöste Probleme mit dem Gesamtfortschritt und den Kategorieaufschlüsselungen. Die Gesamtwerte bleiben stabil, wenn Sie den Opportunity-Typ wechseln.
- **Tour zu unterbrochenen Backlinks für die Bereitstellung (frühzeitiger Zugriff)** - Führen Sie eine interaktive Anleitung durch, um Fehlerbehebungen auszuwählen, zu überprüfen, wo die Bereitstellung Änderungen schreibt, und bereitgestellte Fehlerbehebungen zu finden.

### Verbesserungen

- **Zugriff auf Site-Profil** — Site-Profil und seine Architektur, Client-seitiges Rendering, Inhaltseinfügung und Bildauflösungsansichten sind jetzt vorbehaltlich der Zugriffsberechtigungen für AEM as a Cloud Service- und Edge Delivery Services-Sites verfügbar.
- **Alt-Text-Bereitstellung überprüfen** - Überprüfen Sie vor der Bereitstellung die spezifischen Inhaltsänderungen, die für jede ausgewählte Alt-Text-Fehlerbehebung geplant sind, einschließlich der betroffenen Felder, Assets und Vererbungsänderungen, falls verfügbar.
- **ARIA Label Fix Organization (Early Access)** - Konzentrieren Sie sich auf Beschriftungen, die bereit sind, Probleme zu beheben, die einen Entwickler benötigen, und erweitern Sie kompakte Zeilen, um bereits live bestätigte Code-Fehlerbehebungen zu überprüfen.
- **Call-to-action-Bereitstellung in AEM Multi-Site-Manager (Early Access)** - Wenn Sie eine Fehlerbehebung für eine fehlende call to action oberhalb des Falzes bereitstellen, wählen Sie die Quellseite oder die lokale Kopie aus und überprüfen Sie die Vererbungsfolgen und Zielberechtigungen.
- **Verfügbarkeit der Preflight-Einstellungen** — In den Einstellungen werden jetzt nur die für den ausgewählten Standort aktivierten Preflight-Prüfungen angezeigt, sodass Sie sich auf die ausgeführten Prüfungen konzentrieren können.
- **Vollständige Zugriffsanfragen für Personal Agent** — Testbenutzer können den vollständigen Zugriff auf Personal Agent Optimization anfordern, selbst wenn sie sich an den Vertrieb wegen einer anderen Funktion gewandt haben, und sehen, wer wann Zugriff angefordert hat.
- **Überprüfung der Personal-Agent-Fehlerbehebung (frühzeitiger Zugriff)** — Öffnet die entsprechende Opportunity aus der Bereitschaftsfindung und stellt fest, ob die Vorschläge für die zugehörigen Seiten, andere Seiten oder Fehlerbehebungen gelten, die auf einen neuen Test warten.
- **Anleitung zur Behebung von personenbezogenen Agenten (Early Access)** - Erhalten Sie spezifische Anleitungen zu Cookie-Einverständnisbarrieren und Inhalten, die Agenten ohne JavaScript nicht lesen können.
- **Diagnose des Personal-Agent-Protokolls (Early Access)** — Identifizieren Sie die Protokolldateiadresse, die fehlgeschlagen ist, und den Punkt, an dem eine Umleitung die Anfrage gesendet hat.
- **Blockierte Bereitschaftsprüfungen (Early Access)** - Unterscheiden Sie zwischen auf Ihrer Site abgelehnten und nicht ausgeführten Prüfungen und erhalten Sie Details, die Ihnen bei der Lösung des Zugriffsproblems helfen.

### Fehlerbehebungen

- Der Personal Agent Traffic speichert jetzt Messwerte aus vollständigen Protokolltagen, wenn andere Tage unvollständig sind, identifiziert ausgeschlossene Tage und macht Datenwarnungen per Klick, Tippen oder Tastatur zugänglich.
- Der Personal Agent Traffic meldet keinen Aufwärts- oder Abwärtstrend mehr, der durch einen einzigen ungewöhnlich geschäftigen Tag bedingt ist, und erklärt, wann zu wenige Besuche verfügbar sind, um den Pfad einer Aufgabe anzuzeigen.
- Berechtigte Fehlerbehebungen für fehlerhafte Backlinks werden nicht mehr fälschlicherweise für die Bereitstellung in Dispatcher blockiert.
- Seiten für Sites in einem Projekt werden beim Aktualisieren der Projektliste nicht mehr hinter einem Ladebildschirm ausgeblendet.
- Änderungen an der Inhaltsaktualisierung werden jetzt mit dem aktuell gespeicherten Text erneut geöffnet, falsche Konfliktwarnungen vermieden und die KI-Umschreibung wird beim Wiederherstellen einer Bearbeitung korrekt wiederhergestellt.
- Links zur Hilfe-Center-Dokumentation und zu Versionshinweisen werden jetzt in der ausgewählten Sprache geöffnet, wenn Experience League sie unterstützt.
- Statusbeschriftungen für den Auditbereich werden jetzt umschlossen, anstatt abgeschnitten zu werden.

## &#x200B;23. bis 29. November 2026 {#november-23-29-2026}

### Neue Funktionen

- **Kostenlose Prüfung für persönliche Agenten** - Testbenutzer können ausgewählte Site-Prüfungen und das Aufgabenergebnis eines persönlichen Agenten mit klaren Indikatoren darüber überprüfen, was der Vollzugriff freischaltet. Fortschritt und Ergebnisse werden während der Ausführung der Prüfung automatisch aktualisiert.

### Verbesserungen

- **Exploration des Barrierefreiheitsberichts (frühzeitiger Zugriff)** - Untersuchen Sie alle geprüften Seiten, überprüfen Sie die Ergebnisse auf Elementebene, exportieren Sie Problemdetails und überprüfen Sie Erläuterungen zu Änderungen in aktualisierten Barrierefreiheitsberichten. Die Trend-Diagrammanleitung unterscheidet Änderungen bei geprüften Seiten von Änderungen bei Problemen auf vergleichbaren Seiten.
- **Bearbeitung von Personal-Agent-Aufgaben (frühzeitiger Zugriff)** — Eine Anleitung zur Aufgabenlänge und Benachrichtigungen über widersprüchliche Bearbeitungen helfen Ihnen, Aufgaben zu speichern, die der nächste Bereitschaftstest verwenden kann.
- **Details zur Suche nach persönlichen Agenten (frühzeitiger Zugriff)** — Details zur Bereitschaftsausführung listen jetzt auf Ihrer Site durchgeführte Suchen zusammen mit Web-Suchen auf, sofern verfügbar.
- **Core Web Vitals-Code-Patch-Anleitung** - Code-Patches tragen jetzt eine **Beta**-Beschriftung mit Anleitungen, um sie mit Ihren Entwicklerinnen und Entwicklern zu überprüfen und außerhalb der Produktion zu testen, bevor sie bereitgestellt werden.
- **Opportunity-Bereiche ohne neue Probleme** - Bezahlte Kundinnen und Kunden können Opportunity-Bereiche ohne neue Optimierungen überprüfen, anstatt diese Bereiche aus der Liste zu entfernen.
- **Anleitung zur Größe von Jira-Tickets** — Prüfen Sie vor der Erstellung eines Tickets, wann die Beschreibung von Jira das Limit überschreitet, und ob Sie Beschreibungen kürzen oder weniger Probleme auswählen können.
- **Überprüfung des Umfangs der PreFlight-Einstellungen** - Überprüfen Sie Website-spezifische Einstellungen neben übernommenen Organisationseinstellungen, ändern Sie autorisierte Bereiche in Bearbeitungsdialogfeldern und identifizieren Sie nicht gespeicherte Ergänzungen.

### Fehlerbehebungen

- **Als bereitgestellt markieren** aktualisiert jetzt geeignete Vorschläge, die nach der Aktion unverändert blieben, und manuell durchgeführte Korrekturen werden in bereitgestellten Ansichten und Exporten korrekt identifiziert.
- Die Auditabdeckung in den Einstellungen wird jetzt geladen, wenn die Auditergebnisse nur das Datum der letzten Ausführung enthalten und nicht mehr veraltete Überschriftenprüfungen auflisten.
- In den Beschreibungen zur Auditdeckung wird nun klargestellt, dass Audits automatisch nach einem wiederkehrenden Zeitplan ausgeführt werden und von verbundenen Datenquellen abhängen.
- Personal Agent Optimization fordert Sie nicht mehr auf, bereits verbundene Protokolle zu verbinden.
- Der Personal Agent Traffic zählt Umleitungen nicht mehr als erfolgreiche Seitenanfragen, identifiziert 404 erkannte Fehlerseiten und stellt klar, welche Protokollüberprüfungen von den Seitensummen ausgeschlossen werden.
- „Personal Agent Traffic“ erklärt jetzt, dass nicht signierte Agentenanfragen zu einer Unterzählung führen können, anstatt anzudeuten, dass alle Besuche fehlen.
- Der Personal Agent Traffic speichert die letzten verfügbaren vollständigen Protokollmessungen, wenn neuere Protokolle nicht gelesen wurden, mit Datumsangaben, die ihr Alter verdeutlichen.
- Barrierefreiheitsberichte verwenden jetzt den tatsächlichen Umfang der geprüften Seiten und vermeiden die Anzeige einer prozentualen Änderung, wenn die Berichtszeiträume nicht vergleichbar sind.
- Links zu Barrierefreiheitsberichten identifizieren eindeutig Fehlerbehebungen bei Alt-Text und Farbkontrast, und Trenddiagramm-Anmerkungen sind an den Diagrammrändern nicht mehr abgeschnitten.
- Barrierefreiheitsmöglichkeiten geben jetzt korrekt an, ob ihre Probleme zum Bericht zur Barrierefreiheit beitragen.
- Alt-Text-Bereitstellungswarnungen überschneiden sich nicht mehr mit ihren Überschriften oder Anweisungen für wiederholte Berechtigungen.
- Opportunity-Testlisten werben nicht mehr für veraltete Clickthrough-Rate-Prüfungen als gesperrte Funktionen.

## &#x200B;16. bis 22. November 2026 {#november-16-22-2026}

### Neue Funktionen

- **Bereitschaft für persönliche Agenten (frühzeitiger Zugriff)** — Prüfen Sie den Bereitschaftswert Ihrer Site, die Ergebnisse getesteter Aufgaben und priorisierten Verbesserungen für persönliche KI-Agenten, wenn Ergebnisse verfügbar sind.

### Verbesserungen

- **Export von bereitgestellten Fehlerbehebungen** — Exportieren Sie Fehlerbehebungen von der Registerkarte **Bereitgestellt** in CSV mit Bereitstellungsdaten, einschließlich Bilddateinamen und URLs für Fehlerbehebungen im ALT-Text.
- **Konversionsraten beim gebührenpflichtigen Traffic (frühzeitiger Zugriff)** - Siehe Konversionsraten pro Seite für Adobe Analytics im Bericht „Bezahlter Traffic“ und den zugehörigen CSV-Export, wenn Konversionsdaten für den ausgewählten Zeitraum verfügbar sind.
- **Testeinblicke** — Testmetrikkarten passen sich jetzt an kleinere Bildschirme an und erklären, dass durch ein Upgrade zusätzliche Barrierefreiheit und Site-Health-Einblicke freigeschaltet werden.
- **Jira-Cloud-Verbindung** - In den Einstellungen wird jetzt in der Verbindungskarte und Aktion explizit Jira-Cloud identifiziert, wodurch klargestellt wird, mit welchem Jira-Service eine Verbindung hergestellt werden kann.
- **ARIA-Labelbereitstellung** — Zulässige, verifizierte ARIA-Labelkorrekturen für AEM Author aus der Barrierefreiheitsmöglichkeit bereitstellen, anstatt jede Kennzeichnung manuell anzuwenden.
- **Details zu Personal Agent Traffic-Aufgaben (frühzeitiger Zugriff)** — Überprüfen Sie Aufgaben in einer Liste mit den besuchten Seiten und den aufgetretenen Fehlern, zusammen mit klareren Seitenpfaden und Top-Page-Daten aus vollständigen Traffic-Protokollen, sofern verfügbar.

### Fehlerbehebungen

- Der Site Health Monitor behält jetzt vorhandene Ergebnisse bei, wenn ein Audit deaktiviert ist, und verwendet eine konsistente Audit-Eignung für Scores und Problem-Registerkarten.
- Die Kategoriebewertungen des Site-Health-Monitors bleiben über Seitenzeilen hinweg ausgerichtet, auch wenn einige Bewertungen fehlen oder Beschriftungen in anderen Sprachen umbrochen sind.
- Kanonische Vorschläge empfehlen nicht mehr, eine Zuordnung zu ändern, die absichtlich erscheint, ohne die Überprüfungsauswahl zu erklären, und Anleitungen empfehlen jetzt, anstatt absolute URLs zu erfordern.
- Fehlerkorrekturen mit Barrierefreiheits-Code, die jetzt live bestätigt wurden, zeigen **Live** anstelle von **Patch-bereit** an und bitten Sie nicht mehr, die Bereitstellung erneut zu bestätigen.
- Alt-Text **Details** zeigt keine Auswahl- oder Massenaktionssteuerelemente mehr an, wenn weder automatische Korrekturen noch die Erstellung von Jira-Tickets verfügbar ist.
- Die Kacheln der Profilanzahl der Site enthalten nicht mehr das englische Wort „von“, wenn eine andere Sprache ausgewählt ist.
- **Zuletzt crawlen** Daten werden nun in Core Web Vitals, im Desktop-Bericht zur Barrierefreiheit und in der Paid-Traffic-Analyse korrekt in allen Sprachen angezeigt.
- Bei der Überprüfung von Metadatenproblemen in der AEM Multi-Site-Manager-Bereitstellung wird jetzt die ausgewählte Sprache verwendet und umschlossen, ohne dass sich benachbarte Informationen überschneiden.
- Die defekte Bereitstellung von Backlinks erklärt jetzt durchgängig die Upgrade-Anforderungen oder blockiert die Bereitstellung, wenn die Einrichtung der Site unvollständig ist.
- Deaktivierte Schaltflächen **Bereitstellen** in Opportunity-Testtabellen erklären jetzt, warum die Bereitstellung nicht verfügbar ist.
- Alt-Textfilter unterscheiden jetzt zwischen fehlendem Alt-Text und leerem Alt-Text, und Meldungen mit leerem Status beschreiben die ausgewählte Registerkarte korrekt.

## &#x200B;9. bis 15. November 2026 {#november-9-15-2026}

### Neue Funktionen

- **Zusätzliche Barrierefreiheitsmöglichkeiten (Early Access)** - Suchen Sie nach Tastaturzugriff, Seitensprache und Titel, Datentabellen, Medien und Bewegung sowie Problemen mit Abstand und Zielgröße als separate Barrierefreiheitsmöglichkeiten, jede mit einer eigenen Detailseite.
- **Personal Agent Traffic (Early Access)** - Überprüfen Sie den geschätzten Traffic von Personal AI-Agenten, einschließlich der täglichen Aktivität und der Seiten, die sie am häufigsten anfordern, wenn Traffic-Messungen für Ihre Site verfügbar sind.

### Verbesserungen

- **Bedienfeld für PreFlight-Elemente** - Im Abschnitt **Element** wird nun, sofern möglich, eine Miniaturansicht oder ein lesbarer Text anstelle einer CSS-Auswahl angezeigt und Sie können den Text oder die CSS-Auswahl des Elements kopieren.
- **Kanonische HTTPS-Prüfung vor dem Flug** - Die kanonische Prüfung kennzeichnet jetzt eine kanonische URL, die `http://` anstelle von `https://` verwendet, anstatt eine kanonische URL zu kennzeichnen, deren Protokoll sich vom Protokoll der Seite unterscheidet.
- **Priorisierung der Core Web Vitals-Fehlerbehebung** — Auf der Registerkarte **Aktuell** werden nun zuerst Core Web Vitals-Probleme mit den gründlich getesteten Code-Patches aufgeführt, sodass Sie mit den zuverlässigsten Fehlerbehebungen beginnen können.
- **Core Web Vitals-Anleitungen** - Nur-Anleitungen-Vorschläge identifizieren jetzt die betroffene Metrik und den Fehlerbehebungstyp, wodurch das Verständnis der empfohlenen Änderungen erleichtert wird, wenn kein Code-Patch verfügbar ist.
- **Beschädigte interne Links in AEM Multi-Site-Manager (früher Zugriff)** - Wählen Sie beim Bereitstellen einer Fehlerbehebung für einen vererbten beschädigten internen Link für AEM Author aus, ob Sie die Quellseite oder die lokale Kopie beheben möchten.
- **Aktionen zur Optimierung des persönlichen Agenten (frühzeitiger Zugriff)** - Verknüpfte Opportunitys unterscheiden jetzt zwischen einsatzbereiten Fehlerbehebungen und Code-Patches, die überprüft werden müssen, und zeigen die Anzahl der einsatzbereiten und bereitgestellten Fehlerbehebungen an, sofern verfügbar.
- **Ausschlüsse von Barrierefreiheitsberichten** — In Berichten wird jetzt angegeben, wie viele übersprungene Probleme sie ausschließen, wenn diese Informationen verfügbar sind. Meldungen zum Überspringen und Zurücksetzen erklären, dass Änderungen für den nächsten Barrierefreiheitsbericht gelten.
- **Paid-Traffic-Berichte für Adobe Analytics (vorzeitiger Zugriff)** - Wechseln Sie im Paid-Traffic-Bericht zwischen der echten Benutzerüberwachung und Adobe Analytics, wenn für den ausgewählten Zeitraum Paid-Traffic-Daten für Adobe Analytics verfügbar sind.

### Fehlerbehebungen

- Es wurde ein Problem behoben, durch das eine Opportunity sowohl in den **aktuellen** als auch in den **bereitgestellten** Registerkarten ausgeblendet werden konnte.
- Der Link KI-Benutzerrichtlinien in der KI-Offenlegung wird jetzt in der ausgewählten Sprache geöffnet.
- Ankündigungen zu neuen Inhalten werden jetzt in vereinfachtem und traditionellem Chinesisch anstelle von Englisch angezeigt.
- Ein Problem wurde behoben, das dazu führte, dass Benutzer mit der Rolle Automatischer Vorschlag fehlerhafte Link-, Alternativtext- und Metadatenvorschläge nicht bearbeiten konnten.
- Core Web Vitals deaktiviert jetzt **alle Select**, wenn keine Vorschläge ausgewählt werden können, und erklärt, warum dies so ist, auch wenn Patches nur zum Herunterladen verfügbar sind.
- Bereitstellungsdialogfelder bleiben jetzt geöffnet, während eine Bereitstellungsanfrage verarbeitet wird, anstatt sofort geschlossen zu werden.
- Die Bereitstellung von Alt-Text erklärt jetzt, wenn die Originalseite nicht ermittelt werden kann und das Ziel **Source** nicht verfügbar ist.
- Die Auditabdeckung in den Einstellungen listet jetzt aktivierte Prüfungen der Umleitungskette anstelle von 404-Fehlerseitenprüfungen auf und beschreibt den Abschnitt als schreibgeschützte Ansicht der verfügbaren Audits.

## &#x200B;2. bis 8. November 2026 {#november-2-8-2026}

### Neue Funktionen

- **Fehlerbehebungen für ARIA-Label-Code (frühzeitiger Zugriff)** — Überprüfen und laden Sie Code-Patches auf Komponentenebene für unterstützte ARIA-Label-Probleme herunter. Überprüfen Sie, welche Labels zuerst eine Code-Änderung erfordern, und identifizieren Sie Probleme, für die ein Entwickler bzw. eine Entwicklerin erforderlich ist.
- **Agentenbezogene Opportunities (frühzeitiger Zugriff)** - Erfahren Sie, wie gut Ihre Website KI-Agenten bedient, die im Namen von Besuchern browsen, und erhalten Sie Möglichkeiten für Agententools, für Agenten lesbare Barrierefreiheit sowie Website-Stabilität und -Auffindbarkeit.

### Verbesserungen

- **Geschätzte Werteabdeckung (frühzeitiger Zugriff)** - Der geschätzte Wert ist jetzt für fehlerhafte Backlinks, fehlerhafte interne Links, kanonische, strukturierte Daten, Meta-Tags, Cookie-Einverständnis und Formularkonvertierungsmöglichkeiten verfügbar, wenn unterstützende Daten verfügbar sind. Hrefang-Möglichkeiten können auch geschätzte Einmaleinsparungen von Arbeitskräften aufzeigen.
- **Details des geschätzten Werts (frühzeitiger Zugriff)** - Opportunity-Karten und -Detailseiten zeigen jetzt eine einzige Überschriftenschätzung mit Bereichen und klareren Erklärungen in der Aufschlüsselung. Core Web Vitals-Arbeitseinsparungen werden als einmalige Einsparungen anstatt als monatliche Einsparungen bezeichnet.
- **Jira-Tickets für Core Web Vitals (frühzeitiger Zugriff)** - Erstellen Sie Jira-Tickets für ausgewählte Seiten mit Problemen mit Desktops und Mobilgeräten, Empfehlungen und verfügbaren Code-Patches, auch wenn eine Seite keinen bereitstellbaren Patch hat.
- **Jira-Tickets für Testbenutzer** - Testbenutzer können Jira verbinden und Tickets für Alt-Text, fehlerhafte Backlinks, interne Links, Core Web Vitals, Barrierefreiheit, Farbkontrast und Probleme mit der Barrierefreiheit von Formularen erstellen.
- **Image-First-Alt-Text-Überprüfung** - Die Registerkarte „Alt-Text“ **Aktuell** zeigt nun Vorschläge nach Bild an, zeigt jede betroffene Seite an und fügt ein Detailbedienfeld zur Bearbeitung und Bereitstellung hinzu. Wählen Sie für AEM Multi-Site-Manager-Sites aus, ob Sie eine Fehlerbehebung an der Quelle oder lokal im selben Bereitstellungsfluss anwenden möchten.
- **Code-Fix-Bereitstellungsbestätigung (Early Access)** - Bestätigen Sie mit einer ARIA-Label-Code-Fix-Karte, ob Ihre bereitgestellte Änderung live ist.
- **Opportunity-Teststatus** - Alternativtext, fehlerhafte Backlinks und Core Web Vitals-Karten bleiben verfügbar, wenn keine aktuellen Probleme gefunden werden und ihre Detailseiten eine leere Problemliste von einem abgeschlossenen monatlichen Optimierungskontingent unterscheiden.
- **Vorschläge zur Barrierefreiheit** - Vorschläge mit herunterladbaren Code-Patches werden zuerst angezeigt, wodurch einsatzbereite Fehlerbehebungen leichter zu finden sind.
- **Bereitstellungshandbuch für Formulare von Drittanbietern** — Hohe Formularansichten, niedrige Konversionsmöglichkeiten erklären jetzt, wenn ein Formular nicht in AEM verfasst wird und nicht automatisch bereitgestellt werden kann, und deaktivieren die Bereitstellung für diese Formulare.
- **Gezielte Formularempfehlungen** — Formularoptionen zeigen keine unvollständigen Empfehlungen mehr an, wie z. B. Empfehlungen ohne verwendbare Variante oder bereitstellbare Fehlerbehebung, oder ihre verknüpften Testvarianzen.

### Fehlerbehebungen

- Berichte zur Barrierefreiheit auf Mobilgeräten verwenden in ihren Problemdetails und CSV-Exporten jetzt die Ergebnisse des mobilen Scans anstelle der Desktop-Fehlerbehebungen. Einheitliche Berichte sind auch nicht mehr mit einem ersetzten ausführlichen Bericht verknüpft.
- Es wurde ein Problem behoben, durch das Core Web Vitals-Empfehlungen für Seiten mit bezahltem Traffic ausgeblendet werden konnten.
- Auf den Karten „Site-Geschwindigkeit“ und „Durchschnittliche Ladezeit“ auf der Startseite und im Sitezustandsmonitor wird jetzt die Sekundeneinheit in der ausgewählten Sprache angezeigt.
- Generische Fehler beim Hinzufügen von Mitgliedern in Berechtigungen werden jetzt in der ausgewählten Sprache angezeigt.
- Hrefang-Opportunity-Karten zeigen keine redundante Untertyp-Kennzeichnung mehr an.
- Im Onboarding von Testversionen wird jetzt erklärt, warum eine Domain nicht hinzugefügt werden kann, anstatt einen generischen Fehler anzuzeigen.
- Bei Opportunitys mit Alt-Text werden Bilder, die als dekorativ identifiziert werden, nicht mehr aufgelistet.
- Der Platzhalter „NA“ auf der Startseite wird jetzt in der ausgewählten Sprache angezeigt.

## &#x200B;26. Oktober bis 1. November 2026 {#october-26-november-1-2026}

### Neue Funktionen

- **Auditabdeckung in Einstellungen** — Die Einstellungen enthalten jetzt einen Abschnitt **Auditabdeckung**, der die für Ihre Site ausgeführten Audits auflistet, gruppiert nach Kategorie wie SEO, Barrierefreiheit, Sicherheit und Konversion und Interaktion, einschließlich aktivierter Prüfungen auf 404-Fehlerseiten, Cross-Site-Scripting und Cookie-Zustimmung.
- **Geschätzter Wert (frühzeitiger Zugriff)** - Core Web Vitals, Alternativtext, Barrierefreiheit, Farbkontrast, Barrierefreiheit von Formularen und Sicherheitsmöglichkeiten zeigen jetzt einen geschätzten Wert an, z. B. eingesparte oder vermiedene Arbeitskräfte, damit Sie Korrekturen priorisieren können. Arbeit, die für Barrierefreiheits- und Sicherheitskorrekturen eingespart wurde, wird als einmaliger Wert angezeigt, und Sitemap- und Heflang-Gelegenheiten zeigen, wie viele Probleme gekennzeichnet wurden.

### Verbesserungen

- **Jira-Tickets für ALT-Text (frühzeitiger Zugriff)** - Erstellen Sie Jira-Tickets für ein oder mehrere Probleme mit ALT-Text, wobei die Seiten-URL, die Bild-URL und der vorgeschlagene ALT-Text in jedem Ticket enthalten sind.
- **Fehlerbehebungsdetails für Farbkontrast** - Überprüfen Sie auf unterstützten Websites für jede Seite und jede Grundursache eine separate Zeile mit einer gemeinsamen Fehlerbehebung für die betroffenen Elemente und einer Erklärung der Benutzerauswirkungen der einzelnen Elemente.
- **Cloud Manager-Bereitstellungskontext** - Die Zeitleiste für Site-Warnhinweise identifiziert jetzt **Cloud Manager-Bereitstellungen** und erläutert, welche Produktionsbereitstellungen angezeigt werden.
- **Meta-Tag-Bereitstellung** - Wenn Seitenbeziehungsinformationen verfügbar sind, wird das Bereitstellungsdialogfeld ohne zusätzliche Verbindung zur AEM-Autoreninstanz geöffnet, sodass zuverlässiger ausgewählt werden kann, ob die Quellseite oder eine lokale Kopie in AEM Multi-Site-Manager korrigiert werden soll.
- **PreFlight-Prüfungen, die nicht abgeschlossen werden konnten** — Ein Audit, das jetzt nicht abgeschlossen werden konnte, zeigt den Grund an, anstatt als bestanden angezeigt zu werden. In der Zahl **%** wird sie als nicht übergeben gezählt, und CSV- und PDF-Exporte führen sie immer auf.
- **Fortschritt des ALT-Texts vor dem Flug** — Während die KI-Prüfung für ein Bild noch ausgeführt wird, wird die Opportunity des ALT-Texts mit einem **Vorschlag wird erstellt**-Indikator angezeigt. Die Detailansicht der Opportunity bleibt auch auf der Opportunity, die Sie anzeigen, wenn sich die Ergebnisse ändern.
- **Gründe für externe Links vor dem Flug** - Im Audit „Externe Links“ werden jetzt weitere Fehlertypen erläutert, darunter Server-Fehler, Umleitungsschleifen, Links, für die eine Anmeldung erforderlich ist, und Links, die aus rechtlichen Gründen nicht verfügbar sind. Für Links, bei denen eine Zeitüberschreitung auftritt oder automatisierte Prüfungen blockiert werden, wird jetzt eine manuelle Bestätigung angefordert.
- **Preflight-Lorem-Ipsum-Details** - Lorem-Ipsum-Funde identifizieren jetzt, wo Platzhaltertext angezeigt wird, erklären, wie er behoben werden kann, und zeigen den Text innerhalb des HTML-Tags an.
- **Preflight-Seitenerfassung** - Preflight wartet jetzt bis zu 30 Sekunden, bis eine langsame Seite geladen ist, bevor sie die Seite außerhalb des universellen Editors analysiert.

### Fehlerbehebungen

- Der Ereignisverlauf für Site-Warnhinweise zeigt jetzt für jeden Vorfall die richtige Core Web Vitals-Metrik und den richtigen Wert an. Leistungsrückgänge werden konsistent über Site-Warnhinweise hinweg als **Beeinträchtigung** gekennzeichnet, und durch Vorschläge-Links wird ein verfügbarer Vorschlag anstelle eines veralteten geöffnet.
- Fehlerkorrektur - Bereitgestellte Opportunity-Fehlerbehebungen können jetzt rückgängig gemacht werden.

## &#x200B;19. bis 25. Oktober 2026 {#october-19-25-2026}

### Neue Funktionen

- **Einheitlicher Barrierefreiheitsbericht (Early Access)** - Der Barrierefreiheitsbericht fasst jetzt alle Ergebnisse in einem Bericht zusammen, mit einer Problemübersicht und einer Aufschlüsselung nach Problemtyp, Seitengruppe und Seite. Öffnen Sie ein seitliches Bedienfeld für Korrekturhilfen auf Elementebene und exportieren Sie den Bericht als CSV-Datei.
- **Einstellung für Preflight-Site-Navigations-Links** — Wählen Sie aus, ob die Prüfung „Interne Links“ Links innerhalb der Site-Navigationsmenüs prüft. Die Einstellung ist standardmäßig deaktiviert, sodass Prüfungen schneller abgeschlossen werden. **Reanalyze** zeigt an, wenn eine geänderte Einstellung noch nicht angewendet wurde.
- **PreFlight-Instanzfilter** - Auf den Detailseiten „Interne Links“ und „Externe Links“ müssen Instanzen nach **Fehlerhaft** oder **gefiltert werden.**.

### Verbesserungen

- **Beschädigte Backlinks Dispatcher-Umleitungen (frühzeitiger Zugriff)** - Auf AEM as a Cloud Service-Sites, auf denen Sites Optimizer Umleitungen über Dispatcher bereitstellt, werden defekte Backlink-Korrekturen jetzt als in Dispatcher bereitgestellt anstelle von AEM Author gekennzeichnet, und Sie können eine bereitgestellte Umleitung zurücksetzen.
- **Überwachungsstatus des Site-Health-Monitors** - Die Integritätsbewertungen spiegeln jetzt die für Ihre Site aktivierten Prüfungen wider. Deaktivierte Prüfungen werden ausgeblendet, Prüfungen, die eingerichtet werden müssen, werden mit einer Erklärung angezeigt und keiner der Prüfungen zählt zu den Kategoriebewertungen.
- **Kein CTA über den Faltvorschlägen** — Kein CTA über den Faltvorschlägen zeigt jetzt einen strukturierten call-to-action-Vorschlag mit **Kontroll-** und **Vorschlag**-nebeneinander angezeigten Screenshots an, und Opportunities werden nur angezeigt, wenn beide Screenshots verfügbar sind.
- **Gruppenberechtigungen (frühzeitiger Zugriff)** - Gewähren Sie Website-Zugriff nicht nur einzelnen Personen, sondern auch Benutzergruppen in Ihrer Organisation. Für Mitglieder, die sich nicht mehr im Verzeichnis Ihrer Organisation befinden, wird ein **Abzeichen für inaktive Benutzer** angezeigt.
- **Wiederherstellbare strukturierte Daten überspringen** — Probleme mit übersprungenen strukturierten Daten werden jetzt auf einer Registerkarte **Übersprungen** angezeigt, wo Sie sie wiederherstellen können.
- **Häufig gestellte Fragen zu strukturierten Datenvorschlägen** — Die häufig gestellten Fragen und Antworten zeigen nun genau die Frage-Antwort-Paare an, die bereitgestellt werden. Einzelne Paare können nicht mehr aus der Tabelle gelöscht werden.
- **Audit-Fortschritt vor dem Flug** - Die Bereitschaftsanzeige zeigt jetzt den Prozentsatz der bestandenen Audits an. Jede Kategorie zeigt an, wann ihre Audits noch ausgeführt werden, mit der Zahl „Bisher erfolgreich“, bis die Ergebnisse endgültig sind.
- **Abdeckung interner Preflight-Links** - Der Audit „Interne Links“ überprüft jetzt alle zulässigen Links desselben Hosts auf der Seite, einschließlich Links in wiederholten Komponenten wie Kartenlisten. Seitennavigations-Links sind nur enthalten, wenn **Seitennavigations-Links anzeigen** ausgewählt ist. Links außerhalb der Site-Navigation werden zuerst aufgelistet und Preflight zeigt eindeutig an, wenn eine Seite zu viele Links zum Einchecken in der Zeit hat.
- **Preflight-Header-Aktionen** - **reanalysieren** und **Schließen** bleiben immer im Preflight-Header sichtbar, und **Export** und **Einstellungen** wechseln bei begrenztem Platz in das Menü **Weitere Aktionen**.
- **Wiederholungen interner Preflight-Links** - Die Prüfung interner Links führt jetzt Wiederholungen von Links durch, die vorübergehend fehlschlagen, sodass ein kurzer Ausfall weniger wahrscheinlich als defekter Link gemeldet wird.
- **PreFlight-Fortschrittsanzeigen** - Verarbeitungsindikatoren werden jetzt nur noch in den laufenden Audits angezeigt, nicht in ihren Kategorien.
- **Opportunity-Details vor dem Flug** — Opportunities zeigen keine Schweregrade mehr an und CSV- und PDF-Exporte enthalten keinen Schweregrad mehr.

### Fehlerbehebungen

- Die Opportunity-Suche gibt jetzt konsistente Ergebnisse zurück, unabhängig von Groß-/Kleinschreibung, Akzenten, Bindestrichen oder zusätzlichen Leerzeichen, auch beim Einfügen eines Opportunity-Namens.
- Site Health Monitor listet PDF-Dokumente nicht mehr als Seiten auf.
- **Weitere Informationen** Links im Dialogfeld „Mit AEM Sites verbinden“, zusammengesetzte Schweregrade und Metrikkarten der Testversion werden jetzt in allen unterstützten Sprachen korrekt angezeigt.
- Lange URLs in Preflight-Opportunity-Details werden jetzt umschlossen, anstatt die Karte zu erweitern.

## &#x200B;12. bis 18. Oktober 2026 {#october-12-18-2026}

### Verbesserungen

- **Jira-Bulk-Tickets für Barrierefreiheit (Early Access)** - Probleme mit mehrfacher Barrierefreiheit, Farbkontrast und Formularbarrierefreiheit in Select und Erstellen eines Jira-Tickets mit einem gruppierten Titel und einem einzigen kombinierten Code-Fix-Anhang.
- **Metriken des Site-Health-Monitors** — Der Site-Health-Monitor verwendet nicht mehr die Metrik der eingestellten Clickthrough-Rate (CTR) in seiner Konsistenzlogik oder seinem Dashboard.
- **Preflight-Site-Matching** - Wenn eine Seite mit mehr als einer eingegliederten Site übereinstimmt, erklärt Preflight das Problem und lässt Sie mit einer der übereinstimmenden Sites fortfahren.
- **Vorschläge für ALT-Text vor dem Flug** - Gelegenheiten für ALT-Text zeigen den vorgeschlagenen ALT-Text als einsatzbereiten Vorschlag an, gefolgt vom Grund für den Vorschlag, wenn einer verfügbar ist.
- **PreFlight Lorem Ipsum-Details** - Wenn Platzhaltertext in einem Attribut gefunden wird, z. B. im Alternativtext eines Bildes, zeigt die Opportunity an, welches Attribut übereinstimmt.

### Fehlerbehebungen

- Opportunitys mit veralteten Vorschlägen zeigen jetzt auf den Seiten Opportunitys-Liste und Details einen einheitlichen Status an.

## &#x200B;5. bis 11. Oktober 2026 {#october-5-11-2026}

### Neue Funktionen

- **Häufig gestellte Fragen zur Ansicht „Strukturierte Daten bereitgestellt“ (Early Access)** — Eine **bereitgestellte Ansicht** listet bereitgestellte häufig gestellte Fragen zu strukturierten Daten und Fehlerbehebungen auf und zeigt die Seite an, auf der jede Fehlerbehebung angewendet wurde, einschließlich eines Links zum Öffnen in AEM.

### Verbesserungen

- **Site-Warnhinweise und Core Web Vitals (frühzeitiger Zugriff)** - Wechseln Sie mit einem Klick zwischen Site-Warnhinweisen und Core Web Vitals-Vorschlägen. Warnhinweis-Incidents-Link zu verfügbaren Fehlerbehebungen, und Core Web Vitals-Zeilen zeigen ein **Warnhinweis**-Badge, wenn die Seite über einen Website-Warnhinweis verfügt.
- **Preflight im universellen Editor** - Prüfungen im universellen Editor verwenden jetzt den gerenderten Inhalt der Seite, wodurch sie schneller und zuverlässiger werden.
- **PreFlight-Link-Details** - Beschädigte Links, die vom Link-Checker von AEM gekennzeichnet werden, zeigen jetzt den sichtbaren Text des Links anstelle einer CSS-Auswahl an.

### Fehlerbehebungen

- Das Verbinden eines Google Ads-Kontos in Experience Cloud wird jetzt zuverlässig abgeschlossen. Die Kontoauswahl wird nach dem Speichern der Auswahl nicht mehr erneut geöffnet. Die Verbindungskarte wird nach dem Trennen der Verbindung aktualisiert.
- **Bereitstellen** in einer einzelnen Zeile mit häufig gestellten Fragen und strukturierten Daten öffnet jetzt das Dialogfeld Multi-Site-Manager , in dem Sie auswählen können, ob die Quellseite oder nur die lokale Seite aktualisiert werden soll.

## &#x200B;28. September bis 4. Oktober 2026 {#september-28-october-4-2026}

### Neue Funktionen

- **Gelegenheit für Personal-KI-Agenten (frühzeitiger Zugriff)** — Filtern Sie Möglichkeiten, mit denen Personal-KI-Agenten Ihre Site lesen und mit ihr interagieren können, und erhalten Sie Abzeichen und Anleitungen, die die Vorteile erläutern.

### Verbesserungen

- **Beschädigte Bereitstellung interner Links (frühzeitiger Zugriff)** - Geben Sie eine Ersatz-URL für einen Link an, der nicht automatisch korrigiert werden kann, und stellen Sie das validierte Update bereit.
- **Veröffentlichungsstatus für Alt-Text** - Ermitteln Sie, wann eine Änderung des Alt-Texts live auf der veröffentlichten Seite bestätigt wird, wobei der Status „Fehler löschen“ und „erneute Erkennung“ erhalten bleibt.
- **Core Web Vitals-Code-Patches** — Überprüfen Sie die Patches dateiweise mit Zeilennummern und hervorgehobenen Hinzufügungen und Löschungen.
- **Bereitstellung von Core Web Vitals-Code (frühzeitiger Zugriff)** — Senden Sie geeignete Code-Patches als Pull-Anfrage in Ihrem konfigurierten Code-Repository.

### Fehlerbehebungen

- Forms-Barrierefreiheitsmöglichkeiten unterstützen jetzt das Erstellen von Jira-Problemen.
- Mithilfe von Follow-up-Links zur Bereitstellung wird jetzt das konfigurierte Code-Repository geöffnet.
- Detaillierte Barrierefreiheitsberichte werden jetzt geöffnet und zeigen ihren Inhalt an, anstatt zur Startseite weiterzuleiten oder leer zu erscheinen.
- Die Anzahl der bereitgestellten Alt-Texte und die Datumgruppen stimmen nun mit den angezeigten Fehlerbehebungen überein, ohne dass leere Gruppen für die fehlgeschlagene Bereitstellung vorhanden sind.
- Beim Wiederherstellen übersprungener Sitemap- und Core Web Vitals-Vorschläge wird ihr Status jetzt zuverlässig aktualisiert.

## &#x200B;21. bis 27. September 2026

### Verbesserungen

- **Häufig gestellte Fragen zur Bereitstellung strukturierter Daten (Early Access)** - Wählen Sie für Seiten, die mit AEM Multi-Site Manager verwaltet werden, aus, ob strukturierte Datenaktualisierungen auf die Quellseite oder nur auf die lokale Seite angewendet werden sollen.
- **Formularbereitstellung** - Stellen Sie die Fehlerbehebung, die mit der ausgewählten Formularvariante verknüpft ist, zuverlässig bereit.
- **Lokalisierte Erlebnisse** - Berechtigungsbeschriftungen und abgeschnittene Tabelleninhalte sind in den unterstützten Sprachen klarer.

### Fehlerbehebungen

- Patch-Downloads für Core Web Vitals sind immer verfügbar, wenn ein Patch vorhanden ist.
- CSV-Exporte behalten jetzt lokalisierte Zeichen in Excel bei.
- Leistungsmetriken bleiben beim Laden nicht mehr hängen, wenn die Quelldaten unvollständig sind.

## &#x200B;14. bis 20. September 2026

### Verbesserungen

- **Granulare Berechtigungen** - Administratoren können Mitgliedern Zugriff auf ausgewählte Opportunity-Typen gewähren und gleichzeitig Site-weite Berechtigungen separat verwalten.

### Fehlerbehebungen

- Die Metadatenbereitstellung stellt jetzt die Warnung wieder her, die beim Korrigieren einer lokalen Seite angezeigt wird, die die Vererbung unterbricht.

## &#x200B;7. bis 13. September 2026

### Neue Funktionen

- **Platzierungsausschlüsse für Google Ads** — Überprüfen Sie die Platzierungsrisiken für verbundene Google Ads-Konten und laden Sie Site-spezifische Ausschlusslisten für automatisierte und Performance Max-Kampagnen herunter.

### Verbesserungen

- **Anleitung zu Bereitstellungsfehlern** — In Fehlermeldungen wird jetzt erläutert, ob für eine Inhaltsaktualisierung ein Verbindungszugriff, ein erneutes Überprüfen oder Support erforderlich ist.

### Fehlerbehebungen

- Die Werte und Layouts der Berichte zur Barrierefreiheit werden jetzt in allen unterstützten Sprachen deutlicher angezeigt.
- Die Gesamtwerte für Paid Traffic-Kanal und -Plattform enthalten jetzt nicht klassifizierten Traffic.
- Die unterbrochenen Zählungen der bereitgestellten Backlinks stimmen jetzt mit den angezeigten Zeilen überein, einschließlich des Status der zurückgesetzten und aufgestockten Bereitstellung.
- Berechtigte Edge Delivery Services-Sites werden nicht mehr fälschlicherweise für die Bereitstellung fehlerhafter Links blockiert.

## &#x200B;31. August bis 6. September 2026

### Verbesserungen

- **AEM-Inhaltsverbindungen** - In den Einstellungen werden jetzt von AEM erstellte Edge Delivery Services-Konfigurationen erkannt, deren Quelldetails beibehalten und nicht unterstützte Quell-URLs vor dem Speichern blockiert.
- **Test-Onboarding** — Der Domäneneintrag erklärt jetzt die unterstützten Anforderungen an die Produktions-Site, bevor eine Test-Site hinzugefügt wird.

### Fehlerbehebungen

- Bezeichnungen und Selektoren für Paid Traffic-Monate werden nun in allen unterstützten Sprachen korrekt angezeigt.
- CSV-Exporte verwenden jetzt die richtige Seiten-URL jedes Barrierefreiheitsproblems.
- Berechtigte Edge Delivery Services-Sites werden nicht mehr fälschlicherweise für die Bereitstellung von Alt-Text blockiert.

## &#x200B;20. bis 27. August 2026

### Neue Funktionen

- **Ansicht von Warnhinweisen** - Überprüfen Sie einen 90-tägigen Zeitrahmen automatisch erkannter Site-Health-Vorfälle, korrelieren Sie Änderungen mit Bereitstellungen und Inhaltsaktualisierungen und überprüfen Sie die betroffenen Seiten und Leistungsmetriken an einem Ort.
- **Berichte und Erfolge** - Im Bereich „Berichte“ können Sie den Optimierungsverlauf, Leistungstrends sowie die Vor- und Nachkriegserfolge prüfen, anhand derer Sie die Auswirkungen Ihrer Optimierungsarbeit kommunizieren können.
- **Neue Funktionen und Hilfe-Center** — Entdecken Sie kürzlich veröffentlichte Funktionen, öffnen Sie die Produktdokumentation und greifen Sie direkt über das In-App-Hilfe-Center auf die Versionshinweise zu.
- **Google Ads-Verbindung (frühzeitiger Zugriff)** - Verbinden Sie ein Google Ads-Konto, um Paid-Traffic-Leistungsdaten in Sites Optimizer-Opportunities und -Empfehlungen zu integrieren.

### Verbesserungen

- **Opportunity-Listensteuerelemente** — Opportunities nach URL, Startstatus, Priorität oder Neuigkeit filtern und sortieren, Ansichten in der URL für die Freigabe speichern und Vorschlagsdaten in CSV exportieren.
- **Workflow-Steuerelemente für Vorschläge** - Bearbeiten von KI-generierten Vorschlägen vor der Bereitstellung, Ignorieren einzelner Vorschläge, Überspringen vollständiger Opportunitys und Wiederherstellen übersprungener Opportunitys, wenn sie wieder relevant werden.
- **Bereitstellungsverlauf** - Überprüfen Sie den Bereitstellungsverlauf nach Datum, unterscheiden Sie automatische Bereitstellungen von Änderungen, die als manuell bereitgestellt markiert sind, und folgen Sie Pull-Request-Links für Code-basierte Fehlerbehebungen.
- **Marken- und Slack-Integrationen** — Select ist eine Adobe GenStudio-Marke für die Erstellung von Inhalten innerhalb der Marke und gibt relevante Optimierungsaktualisierungen an einen konfigurierten Slack-Kanal weiter.

## &#x200B;6. bis 19. August 2026

### Neue Funktionen

- **Preflight im AEM Sites-Seiteneditor** - Wenn Ihre Authoring-Umgebung mit AEM 2026.7.0 oder höher ausgeführt wird, können Sie Preflight direkt über die Seiteneditor-Symbolleiste öffnen, um die aktuelle Seite zu analysieren, ohne den Authoring-Workflow zu verlassen.
- **PreFlight-Exportoptionen** - Exportieren Sie PreFlight-Ergebnisse als CSV oder PDF mit Optionen zum Einschließen von durchlaufenen Metadaten und Audits, wodurch die Freigabe von Ergebnissen und die Nachverfolgung der Bereitschaft erleichtert werden.

### Verbesserungen

- **Details zur Preflight-Sitzung** - Wenn Sie eine vorherige Audit-Sitzung fortsetzen, zeigt Preflight an, wann der Durchlauf durchgeführt wurde, und erleichtert die Identifizierung betroffener Elemente durch die Anzeige von lesbarem Text oder einer CSS-Auswahl.

## &#x200B;1. bis 19. Juli 2026

### Neue Funktionen

- **Berechtigungsverwaltung (Early Access)** — Benutzer mit der Funktion „Benutzer verwalten“ können jetzt den Site-Zugriff über eine neue Registerkarte „Berechtigungen“ steuern. Suchen Sie Personen nach Name oder E-Mail und gewähren oder widerrufen Sie bestimmte Funktionen. Aktionen, die ein Benutzer nicht ausführen darf, werden mit einer QuickInfo deaktiviert, die erklärt, wie der Zugriff angefordert wird.
- **Bereitstellungsstatus-Badges** - Fehlerkorrekturen, die als manuell bereitgestellt gekennzeichnet sind, zeigen jetzt in der Ansicht „Bereitgestellt“ ein eigenes Badge „Als bereitgestellt“ an, sodass manuelle Aktualisierungen von automatischen Bereitstellungen unterschieden werden können.

### Verbesserungen

- **Automatische Fehlerbehebung für GitHub (Cloud Manager)** — Code-Patch-Autokorrektur für Opportunities wie Core Web Vitals, Sicherheit und Barrierefreiheit von Formularen kann jetzt Pull-Anfragen für auf GitHub gehostete bring-your-own-git-Repositorys von Cloud Manager auslösen, die mit der bestehenden Unterstützung für GitLab, Bitbucket und Azure DevOps übereinstimmen. Mit dem neuen Umschalter Einstellungen können Sie die einmalige Einrichtungsbestätigung für Ihre Site steuern.
- **Automatische Fehlerbehebung über Verzweigung (Cloud Manager Standard)** — Die automatische Fehlerbehebung über Verzweigung ist jetzt für Cloud Manager Standard-Repositorys verfügbar, wenn sie für Ihre Site aktiviert ist.
- **Bereitgestellte Ansicht: Durchgeführt von** - In der bereitgestellten Ansicht wird nun über die neuen Spalten „Durchgeführt von“ und „Status zuletzt aktualisiert“ angezeigt, wer jede Fehlerbehebung als bereitgestellt und wann ihr Status zuletzt aktualisiert wurde.
- **Google Ads-Feedback zum Trennen der Verbindung** — Wenn Sie ein Google Ads-Konto in den Einstellungen trennen, wird jetzt der Status „Verbindung wird getrennt…“ angezeigt, mit der Fehlermeldung „Zulässig“, wenn die Trennung fehlschlägt, damit Sie es erneut versuchen können.

### Fehlerbehebungen

- Die Opportunity ARIA-Beschriftungen reparieren zeigt jetzt die richtige Seiten-URL im Dialogfeld Details an, wenn eine Fehlerbehebung mehrere Seiten umfasst.
- Die Informationsmeldung zum Überspringen des Dialogfelds wird jetzt korrekt mit ordnungsgemäß ausgerichtetem Text auf Koreanisch, vereinfachtes Chinesisch und traditionelles Chinesisch angezeigt.
- Verwandte Dialogfelder für ALT-Text und ungültige oder fehlende Metadaten werden jetzt zuverlässig geladen, und die Ansicht „Ungültige oder fehlende bereitgestellte Metadaten“ und die Korrekturen von Meta-Tags funktionieren jetzt korrekt mit dem neuesten Vorschlagsformat.

## &#x200B;11. bis 22. Mai 2026

### Neue Funktionen

- **Site-Warnhinweisbericht (frühzeitiger Zugriff)** - Ein neuer 90-tägiger Site-Warnhinweisbericht bietet eine vierteljährliche Übersicht über den Zustand Ihrer Site, wobei farbcodierte tägliche Blöcke verwendet werden, um Zeiträume mit erhöhten Warnhinweisen hervorzuheben, damit Sie Trends im Zeitverlauf schnell identifizieren und untersuchen können.
- **Onboarding von betrieblichen Telemetriedaten** - Websites, die noch keine betrieblichen Telemetriedaten verbunden haben, erhalten jetzt ein beständiges Banner auf der Startseite und ein geführtes Onboarding-Dialogfeld, um die Einrichtung abzuschließen, sodass Sie vollständige Einblicke in die Leistung von echten Benutzern erhalten.
- **Alternativtext: Sensibilisierung für den Multi-Site-Manager** — Beim Generieren von Alternativtext-Fehlerbehebungen für Sites, die AEM Multi-Site-Manager oder Sprachkopie verwenden, prüft Sites Optimizer jetzt, ob Fehlerbehebungen sicher auf jede Sprachvariante angewendet werden können, bevor es sie vorschlägt.

### Verbesserungen

- **Genauigkeit des Alternativtexts** - Vorschläge für Alternativtext stammen jetzt aus dem neuesten Auditsignal, und neu erkannte Probleme werden auf den Registerkarten „Aktuelle Probleme“ und „Bereitgestellt“ angezeigt, um einen vollständigen Überblick zu erhalten.

### Fehlerbehebungen

- Der Status der Schaltfläche Bereitstellen gibt jetzt korrekt an, ob eine Fehlerbehebung tatsächlich bereitgestellt werden kann.
- Dunkles Design wird jetzt bei der Seitenaktualisierung korrekt angewendet.
- Berichte zeigen Datumsangaben im Gebietsschema des Benutzers an.
- Regionale Voreinstellungen für Sprache und Zahlen-/Datumsformat können jetzt unabhängig konfiguriert werden.
- Beschädigter Bild-Alternativtext ist jetzt für Bildschirmlesehilfen zugänglich.

## &#x200B;21. April bis 10. Mai 2026

### Neue Funktionen

- **Kein Onboarding-Status der Site** - Kunden, die noch keine Site hinzugefügt haben, sehen jetzt auf der Startseite eine klare, umsetzbare Eingabeaufforderung für einen schnellen Einstieg.
- **Dokumentation im Hilfe-Center** - Die AEM Sites Optimizer-Dokumentation zu Experience League ist jetzt direkt über das In-App-Hilfe-Center zugänglich, ohne das Produkt verlassen zu müssen.

### Fehlerbehebungen

- Sites ohne aktive Vorschläge zeigen jetzt korrekt das Dialogfeld Aktion erforderlich an.
- Übersprungene Vorschläge werden jetzt erwartungsgemäß auf der Registerkarte Ignoriert angezeigt.
- Dropdown-Listen für die Auswahl von Paid Traffic reduzieren übersetzten Text nicht mehr.
- Die Seitenauswahl der Sitemap hat jetzt die richtige Größe.

## &#x200B;13. März bis 20. April 2026

### Neue Funktionen

- **Onboarding-Testversionen** - Für neue Testbenutzer wird jetzt ein geführter Einrichtungsablauf verwendet: Geben Sie Ihre Domain ein, warten Sie auf die Analyse und erkunden Sie dann Ihre ersten Opportunities - keine Konfiguration erforderlich, um zu beginnen.
- **Seite „Probeabonnements“** — Probeabobenutzende können Opportunitys suchen, sortieren und filtern, wobei drei entsperrte Vorschläge und die verbleibenden Vorschläge in einer gesperrten Vorschau mit einer Upgrade-Eingabeaufforderung angezeigt werden.
- **Monatlicher Optimierungsfortschritt** - In einer Fortschrittsleiste auf der Startseite wird angezeigt, wie viele Optimierungsaktionen Sie in diesem Monat durchgeführt haben. So bleiben Sie immer auf dem Laufenden, was Ihre Website-Integritätsziele angeht.
- **Audit-Ziel-URLs (frühzeitiger Zugriff)** - Unter „Einstellungen“ können Sie jetzt bis zu 100 benutzerdefinierte URLs angeben, um sicherzustellen, dass diese Seiten immer in Audits enthalten sind.
- **Konfiguration des Bereitstellungstyps** — In den Einstellungen können Sie jetzt den Bereitstellungstyp Ihrer Site angeben (Edge Delivery Services, AEM Cloud Service oder AEM Managed Services) und Ihren Inhaltsanbieter verbinden.
- **Core Web Vitals-Neugestaltung** - Die Core Web Vitals-Opportunity wurde mit Jira-Verknüpfung, CSV-Download und Mehrfachauswahl-Unterstützung für Batch-Aktionen neu gestaltet.
- **Zerbrochene Backlinks - Einheitliche Tabelle** - Zerbrochene Backlinks aus allen Quellen werden jetzt in einer einzigen einheitlichen Tabelle angezeigt, mit der Möglichkeit, CDN-Umleitungsregeln direkt zu exportieren.
- **Kein CTA über dem Ordner: Für Autor bereitstellen** — Fehlerbehebungen für den Fehler „Kein CTA über dem Ordner“ können jetzt direkt in AEM Author bereitgestellt werden.
- **Forms-AutoFix-Bereitstellung** — Opportunity-Fehlerbehebungen für Forms können jetzt direkt in der AEM-Autoreninstanz bereitgestellt werden.
- Unterstützung für **AEM Multi-Site-Manager** — Gelegenheiten, die sich auf mehrere Sprachkopien einer Site auswirken, geben jetzt mithilfe einer Spalte mit dem Wert „Behoben bei“ an, auf welche Stamm-Site die Korrektur angewendet wurde.
- **Fehlgeschlagene Fehlerbehebungen überspringen** - Sie können jetzt einzelne Fehlerbehebungen überspringen, bei denen die Bereitstellung fehlgeschlagen ist, sodass Ihr Workflow entsperrt bleibt.
- **Im AEM-Editor öffnen** — Die Vorschläge der Opportunities enthalten jetzt einen direkten Link, um die betroffene Seite im Visual Editor von AEM zu öffnen und so Inline-Bearbeitungen vorzunehmen.

## &#x200B;28. Februar bis 13. März 2026

### Neue Funktionen

- **Opportunity-Intention-Mismatch-Opportunity** - Ein neuer Opportunity-Typ identifiziert Landingpages mit bezahltem Traffic, die keine Konversionen durchführen, sowie Metriken zu Bounce-Rate, Kosten pro Klick und Traffic, damit Sie Verbesserungen auf Landingpages priorisieren können.
- **Kein CTA über dem Falz** — Diese Opportunity ist jetzt ein dedizierter First-Class-Typ mit einer eigenen Detailseite und Filterung, was das Nachverfolgen und Priorisieren von Konversionsverbesserungen erleichtert.
- **URL-Vorschläge für Sitemaps** - Die Sitemap-Opportunity schlägt jetzt Ersatz-URLs für Seiten mit 404-Fehlern vor, um die Korrektur fehlerhafter Sitemap-Einträge zu erleichtern.
- **Beschädigte Backlinks neu gestaltet** - Die Detailseite für beschädigte Backlinks wurde neu gestaltet, um die Übersichtlichkeit und Benutzerfreundlichkeit zu verbessern.

### Verbesserungen

- **Top Organic Search Pages V2** - Organische Traffic-Daten stammen jetzt aus einem 30-tägigen Ahrefs-Datensatz und bieten umfassendere und verwertbare Einblicke in die Suchleistung.
- **Sicherheitslücken: Abhängigkeitsstruktur** — Details zu Sicherheitslücken enthalten jetzt eine Visualisierung der Abhängigkeitsstruktur, damit Sie die volle Auswirkung einer Schwachstelle auf Ihr gesamtes Projekt verstehen können.

## &#x200B;14. bis 27. Februar 2026

### Neue Funktionen

- **Top-Organische Suchseiten** - Der Site Health Monitor enthält jetzt eine dedizierte Registerkarte, die die wichtigsten organischen Traffic-Seiten Ihrer Site anzeigt, sodass Sie sehen können, welche Inhalte den meisten Such-Traffic verursachen.
- **AutoFix V2** für alternativen Text - Vor der Bereitstellung einer Fehlerbehebung für alternativen Text können Sie eine Bewertung der „Fixierbarkeit prüfen“ vor dem Flug durchführen, um zu überprüfen, ob die Fehlerbehebung erfolgreich auf Ihren Inhalt angewendet werden kann.
- **Bereitgestellte Ansicht für ALT-Text** — ALT-Text-Fehlerbehebungen werden jetzt auf der Registerkarte „Bereitstellen“ angezeigt, sodass Sie neben den aktuellen offenen Problemen einen vollständigen Verlauf der Verbesserungen der Barrierefreiheit erhalten.
- **Gate für die Bereitstellung durch externe Organisationen** - Beim Bereitstellen von Fehlerbehebungen für eine extern verwaltete Site ist jetzt ein expliziter Bestätigungsschritt erforderlich, um versehentliche Änderungen zu verhindern.

### Verbesserungen

- **Ausnahmen für Meta-Tags-URLs** - Bestimmte URLs können jetzt über die -Konfiguration von der Meta-Tags-Validierung ausgeschlossen werden, wodurch Fehlalarme bei absichtlich kurzen oder nicht standardmäßigen Titeln reduziert werden.
- **Erweiterte URL-Filterung** - Opportunity-Listen unterstützen jetzt beim Filtern nach URL den Präfixabgleich von Unterrouten, wodurch es einfacher wird, sich auf bestimmte Bereiche Ihrer Site zu konzentrieren.
- **Verbesserte Trenddiagramme** - Traffic-Trenddiagramme verarbeiten jetzt die Daten über das Jahr hinweg korrekt, sodass irreführende Einbrüche an den Jahresgrenzen entfernt werden.

## &#x200B;6. bis 13. Februar 2026

### Neue Funktionen

- **Wartungsmodus** - Sites Optimizer verarbeitet jetzt geplante Wartungsfenster problemlos und zeigt eine klare Statusmeldung an, anstatt unvollständige oder irreführende Daten während der Ausfallzeit anzuzeigen.
- **Bereitgestellte Ansicht für fehlerhafte Backlinks** — Fehlerhafte Backlinks werden jetzt auf einer Registerkarte „Bereitgestellt“ nachverfolgt, gruppiert nach Datum, damit Sie Ihren Korrekturverlauf auf einen Blick sehen können.
- **Kein CTA über dem Falz-Opportunity-Typ** — Ein neuer Opportunity-Typ zeigt Seiten an, auf denen über dem Falz kein eindeutiges call-to-action zu sehen ist, was Ihnen dabei hilft, Seiten mit geringem Konversionspotenzial zu identifizieren und zu verbessern.
- **Jira-Integration für Barrierefreiheit und Farbkontrast (Early Access)** — Barrierefreiheitsmöglichkeiten für Forms und Farbkontrast können jetzt direkt mit Jira-Tickets verknüpft werden, um die Problemverfolgung innerhalb Ihres bestehenden Workflows zu optimieren.

### Verbesserungen

- **Bereitgestellte Ansichten für Meta Tags und Sicherheit** — Meta Tags und Sicherheitsmöglichkeiten umfassen jetzt nach Datum gruppierte bereitgestellte Registerkarten, in Übereinstimmung mit anderen Opportunity-Typen.
- **Bereitstellungs-Tracking für Alt-Text** — „Als bereitgestellt markieren“ ist jetzt für Alt-Text-Korrekturen verfügbar, und manuell bearbeiteter Alt-Text wird in allen Neuanalyseausführungen beibehalten.

## &#x200B;26. Januar bis 6. Februar 2026

### Neue Funktionen

- **Bereitgestellte Ansicht für Canonical &amp; Hrefang** — Änderungen an Opportunitys für Canonical und Hrefang werden jetzt nach Bereitstellungsdatum in einer Registerkarte „Bereitgestellt“ gruppiert, sodass Sie einen klaren Verlauf darüber erhalten, was behoben wurde und wann.
- **CSV-Export** - Sie können jetzt Opportunity-Daten für Opportunity-Daten mit hohem organischen Low-CTR- und Forms-Opportunities für Offline-Analysen und -Berichte in CSV exportieren.
- **Favoriten-Opportunities** - Beginnen Sie jede Gelegenheit in der Kopfzeile, um sie Ihren Favoriten hinzuzufügen, wodurch Sie schneller zu den Opportunitys zurückkehren können, an denen Sie aktiv arbeiten.
- **Bereitgestellte Ansicht für Umleitungsketten** — Fehlerkorrekturen der Umleitungskette können jetzt direkt auf der Detailseite als „Bereitstellen“ markiert werden.

### Verbesserungen

- **Verbesserte Kostenschätzungen für Cookie-Banner** — Kostenberechnungen für die Cookie-Banner-Opportunity wurden verfeinert, um die Genauigkeit zu erhöhen.

## &#x200B;16. bis 23. Januar 2026

### Neue Funktionen

- **Site-Health-Monitor (allgemeine Verfügbarkeit)** — Der Site-Health-Monitor ist jetzt für alle Kunden verfügbar und bietet einen kontinuierlichen Überblick über den Performance-Status Ihrer Site. Beim Onboarding werden neue Sites automatisch eingerichtet.
- **Unterstützung von Unterpfaden-Sites** — Sites, die sich auf bestimmte URL-Unterpfade beziehen, werden jetzt im Sites Health Monitor vollständig unterstützt.

### Verbesserungen

- **Verwertbare Datenhinweise** - Bei Paid Traffic-Gelegenheiten mit weniger als 1.000 Seitenansichten wird jetzt ein Datenhinweis angezeigt, der Ihnen dabei hilft, Optimierungsbemühungen auf Bereiche zu konzentrieren, in denen Traffic-Daten statistisch aussagekräftig sind.
- **Flexible Meta-Titelvalidierung** - Die Mindestzeichenanforderung für Meta-Titel wurde reduziert, sodass Sie jetzt präzisere Seitentitel erstellen können.
- **Lokalisiertes Dialogfeld „Neue Funktionen“** - Das Dialogfeld für In-App-Funktionsankündigungen wird jetzt in der von Ihnen bevorzugten Sprache angezeigt.
- **Veröffentlichungs-Badge** - Variationen der jetzt bereitgestellten Opportunity mit hohem organischen Low-CTR-Wert weisen das Badge „Veröffentlicht“ auf, wodurch es einfacher ist, aktive von ausstehenden Änderungen zu unterscheiden.
- **Links zu Pull-Anfragen in Barrierefreiheit** - Die Registerkarte Bereitgestellt der Barrierefreiheitsmöglichkeit zeigt jetzt für jede Fehlerbehebung die zugehörige URL für Pull-Anfragen an, was die Rückverfolgung von Änderungen an Ihrem Versionsverlauf erleichtert.
