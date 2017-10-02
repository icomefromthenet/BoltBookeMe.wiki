I have created a menu builder to manage the internal menus for this extension. I did not want to have 101 options under the Bolt > Extras system menu.

The Menu uses a builder which is a collection of Menu Groups that have one to many Menu Items. 
This uses a composite pattern to model a tree structure and also implements a validation function though a visitor using the third party library Valitron\Validator to run the checks.    

A twig template is used to control how this composite is displayed. 

##Class Overview
###Menu Item
This represent a link on the menu to a url and accepts the following constructor arguments.
1. Menu Name - This expected to be the text displayed to the operator.
2. Sub Text - A short description that can be used in help popup. 
3. Route Name - A name bound to the router that is converted into a url. 
4. Icon Name - A name that used to identify an incon. 
5. Order - An integer   

