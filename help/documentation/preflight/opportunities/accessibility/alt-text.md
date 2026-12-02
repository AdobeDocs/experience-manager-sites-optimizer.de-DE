---
title: Alt-Text-Audit vor einem Flug
description: Erfahren Sie mehr über den Audit „Alternativtext“ in Preflight für AEM Sites Optimizer.
badgePreflightAccessibility: label="PreFlight - Barrierefreiheit" type="Caution" url="../accessibility.md" tooltip="PreFlight - Barrierefreiheit"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: a5675957ff4ff7d7097d4c301c991a529fb43010
workflow-type: tm+mt
source-wordcount: '1423'
ht-degree: 0%
---
# Preflight - Überprüfung von Alternativtext

Der Audit **Alternativtext** identifiziert Bilder auf Ihrer Seite, deren Alternativtext fehlt oder beachtet werden muss, damit Sie sie vor der Veröffentlichung ansprechen können.

## Warum das wichtig ist

Alternativtext liefert eine Textentsprechung des Inhalts und Zwecks eines Bildes, sodass Personen, die auf Bildschirmlesehilfen angewiesen sind, visuelle Inhalte verstehen und effektiv durch Ihre Seite navigieren können. Ohne sie können informative Bilder die Barrierefreiheit erheblich einschränken. Alternativtext hilft Suchmaschinen auch, Bilder zu verstehen und zu indizieren, was die Auffindbarkeit von Inhalten und die Suchleistung verbessert.

## Was bei der Prüfung überprüft wird

Der Audit überprüft Bilder mit fehlendem oder leerem `alt`-Attribut. Es bewertet die Rolle und Relevanz jedes Bildes innerhalb der Seite, um gemäß den [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/TR/WCAG21/) zu bestimmen, ob ein beschreibender Alternativtext erforderlich ist oder als dekorativ gekennzeichnet werden soll.

* **Informationsbilder:** Bilder, die Informationen vermitteln, benötigen alternativen Text, der ihren Inhalt und ihren Zweck im Kontext beschreibt. Ein informatives Bild mit fehlendem oder leerem `alt`-Attribut wird gemeldet.
* **Dekorative Bilder:** Bilder, die keine Informationen vermitteln, sollten ein leeres `alt`-Attribut (`alt=""`) aufweisen, sodass die Sprachausgabe sie überspringt. Ein dekoratives Bild, das bereits `alt=""` aufweist oder das für Bildschirmlesehilfen ausgeblendet ist, wird nicht gemeldet. Ein dekoratives Bild ohne überhaupt ein `alt`-Attribut wird mit dem Vorschlag `alt=""` gemeldet, da die Sprachausgabe andernfalls den Dateinamen ankündigen kann. Einige dekorative Bilder ohne ein `alt`-Attribut werden nicht gemeldet. Siehe [Bekannte Einschränkungen](#known-limitations).
* **Bilder, die der einzige Inhalt eines Links sind:** Der Alternativtext des Bildes gibt dem Link seinen Namen, daher schlägt Preflight nie `alt=""` dafür vor. Wenn ein solches Bild kein `alt`-Attribut hat und dekorativ erscheint, meldet Preflight es ohne Vorschlag und bittet Sie zu beschreiben, wohin der Link geht, z. B. „Home“.

Jede Opportunity enthält eine **Beschreibung** des Problems, die zugehörige **WCAG-Regel**, [1.1.1 Nichttextlicher Inhalt](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) und die **WCAG-Ebene**, A. Eine Miniaturansicht des betroffenen Bildes wird im Abschnitt **Element: Bild** angezeigt. Verwenden Sie den Instanznavigator, um die Bilder zu überprüfen, die Aufmerksamkeit erfordern.

## So werden Bilder überprüft

Die Prüfung liest die Seite, die Sie bearbeiten, und prüft jedes `<img>`-Element. Ein Bild hat **fehlenden** Alternativtext, wenn es kein `alt`-Attribut hat, und **leeren** Alternativtext, wenn sein `alt`-Attribut keinen Wert hat (`alt=""`).

Ein leeres `alt`-Attribut allein kennzeichnet ein Bild nicht als dekorativ. Um festzustellen, ob ein Bild dekorativ ist, werden bei der Prüfung die folgenden Signale berücksichtigt:

* **Markup für die Barrierefreiheit:** `aria-hidden="true"`, `role="presentation"` oder `role="none"` für das Bild oder ein Element, das es enthält.
* **Layout und Tracking von Bildern:** Tracking von Pixeln und Beacons, Kartenkacheln und kleinen Symbolen in der Navigation.
* **Redundanz mit Text in der Nähe:** Eine Überschrift, Beschriftung, Beschriftung oder ein Link-Text, der bereits die Bedeutung des Bildes vermittelt. Beispielsweise fügt ein kleines Symbol innerhalb eines Links, dessen Text bereits den Namen des Ziels enthält, für Benutzende von Bildschirmlesehilfen nichts hinzu.
* **Bildfunktion:** Ob das Bild benötigt wird, um die Seite zu verstehen oder zu verwenden, z. B. als einzigen Inhalt eines Links.
* **Visueller Inhalt und Seitenkontext:** Sofern verfügbar, untersucht die visuelle KI-Analyse das Bild und seinen umgebenden Inhalt, um zu beurteilen, ob es Informationen vermittelt oder nur visuelle Stile bereitstellt, z. B. ein Abstandshalter- oder Hintergrundmuster.

## Vorschläge

Für jedes identifizierte Problem kann Preflight beschreibenden Alternativtext für das Bild vorschlagen. Es verwendet KI-Bildmodelle, um das Bild zu analysieren und eine Beschreibung zu generieren, die seinen Inhalt und seine Rolle innerhalb der Seite widerspiegelt, oder es verwendet die vorhandene Beschreibung des Assets aus AEM Assets erneut, wenn sie verfügbar ist. Sofern verfügbar, zeigt der Abschnitt **Vorschlag** diesen vorgeschlagenen Alternativtext und enthält eine Begründung, die die Empfehlung erklärt.

Für ein dekoratives Bild ohne `alt`-Attribut lautet der Vorschlag `alt=""` mit einer kurzen Erklärung.

Die Empfehlungen sollen kurz gefasst und relevant sein und mit den Best Practices zur Barrierefreiheit in Einklang stehen. Überprüfen Sie jeden Vorschlag und bearbeiten Sie den Text nach Bedarf, bevor Sie ihn in Ihre Authoring-Umgebung anwenden. Stellen Sie sicher, dass der Text den Zweck des Bildes im Seitenkontext genau beschreibt. Schließen Sie relevante Keywords nur ein, wenn sie natürlich passen, und vermeiden Sie das Füllen von Keywords.

### Vorschlagsfortschritt

Der **Alternativtext**-Audit wird im Ergebnis-Dashboard angezeigt, sobald Preflight die Bilder findet, während noch Vorschläge generiert werden. Bis sie bereit sind, zeigt die Prüfung **Wird überprüft…**; öffnet sie, um den Fortschritt zu verfolgen. Jede Opportunity zeigt **Vorschlag wird erstellt…**, bis der Vorschlag fertig ist.

Preflight generiert Vorschläge innerhalb eines Zeitraums für die Seite. Wenn kein Vorschlag verfügbar ist, wird im Abschnitt **Vorschlag** erläutert, warum z. B.:

* Der Vorschlag konnte nicht rechtzeitig erstellt werden.
* Das Bild konnte weder heruntergeladen noch aufgerufen werden.
* Das Bild ist zu groß oder sein Format wird nicht unterstützt.
* Es wurde kein geeigneter Vorschlag gefunden, z. B. weil der generierte Text nicht den Qualitätsprüfungen entsprach.
* Für kein Bild auf der Seite konnten Vorschläge generiert werden.

Wenn die Analyse ein Bild als dekorativ bewertet, während Sie es anzeigen, wird seine Opportunity aktualisiert. Ein Bild mit leerem ALT-Text ist keine Gelegenheit mehr, da `alt=""` bereits korrekt ist. Ein Bild ohne `alt`-Attribut zeigt den Vorschlag zum Hinzufügen von `alt=""`.

## Bekannte Einschränkungen

* **Bildelemente:** Nur `<img>` Elemente sind aktiviert. CSS-Hintergrundbilder, Inline-`<svg>`-Elemente und Nicht-`<img>`-Elemente mit `role="img"` sind nicht aktiviert.
* **Bildformate und Speicherorte:** Nur JPEG-, PNG-, GIF-, WebP-, BMP-, TIFF- und SVG-Dateien sowie Bild-URLs ohne Dateierweiterung werden überprüft. Bilder in anderen Formaten, z. B. AVIF, Bilder, die als Daten-URIs eingebettet sind, und Bilder, die von AEM-Client-Bibliotheken (`/etc.clientlibs/` oder `/etc/designs/`) bereitgestellt werden, werden nicht überprüft.
* **SVG-Dateien:** SVG-Bilddateien, auf die von `<img>` Elementen verwiesen wird, werden wie andere Bilder analysiert. Ein SVG-Sprite-Verweis, der auf ein Symbol in einer größeren Datei verweist, z. B. `icons.svg#cart`, wird ohne Vorschlag gemeldet.
* **Ausgeblendete Bilder:** Bilder, die durch erkannte CSS-Inline-Stile oder unterstützte Ausblendklassen im Bild oder in einem Element, das es enthält, ausgeblendet sind, werden übersprungen. Bilder, die auf andere Weise ausgeblendet sind, z. B. durch eine Stylesheet-Regel oder das Attribut `hidden`, können dennoch gemeldet werden.
* **Dekorative Bilder ohne ALT-Text:** Kleine Symbole in der Navigation sowie einige Symbole, Logos und Miniaturbilder, die anhand ihres Dateinamens erkannt werden, werden als dekorativ behandelt und nicht gemeldet, selbst wenn sie kein `alt`-Attribut aufweisen, es sei denn, das Bild ist der einzige Inhalt eines Links. Stellen Sie sicher, dass diese Bilder `alt=""` aufweisen.
* **Links, deren einziges Bild leeren ALT-Text enthält:** Wenn ein Bild, das der einzige Inhalt eines Links ist, `alt=""` enthält und als dekorativ eingestuft wird, wird es nicht gemeldet, obwohl der Link dann keinen Namen für Benutzende von Bildschirmlesehilfen hat. Vergewissern Sie sich, dass solche Links alternativen Text enthalten, der beschreibt, wohin sie gehen.
* **Wiederholte Bilder:** Dieselbe Bild-URL wird höchstens einmal pro Seite gemeldet, auch wenn sie an mehreren Stellen auftritt. Überprüfen Sie den Alternativtext bei jedem Vorkommen, um sicherzustellen, dass er in diesen Kontext passt.
* **Vorhandener Alternativtext:** Bilder, die bereits über nicht leeren Alternativtext verfügen, werden nicht auf Qualität oder Genauigkeit überprüft. Alternativtext, der nur Leerzeichen enthält, wird ebenfalls nicht gemeldet. Überprüfen Sie diesen Text manuell, um sicherzustellen, dass er den Inhalt und den Zweck des Bildes wiedergibt.
* **GIFs:** Die Animationsanalyse wird derzeit nicht unterstützt. Bis es unterstützt wird, behandelt der Audit Bilder mit der Dateierweiterung &quot;.gif“ als dekorativ und schließt sie von den Ergebnissen unabhängig vom Inhalt aus, es sei denn, die GIF hat kein `alt`-Attribut und ist der einzige Inhalt eines Links. WCAG 1.1.1 gilt für alle nichttextlichen Inhalte, ob animiert oder nicht. Überprüfen Sie GIFs manuell und geben Sie einen beschreibenden Alternativtext für diejenigen an, die Informationen vermitteln. `alt=""` nur für rein dekorative GIFs verwenden.

## Beheben von Problemen

1. Erweitern Sie im Ergebnisse-Dashboard **Barrierefreiheit** und wählen Sie **Alternativtext** aus, um die Opportunities zu überprüfen.
1. Überprüfen Sie das Problem und den vorgeschlagenen Alternativtext. Verwenden Sie **Hervorhebung auf Seite**, um das betroffene Bild zu finden. Wenn die Hervorhebung nicht verfügbar ist, verwenden Sie die Miniaturansicht im Abschnitt **Element: Bild**, um sie zu identifizieren.
1. Aktualisieren Sie den Alternativtext des Bildes in Ihrer Authoring-Umgebung:
   * Fügen Sie für ein informatives Bild eine knappe Beschreibung hinzu, die den Inhalt und den Zweck des Bildes im Kontext der Seite vermittelt.
   * Für ein dekoratives Bild fügen Sie ein leeres `alt`-Attribut (`alt=""`) hinzu.
   * Beschreiben Sie für ein Bild, das der einzige Inhalt eines Links ist, wo der Link eingefügt wird.
1. Führen Sie **Erneut analysieren** aus, um die Seite nach den Änderungen erneut zu überprüfen.

Im AEM Sites-Seiteneditor und in Adobe Managed Services ist für die Hervorhebung der **Bearbeitungsmodus** erforderlich. Im universellen Editor muss das Bild Teil bearbeitbarer Inhalte sein. Wenn das Bild selbst nicht direkt bearbeitbar ist, markiert Preflight stattdessen den nächsten bearbeitbaren Block. Weitere Informationen finden Sie unter [Hervorhebung auf Seite](../../audit-results.md#highlight-on-page).

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md). Informationen zur Website-weiten Opportunity in Sites Optimizer und deren Optimierungs-Workflow finden Sie unter [Fehlende Alternativtext-Opportunity](/help/documentation/opportunities/missing-alt-text.md).
