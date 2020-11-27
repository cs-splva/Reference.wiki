_Auteur: Thijs Daniels_\
_Datum: 27/11/2020_

### Concept:
Het kan voorkomen dat je op een pagina verschillende concepten wil laten zien, maar dat een bepaalde visualisatie 
type niet het gewenste concept kan overbrengen. Bijvoorbeeld wanneer je iets hebt uitgebeeld in een barchart, 
maar dat je het andere concept graag in een linechart wil visualiseren. Om dit te kunnen doen, kan je door middel 
van IronPython visualisatietypes veranderen. Hierdoor kan je verschillende pagina's onderbrengen in een pagina die 
veranderd door middel van een combinatie van buttons en IronPython.  

### Hoe het werkt:
Het concept werkt door middel van een ingebouwde IronPython variable die **VisualTypeIdentifiers** heet die moet 
worden toegewen aan een eerder gecreerde variable myVis.TypeId. Deze variable zorgt er voor dat de juiste visualisatie
type kan worden toegewezen en daardoor mee kan veranderen naar een ander soort. Alle verschillende soorten visualissatie
types kunnen worden gevonden op de [volgende pagina](https://docs.tibco.com/pub/doc_remote/spotfire/7.9.0/TIB_sfire-analyst_7.9.0_api/html/T_Spotfire_Dxp_Application_Visuals_VisualTypeIdentifiers.htm) van Spotfire.


### Volledige code:
**button** wordt als document property gebruikt om de visualisaties van type te doen veranderen.

```python
from Spotfire.Dxp.Application.Visuals import *
from Spotfire.Dxp.Data import *
from Spotfire.Dxp.Data.Formatters import NumberFormatter, NumberFormatCategory
from Spotfire.Dxp.Application.Visuals.Miniatures import * 

'''
Auteur: Thijs Daniels

This script is an example how to use buttons to differentiate between visualization types.
The script below is an example that differentiates between a Graphical Table and KPI cards. 
'''

if button == 'PR':

	### Graphical Table ###

	# Declare Visual Type 
	myVis.TypeId = VisualTypeIdentifiers.GraphicalTable
	myGT = myVis.As[GraphicalTable]()

	# Add DataTable and set limits
	newTable = Document.Data.Tables.Item['Tav_individuals']
	myGT.Data.DataTableReference = newTable

	myGT.Data.WhereClauseExpression = "[threshold_exceded] = True"

	# 1. Change the axis expression
	myGT.RowAxis.Expression = "<[STATUS]>"

	# Remove all columns:
	for c in myGT.Columns:
		myGT.Columns.Remove(c)

	# Add Count column
	(status,Count) = myGT.Columns.AddNew[CalculatedValueMiniatureVisualization]()
	Count.AutoConfigure()
	Count.Title = 'Count'
	Count.ValueAxis.Expression = "Count([days_exceded_threshold])"

	# Add Min column
	(status,Min) = myGT.Columns.AddNew[CalculatedValueMiniatureVisualization]()
	Min.AutoConfigure()
	Min.Title = 'Min'
	Min.ValueAxis.Expression = "Min([days_exceded_threshold])"

	# Add Max column
	(status,Max) = myGT.Columns.AddNew[CalculatedValueMiniatureVisualization]()
	Max.AutoConfigure()
	Max.Title = 'Max'
	Max.ValueAxis.Expression = "Max([days_exceded_threshold])"

	# Add Median column
	(status,Median) = myGT.Columns.AddNew[CalculatedValueMiniatureVisualization]()
	Median.AutoConfigure()
	Median.Title = 'Median'
	Median.ValueAxis.Expression = "Median([days_exceded_threshold])"

	# Add Value column
	(status,Value) = myGT.Columns.AddNew[CalculatedValueMiniatureVisualization]()
	Value.AutoConfigure()
	Value.Title = 'Total Value'
	Value.ValueAxis.Expression = "Sum([price/qty])"

	NumberFormatter = DataType.Real.CreateLocalizedFormatter() # Create a new formatter object
	NumberFormatter.Category = NumberFormatCategory.Currency  # Set number category to 'General'
	NumberFormatter.DecimalDigits = 2  # Set decimal places to 0
	NumberFormatter.GroupSeparatorEnabled = True
	Value.ValueAxis.Formatting.RealFormatter = NumberFormatter # Apply formatter to calculated field

else:
		
	### KPI Cards Impurity ### 

	# Declare Visual Type 
	myVis.TypeId = VisualTypeIdentifiers.KpiChart
	kpi = myVis.As[KpiChart]()
		
	# Configure the KPI chart.
	myKPI = kpi.KpiCollection.Clear()
	myKPI = kpi.KpiCollection.AddNew()
	myKPI.Title = "Impurity per Reason"
	myKPI = myKPI.Visualization

	# Add DataTable and set limits
	newTable = Document.Data.Tables.Item['Tav_individuals']
	myKPI.Data.DataTableReference = newTable

	# Add marking
	newMarking = Document.Data.Markings["(Potential Risks) Graphical-Table"]
	myKPI.Data.MarkingReference = newMarking

	myKPI.Data.WhereClauseExpression = "[IMPURITY] = True"
		
	# Set up the axes
	myKPI.YAxis.Expression = "count() as [Individuals]"
	myKPI.TileAxis.Expression = "<[reason]>"
	myKPI.ColorAxis.Expression = "THEN [Y.FinalValue]"

```