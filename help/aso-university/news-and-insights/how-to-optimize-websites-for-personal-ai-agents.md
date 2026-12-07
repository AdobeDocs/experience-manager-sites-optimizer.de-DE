---
title: Wie optimiert man eine Website für persönliche KI-Agenten?
description: Erfahren Sie, wie Sie KI-Agenten dabei unterstützen, auf Ihre Website zuzugreifen, sie zu lesen und zu verwenden und ihren Fortschritt zu testen.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# Wie optimiert man eine Website für persönliche KI-Agenten?

Von **Quentin Yacoub**, SEO/GEO-Spezialist

Um eine Website für Personal-KI-Agenten zu optimieren, stellen Sie sicher, dass Agenten Ihre Seiten erreichen, Ihre wichtigsten Inhalte lesen können, auch wenn sie JavaScript nicht ausführen, und Ihre Schaltflächen und Formulare bedienen. Die ASO-Universitätsstunde nennt diese Arbeit Personal Agent Optimization (PAO), ein neuer Begriff und kein Industriestandard. PAO baut auf Suchmaschinenoptimierung (SEO) und Generative Engine Optimization (GEO) auf, da ein Agent immer noch zuerst Ihre Site finden muss. Was sich ändert, ist, wie Sie den Erfolg messen: durch die Aufgabe, die der Agent abschließt, wie z. B. eine Buchung oder einen Kauf, nicht durch einen Klick oder ein Zitat.

**Auf dieser Seite**

* [Was ist Personal Agent Optimization (PAO)?](#what-is-pao)
* [Wie unterscheidet sich PAO von SEO und GEO?](#pao-vs-seo-geo)
* [Wie stellen Sie sicher, dass Agenten Ihre Website erreichen können?](#access)
* [Wie stellen Sie sicher, dass Agenten Ihre Inhalte lesen können?](#read)
* [Wie helfen Sie Agenten bei der Verwendung Ihrer Schaltflächen und Formulare?](#interact)
* [Wo sollte man anfangen?](#where-to-start)
* [Wie kann AEM Sites Optimizer helfen?](#how-sites-optimizer-helps)
* [Häufig gestellte Fragen](#faq)
* [Verwandte Dokumentation](#related-documentation)

## Haupterkenntnisse

* Persönliche Agenten lesen nicht nur Ihre Website. Sie verwenden sie, um eine Aufgabe für jemanden zu beenden, sodass Erfolg die abgeschlossene Aufgabe ist, wie z. B. eine Buchung oder ein Kauf.
* Die meisten Probleme betreffen drei Bereiche: Der Agent kann die Seite nicht erreichen, den Inhalt nicht sehen oder die Schaltflächen und Formulare nicht bedienen.
* Die Barrierefreiheit hilft Agenten und Personen, aber ein guter Barrierefreiheitswert beweist nicht, dass Agenten erfolgreich sind. Testen Sie Ihre wichtigsten Journey mit echten Agenten.

## Was ist Personal Agent Optimization (PAO)? {#what-is-pao}

Personal Agent Optimization (PAO) vereinfacht das Auffinden, den Zugriff, das Lesen und die Verwendung Ihrer Website für persönliche Agenten, damit sie ihre Aufgabe erfüllen können. Ein persönlicher Agent ist ein KI-Assistent, der ein Ziel von einer Person annimmt, z. B. einen Tisch reservieren oder ein Produkt kaufen, und es im Internet für sie vervollständigt. Der Begriff stammt von der Moderatorin des ASO-Hochschulunterrichts. Es ist neu und noch kein Industriestandard.

PAO ist am einfachsten in der Reihenfolge zu befolgen, in der ein Agent arbeitet:

1. **Suchen.** Der Agent findet Ihre Website, wenn er die Website durchsucht. Dies ist die Arbeit von SEO und GEO.
1. **Zugriff.** Der Agent erreicht Ihre Seiten ohne Blöcke, Herausforderungen oder Sackgassen.
1. **Lesen.** Der Agent sieht Ihre Inhalte, einschließlich Preise und Daten.
1. **Interagieren.** Ihre Suche, Schaltflächen und Formulare funktionieren für den Agenten.
1. **Verfolgen.** Sie sehen, welche Agenten sie besuchen und wo sie scheitern.

Zugriff, Lesen und Interaktion sind die Kernelemente. Was zählt, ist das Ergebnis, zu dem sie führen: eine Buchung, eine Anmeldung, eine Antwort oder ein Kauf.

![Diagramm zur Optimierung des persönlichen Agenten in der richtigen Reihenfolge. Vorher: Finden Sie, wo Agenten Ihre Website finden, wenn sie das Web durchsuchen, das ist die Arbeit von SEO und GEO. Dann der Kern, drei Schritte: Zugriff, wo Agenten die Website ohne Blöcke, Herausforderungen oder Sackgassen erreichen; Lesen, wo Agenten den Inhalt, Preise und Daten sehen; und Interaktion, wo Suche, Schaltflächen und Formulare für Agenten funktionieren. Der Kern endet in einer abgeschlossenen Aufgabe: eine Buchung, eine Anmeldung, eine Antwort oder ein Kauf. Nachher: Verfolgen Sie, wo Sie sehen, welche Agenten sie besuchen und wo sie fehlschlagen.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*Die Suche nach der Site hat Vorrang, aber die drei Kernschritte bestimmen, ob der Agent die Aufgabe abschließt.*

## Wie unterscheidet sich PAO von SEO und GEO? {#pao-vs-seo-geo}

PAO ersetzt weder SEO noch GEO. Es baut auf ihnen auf, weil ein Agent Ihre Site finden und lesen muss, bevor er handeln kann. Der Unterschied besteht darin, wer Ihre Site verwendet und was Sie erhalten, wenn sie funktioniert.

| | SEO | GEO | PAO |
|---|---|---|---|
| Wer Ihre Site verwendet | Suchmaschinen | Generative Engines | Persönliche Agents |
| Was sie tun | Seiten crawlen, indizieren und nach Rang ordnen | Lesen Sie Ihre Seiten und zitieren Sie sie in einer Antwort | Verwenden der Site zum Abschließen einer Aufgabe |
| Worauf sie angewiesen ist | Seiten, die crawlen und indiziert werden können | Lesbare, strukturierte, zitierbare Inhalte | Zugriff, eine Schnittstelle, über die Agenten ausgeführt werden können, und Agentprotokolle |
| Was Sie gewinnen | Ein Klick | Zitat | Eine Buchung, ein Kauf oder eine Anmeldung |

Die Suche und die Inhaltsarbeit, die Sie bereits ausführen, wird übernommen. Neu ist, dass Agenten durchgelassen und mit einer Schnittstelle ausgestattet werden, die sie bedienen können.

## Wie stellen Sie sicher, dass Agenten Ihre Website erreichen können? {#access}

Der Zugriff beginnt mit einer Entscheidung: Welche Agenten möchten Sie willkommen heißen? Die Blockierung einiger Agenten ist eine gültige Entscheidung, solange die von Ihnen getroffene Entscheidung in Ihrem Setup tatsächlich angewendet wird.

Aus der Erfahrung des Moderators ist der häufigste Blocker heute nicht robots.txt. Es ist das Content Delivery Network (CDN) oder die Firewall. In der OpenAI-eigenen Anleitung wird auch darauf hingewiesen, dass Firewalls den Cloud-Browser [&#x200B; blockieren oder unterbrechen können](https://developers.openai.com/commerce/agent-access). Drei zu prüfende Situationen:

| Was im Weg steht | Vorgehensweise |
|---|---|
| **Eine Bot-Herausforderung.** Eine CAPTCHA- oder JavaScript-Abfrage hält den Browser des Agenten an, bevor die Seite geladen wird. | Lassen Sie die Agenten, die Sie über Ihr CDN und die Firewall begrüßen. |
| **Ein Standard, den Sie nicht ausgewählt haben.** Seit dem 15. September 2026 blockieren [neue Cloudflare-Domains als Agent oder Schulung klassifizierte Bots auf Seiten, auf denen Anzeigen angezeigt werden](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), während Suchbots weiterhin zulässig sind. Kunden können die Einstellung ändern. | Überprüfen Sie die KI-Bot-Einstellungen Ihres CDN. |
| **Regel für einen Namen, den niemand sendet.** Einige persönliche Agenten suchen mit einem gewöhnlichen Chrome-Benutzeragenten, sodass robots.txt Regeln, die für den Namen eines Agenten geschrieben wurden, sie vermissen. | Verlassen Sie sich nicht allein auf robots.txt. |

### Schnellüberprüfung: Suchen von Agenten in Ihren Protokollen

Hier finden Sie eine echte Anfrage des Dots-Agenten von OpenAI, die aus den Protokollen der Test-Site des Moderators im November 2026 entnommen wurde:

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

Der Benutzeragent sieht wie ein normaler Chrome-Browser unter Linux aus, sodass eine Regel, die nach einem OpenAI-Bot-Namen sucht, nicht damit übereinstimmen würde. Die Kopfzeile `Signature-Agent` ist das, was sie verrät: OpenAI [Dokumente](https://developers.openai.com/commerce/agent-access), die Anfragen vom Cloud-Browser von ChatGPT können eine Signatur mit dieser Kopfzeile enthalten. Überprüfen Sie dann den Status-Code, den Ihre Site zurückgegeben hat. Eine 200 bedeutet, dass der Agent durchgekommen ist. Eine 403 bedeutet, dass sie blockiert war.

## Wie stellen Sie sicher, dass Agenten Ihre Inhalte lesen können? {#read}

Sobald ein Agent eintritt, muss er Ihre Inhalte sehen. Einige Agenten lesen zuerst die unbearbeitete HTML, ohne JavaScript auszuführen. Wenn Ihre Seite wichtige Inhalte wie den Preis mit JavaScript lädt, kann diese HTML eine leere Shell sein:

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

Einem Agenten, der nur diese HTML liest, gibt es auf der Seite kein Produkt, keinen Preis und keine Schaltfläche. Im Präsentationstest benötigte Meta Muse doppelt so lange, um einen Preis zu finden, der von JavaScript geladen wurde.

So machen Sie Ihren Inhalt lesbar:

* **Schlüsselseiten auf dem Server rendern oder statische Seiten verwenden**, sodass sich der Inhalt von Anfang an in der HTML befindet.
* **Schlüsselinhalte ohne Anmeldung, Cookie-Wand oder Zwischenraum sichtbar halten**.
* **Verwenden Sie klare Überschriften und schreiben Sie Preise und Daten als Text**, damit die Details leicht zu finden sind.

## Wie helfen Sie Agenten bei der Verwendung Ihrer Schaltflächen und Formulare? {#interact}

Um zu handeln, lesen Agenten, die einen Browser betreiben, die Barrierefreiheitsstruktur der Seite. Dies ist die Struktur, die Bildschirmlesehilfen verwenden: die Rolle jedes Elements, z. B. eine Schaltfläche oder ein Textfeld, und sein Name, z. B. „Zum Warenkorb hinzufügen“. Zugänglichkeit ist die sicherste Option, und sie hilft den Menschen zuerst.

Die Namen müssen mit den Funktionen der einzelnen Schaltflächen übereinstimmen. Im Rahmen des Moderatortests mit vier Personal Agents im November 2026 musste jeder Agent ein Produkt zum Warenkorb hinzufügen:

* **Namen getauscht.** Wenn die Schaltfläche „Zum Warenkorb hinzufügen“ und die Schaltfläche „Zum Warenkorb hinzufügen“ benannt waren, klickten die Kundendienstmitarbeiter in 5 von 10 Durchläufen zuerst auf die Wunschliste. Alle fünf haben das Produkt noch in den Warenkorb gelegt, aber bei einer Pay-or-Delete-Schaltfläche kann ein falscher Klick nicht rückgängig gemacht werden.
* **Keine Namen.** Wenn die Symbolschaltflächen überhaupt keine Namen hatten, klickten die Agenten in 0 von 12 Durchgängen zuerst auf die Wunschliste.

Es ist ein kleiner Test, aber die Lektion ist klar: Ein falscher Name kann schlechter sein als kein Name. Ein fehlender Name ist jedoch nicht die Lösung. Agenten können von einem Symbol raten, Bildschirmlesehilfen jedoch nicht.

![Veranschaulichendes Diagramm zweier Symbolschaltflächen, eines Warenkorbs und eines Herzens, mit den Namen „Drei verschiedene Arten“, die die Code-Agenten lesen. Namen getauscht: Die Schaltfläche „Warenkorb“ heißt „Zur Wunschliste hinzufügen“ und die Schaltfläche „Herz“ „Zum Warenkorb hinzufügen“. Beim Moderatortest klickten die Kundendienstmitarbeiter in 5 von 10 Durchgängen zuerst auf die Wunschliste. Keine Namen: Keine der beiden Schaltflächen hat einen Namen, und Agenten klickten in 0 von 12 Ausführungen zuerst auf die Wunschliste, aber Bildschirmlesehilfen können den Namen einer Schaltfläche von ihrem Bild aus nicht erraten. Passende Namen: Die Schaltfläche „Warenkorb“ heißt „Zum Warenkorb hinzufügen“ und die Schaltfläche „Herz“ „Zur Wunschliste hinzufügen“. Dies funktioniert für Agenten und für Bildschirmlesehilfen.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*Ein falscher Name kann einen Agenten mehr als keinen Namen irreführen, und nur ein übereinstimmender Name funktioniert auch für Bildschirmlesehilfen.*

Drei weitere Dinge können im Weg stehen:

* **Nur-Symbol-Schaltflächen.** Geben Sie jeder Schaltfläche und jedem Link einen eindeutigen Namen, der dem entspricht, was sie tut.
* **Popups.** Im WebMCP-Benchmark des Moderators im Oktober 2026 blockierte ein Cookie-Banner Gemini. Halten Sie Popups von den Schaltflächen fern, die Agenten benötigen.
* **Forms ohne Kennzeichnungen.** Bei Feldern ohne sichtbare Kennzeichnung rät der Agent, was eingegeben werden soll. Geben Sie jedem Feld eine sichtbare Beschriftung.

Beachten Sie ein Limit: Barrierefreiheitswerte überprüfen die Voraussetzungen, nicht die Ergebnisse. Eine gute Punktzahl zeigt an, dass die Grundlagen vorhanden sind, nicht dass ein Agent die Aufgabe abschließen kann. Testen Sie Ihre wichtigsten Journey mit echten Agenten.

## Wo sollte man anfangen? {#where-to-start}

1. **Zugriff prüfen.** Stellen Sie sicher, dass Agenten Ihre Site ohne CDN-Blöcke, Bot-Herausforderungen oder Nur-JavaScript-Inhalte erreichen können.
1. **Journey testen.** Führen Sie Ihre wichtigsten Aufgaben mit echten Agenten aus und sehen Sie, wo sie stecken bleiben. Fehlerbehebungen zur Barrierefreiheit entfernen viele Blocker.
1. **Experiment, dann messen.** Probieren Sie aus, was noch nicht bewiesen ist, z. B. Markdown-Versionen Ihrer Seiten, llms.txt oder WebMCP, und messen Sie, was jede einzelne bringt.
1. **Agenten nachverfolgen.** Analytics, Nur-Agent-Dateien und CDN-Protokolle kombinieren. Keiner von ihnen sieht alles für sich.

Agenten ändern sich schnell. Testen Sie also weiter, was auf Ihrer Site funktioniert.

## Wie kann AEM Sites Optimizer helfen? {#how-sites-optimizer-helps}

AEM Sites Optimizer kann bei mehreren dieser Schritte helfen, von der Behebung von Barrierefreiheitsproblemen bis zum Testen, wie bereit Ihre Site für persönliche Agenten ist.

### Möglichkeit „Probleme mit der Barrierefreiheit“

Bei der Gelegenheit zu [Problemen mit der Barrierefreiheit](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) werden Probleme mit der Barrierefreiheit auf Ihrer Site festgestellt und jedes Problem den Web Content Accessibility Guidelines (WCAG) zugeordnet. Für jedes Problem werden die Richtlinie, die Auswirkungen auf Benutzende, die fehlschlagenden Elemente und deren Position auf der Seite mit KI-generierten Vorschlägen unter **Beheben des Problems** angezeigt. Für die automatische Bereitstellung von Fehlerbehebungen ist Sites Optimizer Ultimate erforderlich. Andernfalls sendet **Genehmigung anfordern** eine E-Mail mit den Details der Fehlerbehebung an den Administrator der AEM-Site.

### Optimierung von Personal Agents (Betaversion)

Personal Agent Optimization ist in der Beta-Version für Co-Innovation-Kunden verfügbar. Es zeigt, welche persönlichen Agenten Ihre Site besuchen und wo sie fehlschlagen, bewertet, wie bereit Ihre Site ist, indem ein echter Agent Ihre wichtigsten Aufgaben testet, und schlägt eine Lösung für jedes Problem vor, das er findet. Die Registerkarte **Bereitschaft** unterteilt die Punktzahl in die folgenden Bereiche dieses Artikels: Zugriff, Lesen und Interagieren sowie einen **Agententest**.

![Die Seite „Personal Agent Optimization“ in AEM Sites Optimizer auf der Registerkarte „Readiness“ für die Demosite „frescopa.café“ hat Beispieldaten gekennzeichnet. Ein Readiness Score von 51 von 100 stammt aus einem Test von Muse mit 5 Aufgaben am 12. November 2026. Die Punktzahl wird in Access 14.4 von 25, Read 15.5 von 25, Interact 6.2 von 25 und Agent Test 15 von 25 aufgeteilt. In einem Hinweis wird angegeben, dass Muse im letzten Test 2 von 5 Aufgaben abgeschlossen hat, wobei ein Link zu 19 Korrekturen mit hoher Priorität enthalten ist.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*Die Registerkarte „Bereitschaft“ in „Personal Agent Optimization“ (Beta). Frescopa.Coffee ist die Demosite von Adobe, und die Zahlen sind Beispieldaten. [Den Screenshot in voller Größe anzeigen](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

Um zu sehen, wie bereit Ihre eigene Site für persönliche Agenten ist, führen Sie den [kostenlosen Check auf siteoptimizer.live](https://sitesoptimizer.live/) durch. Geben Sie Ihre Domain ein. Eine Anmeldung ist nicht erforderlich.

## Häufig gestellte Fragen {#faq}

### Können Sie persönliche Agenten hereinlassen, ohne jeden Bot reinzulassen?

Ja, wenn Ihr CDN oder Ihre Firewall überprüfen kann, wer fragt. Da einige Agenten einen normalen Browser-Benutzeragenten verwenden, kann eine Regel, die nur auf dem Benutzeragenten basiert, sie nicht herausfiltern. Einige Agenten signieren ihre Anfragen mit Web Bot Auth, einer Signatur, die Ihr CDN überprüfen kann. OpenAI, z. B. [Dokumente](https://developers.openai.com/commerce/agent-access), die Anfragen aus dem Cloud-Browser von ChatGPT signiert werden können und die Akamai, Cloudflare, HUMAN und Vercel diese Signaturen automatisch überprüfen. Mit Cloudflare können Sie auch [den KI-Traffic nach Kategorie](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/) verwalten: Suche, Agent und Schulung.

### Benötigen Sie llms.txt oder WebMCP?

Nicht unbedingt. Beide sind einen Test wert, aber keiner davon ist bisher bewiesen. [llms.txt](https://llmstxt.org/) ist ein Vorschlag für eine Markdown-Datei, die Agenten bei der Nutzung einer Website hilft, und es wird auch empfohlen, Markdown-Versionen Ihrer Seiten anzubieten. [WebMCP](https://webmachinelearning.github.io/webmcp/) ist eine Entwurfs-JavaScript-API einer W3C-Community-Gruppe, mit der eine Website Agenten ihre Funktionen als Tools anbieten kann, die sie aufrufen können. Beide als Experimente behandeln: eines hinzufügen und dann messen, welche Änderungen vorgenommen wurden.

## Verwandte Dokumentation {#related-documentation}

* [Erste Schritte mit AEM Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Möglichkeit „Probleme mit der Barrierefreiheit“](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [OpenAI-Entwicklerdokumentation: Agentenzugriff](https://developers.openai.com/commerce/agent-access)
* [Cloudflare-Änderungsprotokoll: neue Optionen zum Verwalten von KI-Traffic](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [Der Vorschlag llms.txt](https://llmstxt.org/)
* [WebMCP-Entwurfsspezifikation](https://webmachinelearning.github.io/webmcp/)

## Über den Autor

**Quentin Yacoub**, SEO/GEO-Spezialist

Quentin Yacoub ist SEO- und GEO-Spezialist und arbeitet als Domain-Experte mit dem Engineering-Team hinter AEM Sites Optimizer.
