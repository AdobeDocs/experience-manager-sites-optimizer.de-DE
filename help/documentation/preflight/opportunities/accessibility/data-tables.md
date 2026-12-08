---
title: Audit der Preflight-Datentabellen
description: Erfahren Sie mehr über den Audit von Datentabellen in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 0%
---
# Preflight - Prüfung von Datentabellen

Der Audit **Datentabellen** prüft, ob Tabellenzellen, die ihre Überschriften mit dem Attribut `headers` benennen, auf Überschriftzellen in derselben Tabelle verweisen.

## Warum das wichtig ist

Wenn Benutzende, die eine Bildschirmlesehilfe nutzen, durch eine Datentabelle navigieren, gibt die Bildschirmlesehilfe die Kopfzeilen jeder Zelle aus, damit die Benutzenden wissen, was jeder Wert bedeutet. Wenn Kopfzeilen und Zellen nicht korrekt zugeordnet werden, sind diese Ankündigungen falsch oder fehlen, und die Daten der Tabelle sind schwer zu verstehen.

## Was bei der Prüfung überprüft wird

Der Audit-Bericht bietet eine Gelegenheit für das folgende Problem:

* **Kopfzeilen, die auf die falschen Zellen verweisen:** Zellen, deren `headers`-Attribut auf IDs verweist, die keine Kopfzeilenzellen (`<th>`) in derselben Tabelle sind.

Der Audit umfasst die folgenden WCAG-Erfolgskriterien: 1.3.1 Info und Beziehungen.

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Der Audit „Datentabellen“ erzeugt keine KI-Vorschläge.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Kopfzeilenzellen ohne Datenzellen:** Kopfzeilenzellen, die keine Datenzellen beschreiben, können nur von einer Person bestätigt werden und Preflight meldet sie derzeit nicht.
* **Tabellen ohne Kopfzeilen:** Datentabellen, die überhaupt keine Kopfzeilenzellen haben, und Beschriftungen, die als Tabellenzellen geschrieben wurden, werden nicht aktiviert.
* **Layouttabellen:** Ob eine Tabelle für das Layout oder für Daten verwendet wird, ist nicht aktiviert.
* **Frames:** Inhalt innerhalb von Frames (`<iframe>`) ist nicht aktiviert.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Datentabellen** aus, um ihre Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Kopfzeilen, die auf die falschen Zellen verweisen:** verweisen jedes `headers`-Attribut auf die IDs von Kopfzeilenzellen in derselben Tabelle, oder verwenden Sie stattdessen `scope` für die Kopfzeilenzellen.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
