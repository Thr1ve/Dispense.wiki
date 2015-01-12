This is a simple list of things we really should do with EACH change (As in, whenever you save a file...even if you aren't committing changes...) we make to be sure we have not broken anything else. These need to be moved to automated tests once we learn how.

####Dispense App

* Can I search for a product
* Can I request / receive a code
* Can I request / receive a code a second time without refreshing
* Does Tab cycle through filtered products and wrap to beginning correctly
* Does Shift+Tab cycle back through filtered products and wrap to end correctly
* Does Enter navigate to correct requestCode page
* Does Double-tap escape on requestCode and codeReceived pages correctly navigate to home search


####Dispense Manager

* Can I search for a product
* Can I view the current available codes for a product
    - Are they accurate?
* Can I add codes to a product
* Are added codes populated correctly in "view codes" section once added
* Can I do the above a second time without refreshing

####Backend
* Pending...