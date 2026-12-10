# RDMP Epidemiologische Studien

Im Rahmen von NFDI4Health wurde ein Forschungsdatenmanagementplan für epidemiologische Forschung entwickelt, 
um Forschende bei der Planung ihrer Forschungsprojekte zu unterstützen. 

Die Vorlage „Forschungsdatenmanagementplan (RDMP) – Epidemiologische Studien“ wurde in Kooperation mit DMP4NFDI in RDMO implementiert. 
Der RDMP enthält Fragen zu den Bereichen Allgemeine Informationen, Datenbeschreibung und - formate, Sensible Daten, Nachnutzung und Speicherung 
und darf unter CC-BY NFDI4Health für eigene Bedürfnisse adaptiert werden.

Die Entwicklung wurde durch DMP4NFDI unterstützt. DMP4NFDI ist ein Basisdienst von Base4NFDI, gefördert durch die Deutsche Forschungsgemeinschaft (DFG) unter der Projektnummer 521453681.

## Dateien

*full_Epidemiological_Studies.xml* ist der gesamte Katalog samt Optionen und Bedingungen. 

*single_Epidemiological_Studies.xml* ist der Katalog ohne Optionen und Bedingungen. Diese finden sich separat in den jeweiligen Dateien und sollten **vor** dem Katalog importiert werden.

## Import

Wenn Sie den kompletten (Full)-Export importieren möchten, sollten Sie folgende Reihenfolge beachten:
1. Import attributes_4health.xml
2. Import full_Epidemiological_Studies.xml

Wenn Sie alle einzelnen Elemente importieren möchten, sollten Sie folgende Reihenfolge beachten:
1. Import attributes_4health.xml
2. Import optionsets_4health.xml
3. Import conditions_4health.xml
4. Import single_Epidemiological_Studies.xml