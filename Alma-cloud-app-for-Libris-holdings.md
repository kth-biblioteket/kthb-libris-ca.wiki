# About

The cloud app _Libris holdings_ is developed by the *KTH Royal Institute Of Technology Library* and uses [the Libris API:s](https://github.com/libris/librisxl/blob/develop/rest/API_sv.md). Libris is the Swedish national union catalogue.

For views with bibliographic information in Alma (search results list, individual records), the corresponding holdings from Libris is searched for and displayed in the cloud app.

Since the search is done in Libris, it is primarily searches for *Physical titles* and *Physical items* that yields results. Of course, _All titles_ searches also work well, but may give quite a few *No Libris ID found in Alma record* messages since electronic materials are included in the search.

To be able to use _Libris holdings_, Cloud apps need to be activated in Alma by a systems administrator and the app itself must be configured as shown below.

## How to use

In Alma, click the Alma Cloud apps icon, then click _Libris holdings_. The first time you use the app, you need to search for it under the _Available apps_ tab and then click *Install*. After this the app will be available under the *Installed apps* tab.

Click on the pin-icon for the Cloud app window to be visible continuously when you work in Alma. This setting needs to be done for each new session.

[Read more about Cloud apps at Ex Libris](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/050Administration/050Configuring_General_Alma_Functions/Configuring_Cloud_Apps)

![Aktivera app](https://raw.githubusercontent.com/kth-biblioteket/kthb-libris-ca/main/cloudapp/src/assets/activate_app.png)

## Links
For each result from Libris, a link to the bibliographic record is displayed as the title and there are also a link to the holdings record below the Library code.
![](https://github.com/kth-biblioteket/kthb-libris-ca/blob/main/cloudapp/src/assets/help_1.png)

## Subfields from holdings records
From the Libris holdings records the following subfields are retrieved and displayed:
* 852 #c
* 852 #h
* 852 #j
* 852 #l
* 852 #t
* 866 #a
* 866 #z

(https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/050Administration/050Configuring_General_Alma_Functions/Configuring_Cloud_Apps)

## The new Metadata Editor
Please note that Cloud app support is lacking for the new Metadata Editor in Alma. The app "loses contact" with the contents of the displayed record. According to Ex Libris, improved support for cloud apps in the new metadata editor is on the road map and planned for future releases.

In most cases, you can still see holdings from Libris for current record in the cloud app. E.g. if a results list remains in the cloud app from the  previous search, just verify that you are viewing the correct record by comparing the ID in the Alma record's 035 field and the ID displayed in the app at *Holdings for ID XXXXXXX*.