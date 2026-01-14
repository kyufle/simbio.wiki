
<img width="1461" height="698" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/f04a85d0-d2b4-435a-ae9e-e4b4de904ce1" />

# Descripció de la Base de Dades

En la creació d'aquesta base de dades es pot observar que hi ha diferents taules, entre les quals trobem:

* User: on es guarda tota la informació sobre l'usuari.

* Message: on s'emmagatzema tota la informació dels missatges entre usuaris.

* Project_like: on es registren els "m'agrada" que els usuaris donen als projectes d'altres usuaris.

* Project: on es registren tots els projectes que creen els usuaris.

*  Tag: on s'emmagatzemen totes les etiquetes dels graus mitjans i superiors, així com les seves famílies professionals.

*  Project_tags: on es guarda la informació quan l'usuari vol posar etiquetes en el projecte.

*  Project_tags_partner: per saber que l'usuari té un projecte semblant o amb els mateixos tags que el teu.

## Relació entre les taules:

* User amb si mateix (N:M): ja que hi pot haver registres de missatges amb molts usuaris.

* User - Project (1:N): un usuari pot tenir molts projectes. D'aquesta relació també en neix una altra, que és l'acció de donar "m'agrada" a un projecte; per això, molts usuaris poden donar "m'agrada" a diferents projectes (N:M).

* Project - Tag: D'aquesta interacció sorgeixen dues relacions addicionals:

* L'usuari que crea el projecte pot afegir-hi etiquetes; és una relació N:M, ja que molts projectes poden tenir diversos tags.

* El "partner" o els projectes que poden aparèixer al feed és Project_tags_partner. És la mateixa relació en els diferents projectes que es poden trobar: tots poden arribar a tenir un o diversos tags.

Tag amb si mateix (1:N): El tag pot generar tant les famílies professionals com els mateixos cicles. És a dir, primer es crea la família i, després, quan es crea el cicle, se li assigna la família creada anteriorment. Per això és 1:N, perquè una família té diversos cicles.