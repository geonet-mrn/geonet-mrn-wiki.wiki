# Allgemeines

Dieser Artikel basiert auf Informationen aus u.a. folgenden Quellen:

- https://github.com/ckan/ckanext-dcat#rdf-dcat-to-ckan-dataset-mapping
- https://www.dcat-ap.de/def/dcatde/1_0/implRules.pdf

# Mapping von CKAN zu DCAT-AP.de 

## dcat:theme


Das DCAT-AP-Feld *dcat:theme* wird aus dem CKAN-Feld *extra:theme* gefüllt. Dabei handelt es sich um ein benutzerdefiniertes Feld mit dem Schlüssel 'theme' (in der GUI ohne das Präfix 'extra' angeben).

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