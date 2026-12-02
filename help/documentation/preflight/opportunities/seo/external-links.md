---
title: Prüfung externer Links vor einem Flug
description: Erfahren Sie mehr über die Prüfung externer Links in Preflight für AEM Sites Optimizer.
badgePreflightSEO: label="PreFlight - SEO" type="Caution" url="../seo.md" tooltip="PreFlight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1256'
ht-degree: 0%
---
# Preflight - Prüfung externer Links

Der Audit **Externe Links** überprüft die Links auf Ihrer Seite, die auf andere Sites verweisen. Die Prüfung prüft jeden externen Link auf der Seite, die Sie bearbeiten, und kennzeichnet die fehlerhaften, unsicheren oder nicht automatisch verifizierten Links.

## Warum das wichtig ist

Ein defekter externer Link ist eine Sackgasse für den Leser und ein Signal an Suchmaschinen, dass die Seite nicht gut gepflegt ist. Externe Links sind auch die Links, auf die Sie am wenigsten Kontrolle haben: Die andere Site kann eine Seite jederzeit verschieben, umbenennen oder entfernen, und Ihr Link funktioniert im Hintergrund nicht mehr. Wenn Sie sie vor der Veröffentlichung überprüfen, werden die Links erfasst, die seit dem ersten Hinzufügen veraltet sind.

## Was bei der Prüfung überprüft wird

Bei der Prüfung werden Probleme in drei Gruppen unterteilt:

* **Beschädigt:** Der Link schlägt derzeit für jeden Besucher fehl und wird voraussichtlich nicht wiederhergestellt.
* **Nicht verifiziert:** Der Link schlägt für einige Besucher fehl, kann nur vorübergehend fehlschlagen oder konnte nicht überprüft werden.
* **Best Practice:** Der Link funktioniert, sollte jedoch nicht auf diese Weise erstellt werden, z. B. als unsicherer `http://`-Link.

Der Audit meldet eine Opportunity für jeden externen Link, der eines der folgenden Probleme aufweist:

* **Beschädigter Link:** Der Link funktioniert für niemanden, der ihn öffnet. Preflight meldet einen Link als unterbrochen, wenn:
  * Seine Site ist überhaupt nicht erreichbar, zum Beispiel weil die Domain nicht mehr existiert.
  * Gibt `Status 404` oder `Status 410` zurück.
  * Es werden `Status 405` zurückgegeben, d. h. die Site lehnt normale Seitenanfragen ab.
  * Er leitet in einer Schleife oder mehr als 20-mal weiter. Browser verwenden dieselbe Begrenzung und zeigen den Fehler „Zu viele Weiterleitungen“ an.

  Ein Link, der einen dieser Fehler nach einer Umleitung erreicht, wird auf die gleiche Weise gemeldet.
* **Nicht sicherer Link:** Der Link verwendet `http://` und Preflight sah keine Umleitung zu `https://`, auch wenn die Site nicht geantwortet hat. Ein Link, der als `http://` beginnt, aber zu einer sicheren `https://`-Seite umgeleitet wird, ist nicht gekennzeichnet. Aktualisieren Sie den Link zur Verwendung von `https://`.
* **Nicht verifizierter Link:** Preflight konnte nicht bestätigen, ob der Link funktioniert. Daher werden Sie aufgefordert, den Link zu öffnen und selbst zu überprüfen. Die Gelegenheit erklärt, welcher Fall zutrifft:
  * **Anmeldung erforderlich:** Der Link gibt `Status 401` zurück. Besucherinnen und Besucher ohne Konto können es nicht öffnen. Bestätigen Sie daher, dass dies beabsichtigt ist.
  * **Blockiert automatisierte Prüfungen:** Der Link gibt `Status 403` oder `Status 429` zurück oder die Site blockiert automatisierte Anforderungen auf eine andere Weise, wie LinkedIn es tut. Bestätigen Sie, dass der Link in einem Browser geöffnet wird.
  * **Social-Media-Websites und mit Anmeldung versehene Websites:** LinkedIn, Instagram, Facebook, X (Twitter), TikTok und Threads geben irreführende Fehler bei anonymen Anfragen zurück, sodass eine `Status 404`-, `Status 410`-, `Status 405`- oder Umleitungsschleife von diesen Websites als nicht verifiziert anstatt als beschädigt gemeldet wird.
  * **Server-Fehler:** Die Relation gibt einen Server-Fehler (`Status 5xx`) zurück, der bestehen bleibt, wenn Preflight sie erneut prüft. PreFlight-Wiederholungen einmal vor der Berichterstellung. Der Fehler kann temporär sein. Überprüfen Sie daher vor der Veröffentlichung, ob der Link funktioniert.
  * **Aus rechtlichen Gründen nicht verfügbar:** Der Link gibt `Status 451` in der Region zurück, von der aus Preflight-Prüfungen durchgeführt werden. Vergewissern Sie sich, dass es für Ihre Zielgruppe funktioniert.
  * **Keine Antwort in der Zeit:** Die Site hat nicht rechtzeitig reagiert, auch nicht nach einem erneuten Versuch von Preflight. Die Site kann langsam oder vorübergehend langsamer sein.

Ein Link kann sowohl unsicher als auch defekt oder sowohl unsicher als auch unverifiziert sein. In diesem Fall werden beide Opportunitys gemeldet. Eine Umleitungskette allein wird nicht gekennzeichnet, wenn sie innerhalb von 20 Umleitungen eine Arbeitsseite erreicht.

## Welche Links werden überprüft?

Alle externen Links auf der Seite werden aktiviert, mit Ausnahme von Links zu einer Domain in [zu ignorierenden Domains](#ignore-specific-domains). Ein externer Link ist ein Link, dessen Host sich von der Seite, die Sie bearbeiten, unterscheidet. Der Host ist der Domain-Name plus alle nicht standardmäßigen Ports, z. B. `:8443`. Subdomains werden als verschiedene Hosts gezählt, sodass `blog.example.com` und `example.com` beide außerhalb von `www.example.com` liegen. Links zum selben Host, einschließlich `http://` Links zu Ihrer eigenen Site, werden stattdessen vom Audit [Interne Links](./internal-links.md) abgedeckt. Links in der Site-Navigation sind immer enthalten, da die Einstellung **Links zur Site-Navigation anzeigen** nur für den Audit „Interne Links“ gilt. Links wie `mailto:`, `tel:` und `javascript:` werden ignoriert.

Jeder Link wird einmal gemeldet, auch wenn er mehrmals auf der Seite oder mit verschiedenen Ankern wie `#pricing` und `#features` angezeigt wird. Die Opportunity hebt die erste Stelle hervor, an der der Link angezeigt wird.

Links, die der Link-Checker von AEM bereits als ungültig markiert hat, werden in die Prüfung einbezogen, auch wenn der Editor den anklickbaren Link von der Seite entfernt. Sie werden erneut überprüft, anstatt sie als vertrauenswürdig anzusehen, sodass ein Link, der seitdem funktioniert hat, nicht gemeldet wird.

## Bestimmte Domains ignorieren

Um das Überprüfen von Links zu einer Domain zu beenden, fügen Sie die Domain zu **Domains hinzu, die ignoriert werden sollen** in den [Audit-Einstellungen vor dem Flug](../../audit-settings.md#external-links-domains-to-ignore). Links zu einer ignorierten Domain und zu deren Subdomains werden nicht überprüft und nicht gemeldet. Beispielsweise ignoriert `example.com` auch `www.example.com` und `blog.example.com`.

Sie können festlegen, dass **Domains** für eine Site oder für Ihre gesamte Organisation ignoriert werden, falls Sie über die entsprechenden Berechtigungen verfügen. Nur einen Domain-Namen eingeben, z. B. `example.com`, ohne `https://`, einen Pfad, einen Port, Leerzeichen oder Platzhalter. Geben Sie einen internationalisierten Domain-Namen in der Form `xn--` ein (punycode). Jede Liste kann bis zu 200 Domains enthalten. Die Einstellungen gelten für den nächsten Preflight-Durchgang.

Um diese Einstellungen in Preflight zu öffnen, wählen Sie **Einstellungen für externe Links** (das Zahnradsymbol) am Ende des Audittitels auf der Detailseite aus. Sie werden in einer neuen Browser-Registerkarte geöffnet.

## Filtern der Ergebnisse

Verwenden Sie auf der Detailseite den Filter neben der Überschrift **Instanzen**, um nur einige der Opportunitys anzuzeigen:

| Filter | Angezeigte Opportunities |
|---|---|
| **Alle** (Standard) | Jede Gelegenheit |
| **Beschädigt** | Beschädigte Links |
| **Muss überprüft werden** | Nicht verifizierte Links und unsichere Links |

Wenn ein Link mehr als eine Opportunity hat, z. B. einen unsicheren Link, der ebenfalls unterbrochen ist, wird jede Opportunity unter einem eigenen Filter angezeigt. Weitere Informationen finden Sie unter [Instanzen filtern](../../audit-results.md#filter-instances).

## Bekannte Einschränkungen

* **Private Adressen:** Links zu privaten oder internen Netzwerkadressen, z. B. einer Intranet-Site, werden nicht geprüft und nicht gemeldet.
* **Zeitbeschränkungen:** Jeder Link hat ein eigenes Zeitlimit, sodass eine langsame Site nicht verhindert, dass andere Links überprüft werden. Jeder Link auf der Seite erhält ein Ergebnis. Ein Link, der selbst nach einem erneuten Versuch nicht rechtzeitig antwortet, wird als **Nicht verifizierter Link** gemeldet, anstatt als defekt.
* **Ausgeschlossene Domains:** Links zu einer Domain in **zu ignorierenden Domains** oder zu einer ihrer Subdomains werden nicht überprüft und nicht gemeldet. Siehe [Bestimmte Domains ignorieren](#ignore-specific-domains).
* **Server-seitige Ansicht:** Preflight prüft externe Links von Adobe-Servern statt von Ihrem Browser aus. Eine Site, die sich je nach Standort, Anmeldung oder Bot-Erkennung anders verhält, kann ein anderes Ergebnis zurückgeben, als Sie in Ihrem Browser sehen. Solche Links werden in der Regel als **nicht verifizierter Link** gemeldet und nicht als defekt.

## Beheben von Problemen

Wenn der Audit Chancen findet, beschreibt jede das Problem und die empfohlene Änderung und identifiziert den betreffenden Link. Verwenden Sie die **Hervorhebung auf Seite**, um zum Link in Ihrem Inhalt zu springen, und öffnen Sie die URL in einer neuen Registerkarte, um das Problem für sich selbst zu bestätigen. Handeln Sie dann entsprechend der Opportunity:

* **Beschädigter Link:** Aktualisieren Sie den Link zum neuen Speicherort der Seite oder ersetzen oder entfernen Sie ihn. Für eine Umleitungsschleife kontaktieren Sie den Eigentümer der anderen Website oder einen Link zu einer anderen Quelle.
* **Nicht sicherer Link:** Ändern Sie den Link in `https://`, nachdem Sie bestätigt haben, dass die sichere Version funktioniert.
* **Nicht verifizierter Link:** Öffnen Sie den Link in Ihrem Browser und bestätigen Sie, dass er die erwartete Seite anzeigt. Bestätigen Sie bei einem Link, für den eine Anmeldung erforderlich ist, dass Ihre Leser über ein Konto verfügen sollen. Überprüfen Sie bei einem Server-Fehler den Link erneut, bevor Sie die Veröffentlichung durchführen. Wenn der Link nicht funktioniert, behandeln Sie ihn als beschädigt.

Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
