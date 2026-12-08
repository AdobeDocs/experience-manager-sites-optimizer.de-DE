---
title: Audit der ARIA-Kennzeichnungen vor dem Flug
description: Erfahren Sie mehr über den Audit von ARIA-Kennzeichnungen in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 0%
---
# Preflight - Prüfung von ARIA-Kennzeichnungen

Die **ARIA-Beschriftungen**-Prüfung identifiziert Elemente, die von Hilfstechnologien nicht korrekt identifiziert oder angekündigt werden können: Steuerelemente und Links ohne barrierefreien Namen, Formularfelder ohne Beschriftung, ungültiges ARIA-Markup und Listen, die nicht korrekt strukturiert sind.

## Warum das wichtig ist

Bildschirmlesehilfen und andere Hilfstechnologien geben jedes Element anhand seines Namens, seiner Rolle und seines Status an. Eine Schaltfläche, die nur ein Symbol, einen Link ohne Text oder ein Formularfeld ohne Beschriftung anzeigt, wird einfach als „Schaltfläche“, „Link“ oder „Text bearbeiten“ angekündigt, sodass niemand sagen kann, was sie tut. Ungültiges ARIA-Markup kann schlechter sein als keines: Es kann die falsche Rolle ankündigen oder Inhalte vollständig aus Hilfstechnologien ausblenden. Korrekte Namen und Strukturen ermöglichen es jedem, die Seite zu verstehen und zu bedienen.

## Was bei der Prüfung überprüft wird

Die Prüfung bietet eine Gelegenheit für die folgenden Problemarten:

* **Fehlende barrierefreie Namen:** Schaltflächen, Links, Bildschaltflächen, Auswahllisten, `<summary>` Elemente, Frames, `<object>` Elemente, Imagemap-Bereiche und ARIA-Widgets wie Registerkarten, QuickInfos, Umschalter, Meter und Fortschrittsbalken, die keine namenshilfenden Technologien aufweisen, können angekündigt werden.
* **Formularfelder:** Felder ohne Kennzeichnung und `autocomplete` Werte, die nicht gültig sind.
* **Ungültiges ARIA-Markup:** Rollen, die nicht vorhanden oder veraltet sind; Attribute, die falsch geschrieben sind, ungültige Werte haben, für das Element oder dessen Rolle nicht zulässig sind oder fehlen, wenn die Rolle sie erfordert; und Rollen, die ohne die erforderlichen übergeordneten oder untergeordneten Rollen verwendet werden.
* **Aus Hilfstechnologien ausgeblendeter Inhalt:** `aria-hidden="true"` im Seitentext und ausgeblendete Elemente, die weiterhin den Tastaturfokus erhalten können.
* **Listen- und Steuerelementstruktur:** Listen (`<ul>`, `<ol>` und `<dl>`), die Elemente enthalten, die sie nicht enthalten sollten, Listenelemente außerhalb einer Liste und interaktive Steuerelemente, die in anderen interaktiven Steuerelementen verschachtelt sind.

Die Prüfung umfasst die folgenden WCAG-Erfolgskriterien: 1.1.1 Nichttextlicher Inhalt; 1.3.1 Informationen und Beziehungen; 1.3.5 Identifizieren des Eingabezwecks; 2.4.4 Link-Zweck (im Kontext); 4.1.2 Name, Rolle, Wert.

## Wie die Seite überprüft wird

* Der Audit überprüft die Seite, wie sie ohne den Editor in einem Browser-Fenster in Desktop-Größe (1920 × 1080 Pixel) gerendert wird.
* Die gesamte Seite wird überprüft, einschließlich Inhalten aus der Seitenvorlage, wie Kopfzeile, Navigation und Fußzeile, und Inhalten, die Skripte der Seite hinzufügen, wie z. B. einem Cookie-Banner.
* Der Inhalt in Frames (`<iframe>`), z. B. eingebettete Videos, Formulare und Karten, wird nicht aktiviert.

## Vorschläge

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, die mit der W3C-Erklärung des Erfolgskriteriums verknüpft ist, und die **WCAG-Ebene**. Unter ihnen wird in einer Liste wie **Beheben eines der folgenden Probleme** erläutert, was geändert werden muss. Die Prüfung der ARIA-Kennzeichnungen erzeugt keine KI-Vorschläge.

## Wenn ein gekennzeichnetes Element korrekt aussieht

Wenn eine Opportunity nicht dem entspricht, was Sie erwarten, ist normalerweise einer der folgenden Gründe:

* **Das Element ist Teil Ihrer Seitenvorlage oder einer freigegebenen Komponente.** Elemente in Kopf- und Fußzeile sowie Navigation werden zusammen mit Ihrem Inhalt überprüft. Durch das Korrigieren der Vorlage oder Komponente wird das Problem auf jeder Seite behoben, die diese verwendet.
* **Das Element stammt aus einem Skript eines Drittanbieters.** Cookie-Banner und andere Inhalte, die Skripte zur Seite hinzufügen, werden ebenfalls überprüft, es sei denn, sie befinden sich innerhalb eines Rahmens. Korrigieren Sie sie in der Konfiguration des Tools oder wenden Sie sich an den Anbieter.
* **Der Name wird visuell angezeigt, steht jedoch nicht für Hilfstechnologien zur Verfügung.** Ein Symbol, eine Symbolschriftart oder Text in einem CSS-Hintergrundbild gibt einem Element keinen Namen. Fügen Sie Text hinzu, den Hilfstechnologien lesen können, z. B. eine Barrierefreiheitsbezeichnung.

## Bekannte Einschränkungen

* **Nur automatisierte Prüfungen:** Die Prüfung findet Probleme, die automatisch erkannt werden können. Eine Seite ohne Opportunities ist nicht unbedingt vollständig zugänglich. Testen Sie die Seite daher auch manuell, z. B. mit einer Tastatur und einer Bildschirmlesehilfe.
* **Name und Qualität:** Bei der Prüfung wird überprüft, ob ein Element einen Namen hat, nicht, ob der Name aussagekräftig ist. Eine Schaltfläche mit dem Namen „Hier klicken“ wird nicht gemeldet. Namen manuell überprüfen.
* **Prüfungen, die überprüft werden müssen:** Einige Probleme können nur von einer Person bestätigt werden und Preflight meldet sie derzeit nicht: Formularfelder mit mehr als einer Kennzeichnung, von ARIA-Attributen verwendete IDs und nicht eindeutige Beschriftungen, Rahmen mit demselben Titel und `aria-braille` Attribute ohne eine Nicht-Braille-Entsprechung.
* **Frames:** Inhalt innerhalb von Frames (`<iframe>`) ist nicht aktiviert.
* **Hervorhebung des universellen Editors:** Die Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor des Elements, um es zu finden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **ARIA-Bezeichnungen** aus, um die Opportunities zu überprüfen.
1. Überprüfen Sie die Beschreibung, die WCAG-Regel und die Liste der zu behebenden Probleme. Verwenden Sie den Instanznavigator, um jedes betroffene Element schrittweise zu durchlaufen.
1. Suchen Sie das Element mit **Hervorhebung auf Seite** oder mit der Text- oder CSS-Auswahl, die im Abschnitt **Element** angezeigt wird.
1. Aktualisieren Sie den Seiteninhalt, die Komponente oder die Vorlage, die für das Problem verantwortlich ist:
   * **Fehlender barrierefreier Name:** Fügen Sie sichtbaren Text oder einen barrierefreien Namen hinzu, z. B. die Barrierefreiheitsbezeichnung der Komponente, `aria-label` oder `aria-labelledby`. Der Name sollte beschreiben, was das Steuerelement tut oder wohin der Link geht.
   * **Formularfeld:** Verknüpfen Sie das Feld mit einem sichtbaren `<label>` und verwenden Sie einen gültigen `autocomplete`-Wert.
   * **Ungültige ARIA:** Korrigiert oder entfernt die Rolle oder das Attribut. Native HTML-Elemente wie `<button>` und `<nav>` benötigen häufig überhaupt keine ARIA.
   * **Ausgeblendeter fokussierbarer Inhalt:** `aria-hidden="true"` entfernen oder die ausgeblendeten Elemente unfokussierbar machen.
   * **Struktur:** Nur Listenelemente direkt in Listen speichern, Listenelemente in einer Liste platzieren und keine interaktiven Steuerelemente verschachteln.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Wie die **Hervorhebung auf Seite** funktioniert, hängt davon ab, wo Sie Preflight ausführen:

* **Edge Delivery Services:** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet es.
* **AEM Sites-Seiteneditor und Adobe Managed Services (AMS):** Wenn Preflight das Element auf der Seite finden kann, wird es zum Element gescrollt und umrandet. Die Hervorhebung erfordert den **Bearbeitungsmodus**.
* **Universeller Editor:** Hervorhebung wird für diese Prüfung noch nicht unterstützt. Verwenden Sie den Text- oder CSS-Selektor im Abschnitt **Element**, um das Element zu finden.

Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
