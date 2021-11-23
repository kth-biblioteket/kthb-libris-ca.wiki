# About

The Alma cloud app _Libris holdings_ is developed by the *KTH Royal Institute Of Technology Library* and uses [the Libris API:s](https://github.com/libris/librisxl/blob/develop/rest/API_sv.md). Libris is the Swedish national union catalog.

For views with bibliographic information in Alma (search results list, individual records) the corresponding holdings from Libris is searched for and displayed in the cloud app.

Since the search is done in Libris, it is primarily searches for *Physical titles* and *Physical items* that yields results. Of course, _All titles_ searches also work well, but may give quite a few *No Libris ID found in Alma record* messages since electronic materials are included in the search.

To be able to use _Libris holdings_, Cloud apps need to be activated in Alma by a systems administrator and the app itself must be configured as shown below.

## How to use

In Alma, click the Alma Cloud apps icon, then click _Libris holdings_. The first time you use the app, you need to search for it under the _Available apps_ tab and then click *Install*. After this the app will be available under the *Installed apps* tab.

Click on the pin-icon for the Cloud app window to be visible continuously when you work in Alma. This setting needs to be done for each new session.

[Read more about Cloud apps at Ex Libris](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/050Administration/050Configuring_General_Alma_Functions/Configuring_Cloud_Apps)

![Active app](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/activate_app.png)

## Links to Libris
For each result from Libris, a link to the bibliographic record is displayed as the title and there is also a link to the holdings record below the Library code (Sigel):

![Links to Libris cataloguing](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/holding_links.png)

## Subfields from holdings records
From the Libris holdings records the following subfields are retrieved and displayed:

* 852 #c
* 852 #h
* 852 #i
* 852 #j
* 852 #l
* 852 #t
* 866 #a
* 866 #z

_Examples of subfields from holdings records in Libris:_

![Subfields for holdings in Libris](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/holding_details.png)

## Remove holdings from Libris
We are investigating whether it is possible to get a function for removing holdings information in Libris directly from the app. This functionality is not yet in place.

## The new Metadata Editor
Please note that Cloud app support is lacking for the new Metadata Editor in Alma. The app "loses contact" with the contents of the displayed record. According to Ex Libris, improved support for cloud apps in the new metadata editor is on the road map and planned for future releases.

In most cases, you can still see holdings from Libris for the current record in the cloud app. E.g. if a results list remains in the cloud app from the  previous search, verify that you are viewing the correct record by comparing the ID in the Alma record's 035 field and the ID displayed in the app at *Holdings for ID XXXXXXX*.

The old editor is still available in at least until May release.

## Configuration
You need to be _General systems administrator_ to configure the app.

To configure:
* Click on the dots items to display the menu.
* Click the wrench icon.
* Add information as below.
* Click _Save_.

[Click the wrench to configure] (https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/configure_app.png)

### Library code (Sigel)
Click _Add Sigel_ and add your library's code.

Note that holdings from Libris are _only_ searched for Library codes that have been added. If holdings are available in Libris, but _configured_ codes (sigel) have no holdings then the message _No holdings were found for the configured seals_ is displayed.

Update 2021-11-23: Now also the Library code in Alma is needed for each sigel! The possibility to edit single sigelitems is now available.

### Libris URL
Enter https://libris.kb.se (or for Libris test environment https://libris-qa.kb.se/)

### Proxy URL
Proxy URL is not currently in use and is left blank. This may be used in a future version.

## Matching
Matching against Libris is done as follows:

* In the first place: If prefix (LIBRIS) or (SE-LIBR) is in 035, this ID is checked as Libris ID.
* In the alternative: If there is a prefix (LibrisIII) or if there is an unspecified ID in 035 (i.e. an ID that does not have a prefix), it is checked as LibrisIII.

## Error messages
See also above how matching against Libris is done.

** No holdings were found for the configured seals **

No holdings in Libris found for current ID. Note that only configured codes/sigel are checked.

** No Libris ID found in Alma record **

No 035 at all or no Libris / LibrisIII ID is found in 035. The error message is common when searching for _All titles_ because electronic material usually lacks the corresponding Libris ID.

** No match for the ID from the Alma record **

No results in Libris for current ID. The most common reason for printed material searches is probably that the undefined ID:s in 035 is checked since some libraries have LibrisIII in that way, and since other IDs may also appear unspecified in 035, such an ID does not always give a result.