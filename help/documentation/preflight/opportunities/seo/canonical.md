---
title: Canonical Audit Preflight
description: Erfahren Sie mehr über das Canonical Audit in Preflight für AEM Sites Optimizer.
badgePreflightSEO: label="PreFlight - SEO" type="Caution" url="../seo.md" tooltip="PreFlight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 1d3d299266bed96d5160a86345804232b1aa8f3e
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# Preflight - Canonical Audit

Der Audit **Canonical** überprüft den kanonischen Link auf Ihrer Seite. Der kanonische Link ist ein `<link rel="canonical">`-Tag im `<head>` der Seite, das die bevorzugte URL für den Seiteninhalt benennt. Audit kennzeichnet kanonische Links, die fehlen, falsch eingerichtet sind oder auf eine andere Stelle als die Seite selbst verweisen.

## Warum das wichtig ist

Oft kann derselbe Inhalt über mehr als eine URL erreicht werden, z. B. mit und ohne Schrägstrich, mit Tracking-Parametern oder mit unterschiedlicher Groß-/Kleinschreibung. Suchmaschinen behandeln jede URL als separate Seite, sofern nichts anderes angegeben wird. Der kanonische Link teilt ihnen mit, welche URL Sie bevorzugen; dies hilft ihnen, die Duplikate zu gruppieren, Rangfolgesignale wie eingehende Links auf einer URL zu kombinieren und diese URL in den Suchergebnissen anzuzeigen.

Eine kanonische Relation, die falsch ist, kann schlimmer sein als gar keine. Suchmaschinen können einen kanonischen Link ignorieren, dem sie nicht vertrauen können, z. B. einen ohne URL, einen außerhalb von `<head>` platzierten oder einen von mehreren Tags, die nicht übereinstimmen. Ein kanonischer Link, der auf eine andere Seite verweist, fordert Suchmaschinen auf, diese Seite anstelle Ihrer anzuzeigen, wodurch Ihre Seite aus Suchergebnissen ausgeschlossen werden kann.

## Was bei der Prüfung überprüft wird

Die Prüfung deckt Probleme in drei Bereichen ab:

* **Ob die Seite einen kanonischen Link hat:** Der kanonische Link fehlt oder die Seite hat mehr als einen. Mehrere kanonische Links, die auf verschiedene URLs verweisen, werden separat gemeldet, da Suchmaschinen alle ignorieren können.
* **Ob das Tag richtig eingerichtet ist:** Das Tag liegt außerhalb von `<head>`, hat kein `href`-Attribut oder ein leeres oder hat ein -Attribut wie `hreflang`, `media` oder `type`, das dazu führen kann, dass Suchmaschinen es ignorieren.
* **Richtige URL:** Die kanonische URL ist keine Web-Seiten-URL (z. B. ein `mailto:`- oder `javascript:`-Link), unterscheidet sich von der Seiten-URL nur in Groß-/Kleinschreibung, verwendet `http://` anstelle von `https://` oder verweist auf eine andere Seite als die, die Sie bearbeiten.

## Vergleich der kanonischen URL

Preflight wird auf Vorschauseiten ausgeführt, deren Host sich in der Regel von Ihrer Produktions-Site unterscheidet. Um zu vermeiden, dass jede Vorschauseite gekennzeichnet wird, vergleicht der Audit den Host der kanonischen URL nicht mit dem Host der Seite. Wenn überprüft wird, ob der kanonische Link auf die Seite selbst verweist, wird nur der Pfad der URL verglichen, sodass `https://www.example.com/products/shoes` mit der Vorschauseite `/products/shoes` übereinstimmt. Ein Schrägstrich und eine Buchstabenformatierung im Pfad zählen bei dieser Prüfung nicht als Unterschiede.

## Bekannte Einschränkungen

* **Unterschiedliche Domain:** Eine kanonische URL, die auf eine andere Site verweist, wird von Preflight nicht gekennzeichnet, da sich Vorschau-Hosts immer von der Produktions-Site unterscheiden. Bestätigen Sie, dass die Domain in der kanonischen URL die erwartete ist.
* **HTTP `Link`-Header:** Preflight prüft nur das kanonische Tag, nicht die HTTP `Link`-Header. Bei einer Seite, die ihre kanonische URL nur in der Kopfzeile festlegt, fehlt der kanonische Link.

## Beheben von Problemen

Wenn der Audit Chancen findet, beschreibt jede das Problem und die empfohlene Änderung. In den meisten Fällen sollte die Seite genau einen kanonischen Link in der `<head>` haben, mit einer absoluten `https://`-URL, die auf die Seite selbst verweist und dieselbe Groß-/Kleinschreibung wie die Seiten-URL verwendet. Wenn die Seite absichtlich auf eine andere Seite als kanonische Version verweist, z. B. ein Duplikat oder eine druckerfreundliche Kopie, können Sie sie unverändert lassen. Die Prüfung wird dennoch darüber berichten. Informationen zum Überprüfen und Beheben von Opportunities finden Sie unter [Audit-Ergebnisse in Preflight](../../audit-results.md).
