_Auteur: David van Dorsten_\
_Datum: 10/7/2020_

### Concept:
Via IronPython can de HTML content van een Text Area opgehaald, aangepast en/of vervangen worden.
Een idee zou bijvoorbeeld kunnen zijn om n.a.v een trigger een stuk tekst in een Text Area te vervangen met een stuk tekst die IronPython genereerd.

### Benodigheden:

Importeer de volgende module.
```python
from Spotfire.Dxp.Application.Visuals import HtmlTextArea
```
`ta` is hier een variabele die aangemaakt moet worden en gekoppeld aan een Text Area op een pagina\
`vis` wordt geinitialiseerd als object waar de Spotfire Html Text Area aan verbonden is
```python
vis = ta.As[HtmlTextArea]()
```

### Voorbeelden:

Variabele `x` krijgt de Html inhoud als String en wordt geprint naar de console
```python
x = vis.HtmlContent
print(x)
# Print: "<h1>Hello world!</h1>"
```

Vervang de __volledige__ inhoud van de Text Area met nieuwe content via een String
```python
vis.HtmlContent = "<h1>Goodbye world!</h1>"
```

Plaats de content van een Text Area in variabele `x`, vervang een woord, en plaats het terug in de Text Area
```python
x = vis.HtmlContent
print(x)
# Print: "<h1>Hello world!</h1>"

x = x.replace("Hello", "Goodbye")
print(x)
# Print: "<h1>Goodbye world!</h1>"

vis.HtmlContent = x
```