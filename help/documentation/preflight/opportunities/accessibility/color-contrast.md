---
title: Prüfung des Farbkontrasts vor dem Flug
description: Erfahren Sie mehr über die Farbkontrast-Prüfung in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Preflight - Prüfung des Farbkontrasts

Der **Farbkontrast**-Audit identifiziert Text, der nicht genug Kontrast zum Hintergrund hat, sowie Links innerhalb von Text, die nur eine ähnliche Farbe vom umgebenden Text unterscheiden.

## Warum das wichtig ist

Text mit geringem Kontrast ist für Menschen mit Sehschwäche oder Farbenblindheit, für ältere Leser und für alle, die bei hellem Licht oder auf einem Bildschirm mit geringer Qualität lesen, schwer zu lesen. Links, die sich vom umgebenden Text nur durch die Farbe unterscheiden, können von Leuten, die die Farben nicht unterscheiden, nicht gefunden werden. Ausreichend Kontrast und ein visueller Hinweis über die Farbe hinaus machen Inhalte für alle lesbar.

## Was bei der Prüfung überprüft wird

Die Prüfung bietet eine Gelegenheit für jedes der folgenden Probleme:

* **Unzureichender Textkontrast:** Text, dessen Kontrastverhältnis gegenüber dem Hintergrund unter 4,5:1 bzw. unter 3:1 liegt, wenn er sehr groß ist (mindestens 24 Pixel oder mindestens etwa 18,7 Pixel, wenn er fett gedruckt ist). Die Liste der zu behebenden Probleme zeigt das gemessene Kontrastverhältnis, die Vordergrund- und Hintergrundfarben, die Schriftgröße und -stärke sowie das erwartete Verhältnis an.
* **Links, die nur durch Farbe unterschieden werden können:** Links innerhalb eines Absatzes oder eines anderen Textblocks, die keine Unterstreichung oder einen anderen visuellen Hinweis aufweisen und deren Farbe ein Kontrastverhältnis von unter 3:1 zum umgebenden Text aufweist.

Die Prüfung umfasst die folgenden WCAG-Erfolgskriterien: 1.4.1 Verwendung von Farbe; 1.4.3 Kontrast (Minimum).

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.
* Der Kontrast wird anhand der Farben gemessen, mit denen die Seite gerendert wird, sowie anhand von Stylesheets und Inline-Stilen.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Die Farbkontrast-Prüfung erzeugt keine KI-Vorschläge.

## Wenn ein gekennzeichnetes Element korrekt aussieht

Wenn eine Opportunity nicht dem entspricht, was Sie erwarten, ist normalerweise einer der folgenden Gründe:

* **Die Farbe stammt aus Ihrem Design oder einer freigegebenen Komponente.** Text- und Link-Farben werden oft in den Stylesheets der Website festgelegt, sodass auf jeder Seite, die sie verwendet, dasselbe Problem angezeigt wird. Durch die Behebung des Stils wird das Problem überall behoben.
* **Der Text ist Teil eines Logos oder rein dekorativ.** WCAG erfordert keinen Kontrast für Logos und dekorativen Text, aber die Prüfung kann sie nicht von anderem Text unterscheiden. Wenn der Text ein Logo oder dekorativ ist, können Sie ihn so lassen, wie er ist.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Text über Bildern, Verläufen oder überlappenden Elementen:** Wenn die Hintergrundfarbe nicht automatisch bestimmt werden kann, muss das Ergebnis überprüft werden, und Preflight meldet dies nicht. Überprüfen Sie den Kontrast des Textes manuell.
* **Text in Bildern:** Text, der Teil eines Bildes ist, wird nicht markiert.
* **Andere Status:** Aktivieren Sie diese Option nur, wie die Seite beim Laden aussieht. Farben beim Bewegen des Mauszeigers, Fokus und in anderen Zuständen nicht.
* **Frames:** Inhalt innerhalb von Frames (`<iframe>`) ist nicht aktiviert.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Farbkontrast**, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Unzureichender Textkontrast:** Verdunkeln Sie den Text oder hellen Sie den Hintergrund oder drehen Sie ihn um, bis das Kontrastverhältnis dem erwarteten Verhältnis entspricht. Wenn die Farbe aus Ihrem Design kommt, ändern Sie sie dort.
   * **Links, die nur durch Farbe unterschieden werden:** Unterstreichen von Links innerhalb von Text oder Hinzufügen eines weiteren visuellen Hinweises, der nicht auf Farbe angewiesen ist.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
