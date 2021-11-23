# Om appen
Cloud appen _Libris holdings_ har utvecklats av KTH:s bibliotek och använder [Libris api:er](https://github.com/libris/librisxl/blob/develop/rest/API_sv.md).

För vyer med bibliografisk information i Alma (träfflista, enskilda poster) söks och visas motsvarande bestånd från Libris.

Eftersom sökningen görs mot Libris är det framförallt sökning på _Physical titles_ och _Physical items_ som ger träffar. _All titles_ går förstås också bra, men ger förmodligen rätt många _No Libris ID found in Alma record_ eftersom elektroniskt material inkluderas.

Notera att vid sökning på _Physical items_ visas f.n en träff per bibliografisk post från Libris, alltså inte en post för varje exemplar i listan i Alma.

För att kunna använda _Libris holdings_ behöver Cloud apps vara aktiverat i Alma av systemadministratör och själva appen ska vara konfigurerad enligt nedan.

## Använda appen
Klicka på symbolen för _Cloud apps_ i Alma och klicka sedan på _Libris holdings_. Första gången du använder appen behöver du söka fram den under _Available apps_ och klicka på _install_. Efter det finns den tillgänglig under _Installed apps_.

Klicka på häftstiftsikonen så visas Cloud app-fönstret kontinuerligt. Denna inställning behöver göras om vid ny session.

[Läs mer om Cloud apps hos Ex Libris](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/050Administration/050Configuring_General_Alma_Functions/Configuring_Cloud_Apps)

![Aktivera app](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/activate_app.png)

## Länkar till Libris
För varje träff från Libris i appen visas länk till den bibliografiska posten som rubrik och länk till bestånd under aktuellt sigel:

![Länkar till Libris katalogisering ](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/holding_links.png)

## Delfält från beståndsposten
För närvarande hämtas och visas information från följande delfält från beståndsposten i Libris:

* 852 #c
* 852 #h
* 852 #i
* 852 #j
* 852 #l
* 852 #t
* 866 #a
* 866 #z

Läs mer om [Libris beståndsregistrering](https://libris.kb.se/katalogisering/help/workflow-holding)

_Exempel på delfält från beståndsposter i Libris:_

![Delfält från beståndsposter i Libris](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/holding_details.png)

## Ta bort från Libris
Vi undersöker om det går att få in funktion för att gallra bestånd i Libris direkt från beståndsinformationen i appen. Denna funktionalitet finns ännu ej på plats.

## Nya Metadataeditorn
Notera att Cloud app-stödet är bristande i den nya Metadataeditorn i Alma. Appen "förlorar kontakten" med innehållet i poster som visas. Förbättrat stöd finns enligt Ex Libris i road map och är planerat för framtida release.

I de flesta fall kan du ändå se bestånd från Libris för aktuell post i cloud appen, t.ex. om en träfflista ligger kvar sedan en tidigare sökning. Verifiera att du tittar på rätt post genom att jämföra ID i postens 035-fält och det ID som visas i appen vid _Holdings for ID XXXXXXX_.

Den gamla editorn kommer finnas kvar åtminstone fram t.o.m. maj-releasen av Alma.

## Konfiguration 
Du behöver vara _General systems administrator_ för att konfigurera appen.

För att konfigurera:
* Klicka på de tre punkterna för att visa menyn.
* Klicka på skiftnyckeln.
* Lägg till information enligt nedan.
* Klicka på _Save_.

![Klicka på skiftnyckeln för att konfigurera](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/configure_app.png)

### Sigel
Klicka på _Add sigel_ och lägg till ditt biblioteks sigler.

Notera att bestånd från Libris _endast_ söks för de sigler som har lagts in. Om träff finns i Libris, men _konfigurerade_ sigel inte har något bestånd visas _No holdings were found for the configured sigels_.

Uppdatering 2021-11-23: Ändringar gör att även Library code i Alma behöver läggas in! Möjlighet att redigera varje sigelpost är nu tillgängligt.

### Libris URL
Ange https://libris.kb.se (eller för Libris testmiljö https://libris-qa.kb.se/)

### Proxy URL
Proxy URL används inte för tillfället och lämnas tomt. Detta kan komma att användas i en framtida version.

## Matchning
Matchning mot Libris görs på följande sätt: 

* I första hand: Om prefix (LIBRIS) eller (SE-LIBR) finns i 035 så kollas detta ID som Libris-ID.
* I andra hand: Om prefix (LibrisIII) finns eller om det finns ett ospecificerat ID i 035 (d.v.s. ett ID som saknar prefix), så kollas det som LibrisIII.

## Felmeddelanden 
Se även ovan hur matchning mot Libris görs.

**No holdings were found for the configured sigels**

Inget bestånd i Libris hittas för aktuellt ID. Notera att endast konfigurerade sigler kollas.

**No Libris ID found in Alma record**

Inget 035 alls eller inget Libris/LibrisIII-ID hittas i 035. Felmeddelandet är vanligt vid sökning på _All titles_ eftersom elektroniskt material oftast saknar motsvarande Libris ID.

**No match for the ID from the Alma record**

Ingen träff i Libris för aktuellt ID. Vanligaste orsaken vid sökning av tryckt material är nog att odefinierade ID:n i 035 kollas då vissa bibliotek har LibrisIII på det viset, men eftersom andra ID:n kan förekomma ospecificerade i 035 ger ett sådant ID inte alltid träff.