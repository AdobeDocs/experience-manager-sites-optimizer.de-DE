---
title: Was ist ein persönlicher KI-Agent?
description: Erfahren Sie, wie Personal AI-Agenten Web-Seiten finden, lesen und darauf reagieren und wie Sie Ihre Website darauf vorbereiten.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 2%
---
# Was ist ein persönlicher KI-Agent? {#personal-ai-agent-overview}

Von **Quentin Yacoub**, SEO/GEO-Spezialist

>[!VIDEO](https://video.tv.adobe.com/v/3509220/?captions=ger&learn=on&enablevpops)

Ein persönlicher KI-Agent ist ein KI-Assistent, der ein Ziel von einer Person übernimmt und es im Internet für sie vervollständigt. Es verwendet einen eigenen Browser, um Formulare zu suchen, zu klicken und auszufüllen, und es funktioniert weiter, nachdem die Person die App geschlossen hat. Im Gegensatz zu einem Chatbot, der Ihre Seiten liest, um eine Frage zu beantworten, betreibt ein Agent Ihre Site, sodass sie eine Oberfläche benötigt, die sie verwenden kann. Ihre Seiten barrierefrei zu machen, ist die praktischste Art der Vorbereitung, und dieselben Fehlerbehebungen helfen auch den Benutzern.

**Auf dieser Seite**

* [Was ist ein persönlicher KI-Agent?](#what-is-a-personal-ai-agent)
* [Wie schnell übernehmen Menschen persönliche Agenten?](#adoption)
* [Wie unterscheidet sich ein persönlicher Agent von einem KI-Chatbot?](#agent-vs-chatbot)
* [Wie nutzt ein persönlicher Agent Ihre Website?](#how-agents-use-your-site)
* [Warum ist Barrierefreiheit für KI-Agenten wichtig?](#why-accessibility-matters)
* [Wie erkennt man, wann Agenten Ihre Website besuchen?](#detecting-agents)
* [Wie kann AEM Sites Optimizer helfen?](#how-sites-optimizer-helps)
* [Häufig gestellte Fragen](#faq)
* [Verwandte Dokumentation](#related-documentation)

## Haupterkenntnisse

* Persönliche Agenten handeln im Namen einer Person. Sie beantworten nicht nur Fragen, sondern suchen, klicken und füllen Formulare auf Ihrer Website aus.
* Agenten, die einen Browser betreiben, sind auf die Struktur der Seite angewiesen, dieselbe Barrierefreiheitsstruktur wie die Sprachausgabe. Klare Namen, beschriftete Formulare und ein stabiles Layout erleichtern Agenten und Benutzern die Arbeit.
* Kein Signal zeigt jeden Agentenbesuch an. Eine bessere Schätzung erhalten Sie, wenn Sie CDN-Protokolle, signierte Anfragen, Benutzeragenten, Page Beacons und Nur-Agent-Dateien kombinieren.

## Was ist ein persönlicher KI-Agent? {#what-is-a-personal-ai-agent}

Ein persönlicher KI-Agent ist ein Assistent, der für eine Person agiert. Man gibt ihm ein Ziel, wie „Finde eine Espressomaschine unter 300 $ mit tollen Bewertungen und kaufe sie“, und es funktioniert durch die Schritte im Web, bis die Aufgabe erledigt ist.

Vier Eigenschaften unterscheiden einen persönlichen Agenten von anderen KI-Tools:

* **Es ist ein Ziel erforderlich, nicht nur eine Frage.** Die Person beschreibt ein Ergebnis, keine Suche.
* **Es wird ein echter Browser verwendet.** Der Agent läuft auf seinem eigenen Computer in der Cloud, wo er nach Formularen sucht, klickt und sie ausfüllt.
* **Er ist immer an.** Es funktioniert weiterhin, nachdem die Person die App geschlossen hat und Aufgaben nach einem Zeitplan ausführen kann.
* **Es wird gefragt, bevor es handelt.** Buchungen, Zahlungen und Nachrichten warten auf die Zustimmung der Person.

Bekannte Beispiele sind Meta Muse, OpenAI Dots und Grok Bot.

## Wie schnell übernehmen Menschen persönliche Agenten? {#adoption}

Bis vor kurzem waren Agenten wie diese hauptsächlich Tools für technische Anwender. Im Herbst 2026 erreichten Verbraucherversionen schnell große Zielgruppen:

* **Muse:** Mehr als 10 Millionen Menschen in den USA und Kanada haben Muse eingerichtet, nachdem es am 8. September 2026 verfügbar geworden war. Dies sagte Meta-CEO Mark Zuckerberg zum Gewinnaufruf des Unternehmens vom [21. Oktober](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html). Das sind ungefähr sechs Wochen.
* **Punkte:** OpenAI [führte Dots](https://openai.com/index/introducing-dots/) am 29. September 2026 ein. Am 11. Oktober schrieb Thibault Sottiaux von OpenAI, dass 1 Million Punkte für ihre Benutzer laufen würden. Diese Zahl zählt Agenten, nicht Einzelpersonen.
* **Grok Bot:** Grok Bot erreichte im Oktober 800.000 bezahlte wöchentliche Benutzer, mehr als das Doppelte in einem Monat, so Gwynne Shotwell beim Gewinnaufruf für das dritte Quartal 2026 in SpaceX am 20. Oktober.

## Wie unterscheidet sich ein persönlicher Agent von einem KI-Chatbot? {#agent-vs-chatbot}

Ein Chatbot beantwortet Fragen, während man mit ihm spricht. Ein persönlicher Agent erledigt Aufgaben im Hintergrund. Dieser Unterschied ändert, was jeder von Ihrer Website benötigt.

| | KI-Chatbot | Personalvertreter |
|---|---|---|
| Was du ihm gibst | Eine Frage | Ein Ziel oder ein ständiger Job |
| Wenn es funktioniert | Während Sie mit ihm chatten | Im Hintergrund, auch bei geschlossener App |
| Funktionen Ihrer Site | Liest Seiten und zitiert sie in einer Antwort | Suchvorgänge, Klicks und Ausfüllen von Formularen |
| Was von Ihrer Site benötigt wird | Inhalte, die er lesen kann | Eine Schnittstelle, die sie bedienen kann |

Einige Chatbots konnten bereits im Web surfen, zum Beispiel ChatGPT Agent Mode oder Perplexity Comet. Neu ist, dass persönliche Agenten allein im Hintergrund agieren, ohne dass die Person jeden Schritt beobachtet.

## Wie nutzt ein persönlicher Agent Ihre Website? {#how-agents-use-your-site}

Ein typischer Agentenbesuch umfasst vier Schritte, von denen jeder abgebrochen werden kann.

1. **Suchen.** Der Agent findet Ihre Site häufig über eine KI-Suche-Engine, bevor sie jemals Ihre Seiten erreicht.
1. **Lesen.** Normalerweise wird die Seite im Browser geladen, wie dies auch eine Person tun würde. Einige Agenten können auch nur die unformatierte HTML abrufen.
1. **Tat.** Sie verwendet die Struktur der Seite, um die richtige Schaltfläche oder das richtige Feld zu finden, klickt dann auf und gibt die Typen ein.
1. **Bestätigen.** Für alles Sensible, wie z. B. eine Zahlung, gibt es die Kontrolle zurück an die Person.

Häufige Schwachstellen:

* **Zugriff blockiert.** Eine Firewall- oder Bot-Herausforderung kann den Agenten stoppen, bevor die Seite geladen wird.
* **Ausgeblendeter Inhalt.** Inhalte, die erst nach der Ausführung von JavaScript angezeigt werden, sind für einen Agenten, der nur die unformatierte HTML abgerufen hat, unsichtbar.
* **Unklare Struktur.** Eine Symbolschaltfläche ohne barrierefreien Namen, z. B. ein fehlendes `aria-label`-Attribut, gibt dem Agenten keine Möglichkeit zu sagen, was die Schaltfläche tut. Es kann auf das falsche klicken.

![Abbildung des Besuchs eines persönlichen Agenten in vier Schritten. Suche: Es findet Ihre Website, oft über eine KI-Suche-Engine. Lesen: Es lädt die Seite im Browser oder ruft die rohe HTML ab. Akt: Verwendet die Seitenstruktur, um die richtige Schaltfläche oder das richtige Feld zu finden. Bestätigen: Sensible Schritte wie Zahlung werden an die Person zurückgegeben. Der Schritt „Lesen“ kann fehlschlagen, wenn eine Firewall oder eine Bot-Herausforderung den Agenten blockiert oder wenn Inhalte erst nach der Ausführung von JavaScript angezeigt werden. Der Akt-Schritt kann fehlschlagen, wenn eine Symbolschaltfläche keinen barrierefreien Namen hat.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*Ein Agentenbesuch umfasst vier Schritte. Die meisten Fehler treten auf, während die Seite gelesen wird oder versucht wird, darauf zu reagieren.*

[Diagramm in voller Größe anzeigen](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## Warum ist Barrierefreiheit für KI-Agenten wichtig? {#why-accessibility-matters}

Wenn eine Person eine Seite sieht, liest ein Agent, der einen Browser betreibt, die Barrierefreiheitsstruktur. Dies ist die strukturierte Version der Seite, die Bildschirmlesehilfen verwenden: die Rolle jedes Elements, z. B. Überschrift, Textfeld oder Schaltfläche, und sein Name, z. B. „E-Mail“ oder „Anruf buchen“. Wenn diese Namen fehlen oder vage sind, muss der Agent raten.

![Illustratives Diagramm eines Formulars zeigt zwei Möglichkeiten. Was eine Person sieht: ein Formular mit der Überschrift Eine Demo buchen , ein E-Mail-Feld und eine rote Anrufschaltfläche buchen . Was der Agent liest: die Barrierefreiheitsstruktur für dasselbe Formular, in der eine Hauptregion aufgelistet ist, eine Überschrift mit dem Namen Demo buchen, ein Textfeld mit dem Namen E-Mail und eine Schaltfläche mit dem Namen Anruf buchen.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*Das Formular, das eine Person sieht und das ein Agent liest.*

[Diagramm in voller Größe anzeigen](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Vier Bereiche sind am wichtigsten:

| Priorität | Was es bedeutet |
|---|---|
| Namen löschen | Verwenden Sie echte Links und Schaltflächen, die für das beschriftet sind, was sie tatsächlich tun. |
| Nichts im Weg | Vermeiden Sie Popups und Cookie-Wände, die Inhalte ausblenden. |
| Stabiles Layout | Inhalte, die sich beim Laden verschieben, können einen Agenten dazu bringen, auf das Falsche zu klicken. |
| Bezeichnete Formulare | Geben Sie jedem Feld eine sichtbare Beschriftung, damit der Agent weiß, was eingegeben werden soll. |

Diese Arbeit ist nicht nur für Agenten. Dieselben Fehlerbehebungen erleichtern die Verwendung Ihrer Site für Personen, einschließlich Personen, die Bildschirmlesehilfen und andere Hilfstechnologien verwenden.

## Wie erkennt man, wann Agenten Ihre Website besuchen? {#detecting-agents}

Das Erkennen persönlicher Agenten ist schwieriger, als es sich anhört. Die meisten identifizieren sich nicht selbst, sie browsen von Cloud-Computern, die wie reguläre Besucher aussehen, und Analytics-Tags vermissen sie entweder oder zählen sie als Personen.

Kein einzelnes Signal sieht jeden Agenten, also kombinieren Sie mehrere:

| Signal | Was es zeigen kann |
|---|---|
| CDN-Protokolle | Jede Anfrage, einschließlich KI-Crawlers, die JavaScript nie ausführen |
| Signierte Anfragen | Agenten, die ihre Anfragen mit Web Bot-Authentifizierung signieren. OpenAI [dokumentiert](https://developers.openai.com/commerce/agent-access) dies für bestimmte Anfragen aus dem Cloud-Browser von ChatGPT. |
| Benutzeragenten | Agenten, die sich in der Benutzeragenten-Zeichenfolge selbst benennen |
| Seiten-Beacons | Agenten, die die Seite in einen Browser laden und Tags ausführen, z. B. Adobe Analytics |
| Reine Agentendateien | Anfragen für Dateien, die für Agenten gesendet werden, z. B. `llms.txt`- oder Markdown-Versionen von Seiten. Die Menschen fordern diese nur selten an, daher sind sie ein starkes Signal. |

Jedes Signal hat blinde Flecken. Zusammen geben sie Ihnen eine Schätzung der Aktivität für jeden Agenten.

![Diagramm, das fünf Methoden zur Erkennung von Agentenbesuchen nach dem Beobachtungsort jedes einzelnen Besuchs zeigt. In der Anfrage selbst: die user-agent-Zeichenfolge, wenn sich ein Agent selbst benennt, und eine Web-Bot-Authentifizierungssignatur, die einige Agenten hinzufügen. Auf Ihren Servern und in Ihrem CDN: CDN-Protokolle, in denen jede Anfrage aufgezeichnet wird, einschließlich AI-Crawlers, die JavaScript nie ausführen, und Anfragen für reine Agentendateien wie llms.txt oder Markdown-Seitenversionen. Im Browser: Seiten-Beacons wie Adobe Analytics, die nur Besucher sehen, die die Seite laden und ihre Tags ausführen. In einer Notiz wird angegeben, dass jedes Signal blinde Flecken hat, und zusammen schätzen sie die Besuche für jeden Agenten.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Für jedes Signal werden Agentenbesuche von einem anderen Ort angezeigt. Keiner von ihnen sieht jeden Agenten.*

[Diagramm in voller Größe anzeigen](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## Wie kann AEM Sites Optimizer helfen? {#how-sites-optimizer-helps}

AEM Sites Optimizer kann Probleme mit der Barrierefreiheit auf Ihrer Site erkennen und Fehlerbehebungen auf der Grundlage der Web Content Accessibility Guidelines (WCAG) vorschlagen. In der ASO-Universitätsstunde wird außerdem darauf hingewiesen, dass Sites Optimizer ein Dashboard bietet, das die persönlichen Agenten, die Ihre Site besuchen, und die Aufgaben, die sie ausführen, aufzeichnet.

### Möglichkeit „Probleme mit der Barrierefreiheit“

Die Opportunity [Probleme mit der Barrierefreiheit](https://experienceleague.adobe.com/de/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) listet jedes Problem mit der zugehörigen WCAG-Richtlinie, den Auswirkungen auf Benutzende, die fehlschlagenden Elemente und deren Position auf der Seite auf. KI-generierte Vorschläge werden unter **Beheben des Problems** angezeigt. Für die automatische Bereitstellung von Fehlerbehebungen ist Sites Optimizer Ultimate erforderlich. Andernfalls benachrichtigt **Genehmigung anfordern** den AEM-Site-Administrator. Überprüfen Sie die aktuelle Dokumentation für die Anforderungen Ihrer Site, bevor Sie Änderungen anwenden.

## Häufig gestellte Fragen {#faq}

### Sollen persönliche Agenten blockiert werden?

Das ist eine geschäftliche Entscheidung, aber sie muss absichtlich überprüft werden. Eine Firewall- oder Bot-Herausforderung, die für unerwünschte Bots eingerichtet wurde, kann einen Agenten auch daran hindern, eine Aufgabe für einen echten Kunden auszuführen, bevor die Seite geladen wird.

### Gewährleistet eine barrierefreie Website, dass Agenten ihre Aufgaben erledigen?

Nein. Die Barrierefreiheit beseitigt gängige Hindernisse wie unbenannte Schaltflächen und ungekennzeichnete Felder, aber ein Agent kann weiterhin auf Netzwerkebene blockiert werden oder Inhalte verpassen, die nur mit JavaScript geladen werden. Agenten geben auch sensible Schritte wie Zahlung zurück an die Person.

## Verwandte Dokumentation {#related-documentation}

* [Erste Schritte mit AEM Sites Optimizer](https://experienceleague.adobe.com/de/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Möglichkeit „Probleme mit der Barrierefreiheit“](https://experienceleague.adobe.com/de/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI-Entwicklerdokumentation: Agentenzugriff](https://developers.openai.com/commerce/agent-access)
* [Was ist Poppy: das Personal Agent Protocol?](what-is-poppy-the-personal-agent-protocol.md)
* [Was ist WebMCP](what-is-webmcp.md)

## Über den Autor

**Quentin Yacoub**, SEO/GEO-Spezialist

Quentin Yacoub ist SEO- und GEO-Spezialist und arbeitet als Domain-Experte mit dem Engineering-Team hinter AEM Sites Optimizer.
