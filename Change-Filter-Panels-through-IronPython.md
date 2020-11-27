_Auteur: Thijs Daniels_\
_Datum: 20/11/2020_

### Concept:
Wanneer je verschillende filtering schemes gebruikt om zo een aantal doorsnedes van je data te laten zien, is het slim 
om één filtering scheme te hebben die je door middel van een document property en IronPython laat veranderen. Hierdoor 
hoeft de gebruiker niet zelf een filtering scheme samen te stellen en blijft de ontwikkelaar in controle wat er 
gezien wordt. 

### Hoe het werkt:
Het concept werkt door middel van twee verschillende IronPython functies die fungeren als een tweetrapsraket. De eerste 
functie, **changeFilterPanel**, zorgt er voor dat de juiste filtering scheme op de jusite pagina aanwezig is. De tweede 
funcie, **clickCheckboxes**, gaat vervolgens op zoek naar de te filteren kolommen en klikt de juiste filtering aan.

De functies worden hieronder individueel verder uitlegd. 

### changeFilterPanel
De functie changeFilterPanel dient als eerste opgeroepen te worden en gebruikt als input variabelen de naam van de pagina
waar de filtering scheme van toepassing is (page) en de filtering scheme zelf (filter). Wanneer de functie opnieuw wordt 
aangeroepen, zullen alle actieve filters gereset worden zodat er weer met een schone lei gefilterd kan worden. 

```python
def changeFilterPanel(page, filter):
	page_list = []
	for p in Document.Pages:
		page_list.append(p)

	for p in range(0, len(page_list)):
		if Document.Pages[p].Title == page: # Change Page Filter only of Desired Page 
			panels=Document.Pages[p].Panels
			(found, filterPanel) = panels.TryGetPanel [FilterPanel]()
			for fs in Document.FilteringSchemes:
				filteringSelection = fs.FilteringSelectionReference
				if filteringSelection.Name == filter: # Insert Filter Name from Library
					filterPanel.FilteringSchemeReference = fs
					fs.ResetAllFilters()
```

### clickCheckboxes
Het tweede gedeelte van het script focust zich op het 'aanklikken' van de verschillende checkboxes om zo een 
filtering scheme te creëren. De functie clickCheckboxes heeft vijf input variablen: filter, filterTable, checkboxes, selections, uncheck.
filterPanel is de filtering scheme die gebruikt dient te worden, filterTable is de Data Table die gefilterd moet worden, checkboxes zijn
de kolomnamen van de Data Table die gefilterd moeten worden, selections zijn de waarden in de kolommen en uncheck is een boolean value 
om aan te geven of eerst alle waardes in de kolom uitevinkt moeten worden (True) of dat er een enkele waarde uitgevinkt moet worden (False).  

De functie clickCheckboxes dient als eerste opgeroepen te worden en gebruikt als input variabelen de naam van de pagina
waar de filtering scheme van toepassing is (page) en de filtering scheme zelf (filter). Wanneer de functie opnieuw wordt 
aangeroepen, zullen alle actieve filters gereset worden zodat er weer met een schone lei gefilterd kan worden. 


```python
def clickCheckboxes(filterPanel, filterTable, checkboxes, selections, uncheck):		
	dataTable =  Document.Data.Tables.Item[filterTable] # Assign filterTable as datatable to use 

	for fs in Document.FilteringSchemes:
		if fs.FilteringSelectionReference.Name == filterPanel: # Set filterPanel as active filterin scheme
			for i in range(0 ,len(checkboxes)):
				filt = fs.Item[dataTable].Item[dataTable.Columns.Item[checkboxes[i]]].As[CheckBoxFilter]()
				filt.IncludeEmpty = False # make sure to include the empty values
				if uncheck == True: # If uncheck = True, first uncheck all values and then re-select the desired selection
					filt.UncheckAll()
					for selection in selections[i]:
						filt.Check(selection)
				else: # If uncheck = False, only uncheck the desired selection
					for selection in selections[i]:
						filt.Uncheck(selection)	
```


### Volledige code:
**download** wordt als document property gebruikt om de verschillende filterings te triggeren.

```python
from Spotfire.Dxp.Application.Visuals import *
from Spotfire.Dxp.Application.Filters import *

'''
Auteur: Thijs Daniels

This script allows the user to pre-define a set of filter selections for a filtering scheme that are triggered 
based upon a document property.

It can be used to minimize the number of filtering schemes 
while displaying tables with different filtering properties.
'''

def changeFilterPanel(page, filter):
	page_list = []
	for p in Document.Pages:
		page_list.append(p)

	for p in range(0, len(page_list)):
		if Document.Pages[p].Title == page: # Change Page Filter only of Desired Page 
			panels=Document.Pages[p].Panels
			(found, filterPanel) = panels.TryGetPanel [FilterPanel]()
			for fs in Document.FilteringSchemes:
				filteringSelection = fs.FilteringSelectionReference
				if filteringSelection.Name == filter: # Insert Filter Name from Library
					filterPanel.FilteringSchemeReference = fs
					fs.ResetAllFilters()

def clickCheckboxes(filterPanel, filterTable, checkboxes, selections, uncheck):		
	dataTable =  Document.Data.Tables.Item[filterTable]

	for fs in Document.FilteringSchemes:
		if fs.FilteringSelectionReference.Name == filterPanel:
			for i in range(0 ,len(checkboxes)):
				filt = fs.Item[dataTable].Item[dataTable.Columns.Item[checkboxes[i]]].As[CheckBoxFilter]()
				filt.IncludeEmpty = False # make sure to include the empty values
				if uncheck == True:
					filt.UncheckAll()
					for selection in selections[i]:
						filt.Check(selection)
				else:
					for selection in selections[i]:
						filt.Uncheck(selection)	


if download == 'download1':
	changeFilterPanel(page = 'Downloads', 
		          filter = 'downloads')

	 clickCheckboxes(filterPanel = 'downloads',
			 filterTable = 'TPFF_Lookup', 
			 checkboxes = ['OPERATIONEEL', 'CI_100pct_N'], 
			 selections = [['Y'], [True]], 
			 uncheck = True)

elif download == 'download2':
	changeFilterPanel(page = 'Downloads', 
		          filter = 'downloads')

	clickCheckboxes(filterPanel = 'downloads',
			filterTable = 'TPFF_Lookup', 
			checkboxes = [['OPERATIONEEL', 'CI_100pct_N']}, 
			selections = [['N'], [False]], 
			uncheck = True)

	clickCheckboxes(filterPanel = 'downloads',
			filterTable = 'TabelTREF', 
  			checkboxes = ['CI'], 
			selections = ['N'], 
			uncheck = False)

elif download == 'download3':
	changeFilterPanel(page = 'Downloads', 
		          filter = 'downloads')

	clickCheckboxes(filterPanel = 'downloads',
			filterTable = 'CODENR_Lookup', 
			checkboxes = ['CI_100pct_N', 'AUACCL_Matrix'], 
			selections = [[True], [True]], 
			uncheck = True)

	clickCheckboxes(filterPanel = 'downloads',
			filterTable = 'TabelAUACCL', 
			checkboxes = ['Substatus'], 
			selections = [['#', '*']], 
			uncheck = False)

```
