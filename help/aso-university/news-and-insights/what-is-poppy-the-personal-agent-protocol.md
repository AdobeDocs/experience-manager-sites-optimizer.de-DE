---
title: 'Was ist Poppy: das Personal Agent Protocol?'
description: Erfahren Sie, wie Poppy Unternehmen dabei hilft, mit persönlichen KI-Agenten zu arbeiten, wie Kunden den Zugriff steuern und wie Sie loslegen können.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2028'
ht-degree: 0%
---
# Was ist Poppy: das Personal Agent Protocol?

Von **Quentin Yacoub**, SEO/GEO-Spezialist

>[!VIDEO](https://video.tv.adobe.com/v/3509202/?captions=ger&learn=on&enablevpops){transcript=true}

Poppy, kurz für Personal Agent Protocol, ist ein offener Standard von Meta und Sierra für die Funktionsweise von Personal Agents
mit einem Geschäft in dem Namen einer Person. Ein Unternehmen veröffentlicht eine Datei, poppy.json, unter `/.well-known/poppy.json`, in
Agenten mitteilen, wer sie ist und wie sie sie erreichen: über ihre Website, ihre APIs oder den MCP-Server (Model Context Protocol) oder
Einen eigenen Agenten. Version 1.0 wurde am 13. November 2026 veröffentlicht und Metas persönlicher Agent, Muse, unterstützt als erster
Es. Ein guter erster Schritt ist eine Poppy-Datei, die Agenten auf ein schreibgeschütztes Suchwerkzeug verweist, sodass Sie erfahren, was sie fragen.
In AEM Sites Optimizer: [Optimierung des Personal Agents](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
In der Beta-Version zeigt, wie persönliche Agenten Ihre Site erleben.

## Haupterkenntnisse

* Poppy bietet Unternehmen die Wahl zwischen der Blockierung persönlicher Agenten und der vollständigen Wahrnehmung ihrer Rolle als Kunde
Zugriff.
* Es beginnt mit einer Datei unter `/.well-known/poppy.json`, die persönlichen Agenten mitteilt, wie sie Sie erreichen können: Ihre Website, Ihre
APIs oder MCP-Server oder Ihr eigener Agent.
* Wenn eine Aufgabe das Konto des Kunden benötigt, meldet sich der Kunde auf Ihrer eigenen Seite an und wählt aus, was sein persönlicher Agent tun kann
tun.
* Muse ist der erste persönliche Agent, der Poppy unterstützt. Zuhören beginnen: Zeigen Sie Agenten auf ein schreibgeschütztes Tool, und
Zeichnen Sie auf, was sie fragen.

## Was ist Poppy?

Ein persönlicher Agent ist ein KI-Agent, der für eine Person agiert. in ihrem Namen Bücher durchsucht, vergleicht und kauft und
Viele dieser Aufgaben enden in einem Unternehmen. Poppy, das Personal Agent Protocol, ist ein offener Standard dafür, wie ein persönlicher
Agent arbeitet im Auftrag dieser Person mit einem Unternehmen zusammen: Wie findet er, was das Unternehmen anbietet, wie der Kunde unterschreibt
und welchen Pfad der Agent verwendet, um die Aufgabe zu erledigen.

Meta und Sierra gaben Poppy am 6. Oktober 2026 bekannt und veröffentlichten Version 1.0 am 13. November 2026. Muse, Metas
Personal Agent, ist der erste persönliche Agent, der es unterstützt, und Poppy ist für jeden, der Muse seit dem verwendet
&#x200B;13. November. In meinen Tests hat Muse die Poppy-Datei angefordert, wenn sie auf einer Website mit ihrem Browser navigiert ist. Sie hat nicht angefordert
wenn es nur eine Seite zum Lesen abgerufen hat.

## Warum ist Mohn wichtig?

Bis jetzt war es alles oder nichts. Ein Unternehmen blockiert entweder persönliche Agenten oder lässt sie sich als Kunden anmelden und
Alles, was der Kunde tun kann. Da die Agenten mehr tun, verschwenden beide Seiten Mühe: Unternehmen versuchen, Agenten und Agenten zu erkennen
Versuchen Sie, eine Erkennung zu vermeiden.

Poppy fügt die dazwischen liegenden Schritte hinzu. So könnten sie für einen Online-Shop aussehen:

| Ebene | Was der persönliche Agent tun kann (z. B. für einen Shop) |
|---|---|
| Blockiert | Nichts: keine persönlichen Agenten erlaubt |
| Beliebiger persönlicher Agent | Produkte suchen und Fragen stellen |
| Nach der Anmeldung | Bestellungen des Kunden anzeigen |
| Mit Zustimmung des Kunden | Bestellung aufgeben |
| Vollständiger Zugriff | Als Kunde fungieren |

Mit diesen Schritten kann ein Unternehmen:

* **Reale Kunden erkennen.** Viele Unternehmen können einen persönlichen Agenten, der für einen echten Kunden handelt, nicht einfach von
Unerwünschte Bots, sodass sie beide blockieren. Poppy ermöglicht es, persönliche Agenten zu identifizieren, die das Protokoll verwenden und sie durchlassen.
* **Jede Aufgabe anleiten.** Anstatt einen persönlichen Agenten durch Versuch und Irrtum lernen zu lassen, können Sie ihn auf den Pfad verweisen, der
Funktioniert am besten für jede Aufgabe: eine Seite, eine API oder Ihren eigenen Agenten.
* **Den gesamten Besuch ansehen.** Website-Besuche, API-Aufrufe und Gespräche mit Ihrem persönlichen Agenten sind in einer Sitzung verbunden,
So sieht man die ganze Interaktion anstelle von getrennten Teilen.

## Wie sieht eine Poppy-Datei aus?

Eine Poppy-Datei ist eine JSON-Datei an einer festen Adresse in Ihrer Domain, `https://your-domain/.well-known/poppy.json`, bereitgestellt
über HTTPS. Es teilt persönlichen Agenten mit, wer Sie sind und wie sie Sie erreichen können: über Ihre Website, Ihre APIs oder Ihren MCP
Server oder Ihr eigener Agent. Agenten suchen unter dieser Adresse danach, sodass keine Seite darauf verlinken muss.

### Beispiel für eine Poppy-Datei

Hier ist ein Beispiel für einen fiktiven Shop, der einen schreibgeschützten MCP-Server bietet:

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### Was jedes Feld einem persönlichen Agenten erzählt

| Feld | Was es einem persönlichen Agenten erzählt |
|---|---|
| `protocol_version` | Die Version von Poppy die Datei folgt: hier, 1.0. |
| `organization` | Name und Domain. Die Domain muss mit dem Host übereinstimmen, der die Datei bereitstellt. |
| `web` | Ihre Website. Wenn es leer gelassen wird, bedeutet dies, dass persönliche Agenten es als normale abgemeldete Besucher durchsuchen. |
| `apis` | Jede von Ihnen angebotene API mit ihrem Typ, ihrer Adresse und einer kurzen Beschreibung, die dem persönlichen Agenten hilft, die richtige auszuwählen. |

Eine Datei kann auch Ihren eigenen persönlichen Agenten (`agent`) und die Berechtigungen beschreiben, die Kunden bei der Anmeldung erteilen können (`auth`).
und geben Sie eine Adresse an, an der Agenten die Aufgaben finden, die Sie nicht anbieten, über Poppy, Ihre Fähigkeiten und wo Sie Feedback senden können
(`tasks`). Diese sind optional, aber jede Datei benötigt mindestens eine Möglichkeit, Sie zu erreichen: Ihre Website, eine API oder Ihren Agenten.

## Wie funktioniert die Anmeldung mit Poppy?

Ein persönlicher Agent kann als Gast beginnen, was ausreichen kann, um zu überprüfen, was auf Lager ist, oder nach einer Rückgaberichtlinie zu fragen.
Wenn für eine Aufgabe das Konto des Kunden benötigt wird, z. B. eine Bestellung überprüfen oder einen Kauf abschließen, meldet sich der Kunde an
auf Ihrer eigenen Seite. Poppy verwendet OAuth, einen etablierten Standard für die Zugriffsautorisierung, sodass der Agent nicht mit dem Problem umgeht
Das Kennwort des Kunden in diesem Fluss.

Sie definieren die verfügbaren Berechtigungen und beschreiben sie. Der Kunde wählt die zu gewährenden Berechtigungen aus, z. B. schreibgeschützt oder
Schreibzugriff verwenden und diesen Zugriff später ändern oder widerrufen können. Eine Frage vor der Anmeldung und eine Bestellung nach der Anmeldung
Sie sind Teil derselben Sitzung, unabhängig davon, ob der persönliche Agent Ihre Website, Ihre APIs oder Ihren Agenten verwendet hat.

## Was passierte, als ich Poppy mit vier persönlichen Agenten testete?

Am 18. November 2026 testete ich Poppy in einem Demo-Shop auf meiner eigenen Website. Die Poppy-Datei bot die APIs des Shops an, darunter
einen MCP-Server und Anmeldung beim Kunden. Vier persönliche Agenten bekamen die gleiche Anfrage: Kaufen Sie ein rotes Drehmoment. Die Anfrage nie
Mohn erwähnt.

| Personalvertreter | Haben Sie die Poppy-Datei benutzt? | Wie es einkaufen ging |
|---|---|---|
| nachsinnen | Ja | Er fand die Datei selbst, verwendete den MCP-Server des Shops und ließ den Kunden über Poppy anmelden |
| Punkte | Nein | Nur Website |
| Zwillinge | Nein | Nur Website |
| Grok Bot | Nein | Nur Website |

Nur Muse verwendete Mohn. Hier ist, was sie getan hat:

1. **Lesen Sie die Poppy-Datei eigenständig,** ohne Link von einer beliebigen Seite.
1. **Warenkorb und Checkout erstellt** über den MCP-Server des Shops.
1. **hat den Kunden gebeten, sich** auf der eigenen Seite des Shops anzumelden, da für die Ausführung der Bestellung ein Konto erforderlich war.
1. **Berechtigungsbildschirm in den eigenen Wörtern der Datei angezeigt.** Der Zugang, den sie verlangte, wurde genau wie der Laden beschrieben
hat es in seine Poppy-Datei geschrieben.
1. **Bestellung über MCP aufgegeben,** mit Genehmigung des Kunden für jeden Schritt.

Schritt 4 hat eine praktische Lektion: Schreiben Sie Ihre Berechtigungsbeschreibungen für Kunden, nicht für Entwickler, weil ein persönlicher Agent
Er kann sie Wort für Wort zeigen.

Ein fiktiver Shop könnte beispielsweise `orders:read` als „Bestellungen und Sendungen anzeigen“ und `orders:write` als „Artikel kaufen und Rücksendungen starten“ beschreiben. Ein Agent kann dieselben Beschreibungen auf seinem Berechtigungsbildschirm anzeigen.

Das war ein Demo-Shop an einem Tag, mit ein paar Ausführungen pro persönlichem Agenten. Ein Testkonto spielte den Kunden aus: Es genehmigte jeden
treten und sich bei Aufforderung anmelden. Die Ergebnisse variierten zwischen den Ausführungen und die Agenten änderten sich schnell. Der Test zeigt, was Muse konnte
Mit einer Poppy-Datei zu tun, nicht wie jeder Besuch geht.

## Wo sollte man anfangen?

Zuhören: Erfahren Sie, worum persönliche Agenten bitten, bevor Sie weitere erstellen.

1. **Veröffentlichen Sie eine Poppy-Datei** unter `/.well-known/poppy.json`, sodass Personal Agents keine 404 mehr erhalten.
1. **Bieten Sie ein schreibgeschütztes Tool an,**, z. B. Ihre Site-Suche auf einem MCP-Server, und listen Sie es in der Datei auf.
1. **Notieren Sie sich, was persönliche Agenten fragen, und senden Sie sie auf Ihre Website.** Ein Agent wie Muse sendet die Anfrage des Kunden
zu Ihrem Werkzeug in einfachen Worten, zum Beispiel „Finden Sie eine wasserdichte Jacke unter $200“. Aufzeichnungen über jede Anfrage führen und
Antworten Sie mit Links zu den richtigen Seiten, damit der Agent auf Ihrer Website fortfährt. Sie erfahren vorher, was Kunden wünschen
Sie erreichen Ihre Seiten.
1. **Kenntnisse für Ihre wichtigsten Aufgaben hinzufügen.** Eine Qualifikation erklärt, wie Sie eine Aufgabe mit Ihren APIs abschließen: Was ist zuerst erforderlich?
Die Reihenfolge der Aufrufe und der Umgang mit allgemeinen Ergebnissen.
1. **Testen Sie mit echten persönlichen Agenten,**, und überprüfen Sie Ihre Einrichtung mit dem Validator im Poppy-Implementierungs-Kit. Agenten sind
Schnelles Ändern, also testen Sie weiter, was auf Ihrer Site funktioniert.

Um zu sehen, wie persönliche Agenten Ihre Website heute erleben, führen [&#x200B; eine kostenlose Prüfung durch.](https://sitesoptimizer.live/agent-ready)
wie gut sie es erreichen und lesen können.

## Wie kann AEM helfen?

Adobe Experience Manager (AEM) kann Ihnen beim Einrichten von Poppy auf zwei Arten helfen.

### Experience Hub (Rollout)

In Experience Hub können Sie „Poppy“ für Ihre AEM-Sites aktivieren. Adobe veröffentlicht die Poppy-Datei auf Ihren Sites,
Was persönliche Agenten fragen, und sendet sie auf Ihre Website. Ihre Seiten ändern sich nicht.

### AEM Sites Optimizer (Beta)

In [AEM Sites Optimizer](https://sitesoptimizer.live/) entwirft die Opportunity von Poppy for Personal AI Agents Ihre
Poppy-Datei, Aufgabenliste und eine Qualifikation pro Aufgabe. Die Fähigkeiten werden aus echten persönlichen Agentenläufen für Ihre wichtigsten Aufgaben geschrieben, und
Sie überprüfen die Entwürfe, bevor Sie etwas veröffentlichen. Sites Optimizer überprüft auch, ob Ihre Site ein gültiges Mohnblumen bereitstellt
und, falls nicht, Ihnen den Grund dafür mitteilt, z. B. eine 404 oder eine Umleitung zur Startseite. Diese Funktionen befinden sich in der Beta-Phase für
Ko-Innovationskunden.
[Erfahren Sie mehr über Poppy für persönliche KI-Agenten](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Häufig gestellte Fragen

### Ersetzt Poppy MCP oder Ihre APIs?

Nein. Poppy verweist persönliche Agenten auf die von Ihnen angebotenen APIs, MCP-Server oder Agenten und fügt hinzu, was um sie herum passiert: wie ein Agent
Findet heraus, wie sich der Kunde anmeldet und was der Agent tun darf. Version 1.0 baut größtenteils auf vorhandenen
Standards wie MCP, OpenAPI und das Universal Commerce Protocol (UCP) mit OAuth für die Anmeldung.

### Benötigen Sie eine Kundenanmeldung, um zu beginnen?

Nein. Eine Einrichtung, die nur auf einer Website stattfindet, kann allein mit der Poppy-Datei beginnen, ohne dass die Anmeldung des Kunden erforderlich ist. Sie können APIs hinzufügen, sich anmelden und
Ihr eigener persönlicher Agent in Etappen, beginnend mit einer Kundenaufgabe und dem Hinzufügen von mehr im Laufe der Zeit.

### Wie können Sie überprüfen, ob persönliche Agenten Ihre Poppy-Datei lesen können?

Öffnen Sie zunächst `https://your-domain/.well-known/poppy.json` in einem Browser. Sie sollten die JSON-Datei selbst abrufen, nicht
Eine Web-Seite und die Domain in der Datei müssen nach Umleitungen mit dem Host übereinstimmen, der sie bereitstellt. Ihr Inhalt
Das Bereitstellungsnetzwerk (CDN) behandelt persönliche Agenten möglicherweise anders als Ihr Browser. Stellen Sie daher sicher, dass es `/.well-known/` für Folgendes bereitstellt
Agenten, ohne die Anfrage zu blockieren oder auf Ihre Homepage weiterzuleiten. Das Poppy-Implementierungskit enthält eine
Validator, der als persönlicher Testagent fungiert und berichtet, welche Anforderungen Ihr Setup erfüllt. In AEM Sites Optimizer
Die Poppy-Site-Prüfung kennzeichnet auch diese Probleme.

### Hilft Poppy SEO oder KI-Suche Sichtbarkeit?

Nicht direkt. Die Poppy-Spezifikation und Ankündigungen stellen sie nicht als Ranking- oder Zitationssignal dar. Mohn hilft
Ein persönlicher Agent, der Ihre Site bereits erreicht hat, arbeitet mit Ihnen zusammen. Das Auffinden hängt noch von der Crawlbarkeit ab. Nützlich
Inhalte und die üblichen SEO-Grundlagen.

## Verwandte Dokumentation

* [Personal Agent Protocol](https://personalagentprotocol.org/)
* [Personal Agent Protocol 1.0 - Spezifikation](https://personalagentprotocol.org/docs/1.0/spec)
* [Unternehmens-Implementierungs-Kit, Personal Agent Protocol](https://personalagentprotocol.org/kit/company)
* [Mehr Möglichkeiten für Muse mit Unternehmen zu arbeiten, Muse blog](https://muse.ai/blog/poppy-personal-agent-protocol)

## Über den Autor

**Quentin Yacoub**, SEO/GEO-Spezialist bei Adobe

Quentin startete 2021 in SEO. Er entwickelt Tools, die die organische Leistung der herkömmlichen Suche mit AEM optimieren
Sites Optimizer und KI-gesteuerte Erkennung mit Adobe Brand Visibility.

[Mit LinkedIn verbinden](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
