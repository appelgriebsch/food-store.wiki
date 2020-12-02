### Scenario

Currently there is a trend showing up in the retail world: more and more customers are looking for healthy food! To provide better service to the customer it is planned to show a self-service terminal on Wincor World 2014 that allows the consumer to browse through and check for high quality recipes in the store. These recipes can be configured to the expected number of people in the detail screen, which will also show the ingredients and step-by-step instructions. Based on an QR code that gets generated on user demand the consumer can transfer the recipe with its ingredients and instructions to the companion application on his / her smartphone.

During the idle mode of the kiosk the system will show and animate different recipes that are available to attract the people standing nearby. In operation mode the kiosk is handled by gestures, which allows to navigate the system w/o having to touch the screen. This is quite important as most of the touch screens will have a lot of bacteria on them after a while, which is not expected on a kiosk for organic food.

**optional features**

1. recipes are grouped into categories - e.g. starter, main, dessert or based on local or seasonal settings
1. the kiosk system shows matching dishes based on the current main dish selection  

### Mockups

![Welcome Page](polytouch_entry_page.png "Welcome Page")
![Recipe Page](polytouch_recipe_page.png "Recipe Page")

### HW/SW specs

The PolyTouch kiosk has the following HW specs:

* 22" Full-HD multi-touch display (1920x1080)
* Intel Core i7-3770S CPU w/ 3.1 GHz
* Intel HD4000 graphics unit
* 4 GB RAM
* 120 GB SSD
* 1GB LAN, WLAN
* 2D barcode scanner
* RFID / NFC module
* **OS**: Windows 7

The kiosk application is an web-based application that will be started w/ system startup automatically. The server-side components will be hosted on the [server system](Server System.md). The kiosk application communicates w/ the server via a REST API.

### Open Points

* detailed screen layouts for kiosk application
* detailed description of REST API on server
* mockup data for recipes
* real-world recipes from famous chef - e.g. Tim Maelzer, Jamie Oliver