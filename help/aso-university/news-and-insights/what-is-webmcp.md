---
title: Was ist WebMCP
description: Erfahren Sie, wie WebMCP es Personal AI-Agenten ermöglicht, Website-Tools direkt zu verwenden, wie es sich von MCP unterscheidet und wie Sie sich auf agentengesteuerte Interaktionen vorbereiten können.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# Was ist WebMCP

Von **Quentin Yacoub**, SEO/GEO-Spezialist

>[!VIDEO](https://video.tv.adobe.com/v/3509211/?captions=ger&learn=on&enablevpops)

WebMCP ist ein vorgeschlagener Web-Standard, mit dem eine Web-Seite Tools veröffentlichen kann, die persönliche Agenten direkt aufrufen können, anstatt
Durch Klicken auf die Seite so wie eine Person es tun würde. Es wird in der W3C Web Machine Learning-Community inkubiert
Gruppieren Sie und ist immer noch experimentell. Heute funktioniert es in Chromium-basierten Browsern durch Origin Trials und im ChatGPT
Der integrierte Browser des Desktop-Programms. Für die meisten Sites sind barrierefreie Websites und ein schreibgeschütztes Tool der beste Ausgangspunkt
auf Ihrer nützlichsten Suche oder Ihrem nützlichsten Filter. In AEM Sites Optimizer gilt für
Die [WebMCP-Integration](https://sitesoptimizer.live/opportunities/webmcp-integration)-Opportunity in der Beta-Phase empfiehlt
WebMCP-Tools für die Seiten, auf denen Personal Agents landen.

## Haupterkenntnisse

* Mit WebMCP kann eine Seite persönlichen Agenten mitteilen, welche Aktionen sie anbietet, sodass ein Agent ein Tool aufrufen kann, anstatt seinen Weg zu erraten
Über die Benutzeroberfläche.
* WebMCP wird im Browser des Besuchers ausgeführt und ergänzt MCP, das KI-Plattformen mit Ihren Servern verbindet.
* Schreibgeschützte Tools sind der sicherste Ausgangspunkt. Jedes Tool, das etwas ändert, sollte die Person um Bestätigung bitten.
* WebMCP ist experimentell und die Unterstützung ist Chromium zuerst, sodass eine barrierefreie Website noch wichtiger ist.

## Warum kämpfen persönliche Agenten heute mit Websites?

Persönliche Agenten beantworten nicht mehr nur Fragen. Sie suchen, vergleichen Produkte und buchen Dinge für die Menschen, die sie benutzen,
auf Websites, die für menschliche Augen entwickelt wurden. Um eine Seite zu verwenden, schaut sich ein Agent normalerweise Screenshots an, liest die Seite
Code oder liest die Barrierefreiheitsstruktur, die strukturierte Version der Seite, die Bildschirmlesehilfen verwenden. Dann klappt es
Welches Steuerelement verwendet werden soll, klickt, scrollt, überprüft die Seite erneut und wiederholt sie.

Jeder dieser Schritte braucht seine Zeit und kostet Geld, und jeder ist eine Chance, etwas falsch zu machen. Ein Missverständnis
Ein Filter oder ein ausgeblendetes Menü kann ausreichen, um die gesamte Aufgabe fehlschlagen zu lassen.

## Was ist WebMCP?

Mit WebMCP kann eine Webseite Tools veröffentlichen, die persönliche Agenten direkt aufrufen können. Ein Tool ist eine Funktion, die die Site bereits kennt
die Ausführung, z. B. eine Produktsuche, in einer Weise beschrieben, die ein KI-Modell verstehen kann.

WebMCP ist ein vorgeschlagener Standard, kein fertiger. Die W3C Web Machine Learning Community Group ist dabei, sie als
Ein offener Web-Standard. In der Praxis kann Ihre Benutzeroberfläche damit wie eine API für persönliche Agenten funktionieren, ohne dass Sie und erstellen müssen.
eine separate beibehalten.

## Was ändert sich, wenn eine Seite ein Tool anbietet?

Nehmen wir ein Beispiel: Ein persönlicher Agent kauft Laufschuhe in der Größe 42 unter 120 Dollar ein.

| Ohne WebMCP | Mit WebMCP |
|---|---|
| Der persönliche Agent lädt die Seite, findet die Filter, klickt auf eine Größe und dann auf einen Preis, scrollt die Ergebnisse und überprüft die Seite erneut. | Die Seite teilt dem Agenten mit, dass sie über ein Tool namens `search_products` verfügt. Der Agent ruft ihn einmal mit einer Abfrage, einer Größe und einem Maximalpreis auf. |
| Jeder Schritt hängt davon ab, dass der persönliche Agent eine für Personen erstellte Schnittstelle interpretiert. | Der Agent erhält strukturierte Ergebnisse zurück: Produktnamen, Preise und Lager. |

Die Aufgabe ist dieselbe. Der Unterschied besteht darin, dass der persönliche Agent die Website nach genau dem fragt, was sie braucht, anstatt zu arbeiten
Durch die Seite einen Klick nach dem anderen.

## Was sagt ein WebMCP-Tool einem persönlichen Agenten?

Ein WebMCP-Tool gibt dem persönlichen Agenten drei Arten von Informationen:

* **Ein Name und eine Beschreibung.** Die Beschreibung ist für ein Modell geschrieben, nicht für eine Person. Es funktioniert wie ein Meta
Beschreibung für KI: Der persönliche Agent liest es, um zu entscheiden, ob das Tool zur Aufgabe passt.
* **Parameter.** Eine strukturierte Definition dessen, was der persönliche Agent verlangen kann, z. B. eine Suchanfrage, eine Größe oder ein Maximum
Preis.
* **Sicherheitshinweise.** Ein Tool kann deklarieren, dass es nur Daten liest, sodass persönliche Agenten es anrufen können, ohne die Person zu fragen
Zuerst. Ein Tool, das etwas bucht, kauft oder sendet, sollte als konsequent markiert werden und die Person bitten, zu bestätigen.
Support-Mitarbeiter behandeln diese Hinweise als Behauptungen der Website, nicht als Beweis und wenden dennoch ihre eigene Bestätigung an
Regeln.

Entwickler deklarieren Tools in JavaScript. Chrome unterstützt auch eine deklarative Option, die ein vorhandenes HTML-Formular umwandelt
in ein Tool konvertieren; der W3C-Erklärer beschreibt diesen formularbasierten Ansatz noch als untersucht.

## Wie unterscheidet sich WebMCP von MCP?

MCP, das Model Context Protocol, verbindet eine KI-Plattform mit dem Backend eines Services. WebMCP fügt Tools in die Webseite ein
sich selbst.

| | MCP | WebMCP |
|---|---|---|
| Wo er läuft | Auf Ihren Servern, verbunden mit einer KI-Plattform | Auf Ihrer Web-Seite im Browser des Besuchers |
| Wiederverwendbare Komponenten | Eine separate Integration, die Sie erstellen und verwalten | Der Code, den Ihre Site bereits ausführt |
| Anmeldung und Benutzerstatus | Wird von der Integration selbst verarbeitet | Die Sitzung, bei der der Besucher bereits angemeldet ist |
| Was die Person sieht | Ein Gespräch mit der KI-App | Die Seite wird aktualisiert, während der persönliche Agent funktioniert |

Die beiden sind keine Rivalen. WebMCP wurde entwickelt, um MCP zu ergänzen, nicht zu ersetzen, und eine Site kann beides unterstützen.

## Wofür können Sie WebMCP verwenden?

Es hilft, in zwei Richtungen zu denken: vom Lesen von Daten bis zum Ergreifen von Maßnahmen und von einfach bis komplex.

| Ebene | Beispiele | Beispiel-Tool | Erforderliche Funktionen |
|---|---|---|---|
| Hier beginnen: Inhaltssuche | Blog, News-Site, Hilfedokumente | `search_news(query)` | Schreibgeschützt. Ein statischer Index Ihres Inhalts kann ausreichen. |
| Leichte Aktionen | Lead- oder Kontaktformular, Angebotsanfrage | `request_quote(name, email, need)` | Sendet Informationen, aber keinen Kauf oder keine Buchung. |
| Live-Daten | Produktsuche mit Filtern, Lagerbeständen, Öffnungsdaten | `search_products(query, size, maxPrice)` | Schreibgeschützt, benötigt jedoch Ihre Live-APIs. |
| Flüsse mit hohen Einsätzen | Warenkorb, Buchung, Kontoaktionen, Checkout | `checkout(cartId)` | Eine angemeldete Sitzung und eine explizite Bestätigung. Die Zahlung wird oft an die Person oder an ein dediziertes Commerce-Protokoll zurückgegeben. |

Je weiter Sie sich in Richtung Aktionen, angemeldete Benutzer und Zahlung bewegen, desto mehr Sorgfalt braucht ein Tool.

## Wie sehr hilft WebMCP persönlichen Agenten?

Das Forms-Team von Adobe Experience Manager (AEM) hat im Oktober 2026 eine Benchmark mit einer Reihe von Beispielvorteilen durchgeführt
Anwendung. Das Ausfüllen des Formulars mithilfe von WebMCP-Tools erforderte im Vergleich zum Klicken und Eingeben durch Skripte Folgendes:

* **85 % kürzere Ausführungszeit:** Median von 4,25 Sekunden statt 28,09 Sekunden.
* **71 % weniger Schritte:** 5 Interaktionen statt 17.

Der Test umfasste 6 Szenarien mit jeweils 3 Durchläufen, verwendete synthetische Daten und schloss die Zeit aus, die ein Modell mit Denken verbringt. IT
ist eine Beispielform in einem kontrollierten Test, keine Messung der Ergebnisse auf einer Live-Site. Es zeigt die Richtung: ein
Ein strukturiertes Tool ist für einen persönlichen Agenten einfacher zu verwenden als eine für menschliche Augen erstellte Seite.

## Wo steht WebMCP heute?

WebMCP hat sich in etwa einem Jahr von einem Vorschlag zu einer echten Nutzung entwickelt:

* **August 2025:** Ingenieure von Microsoft und Google veröffentlichen den ersten WebMCP-Erklärer.
* **September 2025:** Die W3C Web Machine Learning Community Group fügt ihrer Charta WebMCP hinzu, damit sie sich als
Öffnen Sie Web-Standard.
* **25. August 2026:** OpenAI kündigt WebMCP-Unterstützung in der ChatGPT-Desktop-App an.

Support ab November 2026:

| Browser oder persönlicher Agent | Status |
|---|---|
| Google Chrome | Origin Trial aus Chrome 149. Entwickler können WebMCP auch lokal mit einem Chrome-Flag aktivieren. |
| Microsoft Edge | Ursprüngliche Testversion von Edge 150. |
| ChatGPT-Desktop-Programm | Im integrierten Browser der App können ChatGPT Work und Codex die WebMCP-Tools einer Seite entdecken und verwenden, die OpenAI Website-Tools aufruft. |
| Firefox | Mozillas [Position](https://github.com/mozilla/standards-positions/issues/1412) ist neutral. |
| Safari | WebKit [lehnt](https://github.com/WebKit/standards-positions/issues/670) den Vorschlag ab. |

## Was sollten Sie vor der Einführung von WebMCP beachten?

* **WebMCP ist experimentell.** Der Spezifikationsentwurf wird noch überarbeitet, und die API kann sich erneut ändern.
* **Die Unterstützung ist begrenzt.** Heute funktioniert es hauptsächlich in Chromium-basierten Browsern und im integrierten ChatGPT-Desktop-Programm
Browser.
* **Es handelt sich um ein Protokoll von mehreren.** Persönliche Agenten verwenden auch MCP, das Universal Commerce Protocol (UCP) und den Agenten
Commerce-Protokoll (AKP), und es ist noch nicht klar, auf welche Akteure sich am meisten stützen werden.
* **Aktionen müssen berücksichtigt werden.** Tools, die Warenkörbe, Buchungen oder Konten berühren, benötigen angemeldete Sitzungen, Bestätigungsschritte und
eine ordnungsgemäße Sicherheitsüberprüfung.
* **Tool-Aufrufe werden nicht als solche in Ihren Server-Protokollen angezeigt.** Ein Tool wird im Browser des Besuchers ausgeführt. Ihr Server sieht möglicherweise Folgendes
Die Anfragen, die ein Tool an Ihre APIs stellt, werden jedoch nicht als Tool-Aufruf eines persönlichen Agenten markiert. Um die Verwendung zu messen, notieren Sie jede
Rufen Sie als Analytics-Ereignis auf.
* **Barrierefreiheit steht an erster Stelle.** Die meisten persönlichen Agenten navigieren immer noch auf Seiten so wie Menschen. WebMCP ist ein Bonus auf eine
Solide, barrierefreie Site, kein Ersatz für eine.

## Wo sollte man anfangen?

1. **Machen Sie es persönlichen Agenten leicht, Ihre Website zu lesen.** Saubere, barrierefreie Seiten sind die Grundlage, auf die sich jeder Agent verlässt.
mit oder ohne WebMCP. [Führen Sie eine kostenlose Prüfung durch](https://sitesoptimizer.live/agent-ready), wie gut Agenten erreichen können.
und lesen Sie Ihre Site.
1. **Testen Sie ein schreibgeschütztes Tool** für Ihre nützlichste Suche oder Ihren nützlichsten Filter. Das Risiko ist gering, und Sie werden schnell lernen
ob persönliche Agenten sie verwenden.
1. **Messen Sie die Aktivität des persönlichen Agenten,** einschließlich der Tool-Aufrufe, damit Sie sehen können, was funktioniert.

## Wie kann AEM Sites Optimizer helfen?

[AEM Sites Optimizer](https://sitesoptimizer.live/) bietet zwei Beta-Gelegenheiten für die beiden Arten, wie Personal Agents Ihre Seiten verwenden:
Aufrufen von Tools und Lesen der Barrierefreiheitsstruktur. Seiten, die beides bieten, sind die einzigen, die jeder Agent zuverlässig verwenden kann,
Sites Optimizer behandelt sie also als einen einzigen Job.

### WebMCP-Integration (Betaversion)

Die WebMCP-Integrationsmöglichkeit empfiehlt WebMCP-Tools für die Seiten, auf denen persönliche Agenten am ehesten landen, Gruppen
Sie fließen in und zeigen an, welche Seiten sie bereits registrieren. Sie können die empfohlenen Tools auf Ihrer eigenen Site in der Vorschau anzeigen
vor der Bereitstellung. Die Tools werden für Sie gehostet: Um sie zu veröffentlichen, fügen Sie jeder Seite normalerweise ein Skript-Tag hinzu
Einmal in der freigegebenen Kopfvorlage. [Informationen zur WebMCP-Integration](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Agent-zentrierte Barrierefreiheit (Beta)

Viele persönliche Agenten verlassen sich auf den Barrierefreiheitsbaum, um eine Seite zu verstehen. Die agentenorientierten Zugänglichkeitsprüfungen für Opportunities
Gibt an, ob diese Baumstruktur auf Ihren Seiten lesbar ist, damit ein Agent Ihre Elemente benennen, suchen und bearbeiten kann. Es hilft, es zu reparieren
alle Agenten, auch die, die keine WebMCP-Tools aufrufen können.
[Erfahren Sie mehr über die agentenorientierte Barrierefreiheit](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer bietet außerdem eine neue Registerkarte (in der Betaversion) für Kundinnen und Kunden von Co-Innovationen, auf der der Traffic persönlicher Agenten für Ihre Kunden angezeigt wird
, um das Ergebnis zu messen.

## Häufig gestellte Fragen

### Unterstützt WebMCP die Sichtbarkeit von SEO oder KI-Suchen?

Nicht direkt. Weder der W3C-Erklärer noch die Chrome-Dokumentation stellen WebMCP als Ranking- oder Zitationssignal dar.
Mit WebMCP kann ein persönlicher Agent eine Aufgabe auf einer Seite erledigen, die er bereits erreicht hat. Das Auffinden hängt noch von der Crawlbarkeit ab,
barrierefreie Inhalte und die üblichen SEO-Grundlagen.

### Kann WebMCP getestet werden, ohne dass die Besucher betroffen sind?

Ja. In Chrome aktiviert die Markierung `chrome://flags/#enable-webmcp-testing` WebMCP nur in Ihrem eigenen Browser, sodass Sie Folgendes tun können
Zuerst ein Tool lokal ausprobieren. Das Chrome-Team bietet auch Testerweiterungen an, z. B. das Model Context Tool Inspector,
, mit dem Sie die Tools einer Seite mit einem persönlichen Agenten über einfache Eingabeaufforderungen ausprobieren können. Chrome-Besucher erhalten nur WebMCP
Nachdem Sie Ihre Site für die Ursprungs-Testversion registriert und den Seiten das Token hinzugefügt haben.

### Ändert ein WebMCP-Tool etwas für menschliche Besucher?

Nein. Die Registrierung eines Tools ändert nichts an der Seite, die die Benutzer sehen. In Browsern ohne WebMCP-Unterstützung ein Registrierungsskript
die nach der API sucht, führt einfach zu nichts. Die Benutzeroberfläche bleibt der primäre Weg, die Website und die Tools zu verwenden
Arbeiten Sie mit ihm für persönliche Agenten.

### Benötigt eine Site mit Inhalten WebMCP?

Nicht unbedingt. Die Inhaltssuche ist der einfachste Ausgangspunkt, und ein statischer Index Ihrer Artikel kann ausreichend sein.
Die größten Vorteile ergeben sich auf actionlastigen Websites wie E-Commerce, Reisebuchung, Software-Dashboards und komplexen Websites
Formulare, bei denen ein Tool einen persönlichen Agenten viele Schritte spart und kostspielige Fehler vermeidet. Bei jeder Site steht Barrierefreiheit an erster Stelle.

## Verwandte Dokumentation

* [WebMCP-Erklärer, W3C Web Machine Learning Community Group](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome für Entwickler](https://developer.chrome.com/docs/ai/webmcp)
* [Site-Tools, ChatGPT Lernen](https://learn.chatgpt.com/docs/webmcp)
* [Probleme mit der Barrierefreiheit, AEM Sites Optimizer](https://experienceleague.adobe.com/de/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## Über den Autor

**Quentin Yacoub**, SEO/GEO-Spezialist bei Adobe

Quentin startete 2021 in SEO. Er entwickelt Tools, die die organische Leistung der herkömmlichen Suche mit AEM optimieren
Sites Optimizer und KI-gesteuerte Erkennung mit Adobe Brand Visibility.

[Mit LinkedIn verbinden](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
