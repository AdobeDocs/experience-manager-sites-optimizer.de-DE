---
title: Audit-Einstellungen vor einem Flug
description: Erfahren Sie, wie Sie Preflight-Prüfungen für eine Site oder für Ihr gesamtes Unternehmen in AEM Sites Optimizer konfigurieren.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '2412'
ht-degree: 1%
---
# Audit-Einstellungen vor einem Flug

![Die Seite mit den Preflight-Einstellungen und dem Audit „Interne Links“ wurde erweitert und zeigt zu ignorierende URLs für die Site und die Organisation an](./assets/audit-settings/hero.png){align="center"}

Einige Preflight-Prüfungen verfügen über Einstellungen, die ändern, was sie überprüfen, z. B. Links zum Ignorieren. Sie können diese Einstellungen in AEM Sites Optimizer auf der Seite **PreFlight-Einstellungen** verwalten. Sie können jede für eine einzelne Site oder für Ihre gesamte Organisation festlegen, wenn Sie über die entsprechenden Berechtigungen verfügen. Siehe [Wer kann die Einstellungen ändern](#who-can-change-the-settings).

Die folgenden Audits verfügen über Einstellungen:

| Audit | Einstellung | Funktion |
|---|---|---|
| [Externe Links](./opportunities/seo/external-links.md) | **Zu ignorierende Domains** | Links zu diesen Domains und deren Subdomains werden nicht überprüft oder gemeldet. |
| [Interne Links](./opportunities/seo/internal-links.md) | **Zu ignorierende URLs** | Links, die mit diesen Einträgen übereinstimmen, werden nicht geprüft, gezählt oder gemeldet. |
| [Begriffssuche](./opportunities/seo/term-search.md) | **Suchbegriffe** | Sucht konfigurierte Wörter und Wortgruppen mit optionalen empfohlenen Ersetzungen. |

## Preflight-Einstellungen öffnen

1. Wechseln Sie zu [AEM Sites Optimizer](https://experience.adobe.com/sites-optimizer/home).
1. Select **Einstellungen** (das Zahnradsymbol) im linken Navigationsbereich.
1. Wählen Sie auf der Karte **PreFlight-Einstellungen** **Einstellungen verwalten** aus.

Die Seite **PreFlight-Einstellungen** wird für die in Sites Optimizer ausgewählte Site geöffnet. Der Text unter dem Seitentitel enthält die Domain der Site, sodass Sie sehen können, welche Site Sie ändern.

Auf der Seite werden alle Prüfungen aufgelistet, die Einstellungen und Ausführungen für diese Site haben. Wenn für die Site kein Audit ausgeführt wird, werden ihre Einstellungen nicht angezeigt. Erweitern Sie ein Audit , um seine Einstellungen anzuzeigen und zu ändern.

Wenn für die Site kein Audit mit Einstellungen ausgeführt wird, zeigt die Seite **Keine Preflight-Einstellungen für diese Site** an. Um eine Prüfung einzuschalten, wenden Sie sich an den Kunden-Support von Adobe.

### Öffnen der Einstellungen aus Preflight

* **Alle Audits:** Wählen Sie **Einstellungen** (das Zahnradsymbol) in der Preflight-Kopfzeile oder in **Weitere Aktionen** (**…**).
* **Eine Prüfung:** Wählen Sie auf der Detailseite **Interne Links** oder **Externe Links** **Einstellungen für interne Links** oder **Einstellungen für externe Links** (das Zahnradsymbol) am Ende des Prüftitels aus. Die Seite wird mit diesem Audit geöffnet und erweitert.

Die Seite wird in einer neuen Browser-Registerkarte für die Site der Seite geöffnet, die Sie bearbeiten. Wenn Sie zu mehr als einer Organisation gehören, wird sie in der Organisation geöffnet, die Sie zuletzt in Experience Cloud verwendet haben. Wenn sich die Site in einer anderen Organisation befindet, wechseln Sie zu dieser Organisation und öffnen Sie die Einstellungen erneut.

### Link zu den Preflight-Einstellungen

Verwenden Sie die folgende URL, um eine direkte Verknüpfung zur Seite **Preflight-Einstellungen** einer Site herzustellen. Ersetzen Sie `<org>` durch Ihre Organisation und `<site id>` durch die ID der Site:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight
```

Um die Seite mit einer bereits erweiterten Prüfung zu öffnen, fügen Sie den Parameter `audit` mit dem Namen der Prüfung aus der folgenden Tabelle hinzu. Beispiel:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight?audit=internal-links-preflight
```

| Audit | Wert von `audit` |
|---|---|
| Externe Links | `external-links-preflight` |
| Interne Links | `internal-links-preflight` |
| **Begriffssuche** | `term-search` |

Ohne den Parameter `audit` wird die Seite geöffnet, wobei alle Prüfungen reduziert sind. Dies geschieht auch, wenn der Wert nicht in der Tabelle enthalten ist oder wenn der Audit für die Site nicht ausgeführt wird. In diesen Fällen entfernt die Seite auch den Parameter aus der URL.

## Wer kann die Einstellungen ändern?

Jeder, der eine Website anzeigen kann, kann ihre Seite **PreFlight-Einstellungen** öffnen. Um die Einstellungen zu ändern, benötigen Sie den folgenden Zugriff. Weitere Informationen finden Sie unter [Benutzerberechtigungen verwalten](../manage-permissions.md).

* **Diese Site:** die **Funktion konfigurieren** für die Site. Ohne sie zeigt die Seite **Diese Einstellungen können zwar angezeigt werden, sind jedoch nicht berechtigt, sie zu ändern.** Wenn die [Benutzer- und Zugriffsverwaltung](../manage-permissions.md#turn-on-user-and-access-management) für Ihre Organisation nicht aktiviert ist, kann jeder, der die Seite öffnen kann, die Einstellungen für diese Website ändern.
* **Organisation:** die **Funktion konfigurieren** für die Site und organisationsweiten Zugriff, der **Konfigurieren** umfasst. Siehe [Unternehmensweite Rollen](../manage-permissions.md#organization-wide-roles-admin-console).

Wenn Sie die Einstellungen für diese Website, aber nicht für die Organisation ändern können, können Sie die Organisationseinträge sehen, sie jedoch nicht ändern. Auf der Seite wird eine der folgenden Anmerkungen angezeigt, um zu erklären, warum:

| Hinweis | Vorgehensweise |
|---|---|
| **Sie können die Einstellungen für diese Website ändern, nicht aber für die Organisation. Um Zugriff zu erhalten, wenden Sie sich an einen Administrator in Ihrer Organisation.** | Bitten Sie einen Administrator in Ihrer Organisation um unternehmensweiten Zugriff. |
| **Sie können die Einstellungen für diese Website ändern, nicht aber für die Organisation. Wenden Sie sich an den Kunden-Support von Adobe, um die Unternehmenseinstellungen zu ändern.** | Die Benutzer- und Zugriffsverwaltung ist für Ihr Unternehmen nicht aktiviert, sodass nur Adobe die Unternehmenseinstellungen ändern kann. Wenden Sie sich an den Adobe-Support. Siehe [Aktivieren der Benutzer- und Zugriffsverwaltung](../manage-permissions.md#turn-on-user-and-access-management). |
| **Wir konnten nicht überprüfen, ob Sie die Unternehmenseinstellungen ändern können. Später erneut versuchen.** | Sites Optimizer konnte Ihren Zugriff nicht überprüfen. Laden Sie die Seite später neu. |

## Site- und Organisationseinstellungen

Jede Einstellung hat zwei Listen von Einträgen:

* **Diese Site:** Einträge, die nur für die Site gelten, die Sie ändern.
* **Organisation:** Einträge, die für jede Website in Ihrer Organisation gelten.

Der Audit verwendet beide Listen zusammen. Wenn beispielsweise die Organisationsliste `example.com` ignoriert und die Liste für diese Site `example.org` ignoriert, werden beim Audit „Externe Links“ für diese Site beide Domains ignoriert.

Auf der Seite werden die Einträge beider Listen in einer Tabelle angezeigt. Die Spalte **Umfang** zeigt die Liste an, in der sich jeder Eintrag befindet:

| Umfang | Der Eintrag ist in | Sie gilt für | **Gilt für** im Dialogfeld |
|---|---|---|---|
| **Site** | Die Liste für diese Site | Nur diese Site | **Diese Website** |
| **Organisation** | Die Liste der Organisationen | Jede Site in Ihrem Unternehmen | **Organisation** |
| **Organisation** und **Website** | Beide Listen | Jede Site in Ihrem Unternehmen | **Organisation** |

Die nächste Spalte, die nach der Einstellung benannt wird, z. B. **zu ignorierende URLs**, zeigt den Eintrag an. Wenn Sie den Eintrag ändern können, verfügt seine Zeile auch über die Schaltflächen Bearbeiten und Entfernen .

Für zu ignorierende **Domains** und zu ignorierende **URLs** gelten die folgenden Regeln:

* Ein Eintrag für diese Website kann einen Organisationseintrag nicht wiederholen, da der Organisationseintrag bereits für diese Website gilt. Auf der Seite **Dieser Eintrag gilt bereits für die Organisation.**
* Wenn Sie einen Organisationseintrag hinzufügen, den die Liste für diese Website bereits enthält, entfernt die Seite den Eintrag aus der Liste für diese Website und teilt Ihnen dies mit. Die Listen anderer Sites ändern sich nicht.
* Ein Eintrag kann in beiden Listen enthalten sein, wenn er zuvor in beiden Listen gespeichert wurde. Wenn Sie die Organisationseinstellungen ändern können und diesen Eintrag bearbeiten, beginnt das Dialogfeld mit **Organisation**. Ihre Änderung ersetzt beide Kopien.

**Suchbegriffe** verwenden separate Spalten für **Suchtext** und **empfohlene Ersetzung**. Ein Site-Eintrag kann einen Organisationssuchbegriff wiederholen, um einen anderen Ersatz für diese Site bereitzustellen. Siehe [Begriffssuche: Suchbegriffe](#term-search-search-terms).

## Einträge hinzufügen, ändern und entfernen

Einen Eintrag hinzufügen:

1. Erweitern Sie die Prüfung.
1. Wählen Sie **Hinzufügen** aus. Ein Dialogfeld wird geöffnet.
1. Geben Sie den Eintrag ein.
1. Wenn Sie die Organisationseinstellungen ändern können, wählen Sie **Gilt für**: **Diese Website** (Standard) oder **Organisation**. Andernfalls gilt der Eintrag für diese Website.
1. Wählen Sie **Hinzufügen** aus. Wenn der Eintrag ungültig ist, wird im Dialogfeld der Grund angegeben und nichts hinzugefügt.

Ein neuer Eintrag zeigt **Neu** am Anfang der Tabelle an, bis Sie speichern.

Um einen vorhandenen Eintrag zu ändern, verwenden Sie die Schaltflächen in der Zeile :

* Um den Eintrag zu ändern, klicken Sie auf die Schaltfläche Bearbeiten (das Stiftsymbol). Ändern Sie den Eintrag und wählen Sie **Anwenden** aus. Wenn Sie die Organisationseinstellungen ändern können, können Sie auch **Gilt für** ändern, um den Eintrag in die andere Liste zu verschieben.
* Um einen Eintrag zu löschen, klicken Sie auf die Schaltfläche Entfernen (Papierkorbsymbol).

Sie können Organisationseinträge nur ändern und löschen, wenn Sie die Organisationseinstellungen ändern können.

Ihre Änderungen werden erst gespeichert, wenn Sie **Speichern** auswählen. Bis dahin zeigt der Titel des Audits **nicht gespeicherte Änderungen**. Um alle nicht gespeicherten Änderungen für die Prüfung rückgängig zu machen, wählen Sie **Änderungen verwerfen**.

## Speichern der Einstellungen

Select **Speichern**, um die Änderungen für eine Prüfung zu speichern. Jede Prüfung verfügt über eine eigene Schaltfläche **Speichern**.

Wenn Ihre Änderungen Organisationseinträge enthalten, werden die **Änderungen für die Organisation speichern?** Das Dialogfeld fordert Sie zur Bestätigung auf, da die Änderungen für jede Site in Ihrer Organisation gelten. Select **Speichern** zum Fortfahren.

Nach Abschluss des Speicherns zeigt die Seite **Gespeicherte Preflight-Einstellungen.**

Wenn ein(e) andere(r) Benutzende(r) die Organisationseinstellungen während der Bearbeitung geändert hat, wird das Speichern gestoppt und die Seite lädt die Einstellungen neu. Nehmen Sie die Änderungen erneut vor und speichern Sie dann.

Die Einstellungen gelten für den nächsten Preflight-Durchgang. Sie ändern die Ergebnisse nicht, die Preflight bereits anzeigt. Um die neuen Einstellungen auf eine Seite anzuwenden, wählen Sie **In Preflight erneut analysieren**. Siehe [Audit-Ergebnisse in Preflight](./audit-results.md#toolbar).

## Externe Links: Zu ignorierende Domains

Links zu einer Domain unter **Zu ignorierende Domains** und zu ihren Subdomains werden nicht überprüft und nicht gemeldet. Beispielsweise ignoriert `example.com` auch `www.example.com` und `blog.example.com`. `www.example.com` ignoriert jedoch `example.com` nicht.

Nur einen Domain-Namen eingeben:

* Schließen Sie `https://`, einen Pfad, einen Port, Leerzeichen oder Platzhalter wie `*` nicht ein.
* Schließen Sie mindestens einen Punkt ein, z. B. `example.com`.
* Verwenden Sie nur Buchstaben, Zahlen, Bindestriche und Punkte. Ein Bindestrich darf nicht der erste oder letzte Bindestrich zwischen zwei Punkten sein.
* Geben Sie einen internationalisierten Domain-Namen in der Form `xn--` ein (punycode). Geben Sie beispielsweise `bücher.example` als `xn--bcher-kva.example` ein.

Großbuchstaben werden kleingeschrieben, und ein Punkt am Ende wird entfernt. Jede Liste kann bis zu 200 Domains enthalten.

Weitere Informationen zur Prüfung finden Sie unter [Prüfung externer Links](./opportunities/seo/external-links.md).

## Interne Links: zu ignorierende URLs

Der Audit „Interne Links“ prüft, zählt nicht und meldet keinen Link, der mit einem Eintrag in **zu ignorierenden URLs übereinstimmt**.

### Eintrag eingeben

Geben Sie den Pfad ein, auf den die Seite verweist:

* Geben Sie auf einer AEM-Site den Inhaltspfad ein, z. B. `/content/site/en/page.html`.
* Geben Sie auf einer Site, die den universellen Editor mit Edge Delivery Services verwendet, den Site-Pfad ein, z. B. `/en/page`.

Leerzeichen vor und nach einem Eintrag werden entfernt. Jede Liste kann bis zu 200 Einträge enthalten. Jeder Eintrag kann bis zu 2.048 Zeichen lang sein. Zählt man den Pfad, die `#` und das Fragment.

### Zuordnen von Links

* **Genaue Groß- und Kleinschreibung:** Ein Eintrag entspricht nur demselben Pfad. Platzhalter werden nicht unterstützt.
* **Abfragezeichenfolge und Schrägstrich:** werden beide ignoriert. `/a` und `/a/` sind derselbe Eintrag, aber `/a.html` ist ein anderer Eintrag.
* **Startseite:** `/` ignoriert nur Links zur Startseite, nicht die gesamte Site.
* **Fragmente:** Ein Eintrag ohne Fragment ignoriert jeden Link zu dieser Seite. Ein Eintrag mit einem Fragment, z. B. `/page#pricing`, ignoriert nur Links mit genau diesem Fragment.
Fügen Sie das Fragment hinzu, wenn JavaScript es verarbeitet, z. B. eine Route wie `/app#/settings` oder eine Registerkarte, die beim Laden der Seite erstellt wird. Dann meldet die **Prüfung fehlender Fragmente** keinen funktionierenden Link.
* **Kodierte Zeichen:** Ein kodiertes Zeichen und das einfache Zeichen sind identisch. Beispielsweise stimmen `/fr/%C3%A9t%C3%A9.html` und `/fr/été.html` überein. Ein kodiertes `%`, `/`, `?`, `#` oder Leerzeichen wie `%20` bleibt kodiert. Ein `%`, das kein kodiertes Zeichen beginnt, wird als `%25` gespeichert.
* **Punktsegmente:** `.` und `..` Segmente werden aufgelöst. Beispiel: `/a/../b` wird als `/b` gespeichert.
* **Host:** Ein Eintrag mit einem Host, wie etwa `https://www.example.com/a`, stimmt nur mit Links zu diesem Host und Port überein. `http` und `https` sind identisch.
Die Prüfung „Interne Links“ prüft nur Links zum Host der Seite, die Sie bearbeiten. Daher hat ein Eintrag mit einem anderen Host in der Regel keine Auswirkungen. Um Links auf eine andere Website zu ignorieren, fügen Sie stattdessen die Domain zu [Zu ignorierende Domänen](#external-links-domains-to-ignore) hinzu.

### Einträge, die ungültig sind

Die Seite fügt keinen Eintrag hinzu und Sites Optimizer speichert ihn nicht, wenn der Eintrag:

* hat keinen Host und beginnt nicht mit `/`. Beispielsweise sind `page.html`, `../page.html`, `?x` und `..` nicht gültig. Sie werden nicht als Homepage gespeichert.
* beginnt mit `//`.
* Enthält ein Leerzeichen oder ein Steuerzeichen im Host, im Pfad oder im Fragment. In der Abfragezeichenfolge ist ein Leerzeichen zulässig, da die Abfragezeichenfolge ignoriert wird.
* Enthält eine Registerkarte oder einen Zeilenumbruch.
* Enthält `*`, auch wenn es als `%2A` codiert ist.
* enthält einen Benutzernamen oder ein Kennwort, z. B. `user:password@`.
* verwendet ein anderes Schema als `http` oder `https`.
* weist eine IPv6-Adresse in Klammern als Host auf.
* hat einen internationalisierten Host, der sich nicht im Punycode befindet.

### Benachrichtigungen beim Hinzufügen eines Eintrags

Nachdem Sie einen Eintrag hinzugefügt haben, kann die Seite einen Hinweis in ihrer Zeile anzeigen. Ein Hinweis informiert Sie über Folgendes:

* Die Seite hat den Eintrag in das Formular geändert, das sie speichert, z. B. ohne Abfragezeichenfolge oder Schrägstrich.
* Der Eintrag hat einen Host, daher werden nur Links zu diesem Host zugeordnet. Siehe **Host** in [Abgleichen von Links](#how-links-are-matched).
* Der Eintrag umfasst auch Einträge, die bereits in der Liste enthalten sind. Sie haben beispielsweise `/my/page` hinzugefügt, während `/my/page#hello` in der Liste ist. Die Seite behält `/my/page#hello` bei, hat aber keine Auswirkungen mehr. Entfernen Sie sie, wenn Sie sie nicht mehr benötigen.

Auf der Seite wird kein Eintrag hinzugefügt, der bereits von einem breiteren Eintrag abgedeckt wird. `/a` ignoriert beispielsweise bereits `/a#top` und `https://www.example.com/a`, sodass Sie sie nicht hinzufügen können. Um nur die engeren Links zu ignorieren, entfernen Sie zuerst den breiteren Eintrag.

Weitere Informationen zur Prüfung finden Sie unter [Prüfung interner Links](./opportunities/seo/internal-links.md).

## Begriffssuche: Suchbegriffe

Der Audit „Term Search“ findet die Wörter und Wortgruppen in **Suchbegriffen** und empfiehlt die für jeden konfigurierten Ersetzungen. Die Einstellungen für die **Begriffssuche** werden nur angezeigt, wenn die Prüfung für die Website aktiviert ist.

### Suchbegriff hinzufügen

1. [PreFlight-Einstellungen öffnen](#open-the-preflight-settings) und **Begriffssuche** erweitern.
1. Wählen Sie unter **Suchbegriffe** **Hinzufügen** aus.
1. Geben Sie **Suchtext** mit bis zu 200 Zeichen ein. Dieses Feld ist obligatorisch. Leerzeichen am Anfang und Ende werden entfernt, und aufeinander folgende Leerzeichen werden zu einem einzelnen Leerzeichen.
1. Geben Sie optional eine **empfohlene Ersetzung** mit bis zu 500 Zeichen ein. Lassen Sie es leer, um Autorinnen und Autoren aufzufordern, den übereinstimmenden Text zu überprüfen, ohne eine bestimmte Formulierung zu empfehlen.
1. Wenn Sie die Unternehmenseinstellungen ändern können, wählen Sie **Gilt für**: **Diese Website** oder **Organisation**.
1. Select **Hinzufügen**, dann **Speichern** für die Prüfung. Bestätigen Sie bei Aufforderung alle organisationsweiten Änderungen.

Jede Liste unterstützt bis zu 100 Begriffe, d. h. eine Website kann bis zu 200 Begriffe in ihren Site- und Organisationslisten verwenden. Eine empfohlene Ersetzung, die mit dem Suchtext nach der Normalisierung der Leerzeichen identisch ist, wird abgelehnt. Ein Ersatz, der nur die Groß-/Kleinschreibung ändert, z. B. `tbd` in `TBD`, ist zulässig.

### Kombination von Site- und Organisationsbegriffen

Der Audit prüft Begriffe aus beiden Listen. Beim Kombinieren von Einträgen wird der Suchtext unabhängig von der Groß-/Kleinschreibung verglichen:

* Ein Site-Begriff, der nicht in der Organisationsliste enthalten ist, fügt einen weiteren zu überprüfenden Begriff hinzu.
* Ein Site-Eintrag mit demselben Suchtext überschreibt die empfohlene Ersetzung des Unternehmens, wenn die Site einen Ersatz bereitstellt.
* Bei einer leeren Site-Ersetzung bleibt der Ersatz für die Organisation erhalten. In der Tabelle wird die Ersetzung als vererbt angegeben.
* Durch Entfernen eines Site-Eintrags wird der Organisationseintrag wiederhergestellt, sofern einer vorhanden ist. Dies hindert die Prüfung nicht daran, diesen Begriff der Organisation zu überprüfen.

Verwenden Sie die Schaltflächen „Bearbeiten“ und „Entfernen“, um vorhandene Einträge zu ändern, und wählen Sie dann **Speichern**. Die Einstellungen gelten für den nächsten Preflight-Durchgang. Select **Erneut analysieren**, um eine Seite mit den gespeicherten Begriffen zu überprüfen.

Es sind keine integrierten Begriffe vorhanden. Wenn beide Listen leer sind, wird ein aktivierter Termsearch-Audit als bestanden angezeigt, da nicht gesucht werden kann.

Informationen zu übereinstimmenden Regeln und Anleitungen zum Beheben von Ergebnissen finden Sie unter [Term Search Audit](./opportunities/seo/term-search.md).
