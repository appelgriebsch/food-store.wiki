QR Codes created by the Kiosk (gesture-controlled Polytouch)
====

    { "i": "r7",                       // id of the recipe
      "p": "4"                         // number of persons
    }



WebSocket Scanner Handler (scans QR Codes created by the Mobile App)
====

Successful result:

    { "evt": "data",
      "data":
        { "u": "wincor",                       // user name
          "s": "Dinner"                        // name of the shopping list
        }
    }

Error result:

    { "evt": "error",
      "desc": "description of the error"
    }
