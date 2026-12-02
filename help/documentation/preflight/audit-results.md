---
title: Audit-Ergebnisse in Preflight
description: Erfahren Sie, wie Sie die Ergebnisse des Preflight-Audits, die Ergebnisanzeige und Auditkategorien interpretieren und zu Opportunities in der Vorschau navigieren.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1849'
ht-degree: 1%
---

# Audit-Ergebnisse in Preflight

Nach Abschluss der Audits zeigt Preflight die Ergebnisse im Ergebnis-Dashboard an. Das Dashboard zeigt einen Gesamtergebniszähler und die gefundenen Chancen an, gruppiert nach Auditkategorie. Innerhalb jeder Kategorie werden bei individuellen Audits spezifische Elemente identifiziert, die überprüft oder korrigiert werden müssen.

## Symbolleiste

Die Symbolleiste am oberen Rand des Ergebnis-Dashboards enthält Aktionen für die aktuelle Ausführung:

* **Erneut analysieren** - Beginnen Sie einen brandneuen Audit-Durchgang auf der aktuellen Seite. Bei der Neuanalyse werden die angezeigten Ergebnisse immer verworfen und alle Prüfungen werden erneut ausgeführt. Verwenden Sie sie daher, wann immer Sie neue Ergebnisse wünschen - beispielsweise nach der Bearbeitung der Seite. Select **Neu analysieren** in der Symbolleiste.
* **Exportieren** - Laden Sie die aktuelle Ausführung als **CSV**-Datei (tabellenfreundlich) oder als **PDF**-Datei (formatiertes Dokument) herunter. Wählen Sie je nach Umgebung **Exportieren** aus der Symbolleiste oder aus den **weiteren Aktionen** (**…**) Menü.
* **Optionen** - Verwenden Sie **Links zur Site-Navigation anzeigen**, um Links zur Site-Navigation einzuschließen (derzeit nur interne Links). Select **Optionen** (das Schiebereglersymbol) oder **Weitere Aktionen** öffnen (**…**) und wählen Sie **Optionen** aus. Optionen sind vor oder nach dem Ausführen verfügbar, aber nicht während der Ausführung von Audits. Siehe [Links zur Site-Navigation einschließen](./opportunities/seo/internal-links.md#include-site-navigation-links).
* **Einstellungen** - Öffnen Sie in AEM Sites Optimizer die [Audit-Einstellungen vor dem Flug](./audit-settings.md) der Site, z. B. zu ignorierende Links, in einer neuen Browser-Registerkarte. Im Gegensatz zu **Optionen** gelten diese Einstellungen für alle Personen, die Preflight auf der Website ausführen. Select **Einstellungen** (Zahnradsymbol) oder **Weitere Aktionen** öffnen (**…**) und wählen Sie **Einstellungen** aus.
* **Hilfe** - Öffnen Sie die Preflight-Dokumentation in einer neuen Browser-Registerkarte. Select **Hilfe** (das Fragezeichen-Symbol) oder **Weitere Aktionen** öffnen (**…**) und wählen Sie **Hilfe**. Hilfe ist auch während der Ausführung von Audits verfügbar.

![Das Menü „Mehr Aktionen“ in der Preflight-Kopfzeile mit Export, Optionen, Einstellungen und Hilfe](./assets/audit-results/more-actions-menu.png){align="center"}

Wenn Sie eine Einstellung nach einem Durchlauf ändern, zeigen ein Punkt auf **Neu analysieren** und die Beschriftung **Neu analysieren, um neue Einstellungen anzuwenden** an, dass die angezeigten Ergebnisse eine andere Einstellung verwendet haben. Select **Erneut analysieren**, um die gespeicherte Einstellung auf eine neue Ausführung anzuwenden.

Beim Exportieren können Sie auch auswählen, was einbezogen werden soll:

* **Metadatentabelle einschließen** - Fügen Sie eine Tabelle mit Ausführungsdetails hinzu, z. B. Host, Inhaltspfad und Generierungsdetails.
* **Bestehende Audits einschließen** - Schließt die Audits ein, die ohne Opportunities bestanden wurden, nicht nur die gefundenen Opportunities.

Audits, die nicht abgeschlossen werden konnten, sind immer enthalten, egal, was Sie auswählen. Weitere Informationen finden Sie unter [Nicht abgeschlossene Prüfungen](#audits-that-could-not-be-completed).

>[!NOTE]
>
>CSV- und PDF-Exporte verwenden Ihre Sprache der Benutzeroberfläche. Text auf Ihrer Seite, z. B. Elementtext und URLs, wird nicht übersetzt. Einige Auditdetails sind nur auf Englisch verfügbar.

## Ergebniszähler

Oben im Dashboard zeigt die Ergebnisanzeige die gesamten Auditergebnisse an. Angezeigt wird der Prozentsatz der Prüfungen, die ohne Opportunities abgeschlossen wurden, mit der Bezeichnung **% bestanden** sowie die Gesamtzahl der in allen Prüfungen gefundenen Opportunitys. **85 % wurden bestanden** bedeutet beispielsweise, dass 85 % der abgeschlossenen Prüfungen keine Chancen gefunden haben. Dieser Prozentsatz beschreibt die Audit-Ergebnisse, nicht den Fortschritt während des Durchgangs.

![Die Ergebnisanzeige und Auditkategorien im Preflight-Dashboard](./assets/overview/hero.png){align="center"}

Wenn Sie eine Ausführung anzeigen, die von einer vorherigen Sitzung neu geladen wurde, zeigt die Kopfzeile an, wie lange sie durchgeführt wurde - zum Beispiel *gestern*. Weitere Informationen finden Sie unter [Fortsetzen einer vorherigen Sitzung](./audits.md#continue-a-previous-session).

Während die Audits noch ausgeführt werden, zeigt das Dashboard **Analysierende Seite** mit einem kurzen Status darunter an. Zunächst wird eine Fortschrittsleiste angezeigt, bevor benannte Auditkategorien eintreffen. Danach wird ein Verarbeitungsanzeiger nur noch neben jedem Audit angezeigt, das noch ausgeführt wird, nicht in seiner Kategorie. Wenn alle Prüfungen abgeschlossen sind, zeigt das Messgerät den endgültigen Prozentsatz und die Anzahl der Vertriebschancen an.

## Audit-Kategorien

PreFlight gruppiert verwandte Prüfungen in Kategorien, z. B. **SEO** und **Barrierefreiheit**. Jede Kategorie wird als Karte angezeigt, die die Anzahl der gefundenen Opportunitys anzeigt oder angibt, dass alle ihre Audits ohne Opportunitys erfolgreich waren.

Erweitern Sie eine Kategorie, um ihre individuellen Audits anzuzeigen. Bei jedem Audit wird angezeigt, ob Opportunities bestanden oder gefunden wurden, eine kurze Beschreibung und eine Anzahl der gefundenen Opportunitys. Select hat ein Audit durchgeführt, bei dem Möglichkeiten zum Öffnen der Detailseite gefunden wurden.

Eine Kategorie kann Ergebnisse anzeigen, während einige ihrer Prüfungen noch laufen. Ihr Status lautet beispielsweise, dass **3/3 Audits bisher bestanden wurden**. Diese Anzahl umfasst nur die Audits, die Ergebnisse zurückgegeben haben. Sie kann sich also ändern, wenn weitere Ergebnisse eingehen. Erweitern Sie die Kategorie, um zu sehen, welche Audits noch ausgeführt werden. Eine Kategorie ohne Opportunities zeigt erst nach Abschluss ihrer ausstehenden Arbeiten ihr Häkchen mit einem Häkchen an.

### Audits, die nicht abgeschlossen werden konnten

Gelegentlich kann eine Prüfung für eine Seite nicht abgeschlossen werden, z. B. weil die Prüfung die Seite nicht auswerten konnte oder auf einen Fehler gestoßen ist. Preflight zeigt eine solche Prüfung nicht als bestanden an. Stattdessen:

* Die Zeile Audit zeigt ein neutrales Symbol und den Grund, warum das Audit nicht abgeschlossen werden konnte, anstelle der üblichen Beschreibung an. Wenn der Grund dies nahe legt, führen Sie Preflight erneut aus, um es erneut zu versuchen.
* Die Prüfung wird in der Zahl **% bestanden** und in der Anzahl der befolgten Prüfungen ihrer Kategorie als nicht bestanden gezählt.
* In seiner Kategorie ist das Häkchen nicht vollständig.
* Der exportierte Bericht listet immer die Prüfung und ihren Grund auf, auch wenn **Bestehende Prüfungen einschließen** nicht ausgewählt ist. In der Zusammenfassung des Berichts steht nie, dass alle Prüfungen bestanden wurden.

Die vollständige Liste der Audit-Kategorien und der Audits in den einzelnen Kategorien finden Sie unter [Preflight-Audit-Kategorien](./overview.md#preflight-audit-categories).

## Details der Möglichkeiten

Auf der Detailseite werden die Chancen angezeigt, die der ausgewählte Audit gefunden hat. Wenn dasselbe Problem an mehr als einer Stelle auftritt, wird jedes Vorkommen als -Instanz bezeichnet. Verwenden Sie den Navigator (**vorherige Instanz** und **nächste Instanz**), um sie zu durchlaufen. Er zeigt Ihre Position an, z. B. *1 von 5 gefundenen Instanzen*. Um zum Ergebnisse-Dashboard zurückzukehren, klicken Sie auf den Rückwärtspfeil neben dem Audittitel. Das Dashboard wird erneut geöffnet, wobei die Kategorie des Audits erweitert ist.

Auf den Detailseiten **Interne Links** und **Externe Links** werden die [Einstellungen](./audit-settings.md) des Audits in AEM Sites Optimizer durch ein Zahnradsymbol am Ende des Audittitels in einer neuen Browser-Registerkarte geöffnet. Die QuickInfo benennt die Prüfung, z. B. **Einstellungen für interne Links**.

Bei Prüfungen, mit denen eine bestimmte URL auf der Seite identifiziert wird, wird der Abschnitt **Element** oben auf der Karte angezeigt, um das Element einzuführen, und der Rest der Opportunity folgt darunter in einem eigenen Abschnitt.

Wenn mehrere Opportunities dasselbe Element betreffen, z. B. mehrere Probleme mit demselben Link, zeigt Preflight sie zusammen auf einer Karte an, jede in einem eigenen Abschnitt mit dem Titel „Instanznummer“, z. B. **Instanz 3**. Der Navigator zeigt dann einen Bereich anstelle einer einzelnen Position an, z. B. *3-5 von 12 gefundenen Instanzen*.

![Die Detailseite für den Audit „Interne Links“ mit dem Zahnradsymbol „Interne Link-Einstellungen“, dem Instanzfilter, einer Opportunity und dem Abschnitt „Aktuelle URL“](./assets/audit-results/audit-detail.png){align="center"}

Jede Opportunity umfasst:

* Details zur Opportunity, z. B. eine Beschreibung des Problems, eine Empfehlung und, bei Barrierefreiheit, die zugehörige WCAG-Regel und Konformitätsstufe.
* Ein **Element**-Abschnitt, der das betroffene Element identifiziert. Der Titel zeigt, was angezeigt wird:
  * **Element: Text** - der Text des Elements oder die Adresse, mit der es verknüpft ist.
  * **Element: Bild** - eine Miniaturansicht des Bildes, z. B. in **Alternativtext** und anderen **Barrierefreiheitsmöglichkeiten**.
  * **Element: Selektor** - der CSS-Selektor des Elements, wenn kein Text oder Bild verfügbar ist.

  Zum Kopieren bewegen Sie den Mauszeiger über den Abschnitt oder konzentrieren Sie sich auf den Abschnitt. **Element: Text** zeigt **Weitere Aktionen** (**…**) Menü mit **Text kopieren** und **Auswahl kopieren**. **Element: Bild** und **Element: Selektor** zeigen ein Kopiersymbol an, das den CSS-Selektor kopiert. Nach erfolgreicher Kopie wird eine Bestätigungsmeldung angezeigt.
* Für **interne Links** und **kanonische** Opportunitys einen Abschnitt **Aktuelle URL**, der die beteiligte URL anzeigt. Select **URL kopieren**, um sie zu kopieren, oder **In neuer Registerkarte öffnen**, um sie zu öffnen.
* Ein **Vorschlagsabschnitt** mit einer empfohlenen Fehlerbehebung. Wenn der Vorschlag von KI generiert wird, wird er als von KI generierter Vorschlag markiert und kann eine kurze Begründung zur Erläuterung der vorgeschlagenen Korrektur enthalten.

### Instanzen filtern

Einige Audits bieten einen Filter, der die Detailseite auf die Instanzen fokussiert, die Sie überprüfen möchten. Wenn ein Audit eines bereitstellt, wird neben der Überschrift **Instanzen** ein Filtersymbol angezeigt. Klicken Sie auf das Symbol Select und wählen Sie dann eine Option aus. Auf der Seite für jede Prüfung werden die Filteroptionen beschrieben.

Wenn Sie eine andere Option als die Standardoption auswählen, wird ihr Name neben dem Filtersymbol angezeigt, und der Navigator durchläuft nur die entsprechenden Instanzen. Wenn keine übereinstimmen, zeigt Preflight **Keine Instanzen entsprechen diesem Filter.** Wenn auf einer Karte mehr als eine Opportunity für dasselbe Element angezeigt wird, kann der Filter einige davon ausblenden.

Der Filter ändert nicht die Anzahl der Opportunities im Ergebnis-Dashboard oder im exportierten Bericht.

## Auf Seite hervorheben

Nach Abschluss der Audits können Sie eine Opportunity schnell finden und verstehen, indem Sie sie direkt auf der Seite hervorheben.

Preflight markiert das betroffene Element im Kontext und verbindet das Ergebnis im Bedienfeld mit seiner Position im Inhalt. Im universellen Editor verwendet Preflight den Auswahlumriss des Editors. In anderen Authoring-Umgebungen verwendet die Hervorhebung kontrastierende Umrissringe, um vor dem Seitenhintergrund sichtbar zu bleiben.

1. Öffnen Sie das Preflight-Bedienfeld im Kontext der zu prüfenden Seite und wählen Sie **Seite analysieren**, um die Prüfungen durchzuführen.
1. Select führt eine Prüfung im Ergebnis-Dashboard durch und wählt dann eine zu überprüfende Gelegenheit aus.
1. Select **Highlight auf Seite**. Die Vorschau scrollt automatisch zum relevanten Bereich und markiert das entsprechende Element, sodass Sie die Opportunity im Kontext leicht identifizieren und optimieren können. Select **Hervorheben auf Seite** erneut, um die Hervorhebung zu entfernen, ohne die Gelegenheit zu verlassen.

Hervorheben ist nicht bei jeder Opportunity möglich. Wenn eine Opportunity beispielsweise nicht mit einem bestimmten Element verknüpft ist, ist das Element ausgeblendet oder befindet es sich nicht mehr auf der Seite. In diesen Fällen ist die Schaltfläche **Hervorheben auf Seite** abgeblendet. Bewegen Sie den Mauszeiger darüber, um zu sehen, warum das so ist.

Im universellen Editor wird das Hervorheben von **SEO**-Opportunitys und **Alternativtext**-Opportunitys in der Kategorie **Barrierefreiheit** unterstützt. Andere **Barrierefreiheitsoptionen** werden noch nicht unterstützt. In diesen Fällen ist die Schaltfläche **Hervorheben auf Seite** abgeblendet. Bewegen Sie den Mauszeiger darüber, um zu sehen, warum das so ist.

Im universellen Editor kann Preflight nur bearbeitbare Inhalte markieren. Wenn das betroffene Element nicht Teil des bearbeitbaren Inhalts ist, ist die Schaltfläche **Hervorheben auf Seite** abgeblendet. Bewegen Sie den Mauszeiger darüber, um zu sehen, warum. Wenn das Element selbst nicht direkt bearbeitbar ist, aber der nächste bearbeitbare Block ist, markiert Preflight diesen Block stattdessen und fügt einen Hinweis hinzu, der erklärt, warum.

Im AEM Sites-Seiteneditor und in Adobe Managed Services (AMS) ist für die Hervorhebung auch der **Bearbeitungsmodus** erforderlich. Im **Vorschaumodus** zeigt Preflight eine **Hervorhebung von Problemen nicht verfügbar**. Hinweis: Wechseln Sie in den **Bearbeitungsmodus**, um Elemente auf der Seite hervorzuheben.

## Vorgangs-ID

Jeder PreFlight-Durchgang hat eine eindeutige Auftrags-ID, die unten im Bedienfeld angezeigt wird. Dies ist vor allem dann nützlich, wenn ein Administrator die Fehlerbehebung bei einer bestimmten Ausführung durchführt. Bewegen Sie den Mauszeiger über die ID und wählen Sie das Kopiersymbol rechts neben der ID aus. Die ID wird in die Zwischenablage kopiert und eine Bestätigungsmeldung wird angezeigt. Fügen Sie diese ID bei der Meldung eines Problems hinzu.

Wenn Sie Preflight außerhalb des universellen Editors verwenden - z. B. über die Sidekick oder eine Lesezeichenliste -, wird in der Fußzeile des Bedienfelds auch Ihr Organisationsname über der Auftrags-ID angezeigt. Im universellen Editor wird Ihre Organisation stattdessen in der Kopfzeile von AEM angezeigt.
