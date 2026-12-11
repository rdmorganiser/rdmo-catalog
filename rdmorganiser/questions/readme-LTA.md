# Long-term availability

## General
Long-term availability (LTA) refers to the systematic preservation of research data to ensure that it remains accessible, usable, and understandable for periods extending beyond the standard 10-year retention period in accordance with good scientific practice. It is an essential part of research data management, as it supports the reproducibility and verifiability of research findings, enables the reuse of valuable datasets for future research, and helps prevent the loss of scientific knowledge. By ensuring the integrity, accessibility, and long-term comprehensibility of research data, LTA contributes to sustainable and responsible research practices.

This catalogue supports researchers and data curators in the process of preparing a dataset for the ingestion into an LTA system.

This RDMO catalogue was mainly developed by the [Research Data Service of TU Dortmund](https://fdm.tu-dortmund.de/) in 2025/2026. Main developers were Kathrin Höhner and Bernd Zey. Contributions were made by the RDMO community during the RDMO hackathon in Dortmund (08/2025), Olaf Kletke (Research Data Service, TU Dortmund), Sonja Hendriks (Research Data Services, University of Duisburg-Essen) as well as by the University Alliance Ruhr DMP group.

The catalogue is available under the CC0 license (https://creativecommons.org/share-your-work/public-domain/cc0/).

# Dependencies and Installation
This catalogue uses many core elements from RDMO. Therefore, all elements from the [domain](/rdmorganiser/domain/attributes.xml), [questions](/rdmorganiser/questions/questions-rdmo.xml), [conditions](/rdmorganiser/conditions/conditions.xml), and [options](/rdmorganiser/options/optionsets.xml) must be installed in advance. The respective order is documented in the [generic Readme file of the RDMO content](/README.md) and must be observed.

We recommend installing the RDMO core first and afterwards, the LTA catalog [questions-lta.xml](/rdmorganiser/questions/questions-lta.xml) can be imported.

In case you don't want to install the RDMO core (only in this case!) you can use the [full xml](/rdmorganiser/questions/questions-lta-fullexport.xml) which additionally contains all core elements.

This catalogue introduces 15 new attributes, 2 optionsets, and 3 conditions to the RDMO domain/core.  For all new attributes the parent attribute is https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta.

### New attributes:
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/ 
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/purpose
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/properties
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/migration_yes_no
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/migration_formats
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/migration_process
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/migration_original
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/system
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/origin
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/license
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/publication_yes_no
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/documentation_reuse
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/parts_with_sensitive_data
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/legal_basis
https://rdmorganiser.github.io/terms/domain/project/dataset/preservation/lta/consent_archiving

### New Optionsets
https://rdmorganiser.github.io/terms/options/lta/reasons
https://rdmorganiser.github.io/terms/options/lta/sensitive_data

### New Conditions
https://rdmorganiser.github.io/terms/conditions/lta/migration_yes
https://rdmorganiser.github.io/terms/conditions/lta/publication_yes
https://rdmorganiser.github.io/terms/conditions/lta/personal_data_yes


# Feedback, discussion, future developtment
We are happy to receive feedback and to improve the catalogue in the future: fdm@tu-dortmund.de
