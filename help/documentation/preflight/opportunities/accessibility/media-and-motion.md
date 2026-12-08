---
title: Preflight Media and Motion Audit
description: Erfahren Sie mehr über das Medien- und Bewegungs-Audit in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '635'
ht-degree: 0%
---
# Preflight - Medien- und Bewegungs-Audit

Der Audit **Medien und Bewegung** identifiziert Inhalte, die sich selbst verschieben, blinken oder aktualisieren.

## Warum das wichtig ist

Inhalte, die sich bewegen und blinken, lenken Menschen mit Aufmerksamkeit und kognitiven Einschränkungen ab und können schwer zu lesen sein. Eine Seite, die auf einem Timer aktualisiert oder umgeleitet wird, kann Personen entfernen, bevor sie das Lesen beenden, und kann dazu führen, dass Benutzende von Bildschirmlesehilfen ihren Platz verlieren.

## Was bei der Prüfung überprüft wird

Die Prüfung bietet eine Gelegenheit für jedes der folgenden Probleme:

* **Blinkender und rollender Text:** `<blink>` und `<marquee>` Elemente.
* **Zeitgesteuerte Aktualisierung:** ein `<meta http-equiv="refresh">`-Element, das die Seite neu lädt oder nach einer Verzögerung zu einer anderen Seite umleitet.

Die Prüfung umfasst die folgenden WCAG-Erfolgskriterien: 2.2.1 Timing anpassbar; 2.2.2 Pause, Stopp, Hide.

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Beim Medien- und Bewegungs-Audit werden keine KI-Vorschläge generiert.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Beschriftungen:** Ob Videos Untertitel haben, muss von einer Person überprüft werden. Preflight meldet dies derzeit nicht. Audiobeschreibungen und Transkripte werden ebenfalls nicht überprüft.
* **Audio automatisch wiedergeben:** `<video>` und `<audio>` Elemente, die Ton automatisch wiedergeben, können nur von einer Person bestätigt werden, und Preflight meldet sie derzeit nicht. Stellen Sie sicher, dass Benutzer Audio, das länger als 3 Sekunden wiedergegeben wird, stoppen oder stummschalten können.
* **Animationen und Karussells:** CSS-Animationen, animierte Bilder, automatisch fortschreitende Karussells und andere sich bewegende Inhalte sind nicht aktiviert. Stellen Sie sicher, dass Benutzer sie anhalten, stoppen oder ausblenden können.
* **Frames:** in Frames (`<iframe>`) eingebettete Medien-Player, z. B. eingebettete Videos, werden nicht aktiviert.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Medien und Bewegung** aus, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Blinkender und rollender Text:** Ersetzen Sie `<blink>` und `<marquee>` durch statischen Inhalt oder durch Bewegung, die von Benutzern angehalten werden kann.
   * **Zeitgesteuerte Aktualisierung:** Entfernt die verzögerte Aktualisierung. Stattdessen auf den Server umleiten oder den Benutzer die Wahl lassen, wann er fortfahren soll.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
