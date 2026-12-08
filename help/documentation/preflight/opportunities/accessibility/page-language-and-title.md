---
title: Prüfung der Sprache und Titel der Preflight-Seite
description: Erfahren Sie mehr über die Seitensprache- und Titelprüfung in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '747'
ht-degree: 0%
---
# Preflight - Prüfung der Seitensprache und des Titels

Die Prüfung **Seitensprache und Titel** überprüft, ob die Seite einen Titel hat und ob die Sprache der Seite und aller Teile in einer anderen Sprache korrekt identifiziert wurde.

## Warum das wichtig ist

Bildschirmlesehilfen verwenden die Sprache einer Seite, um auszuwählen, wie der Text ausgesprochen wird. Eine fehlende oder falsche Sprache kann dazu führen, dass der Inhalt mit dem falschen Akzent gelesen wird oder nicht mehr verstanden werden kann. Der Seitentitel ist das erste, was eine Bildschirmlesehilfe ankündigt, und er identifiziert die Seite in Browser-Registerkarten, Lesezeichen und Suchergebnissen.

## Was bei der Prüfung überprüft wird

Die Prüfung bietet eine Gelegenheit für jedes der folgenden Probleme:

* **Fehlender Seitentitel:** Die Seite hat kein `<title>`-Element oder ist leer.
* **Fehlende Seitensprache:** Das Element `<html>` hat kein Attribut `lang`.
* **Ungültige Sprache:** Ein `lang`-Attribut im `<html>`-Element oder in einem anderen Element ist kein gültiger Sprach-Code, z. B. `lang="english"` statt `lang="en"`.
* **Widersprüchliche Sprachen:** Die Attribute `lang` und `xml:lang` für den Elementnamen `<html>` sind in verschiedenen Sprachen vorhanden.

Der Audit umfasst die folgenden WCAG-Erfolgskriterien: 2.4.2 Seite mit Titel versehen; 3.1.1 Sprache der Seite; 3.1.2 Sprache von Teilen.

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Die Seitensprache- und Titelprüfung generiert keine KI-Vorschläge.

## Wenn ein gekennzeichneter Wert für Sie korrekt aussieht

Der Seitentitel und das Element `<html>` stammen aus Ihren Seiteneigenschaften oder Metadaten und der Seitenvorlage Ihrer Site, nicht aus dem Seiteninhalt. Wenn der Wert in den Seiteneigenschaften korrekt aussieht, überprüfen Sie, wie die Vorlage ihn in die Seite schreibt.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Titelqualität:** Bei der Prüfung wird überprüft, ob die Seite einen Titel hat, nicht, ob sie beschreibend oder eindeutig ist. Die [MetaTags](../seo/metatags.md)-Prüfung überprüft die Länge des Titels.
* **Sprachgenauigkeit:** Ein gültiger Sprach-Code, der nicht mit dem Inhalt übereinstimmt, z. B. `lang="en"` auf einer auf Französisch geschriebenen Seite, wird nicht erkannt.
* **Teile in einer anderen Sprache:** Es werden nur `lang` vorhandene Attribute überprüft. Text in einer anderen Sprache ohne Attribut `lang` wird nicht erkannt.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Seitensprache und Titel**, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Seitentitel:** Geben Sie der Seite in den Seiteneigenschaften einen Titel, der ihren Inhalt beschreibt.
   * **Seitensprache:** Legen Sie die Sprache der Seite so fest, dass das Element `<html>` ein gültiges `lang`-Attribut aufweist, z. B. `en` oder `fr-CA`.
   * **Teile in einer anderen Sprache:** verwenden einen gültigen Sprach-Code im Attribut `lang` des Elements, das sie enthält.
   * **Widersprüchliche Sprachen:** Benennen die Attribute `lang` und `xml:lang` dieselbe Sprache oder entfernen `xml:lang`.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
