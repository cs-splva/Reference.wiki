_Auteur: David van Dorsten_\
_Datum: 10/7/2020_

### Concept:
Met een Data Function kan een Document Property gevuld worden op basis van welke marking op dit moment actief is.

Als input voor de Data Function kun je een tabel gebruiken waarop een marking actief is.\
Met de R functie `nrow()` kun je zien of de tabel niet gemarkeerd is: `nrow(tabel) = 0` of dat de markering actief is: `nrow(tabel) > 0`

### R:
2 input variabelen `inputM1` & `inputM2`, beide gevoed door een tabel, gelimiteerd door een andere marking.\
1 output variabele `output`, gekoppeld aan een Document Property met een String value
```R
M1 <- nrow(inputM1)
M2 <- nrow(inputM2)


if ((M1 > 0) & (M2 == 0)) {
	output <- "Marking 1"
	} else if ((M1 > 0) & (M2 > 0)) {
	output <- "Marking 2"
	} else {
	output <- "No Marking"
}
```
De Data Function plaatst de String `Marking 1`, `Marking 2`, of `No Marking`, in de Document Property\
op basis van de filtering.

### Parameters:
2 dingen zijn van belang bij de parameters.\
Zorg dat `Refresh function automatically` aangevinked is zodat de functie update wanneer er markering wijzigingen zijn.\
Zorg dat de input tabellen gelimiteerd zijn door een Marking die je propbeerd te detecteren.

![Parameter Settings Data Function](https://github.com/cs-splva/cs-splva.github.io/blob/master/static/wiki/DF_Marking.PNG)