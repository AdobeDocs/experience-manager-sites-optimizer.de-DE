---
title: Prüfung der Termsuche vor einem Flug
description: Erfahren Sie, wie der Begriff „Suchprüfung“ in Preflight konfigurierte Wörter und Ausdrücke findet und Ersetzungen empfiehlt, bevor sie veröffentlicht werden.
badgePreflightSEO: label="PreFlight - SEO" type="Caution" url="../seo.md" tooltip="PreFlight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '692'
ht-degree: 1%
---
# Preflight - Prüfung der Begriffssuche

Die Prüfung der **Begriffssuche** findet Wörter und Ausdrücke, die Ihr Unternehmen oder Ihre Website zur Überprüfung vor der Veröffentlichung konfiguriert hat. Sie können beispielsweise Platzhaltertext kennzeichnen, z. B. `TBD`, einen veralteten Produktnamen oder eine Terminologie, die Autorinnen und Autoren in Ihrem Unternehmen ersetzen sollen. Jeder Begriff kann optional ersetzt werden.

## Warum das wichtig ist

Veraltete Namen, unfertige Kopien und inkonsistente Terminologie können die Leser über die sichtbare Seite hinaus erreichen. Sie können auch in Suchergebnissen, Vorschauen für die Freigabe in sozialen Netzwerken, Bildbeschreibungen und Barrierefreiheitsbeschriftungen angezeigt werden. Die Begriffssuche hilft Ihnen, diese Vorkommen zu finden, während Sie die Seite noch bearbeiten.

## Bevor Sie beginnen

Verwalten Sie Suchbegriffe und optionale empfohlene Ersetzungen auf der Seite **PreFlight-Einstellungen** in AEM Sites Optimizer. Unter [Audit-Einstellungen vor einem Flug](../../audit-settings.md#term-search-search-terms) finden Sie Konfigurationsanweisungen, Einschränkungen, Berechtigungen und die Kombination von Site- und Organisationsbegriffen.

Es sind keine integrierten Suchbegriffe vorhanden. Wenn die Prüfung aktiviert ist, aber weder für Ihr Unternehmen noch für Ihre Site Bedingungen konfiguriert sind, wird sie von Preflight als bestanden angezeigt. Dieses Ergebnis bedeutet, dass es nichts zu suchen gab, nicht dass die Seite mit einer Standardliste abgeglichen wurde.

## Was bei der Prüfung überprüft wird

Die Prüfung durchsucht die Authoring-HTML der aktuellen Seite. Dabei wird Folgendes geprüft:

* Seitentext, einschließlich Überschriften, Absätzen, Links, Listen und Tabellenzellen.
* Benutzerorientierte Textattribute, z. B. Bild-Alt-Text, Barrierefreiheitsbeschriftungen und -beschreibungen, Formularfeld-Platzhalter und QuickInfos.
* den Seitentitel
* Textmetadaten, z. B. die Metabeschreibung und Social-Sharing-Titel, Beschreibungen und Bild-Alternativtext.

Inhalte, die ausgeblendet oder als ausgeblendet von Hilfstechnologien markiert sind, werden weiterhin aktiviert, da sie später angezeigt werden können, z. B. in einem Menü oder Dialogfeld. Skripte, Stile, Vorlageninhalte und ausgeblendete Eingabefelder werden nicht aktiviert.

## Übereinstimmung des Textes

Suchtext wird als literaler Text behandelt, nicht als regulärer Ausdruck oder Platzhaltermuster.

* **Groß-/Kleinschreibung:** Bei der Übereinstimmung werden Groß- und Kleinschreibung ignoriert. Beispielsweise entspricht `TBD` auch `tbd`.
* **Ganze Wörter:** Bei Sprachen, die Leerzeichen zwischen Wörtern verwenden, stimmt ein Begriff nicht mit einem längeren Wort überein. Beispiel: `Ford` stimmt nicht mit `Afford` oder `Stanford` überein.
* **Phrasen:** Wörter in einer konfigurierten Phrase können durch Leerzeichen, Zeilenumbrüche oder HTML-Elemente getrennt sein oder keine Leerzeichen dazwischen aufweisen. Beispielsweise entspricht `Old Product` auch `OldProduct`.
* **Sprachen ohne Leerzeichen:** Begriffe in Skripten wie Chinesisch und Japanisch können in laufenden Texten ohne Leerzeichen um den Begriff herum übereinstimmen.

Die Prüfung zeigt übereinstimmende Positionen an, anstatt jede Wiederholung innerhalb desselben Textes zu zählen. Ein Begriff kann mehrere Instanzen auf der Seite haben, und ein Element kann mehr als einen konfigurierten Begriff enthalten.

## Beheben von Problemen

1. [Führen Sie Preflight](../../audits.md) auf der Seite aus, die Sie bearbeiten.
1. Erweitern Sie **SEO** im Ergebnisse-Dashboard und wählen Sie dann **Begriffssuche**, wenn Opportunities gemeldet werden.
1. Verwenden Sie die **vorherige Instanz** und die **nächste Instanz**, um die übereinstimmenden Speicherorte zu überprüfen.
1. Überprüfen Sie **Details** auf den gefundenen konfigurierten Begriff. **Empfehlung** zeigt die konfigurierte Ersetzung an oder bittet Sie, den Text zu überprüfen, wenn keine Ersetzung bereitgestellt wurde. Der Abschnitt **Element** zeigt den betroffenen Text oder Selektor.
1. Select **Markieren Sie auf Seite**, sofern verfügbar, um das betroffene Element zu finden.
1. Bearbeiten Sie den Inhalt in Ihrer Authoring-Umgebung. Überprüfen Sie die Empfehlung im Kontext, bevor Sie den Text ersetzen oder entfernen, insbesondere in Bildbeschreibungen, Barrierefreiheitsbeschriftungen und Metadaten.
1. Select **Führen Sie eine erneute Analyse** durch, um die aktualisierte Seite zu überprüfen.

Die Begriffssuche bietet nur Empfehlungen. Es ersetzt nicht automatisch Text oder wendet keine KI-generierte Neufassung an. Weitere Informationen zum Navigieren in den Ergebnissen finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).

## Bekannte Einschränkungen

* **Nur konfigurierte Begriffe:** Durch ein übergebenes Ergebnis werden andere Platzhaltertexte oder ungeeignete Begriffe, die nicht in der konfigurierten Liste enthalten sind, nicht ausgeschlossen.
* **Markieren auf der Seite:** Seitentitel, Metadaten und ausgeblendeter Inhalt haben möglicherweise kein sichtbares Element zum Hervorheben. Verwenden Sie **Details** und den Abschnitt **Element**, um den Inhalt zu suchen und zu bearbeiten.
* **Große Ergebnismengen:** Der Audit listet bis zu 10.000 übereinstimmende Standorte für alle Begriffe auf einer Seite auf. Wenn die Ergebnisse begrenzt sind, gibt **Details** an, wie viele Ergebnisse für den betroffenen Begriff aufgelistet sind. Aktualisieren Sie den übereinstimmenden Inhalt und führen Sie den Audit erneut aus, um die verbleibenden Ergebnisse anzuzeigen.
