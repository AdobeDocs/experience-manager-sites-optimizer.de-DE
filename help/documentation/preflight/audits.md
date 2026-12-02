---
title: Durchführen von Audits in Preflight
description: Erfahren Sie, wie Sie ein Preflight-Audit für Ihre Seite starten.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 17%
---

# Audits in Preflight

Preflight prüft Ihre Seite, um Möglichkeiten zur Verbesserung Ihrer Inhalte vor der Veröffentlichung zu ermitteln. Im Gegensatz zu einem automatischen Scan können Sie festlegen, wann die Audits ausgeführt werden sollen, sodass Sie eine Seite jederzeit analysieren können.

![Der Preflight-Landingscreen mit der Schaltfläche „Seite analysieren“](./assets/audits/hero.png){align="center"}

So führen Sie Preflight-Audits für eine Seite durch:

1. Öffnen Sie die Seite, für die Sie das Audit durchführen möchten, in der [Autorenumgebung](./access-preflight.md) (universeller Editor, dokumentenbasiertes Authoring oder AEM Sites-Seiteneditor).
1. Öffnen Sie das [Panel „Preflight“](./access-preflight.md). PreFlight wird für den Startbildschirm **Leistungsfähigkeitsprüfung ausführen** geöffnet.
1. Öffnen Sie bei Bedarf **Optionen** (das Schiebereglersymbol), um Website-Navigations-Links in die Prüfung „Interne Links“ aufzunehmen. Diese Einstellung ist standardmäßig deaktiviert. Abhängig von Ihrer Umgebung werden **Optionen** in der Kopfzeile oder in **Weitere Aktionen** (**…**) angezeigt. Siehe [Links zur Site-Navigation einschließen](./opportunities/seo/internal-links.md#include-site-navigation-links).
1. Select **Seite analysieren**. Preflight führt alle seine Audits auf der aktuellen Seite aus und öffnet das Ergebnis-Dashboard, in dem der Prozentsatz der erfolgreich durchgeführten Audits und die gefundenen Opportunitys gruppiert nach Kategorie angezeigt werden.

Informationen zu den Vorschauergebnissen und Optimierungsmöglichkeiten finden Sie unter [Audit-Ergebnisse in Preflight](./audit-results.md).

## Verwenden der integrierten Preflight-Schaltfläche

Wenn in Ihrer Autorenumgebung [AEM 2026.7.0 (Version 27083)](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083) oder höher ausgeführt wird, ist Preflight in die Symbolleiste des AEM Sites-Seiteneditors integriert. Klicken Sie mit dem Symbol **PreFlight** (der Wiedergabeschaltfläche) auf Select, um das Bedienfeld für die aktuelle Seite zu öffnen. Wählen Sie dann **Seite analysieren** aus, um die Audits durchzuführen.

>[!VIDEO](https://video.tv.adobe.com/v/3496629?learn=on&enablevpops)

## Fortsetzen einer vorherigen Sitzung

Preflight speichert Ihre letzte Ausführung, sodass Sie die Prüfungen nicht erneut ausführen müssen, wenn Sie gehen und zurückkommen.

* Wenn Sie das Preflight-Bedienfeld auf derselben Browser-Registerkarte **erneut öffnen**, auch nach einer Aktualisierung, lädt Preflight die Ergebnisse Ihres letzten Durchgangs automatisch.
* Wenn Sie **in einer neuen Registerkarte oder nach dem Schließen des Browsers zurückgeben**, zeigt der Startbildschirm neben **Analyseseite** die Schaltfläche **Letzte Sitzung fortsetzen**. Select **Letzte Sitzung fortsetzen**, um die letzten Ergebnisse neu zu laden, oder **Seite analysieren**, um einen neuen Durchgang zu starten.

Preflight verfolgt den letzten Durchlauf für jede Seite separat. Daher lädt **letzte Sitzung fortsetzen** immer den letzten Durchlauf für die Seite neu, auf der Sie sich befinden.

Wenn Sie einen vorherigen Durchgang neu laden, zeigt die Kopfzeile an, wie lange dieser Durchgang bereits durchgeführt wurde - z. B. vor *2 Minuten* oder vor *gestern* -, sodass Sie auf einen Blick erkennen können, wie aktuell die Ergebnisse sind. Die Beschriftung wird im Laufe der Zeit aktualisiert und bleibt sichtbar, wenn Sie zwischen dem Ergebnis-Dashboard und den Audit-Detailseiten wechseln.

Nachdem die Audits abgeschlossen und die Ergebnisse angezeigt wurden, wählen Sie **Erneut analysieren** in der Symbolleiste aus, um die Ergebnisse zu verwerfen und jede Audits erneut auszuführen. Siehe [Audit-Ergebnisse in Preflight](./audit-results.md#toolbar).
