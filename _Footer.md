# **Desk research Progressive enhancement**
## **Zoektermen:**
Progressive enhancement betekenis

Progressive enhancement frontend development

Progressive enhancement examples


## Bevindingen:
### Betekenis: 
Progressive enhancement is het proces dat je gebruikt bij het coderen van een website. Dit proces bestaat uit verschillende fases waarbij er steeds meer word toegevoegd aan een website.
Werking: Progressive enhancement begint bij “cutting the mustard”, in deze fase word de basiservaring van alle browsers in elkaar gezet met HTML en een beetje CSS. Doormiddel van feature detection maak je dan onderscheid tussen de nieuwe en verouderde browsers. Wanneer de browsers de test doorstaan, wordt de javascript ingeladen en word de “enhanced” tag binnen de css toegevoegd.

In plaats van een complete webpagina maken we nu gebruik van een systeem van componenten, we voegen aan deze componenten enhancements toe op basis van de features die door de browser worden ondersteund.
## Voorbeelden:
_var supportsOpacity = typeof document.body.style.opacity === 'string';_

_if (supportsOpacity) {_
    _// enhance the component_
_}_

In deze code word er gecontroleerd of de browser gebruik maakt van de opacity property, wanneer dit wel het geval is zal hij de enhanced css tag toevoegen aan de css en zal het component veranderen.
## Bronnen:
Veroude, S. (2015, 18 mei). Ontwikkelen met progressive enhancement. Geraadpleegd op 7 mei 2020, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement
