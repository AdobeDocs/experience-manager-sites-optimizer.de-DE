---
title: Prüfung des Tastaturzugriffs vor einem Flug
description: Erfahren Sie mehr über die Tastaturzugriffsprüfung in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Preflight - Überprüfung des Tastaturzugriffs

Der Audit **Tastaturzugriff** identifiziert scrollbare Bereiche, die von Personen, die eine Tastatur verwenden, nicht erreicht oder gescrollt werden können.

## Warum das wichtig ist

Viele Menschen navigieren im Internet mit der Tastatur statt mit der Maus, einschließlich Menschen mit eingeschränkter Beweglichkeit, Menschen, die Bildschirmlesehilfen verwenden und Menschen, die Switch-Geräte verwenden. Sie navigieren mit der Tabulatortaste und den Pfeiltasten durch eine Seite. Inhalte, die den Tastaturfokus nicht erhalten können, sind also Inhalte, die sie nicht verwenden können.

## Was bei der Prüfung überprüft wird

Der Audit-Bericht bietet eine Gelegenheit für das folgende Problem:

* **Bildlauffähige Bereiche ohne Tastaturzugriff:** Ein Bereich mit einer eigenen Bildlaufleiste, der den Fokus nicht erhalten kann und nichts fokussierbares enthält, sodass Tastaturbenutzer ihn nicht scrollen können.

Der Audit umfasst die folgenden WCAG-Erfolgskriterien: 2.1.1 Tastatur.

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Die Tastaturzugriffsprüfung generiert keine KI-Vorschläge.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Prüfungen, die überprüft werden müssen:** Einige Probleme können nur von einer Person bestätigt werden und Preflight meldet sie derzeit nicht: ob die Seite einen Link zum Überspringen, Orientierungspunkte oder Überschriften zur Umgehung wiederholter Blöcke bietet, sowie Bilder, die eine Server-seitige Imagemap (das Attribut `ismap`) verwenden, deren Links nur mit der Maus funktionieren.
* **Fokusreihenfolge, sichtbarer Fokus und Tastaturfallen:** Diese werden nicht automatisch aktiviert. Testen Sie sie, indem Sie mit der Tabulatortaste durch die Seite navigieren.
* **Frames:** Inhalt innerhalb von Frames (`<iframe>`) wird nicht aktiviert, sodass kein Frame mit `tabindex="-1"` gemeldet wird, der den fokussierbaren Inhalt außerhalb der Registerkartenreihenfolge enthält.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Tastaturzugriff** aus, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Bildlauffähiger Bereich:** Stellen Sie sicher, dass der Bereich fokussierbar ist, z. B. mit `tabindex="0"` und einem barrierefreien Namen, oder dass er fokussierbare Inhalte enthält.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
