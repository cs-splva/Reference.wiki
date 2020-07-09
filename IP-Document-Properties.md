# Document Properties met IronPython
_Auteur: David van Dorsten_\
_Datum: 9/7/2020_

### Concept:
Met IronPython kunnen Spotfire Document Properties opgehaald worden om iets mee te doen in Python, of gevuld worden met een resultaat uit Python

### Voorbeelden:
#### Ophalen van een Document Property
Hier wordt variabele x geinitialiseerd met de waarde uit een Document Property
```python
x = Document.Properties["naamVanDocumentProperty"]
```

#### Vullen van een Document Property
Hier wordt een Document Property aangepast naar de string "myvalue"
```python
Document.Properties["naamVanDocumentProperty"] = "myvalue"
```