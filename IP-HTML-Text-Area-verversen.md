_Auteur: David van Dorsten_\
_Datum: 10/7/2020_

### Concept:
In sommige situaties is het handig om na een trigger (bijvoorbeeld een Document Property die veranderd) een Text Area te verversen.
Bijvoorbeeld als een Javascript opnieuw uitgevoerd moet worden wanneer een Document Property veranderd.

Geinspireerd door een [post op het Tibco forum](https://community.tibco.com/questions/there-way-trigger-javascript-function-ironpython)

In plaats van steeds weer een spatie aan de html content toe te voegen (je content blijft maar groeien met een spatie) update ik hier een
html comment (niet zichtbaar dus) met een nieuwe datum/tijd.

### Hoe het werkt:
Het script gaat opzoek naar de String `<!-- Script triggered on: ` en vervangt de volledige comment met bijvoorbeeld
```html
<!-- Script triggered on: 2020-07-10 14:53:57.137000 --> 
```
Wanneer de html comment nog niet aanwezig is (bijvoorbeeld bij eerste gebruik) plaatst het script aan het einde van de textarea de benodigde comment. Het is dus vrij bulletproof te gebruiken.

### Volledige code:
`ta` word als variabele gebruikt om aan een Text Area te koppelen
```python
from Spotfire.Dxp.Application.Visuals import HtmlTextArea
import datetime

'''
Auteur: David van Dorsten

This script will search for the pattern "<!-- Script triggered on:" and replace it with the current DateTime

This has the effect of refreshing the html content.
Can be used to retrigger Javascript code that resides in a textarea
(when a document property changes for instance)
'''

# Get html content from text area (variable ta)
vis = ta.As[HtmlTextArea]()
htmlContent = vis.HtmlContent

# Search for starting position ot pattern
sStart = vis.HtmlContent.find("<!-- Script triggered on:")
# If pattern isn't found, add placeholder pattern and search again
if sStart == -1:
	htmlContent = htmlContent + "<!-- Script triggered on: xxxx-xx-xx xx:xx:xx.xxxxxx -->"
	sStart = htmlContent.find("<!-- Script triggered on:")
# Then just add 56 to the starting position
sEnd = sStart + 56
# Current Strint pattern
currentString = htmlContent[sStart:sEnd]

# Create new String pattern
updateTime = str(datetime.datetime.now())
newString = "<!-- Script triggered on: " + updateTime  + " -->"

# Replace the content
htmlContent = htmlContent.replace(currentString, newString)

# Refresh html content
vis.HtmlContent = htmlContent
```

### Overige links
[IronPython Text Area](https://github.com/cs-splva/Reference/wiki/IP-HTML-Text-Area)