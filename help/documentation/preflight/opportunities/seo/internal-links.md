---
title: Prüfung interner Links vor einem Flug
description: Erfahren Sie mehr über den Audit „Interne Links“ in Preflight für AEM Sites Optimizer.
badgePreflightSEO: label="PreFlight - SEO" type="Caution" url="../seo.md" tooltip="PreFlight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1406'
ht-degree: 0%
---
# Preflight - Prüfung interner Links

Der Audit **Interne Links** überprüft die Links auf Ihrer Seite, die auf Ihre eigene Site verweisen. Die Prüfung prüft jeden internen Link auf der Seite, die Sie bearbeiten, und kennzeichnet die fehlerhaften, unsicheren oder spitzen Links, denen ein Besucher nicht folgen kann.

## Warum das wichtig ist

Ein defekter interner Link ist eine Sackgasse für den Leser und ein vergeudeter crawlen für eine Suchmaschine, der keinen Wert auf die Seite weitergibt, die er erreichen sollte. Interne Links sind auch die einfachste Art, durch Zufall zu brechen: eine Seite wird verschoben oder umbenannt, und jeder Link zu ihr hört leise auf zu funktionieren. Da sich alle Links auf Ihrer eigenen Site befinden, können Sie sie auch selbst reparieren.

## Was bei der Prüfung überprüft wird

Die Prüfung zeigt für jeden internen Link, der eines der folgenden Probleme aufweist, eine Opportunity auf:

* **Beschädigter Link:** Der Link gibt einen Fehler zurück, z. B. `Status 403` oder `Status 404`, oder gibt weiterhin `Status 500` oder `Status 501` zurück, nachdem Preflight es erneut versucht hat. Ein Link, der nach einer Umleitung zum Fehler führt, wird auf die gleiche Weise gemeldet.
* **Nicht sicherer Link:** Der Link verwendet `http://` statt `https://`. Wenn die sichere Version derselben URL funktioniert, bietet Preflight diese als Vorschlag an.
* **Editor-URL:** Der Link verweist auf eine AEM-Editor-URL anstelle auf die Inhaltsseite. Der Link funktioniert für Sie, während Sie Inhalte erstellen, was leicht zu übersehen ist, aber jeder Besucher landet auf der Authoring-Oberfläche. Preflight schlägt die Inhalts-URL vor.
* **Fehlendes Fragment:** Der Link verweist auf einen Anker, z. B. `#pricing`, den die Zielseite nicht hat. Die Seite wird weiterhin geöffnet, aber der Leser gelangt an den Anfang der Seite anstatt des Abschnitts, den Sie gemeint haben, sodass es weniger ernst ist als ein defekter Link. Wenn auf der Seite derselbe Anker unterschiedlich großgeschrieben ist, schlägt Preflight den korrigierten Anker vor. Wenn die Zielseite selbst beschädigt ist, wird stattdessen ein **fehlerhafter Link** gemeldet.
* **Nicht verifizierter Link:** Die Prüfung hat das Zeitlimit überschritten oder ist auf einen Netzwerkfehler gestoßen, oder der Link hat weiterhin `Status 429` zurückgegeben (zu viele Anfragen) oder einen anderen Server-Fehler als `Status 500` oder `Status 501`, z. B. `Status 503`. Preflight kann nicht erkennen, ob der Link funktioniert, daher werden Sie aufgefordert, den Link selbst zu überprüfen, anstatt ihn als beschädigt zu melden.

Ein Link, der erfolgreich aufgelöst wird, wird nicht markiert, selbst wenn mehrere Umleitungen unterwegs sind. Es ist auch kein Link, der zu einer anderen Site umleitet, da es sich nicht mehr um einen internen Link handelt.

## Welche Links werden überprüft?

Ein Link ist intern, wenn sein Host der Host der Seite ist, die Sie bearbeiten. Der Host ist der Domain-Name plus ein beliebiger nicht standardmäßiger Port. Links zu anderen Hosts, einschließlich einer Subdomain Ihrer Site, sind extern. Stattdessen werden sie vom Audit [Externe Links](./external-links.md) überprüft.

Wenn Sie eine Seite in einer Autoreninstanz bearbeiten, hat ein Link mit einer vollständigen URL zu Ihrer veröffentlichten Site, z. B. `https://www.example.com/en/page.html`, einen anderen Host. Der Audit „Externe Links“ prüft es.

Die Prüfung überspringt zwei Arten von Links:

* Navigations-Links der Site, sofern Sie sie nicht einbeziehen. Siehe [Links zur Site-Navigation einschließen](#include-site-navigation-links).
* Links, die mit einem Eintrag in **zu ignorierenden URLs** übereinstimmen. Siehe [Bestimmte URLs ignorieren](#ignore-specific-urls).

## Wie die Links überprüft werden

Der Audit überprüft Links aus Ihrer Autorensitzung, sodass sie so angezeigt werden, wie Sie angemeldet sind, um sie zu sehen. Eine Seite, die nur auf der Autoreninstanz vorhanden ist, wird korrekt aufgelöst, anstatt beschädigt auszusehen. Da die Site ausgeführt wird und Sie angemeldet sind, deutet ein Fehler wie `Status 403` oder `Status 500` auf ein Problem mit der verknüpften Seite hin.

Links, die der Link-Checker von AEM bereits als ungültig markiert hat, werden in die Prüfung einbezogen, auch wenn der Editor den anklickbaren Link von der Seite entfernt. Sie werden dann erneut überprüft, anstatt sie als vertrauenswürdig anzusehen, sodass ein Link, der seitdem funktioniert hat, nicht gemeldet wird.

Wenn bei einem Check-out eine Zeitüberschreitung auftritt, ein Netzwerkfehler auftritt oder `Status 429` oder ein Server-Fehler zurückgegeben wird, versucht Preflight den Link bis zu zweimal erneut. Ein Link, der bei einem erneuten Versuch funktioniert, wird nicht gemeldet.

Für jeden Ort, an dem ein Link angezeigt wird, wird eine Opportunity gemeldet. Ein fehlerhafter Link, der an drei Stellen verwendet wird, liefert also drei zu behebende Instanzen, von denen jede ihren eigenen Platz auf der Seite hervorhebt. Wenn einer dieser Orte mehr als ein Problem hat, zeigt Preflight sie zusammen auf einer Karte an.

## Links zur Site-Navigation einschließen

Standardmäßig überspringt die Prüfung Interne Links die Links zur Site-Navigation. Diese Links werden weder überprüft noch gemeldet. Ein Link im Seitentext wird immer noch aktiviert, selbst wenn dieselbe URL auch im Menü angezeigt wird.

Ein Link zählt als Navigation, wenn der Link selbst oder ein Vorgänger ein `<nav>`-Element ist oder ein `role="navigation"`-Attribut aufweist.

Gehen Sie wie folgt vor, um Navigationslinks in die nächste Auditausführung aufzunehmen:

1. Öffnen Sie **Optionen** (das Schiebereglersymbol) in der Preflight-Kopfzeile, bevor Sie eine Prüfung starten oder nach deren Abschluss ausführen. Wenn das Schiebereglersymbol nicht sichtbar ist, öffnen Sie **Weitere Aktionen** (**…**) und wählen Sie **Optionen** aus.
1. Select **Links zur Site-Navigation anzeigen**.
1. Select **Seite analysieren**, um einen Durchlauf zu starten, oder **Erneut analysieren**, wenn die Ergebnisse bereits angezeigt werden.

![Das Menü „PreFlight-Optionen“ mit der Option „Site-Navigationslinks anzeigen“](./assets/internal-links/options-menu.png){align="center"}

**Links zur Site-Navigation anzeigen** steuert, welche Links die Audit-Prüfungen verknüpfen, und nicht nur, welche Ergebnisse sie anzeigen.

Durch Ändern der Einstellung wird keine Prüfung gestartet und die Ergebnisse werden nicht bereits auf dem Bildschirm geändert. Wenn für diese Ergebnisse eine andere Einstellung verwendet wurde, wird bei **Erneut analysieren** ein Punkt mit der Bezeichnung **Erneut analysieren, um neue Einstellungen anzuwenden** angezeigt. Führen Sie die Audits erneut aus, um die Änderung anzuwenden, oder stellen Sie die vorherige Einstellung wieder her, um den Punkt zu löschen.

Preflight speichert die Einstellung in Ihrem Browser und behält sie nach der Abmeldung bei. Registerkarten auf derselben Site nutzen die gleiche Einstellung. Um Navigationslinks erneut zu überspringen, deaktivieren Sie **Site-Navigationslinks anzeigen** vor der nächsten Ausführung.

Die Einstellung ist während der Ausführung von Audits nicht verfügbar.

## Bestimmte URLs ignorieren

Einige Links funktionieren, aber der Audit meldet sie trotzdem. Beispielsweise kann ein Link mit einem von JavaScript verarbeiteten Fragment, z. B. eine Route in einer Einzelseiten-App, als **fehlendes Fragment gemeldet werden**. Um die Berichterstellung für diese Links zu beenden, fügen Sie sie zu **URLs hinzu, die ignoriert werden sollen** in den [Audit-Einstellungen vor dem Flug](../../audit-settings.md#internal-links-urls-to-ignore). Bei der Prüfung wird kein Link geprüft, gezählt oder gemeldet, der mit einem Eintrag übereinstimmt.

Sie können festlegen, dass **URLs** für eine Website oder für Ihre gesamte Organisation ignoriert werden, falls Sie über die entsprechenden Berechtigungen verfügen. Kurz gesagt:

* Geben Sie den Pfad ein, auf den die Seite verweist. Auf einer AEM-Site ist dies der Inhaltspfad, z. B. `/content/site/en/page.html`. Auf einer universellen Editor-Site mit Edge Delivery Services ist dies der Site-Pfad, z. B. `/en/page`.
* Bei der Zuordnung wird genau zwischen Groß- und Kleinschreibung unterschieden. Platzhalter werden nicht unterstützt.
* Die Abfragezeichenfolge und der nachfolgende Schrägstrich werden ignoriert.
* Ein Eintrag ohne Fragment ignoriert jeden Link zu dieser Seite. Ein Eintrag mit einem Fragment, z. B. `/page#pricing`, ignoriert nur Links mit genau diesem Fragment.

Die Prüfung „Interne Links“ prüft nur Links zum Host der Seite, die Sie bearbeiten. Um das Überprüfen von Links zu einer anderen Website zu beenden, fügen Sie deren Domain **Domains hinzu, die ignoriert werden sollen**, stattdessen für den Audit [Externe Links](./external-links.md).

Alle Regeln finden Sie unter [Interne Links: Zu ignorierende URLs](../../audit-settings.md#internal-links-urls-to-ignore). Die Einstellungen gelten für den nächsten Preflight-Durchgang.

Um diese Einstellungen in Preflight zu öffnen, wählen Sie **Einstellungen für interne Links** (das Zahnradsymbol) am Ende des Audittitels auf der Detailseite aus. Sie werden in einer neuen Browser-Registerkarte geöffnet.

## Filtern der Ergebnisse

Verwenden Sie auf der Detailseite den Filter neben der Überschrift **Instanzen**, um nur einige der Opportunitys anzuzeigen:

| Filter | Angezeigte Opportunities |
|---|---|
| **Alle** (Standard) | Jede Gelegenheit |
| **Beschädigt** | Beschädigte Links und Editor-URLs |
| **Muss überprüft werden** | Nicht sichere Links, fehlende Fragmente und nicht verifizierte Links |

Ein unsicherer `http://`-Link, dessen `https://`-Version beschädigt ist, hat zwei Möglichkeiten auf derselben Karte. **Beschädigt** zeigt nur die Opportunity mit beschädigtem Link an, und **Benötigt eine Verifizierung**. Zeigt nur die Opportunity mit unsicherem Link an. Weitere Informationen finden Sie unter [Instanzen filtern](../../audit-results.md#filter-instances).

## Wo das Audit ausgeführt wird

Die Prüfung wird im AEM Sites-Seiteneditor, im universellen Editor, in Adobe Managed Services (AMS) und im dokumentbasierten Authoring über die Sidekick ausgeführt.

## Beheben von Problemen

Wenn der Audit Chancen findet, beschreibt jede das Problem und die empfohlene Änderung und identifiziert den betreffenden Link. Verwenden Sie die **Hervorhebung auf Seite**, um zum Link in Ihrem Inhalt zu springen, und verwenden Sie den Abschnitt **Aktuelle URL**, um die URL zu kopieren oder in einer neuen Registerkarte zu öffnen, damit Sie das Problem selbst bestätigen können. Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
