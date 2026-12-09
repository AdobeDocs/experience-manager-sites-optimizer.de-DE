---
title: Lorem-IPSUM-Audit vor dem Flug
description: Erfahren Sie mehr über den Lorem-ipsum-Audit in Preflight für AEM Sites Optimizer.
badgePreflightSEO: label="PreFlight - SEO" type="Caution" url="../seo.md" tooltip="PreFlight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 1%
---
# Preflight - Lorem-ipsum-Audit

Der Audit **Lorem ipsum** erkennt Platzhaltertext, der in Ihrem Seiteninhalt hinterlassen wurde.

>[!NOTE]
>
>Der Lorem-ipsum-Audit wird nicht mehr unterstützt. Verwenden Sie stattdessen den [Audit für die Begriffssuche](./term-search.md). Die Termsuche muss für Ihre Site vor ihrer Verwendung aktiviert werden. `lorem ipsum` als Suchbegriff konfigurieren, um weiter nach diesem Platzhaltersatz zu suchen. Während beide Prüfungen aktiviert sind, wird jeder übereinstimmende Ort sowohl unter **Lorem-Ipsum** als auch unter **Begriffssuche** gemeldet, bis der Lorem-Ipsum-Audit entfernt wird.

## Warum das wichtig ist

Wenn Sie eine Seite mit Platzhaltertext veröffentlichen, sieht sie für die Leser unfertig aus. Suchmaschinen können den Platzhaltertext indizieren und in Suchergebnissen anzeigen, und soziale Plattformen können ihn in Link-Vorschauen anzeigen. Platzhaltertext wird oft ausgeblendet, z. B. in Bild-Alt-Text oder Barrierefreiheitsbeschriftungen. Wenn dies der Fall ist, können Personen, die Bildschirmlesehilfen oder andere Hilfstechnologien verwenden, es weiterhin hören, auch wenn es nicht auf der Seite angezeigt wird.

## Was bei der Prüfung überprüft wird

Der Audit meldet jede Stelle auf der Seite, an der der Platzhaltertext angezeigt wird. Er prüft den sichtbaren Seitentext sowie mehrere Stellen, an denen er möglicherweise nicht sofort oder überhaupt sichtbar ist:

* Bild Alt-Text
* Barrierefreiheitsbeschriftungen und -beschreibungen
* Platzhalter für Formularfelder
* QuickInfos
* Der Seitentitel
* Metadaten wie die Metabeschreibung und Social-Sharing-Tags

Code, der Benutzern nicht angezeigt wird, z. B. Skripte und Stile, wird nicht aktiviert.

## Übereinstimmung des Textes

Die Prüfung sucht nach der Phrase „lorem ipsum“ in einer beliebigen Kombination aus Groß- und Kleinbuchstaben. Die Wortgruppe wird auch dann gefunden, wenn die Wörter auf Linien oder Elemente aufgeteilt sind oder keinen Abstand zwischen ihnen aufweisen. Wenn die Phrase mehrmals im selben Element oder Attribut vorkommt, wird diese Stelle einmal gemeldet.

## Bekannte Einschränkungen

* **Nur „lorem ipsum“:** anderer Platzhaltertext, wie „TBD“ oder andere lateinische Füllwörter ohne „lorem ipsum“, wird nicht erkannt. Um nach konfigurierten Wörtern und Wortgruppen zu suchen, verwenden Sie den [Term Search-Audit](./term-search.md).
* **Hervorhebung auf Seite:** ist für den Seitentitel oder die Metadaten nicht verfügbar, da sie nicht auf der Seite angezeigt werden. Verwenden Sie **Details** und das Feld **Element**, um den Text zu finden.

## Beheben von Problemen

Überprüfen Sie **Details** auf die Position des Textes, z. B. Seitentitel, Alternativtext oder Überschrift. **Empfehlung** erläutert, wie Sie dies beheben können, und das Feld **Element** zeigt den Text innerhalb seines Tags an.

Verwenden Sie **Hervorhebung auf Seite**, sofern verfügbar. Ein ausgeblendetes Element kann an anderen Bildschirmgrößen oder in einem Menü oder Dialogfeld angezeigt werden.

Ersetzen oder entfernen Sie den Platzhaltertext. Beschreiben Sie das Bild oder das Steuerelement für Alt-Text und Barrierefreiheitsbeschriftungen. Siehe [Audit-Ergebnisse in Preflight](../../audit-results.md) für weitere Anleitungen.
