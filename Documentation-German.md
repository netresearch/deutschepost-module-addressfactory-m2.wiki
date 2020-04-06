# Deutsche Post Direkt Addressfactory for Magento® 2

Das Modul Addressfactory ermöglicht Ihnen deutsche Versand-Addressen Ihrer Bestellungen vor dem Versand von Deutsche Post Direkt analysieren und korrigieren zu lassen.

## Inhaltsverzeichnis

[[_TOC_]]

## Voraussetzungen

Die nachfolgenden Voraussetzungen müssen für den reibungslosen Betrieb des Moduls erfüllt sein.

### Magento® 2

Folgende Magento® 2-Versionen werden vom Modul unterstützt:

* Open Source 2.3.0 und neuer
* Commerce 2.3.0 und neuer

### PHP

Folgende PHP-Versionen werden vom Modul unterstützt:

* PHP 7.1+
* PHP 7.2+
* PHP 7.3+

Weitere Informationen finden Sie auch in diesen Dateien im Modulpackage:

* `README.md`
* `composer.json`

Im Zweifelsfall sind die Versionsangaben in der Datei *composer.json* maßgeblich.

## Hinweise zur Verwendung des Moduls

### Zugangsdaten

Das Modul kommuniziert mit dem Service *Addressfactory Direkt* von Deutsche Post Direkt. Zur Nutzung sind entsprechende Zugangsdaten notwendig, welche Sie von Deutsche Post Direkt erhalten.

Weitere Informationen: https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory.html

## Installation

Installieren Sie das Modul gemäß der Anweisung in der Datei *README.md*, die Sie im Modulpackage finden. Achten Sie darauf, alle Anweisungen exakt zu befolgen und keine Schritte zu überspringen.

## Konfiguration

Die Konfigurations-Einstellungen finden Sie im Magento® 2 Adminpanel unter:

```
Stores → Konfiguration → Kunden → Kunden Konfiguration → Deutsche Post Direkt
```

Im diesem Konfigurationsbereich können folgende Einstellungen vorgenommen werden:

Das Modul verfügt nicht über einen Sandbox-Modus. Es sind in jedem Fall [Zugangsdaten](#zugangsdaten) erforderlich.

### Allgemeine Konfiguration: 
* *Benutzername (Username)*: Geben Sie den Nutzernamen ein, den Sie von Deutsche Post Direkt erhalten haben, siehe [Zugangsdaten](#zugangsdaten).
* *Passwort (Password)*: Geben Sie das Passwort für den o.g. Nutzer ein.

### Addressfactory Direct Einstellungen:
* *Logging aktivieren (Logging enabled)*: Wenn aktiviert, wird die Kommunikation mit dem *Addressfactory Direct* Service, je nach Protokollierungsstufe, in `var/log/postdirekt_addressfactory.log` protokolliert.
Die Protokollierung sollte nur zur Fehlerbehebung aktiviert sein, und die Logs sollten regelmäßig gelöscht werden.
* *Log Level*: Auswahl der Protokollierungsstufe
* *Konfigurationsname*:
* *Mandanten-Name*:
* *Nicht zustellbare Bestellungen*: Wenn aktiviert, werden nicht zustellbare Bestellungen automatisch nach der Adressanalyse zurückgestellt.
* *Unzustellbare Bestellungen*: Wenn aktiviert, werden unzustellbare Bestellungen automatisch nach der Adressanalyse storniert.
* *Korrigierbare Bestellungen*: Wenn aktiviert, wird die Versand-Adresse automatisch nach der Adressanalyse korrigiert.
* *Automatische Adress-Analyse*: Entscheiden Sie, ob die Sie die Analyse manuell, automatisch via Cron oder bei Bestellungsabschluß durchführen (lassen) wollen.

## Modulnutzung

Das Modul stellt im Adminpanel in der Bestellungsübersicht eine separate Spalte *Zustellbarkeits-Status* bereit. Die möglichen Einträge sind:

* Nicht analysiert (Manuelle Analyse oder keine deutsche Adresse)
* Ausstehend (Analyse via Cron)
* Unzustellbar
* Zustellbar
* Möglicherweise zustellbar
* Korrektur empfohlen
* Adresse korrigiert
* Analyse fehlgeschlagen

### Automatische Analyse

#### Analyse bei Bestellabschluß

Die Adress-Analyse wird automatisch nach Bestellabschluß durchgeführt. Haben Sie alle Optionen in der [Konfiguration](#addressfactory_direct_einstellungen) aktiviert, wird: 
* wenn möglich automatisch korrigiert
* und bei möglicher Zustellbarkeit zurückgestellt (kann manuell wieder freigeben werden)
* bei Unzustellbarkeit storniert

Haben Sie keine automatische Korrektur, Zurückstellung oder Stronierung aktiviert, können Sie diese [manuell](#manuelle_adress-analyse) vornehmen.

#### Analyse via Cron

Sie können die Versand-Adressen aller Bestelllungen, die den Zustellbarkeits-Status _Ausstehend_ haben, automatisiert alle 5 Minuten analysieren und je nach [Konfiguration](#addressfactory_direct_einstellungen) aktualisieren lassen.

Es wird empfohlen, den Zustellbarkeits-Status im Auge zu behalten, um eine Anhäufung fehlgeschlagener Analysen zu vermeiden. 

### Manuelle Adress-Analyse

Die manuelle Adress-Analyse kann im Adminpanel einzeln oder gesammelt durchgeführt werden (Massenaktion).

#### Einzelanalyse

Um die Versand-Adresse einer einzelnen Bestellung zu analysieren, navigieren Sie zur Bestellungs-Detailseite.

```
Verkäufe → Bestellungen → Ansehen
```
Dort finden Sie unter der Versand-Adresse die Address Factory Box. 

Klicken Sie auf die Schaltfläche _Zustellbarkeits-Analyse durchführen_ um die Analyse durchzuführen.

Anschließend haben Sie die Möglichkeiten die Versand-Adresse:

* nach dem Vorschlag korrigieren zu lassen
* manuell zu bearbeiten
* die Bestellung zu stornieren oder zurückgestellte Bestellungen wieder freizugeben. 

#### Massenaktion

Um mehrere bestimmte Bestellungen manuell analysieren zu lassen, navigieren Sie zur Bestellliste, wählen die zu analysierenden Bestellungen aus und verwenden Sie die Massenaktion _Post Direkt Adressfactory_ -> _Zustellbarkeit überprüfen_ .
Für *Analyse und Korrektur* verwenden Sie die Massenaktion _Postdirekt Address Factory_ ->  _Zustellbarkeit überprüfen und verbessern_ 

## Datenschutz

Das Modul sendet Kundendaten zur Ausführung der Adress-Analyse an den Postdirekt Addressfactory Direct Webservice. 

...



## Fehlerbehebung

Die Spalte *Zustellbarkeits-Status* in der Bestellliste und die Adressfactory-Box der Bestelldetailseite zeigen an wenn eine Adress-Analyse fehlgeschlagen ist.

Haben Sie das Logging aktiviert, können Sie im Magento® Log-Verzeichnis in der Log-Datei:
* `var/log/postdirekt_addressfactory.log`

die Fehlerursache finden.

## Modul deinstallieren

Befolgen Sie die Anleitung aus der Datei *README.md* im Modulpackage, um das Modul zu deinstallieren. Die Datei *README.md* ist im Package enthalten.

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ):

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

Sollte sich das Problem damit nicht beheben lassen, können Sie das Supportteam über das o.g. Portal oder per Mail unter postdirekt.support@netresearch.de kontaktieren.


