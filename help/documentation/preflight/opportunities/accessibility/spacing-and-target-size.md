---
title: Audit von PreFlight-Abständen und Zielgrößen
description: Erfahren Sie mehr über die Prüfung der Abstände und Zielgrößen in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 0%
---
# Preflight - Abstands- und Zielgrößenprüfung

Die Prüfung **Abstand und Zielgröße** überprüft, ob Personen den Textabstand anpassen und die Seite zoomen können und ob Touch-Ziele groß genug sind oder ausreichend Platz um sie herum haben.

## Warum das wichtig ist

Menschen mit Sehschwäche zoomen in den Text ein oder vergrößern ihn, und Menschen mit Legasthenie vergrößern oft den Buchstaben-, Wort- oder Zeilenabstand, um leichter lesen zu können. Menschen mit motorischen Beeinträchtigungen und alle, die einen Touchscreen verwenden, benötigen Steuerelemente, die groß genug sind, um aktiviert werden zu können, ohne versehentlich ein benachbartes Steuerelement zu treffen.

## Was bei der Prüfung überprüft wird

Die Prüfung bietet eine Gelegenheit für jedes der folgenden Probleme:

* **Textabstand, der durch Inline-Stile gesperrt ist:** `letter-spacing`, `word-spacing` oder `line-height`, festgelegt mit `!important` im `style`-Attribut eines Elements auf einen Wert, der kleiner ist als der Abstand, den laut WCAG angewendet werden können muss (Buchstabenabstand 0,12-mal die Schriftgröße, Wortabstand 0,16-mal und Zeilenhöhe 1,5-mal), was verhindert, dass Personen ihn mit ihrem eigenen Stylesheet erhöhen. Die Zeilenhöhe ist nur für Text aktiviert, der in mehr als eine Zeile eingeblendet wird.
* **Zoom deaktiviert:** Ein Viewport-`<meta>`-Element mit `user-scalable=no` oder einem `maximum-scale` unter 2, wodurch das Zoomen verhindert wird.
* **Kleine Touch-Ziele:** Schaltflächen, Links und andere Steuerelemente, die kleiner als 24 x 24 CSS-Pixel sind und nicht genügend Platz um sie herum haben. Es gelten WCAG-Ausnahmen wie Links innerhalb eines Satzes.

Die Prüfung deckt die folgenden WCAG-Erfolgskriterien ab: 1.4.4 Textgröße ändern; 1.4.12 Textabstand; 2.5.8 Zielgröße (Minimum).

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.
* Zielgrößen werden bei einer Desktop-Fenstergröße von 1920 × 1080 Pixel gemessen.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Die Prüfung der Abstände und Zielgrößen erzeugt keine KI-Vorschläge.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* Nur **Desktop-Größe:** Die Layouts für Mobilgeräte und Tablets werden nicht aktiviert, sodass keine kleineren Steuerelemente auf kleinen Bildschirmen gemeldet werden.
* **Abstand in Stylesheets:** Der mit `!important` in einem Stylesheet und nicht in einem Inline-`style`-Attribut gesperrte Abstand wird nicht gemeldet.
* **Textfluss und Textgrößenanpassung:** Die Art und Weise, wie die Seite mit hoher Vergrößerung oder vergrößertem Text fließt, wird nicht aktiviert.
* **Frames:** Inhalt innerhalb von Frames (`<iframe>`) ist nicht aktiviert.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Abstand und Zielgröße**, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Textabstand:** Entfernen Sie `!important` aus den Inline-`letter-spacing`-, `word-spacing`- und `line-height`-Stilen oder legen Sie sie mindestens auf die WCAG-Werte fest.
   * **Zoom:** Entfernen Sie `user-scalable=no` und alle `maximum-scale` unter 2 aus dem Element des Darstellungsfelds `<meta>`.
   * **Small-Touch-Ziele:** Legt das Steuerelement auf mindestens 24 x 24 CSS-Pixel fest oder fügt Leerzeichen hinzu, damit sich das Ziel nicht mit einem benachbarten überschneidet.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
