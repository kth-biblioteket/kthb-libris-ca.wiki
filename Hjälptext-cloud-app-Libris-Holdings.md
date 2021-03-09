# Om appen
Cloud appen _Libris holdings_ har utvecklats av KTH:s bibliotek och använder [Libris api:er](https://github.com/libris/librisxl/blob/develop/rest/API_sv.md).

## Funktion
För vyer med bibliografisk information i Alma (t.ex. träfflista, record view) söks och visas motsvarande bestånd från Libris.

Matchning mot Libris görs på följande sätt: 
* I första hand: Om prefix (LIBRIS) eller (SE-LIBR) finns i 035 så kollas detta ID som Libris-ID. 
* I andra hand: Om prefix (LibrisIII) finns eller om det finns ett ospecificerat ID i 035 (d.v.s. ett ID som saknar prefix), så kollas det som LibrisIII.

Följande delfält hämtas.
* 852 #c
* 852 #h
* 852 #j
* 852 #l
* XXX #x copyNumber
* 866 #a
* 866 #z

Läs mer om [Libris beståndsregistrering](https://libris.kb.se/katalogisering/help/workflow-holding)

Metadataeditor
Record view (MARC). Dvs "läsvyn" för MARC-post vid träfflista
Holdings: holdings-lista, record view MARC, metadata editor.
Item: item-lista och itempost.
Träfflista? Om vi kan visa för träfflista så behöver vi även visa titel från Libris.

Appen söker efter bestånd i Libris utifrån det Libris-ID som den hittar i MARC i Alma. Vanligen finns detta i 035 med prefix (LIBRIS) eller ()

De ID:n som används i sökningen är antingen LibrisID eller LibrisIII ID som det förekommer i MARC-posten (035). Om det inte finns något ID i 035 som kan identifieras

Notera att för den nya Metadata editorn är stödet för cloud apps bristande. Appen "förlorar kontakten" med innehållet i poster som visas i nya metadata editorn. Förbättrade stöd finns i framtida road map och planeras enligt Ex Libris för framtida release.

## Konfigurera Sigel
![Klicka på skiftnyckeln för att konfigurera sigel](https://kth.box.com/shared/static/3g9d4igdo2zgk0pg0fcrb3cs0i85slpc.png)

För att konfigurera Sigel:
* Klicka på de tre punkterna för att visa menyn
* Klicka på skiftnyckeln

Notera
* Du behöver vara _General systems administrator_ för att ändra sigel.
* Bestånd från Libris söks _endast_ för de sigler som lagts in.

## Felmeddelanden 

Se även ovan hur matchning mot Libris görs.

**No holdings were found for the configured sigels**
Inget bestånd i Libris hittas för aktuellt ID. Notera att endast konfigurerade sigler kollas.

**No Libris ID found in Alma record**
Inget 035 alls eller inget Libris/LibrisIII-ID hittas i 035.

*No match for the ID from the Alma record*
Ingen träff i Libris för aktuellt ID. Vanligaste orsaken är nog att odefinierade ID:n i 035 kollas eftersom vissa bibliotek har LibrisIII på det viset, men eftersom även andra ID:n kan förekomma ospecificerade i 035 ger ett sådant ID inte alltid träff.