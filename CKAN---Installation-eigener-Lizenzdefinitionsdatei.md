Die von CKAN standardmäßig mitgelieferte Auswahl von Lizenzen kann leicht durch eigene Lizenzdefinitionen ersetzt werden.

Beispielsweise stellt GeoNet.MRN eine CKAN-Lizenzendatei mit den von DCAT-AP.de definierten Lizenzen in einem eigenen GitHub-Repository bereit:

https://github.com/geonet-mrn/ckan-licenses-dcat-ap-de

Eine solche Datei definiert die Lizenzen, die für die Metadatenangaben eines Datensatzes in CKAN zur Auswahl stehen. Eine eigene Lizenzendatei kann folgendermaßen installiert werden:

1. Zuerst muss die Datei an einem via HTTP erreichbaren Ort (Webserver) hinterlegt werden. Sie muss nicht zwangsläufig auf dem selben Webserver gespeichert sein, auf dem CKAN installiert ist. Allerdings bietet sich dies natürlich an.

2. Nun muss die URL zu der hinterlegten Lizenzendatei in CKAN konfiguriert werden. Dies erfolgt über den Eintrag "licenses_group_url" der CKAN-Konfigurationsdatei "production.ini":

```
licenses_group_url = [URL der Lizenzdatei]
```

Falls die Datei auf dem selben System liegt wie CKAN, kann auch eine lokale File-URL angegeben werden, also z.B.

```
licenses_group_url = file:///home/ckanopen/ckan/lib/default/src/ckan/ckan.json
```