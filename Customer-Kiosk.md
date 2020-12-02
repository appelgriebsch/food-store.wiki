### Scenario

Current self-service terminals in the retail market - e.g. those ones from Payback or Deutschland-Card, are limited to basic customer loyalty functionality like identifying by customer card, checking your accumulated bonus points and exchange points into vouchers for your next shopping trip.

These basic functionality of a customer loyalty terminal will not satisfy a new generation of buyers that are always online and always connected with friends in the social networks with their smartphone(s). Therefore we would like to extend the customer loyalty terminal in this Wincor World 2014 showcase to address those new generation of buyers and get them emotionally connected to the retailer. 

First of all the self-service terminal should be able to read the shopping list from the customer's smartphone and provide the local information like product information, availability, price, promotion, ... . When scanning the QR code from the customer's smartphone it will also get basic customer information and if available his connected social network profiles. If connected to Facebook, Google+ or Twitter the customer is able to share his current location when entering the store or promote the current offers from the store to his friends. Last-but-not-least he could choose one of the pre-defined messages and send those to a group of contacts in the social network - e.g. for announcing a private event or party. Any of those social interactions will grant the customer additional "social coins" that will be booked onto his account and can be used later for getting an additional discount / benefits.

**optional features**

1. in addition to the items on the shopping list of the customer the terminal will also display items that might be of interest based on the sales history of all customers (cross-selling)
1. in addition to the items on the shopping list of the customer the terminal will also display items that has been bought or advertised by one of his / her friends on the social networks
1. if an item is not available in the local store the system will offer to order it online and have it shipped to the customers home address
1. "social coins" can be used to get a voucher for Google Play Store or Apple App Store

### Mockups

![Startup Screen](kiosk_entry_page.png "Startup Screen")
![Welcome Screen](kiosk_welcome_page.png "Welcome Screen")
![Sharing Screen](kiosk_social_networks.png "Sharing Screen")

### HW/SW specs

The Beetle Fusion Kiosk terminal has the following HW specs:

* 19" TFT display w/ infrarot touch technology
* Intel Celeron Dual Core T3100 w/ 1.9GHz
* 2 GB RAM
* xx GB HDD
* Proximity Sensor
* 2D barcode scanner
* **OS**: Windows PosReady

The kiosk application is an web-based application that will be started w/ system startup automatically. The server-side components will be hosted on the [server system](Server System.md). The kiosk application communicates w/ the server via a REST API.

### Open Points

* access local hardware like scanner & proximity sensor from web-app
* detailed screen layouts for kiosk application
* detailed description of REST API on server
* mockup data for customers, items and social network profiles