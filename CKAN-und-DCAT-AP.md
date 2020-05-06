# Allgemeines

Dieser Artikel basiert auf Informationen aus u.a. folgenden Quellen:

- https://github.com/ckan/ckanext-dcat
- https://github.com/ckan/ckanext-dcat#rdf-dcat-to-ckan-dataset-mapping
- https://www.dcat-ap.de/def/dcatde/1_0/implRules.pdf
- https://www.w3.org/2016/11/sdsvoc/SDSVoc16_paper_16

Der Artikel beschreibt, wie die CKAN-Erweiterung **ckatext-dcat** in ihrer Standardkonfiguration das Metadatenmodell von CKAN auf DCAT-AP abbildet (Fachbegriff: "Mapping" von Datenmodell A auf Datenmodell B). 

Die DCAT-AP-Erweiterung **ckanext-dcat** basiert sehr stark auf benutzerdefinierten CKAN-Feldern. Schwerpunkt dieses Artikels ist, zu beschreiben, welche benutzerdefinierten Felder in CKAN angelegt werden müssen, um eine größtmögliche Vollständigkeit der DCAT-AP-Repräsentation eines Datensatzes zu erreichen.

**ACHTUNG:** Dieser Artikel ist **unvollständig**. Eine vollständige Beschreibung des in **ckanext-dcat** Standard-Mappings von CKAN auf DCAT-AP finden Sie [hier (englisch)](https://github.com/ckan/ckanext-dcat#rdf-dcat-to-ckan-dataset-mapping).

# Mapping von CKAN zu DCAT-AP.de 

Die folgenden Informationen beziehen sich auf eine Standard-Installation des CKAN-Grundsystems (getestet mit CKAN Version 2.8.3) und der Erweiterung *ckanext-dcat* __ohne spezielle weitere Anpassungen__.

Die Erweiterung ckanext-dcat wurde gemäß folgender Anleitung installiert: https://github.com/ckan/ckanext-dcat#installation

## dct:accrualPeriodicity (Aktualisierungshäufigkeit)

Das DCAT-AP-Feld *dct:accrualPeriodicity* wird einem benutzerdefinierten CKAN-Feld mit dem Schlüssel "frequency" gefüllt.

Gültige Werte sind vom Typ *dct:Frequency*. Dieser ist hier definiert: 

[http://publications.europa.eu/resource/authority/frequency](http://publications.europa.eu/resource/authority/frequency)

TODO: Tabelle aus Spezifikation übernehmen

| Aktualisierungsintervall | Schlüssel |
| --- | --- |
| 1x pro Jahr | ANNUAL |
| 2x pro Jahr | ANNUAL_2 |
| 3x pro Jahr | ANNUAL_3 |
| Alle 2 Jahre | BIENNIAL |
| Alle 2 Monate | BIMONTHLY |
| Alle 2 Wochen | BIWEEKLY |
| Kontinuierlich | CONT |
| 1x pro Tag | DAILY |
| 2x pro Tag | DAILY_2 |
| Unregelmäßig | IRREG |
| 1x pro Monat | MONTHLY |
| 2x pro Monat | MONTHLY_2 |
| 3x pro Monat | MONTHLY_3 |
| Niemals | NEVER |
| Vorläufige Daten | OP_DATPRO |
| Vierteljährlich | OP_QUARTERLY |
| Alle 3 Jahre | TRIENNIAL |
| Unbekannt | UNKNOWN |
| Ständige Aktualisierung | UPDATE_CONT |
| 2x pro Woche | WEEKLY_2 |
| 3x pro Woche | WEEKLY_3 |
| Alle 5 Jahre | QUINQUENNIAL |
| Alle 10 Jahre | DECENNIAL |
| Stündlich | HOURLY |
| Alle 4 Jahre | QUADRENNIAL |
| 2x pro Stunde | BIHOURLY |
| 3x pro Stunde | TRIHOURLY |
| Alle 20 Jahre | BIDECENNIAL |
| Alle 30 Jhare | TRIDECENNIAL |


TODO: Complete







## dct:language (Sprache)

Das DCAT-AP-Feld *dct:language* wird einem benutzerdefinierten CKAN-Feld mit dem Schlüssel "language" gefüllt.

Gültige Werte sind Sprachkürzel gemäß [RFC 4646](https://tools.ietf.org/html/rfc4646) ("de" für Deutsch, "fr" für Französisch, etc.).


## dct:modified (Datum der letzten Änderung)

Das DCAT-AP-Feld *dct:modified* wird einem benutzerdefinierten CKAN-Feld mit dem Schlüssel "modified" gefüllt.

Gültige Werte sind Datumsangaben im Format "yyyy-mm-dd".


## dct:source (Quelle)

Das DCAT-AP-Feld *dcat:source* wird einem benutzerdefinierten CKAN-Feld mit dem Schlüssel "source" gefüllt.

Gültige Werte sind beliebige URLs.

**ACHTUNG**: Das CKAN-Standard-GUI-Feld "Quelle" (Datenmodellschlüssel "dataset:url") wird von der Erweiterung ckanext-dcat in der Standardkonfiguration **ignoriert**!


## dcat:theme (Themenbereich)

Das DCAT-AP-Feld *dcat:theme* wird einem benutzerdefinierten CKAN-Feld mit dem Schlüssel "theme" gefüllt.


Der Wert muss eine URL sein. Folgende Angaben sind erlaubt:

| Themenbereich | URL |
| --- | --- |
| Landwirtschaft, Fischerei, Forstwirtschaft und Nahrungsmittel | http://publications.europa.eu/resource/authority/data-theme/AGRI |
| Wirtschaft und Finanzen | http://publications.europa.eu/resource/authority/data-theme/ECON |
| Bildung, Kultur und Sport | http://publications.europa.eu/resource/authority/data-theme/EDUC |
| Energie | http://publications.europa.eu/resource/authority/data-theme/ENER |
| Umwelt | http://publications.europa.eu/resource/authority/data-theme/ENVI |
| Gesundheit | http://publications.europa.eu/resource/authority/data-theme/HEAL |
| Internationale Themen | http://publications.europa.eu/resource/authority/data-theme/INTR |
| Justiz, Rechtssystem und öffentliche Sicherheit | http://publications.europa.eu/resource/authority/data-theme/JUST |
| Bevölkerung und Gesellschaft | http://publications.europa.eu/resource/authority/data-theme/SOCI |
| Regierung und öffentlicher Sektor | http://publications.europa.eu/resource/authority/data-theme/GOVE |
| Regionen und Städte | http://publications.europa.eu/resource/authority/data-theme/REGI |
| Wissenschaft und Technologie | http://publications.europa.eu/resource/authority/data-theme/TECH |
| Verkehr | http://publications.europa.eu/resource/authority/data-theme/TRAN |