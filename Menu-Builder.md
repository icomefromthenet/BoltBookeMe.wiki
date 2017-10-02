I have created a menu builder to manage the internal menus for this extension. I did not want to have 101 options under the Bolt > Extras system menu.

The Menu uses a builder which is a collection of Menu Groups that have one to many Menu Items. 
This uses a composite pattern to model a tree structure and also implements a validation function though a visitor using the third party library Valitron\Validator to run the checks.    

A twig template is used to control how this composite is displayed. 

## Class Overview
### Menu Item
This represent a link on the menu to a url and accepts the following constructor arguments.
1. Menu Name - This expected to be the text displayed to the operator.
2. Sub Text - A short description that can be used in help popup. 
3. Route Name - A name bound to the router that is converted into a url. 
4. Icon Name - A name that used to identify an incon. 
5. Order - An integer to control where this item is displayed in group, lower give value top of the group.   
6. Query String Parameters - An array of parameters to use when building a url.

There is a limit of 50 characters for Menu Name and 150 characters for the Sub-text while the Order has minimum value of 1 and the Menu Name, Icon and Route are required fields.

### Menu Group.
A group is a collection of items, the class accepts the following constructor arguments.
1. Group Name - This is display name for this group.
2. Order - integer used to control where this group is displayed in menu, lower means closer to the top left.
3. Style Classes - CSS class names to customise the look of the menu item.

The Name, order are require fields with group name having a max of 100 characters.

### Menu Builder.
This is a container for Menu Groups provides an interface to run validation visitor and iterator to return items for display. 

## Example Define Menu. 

```php
use Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuItem;
use Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuGroup;
use Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuException;
use Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuBuilder;


$oMenuBuilder = new MenuBuilder();
            
$oMenuSetupGroup  = new MenuGroup('Setup Book Me', 100, 'bm-menu_linklistheading-setup');
$oSetupGroupItemA = new MenuItem('Calendar Setup','Create new Calendar Years', 'bookme-setup-calendar', 'bla.png', 10, []);
$oSetupGroupItemB = new MenuItem('Timeslot Setup','Manage Timeslots used in schedules', 'bookme-setup-timeslot', 'bla.png', 20, []);

$oMenuSetupGroup->addMenuItem($oSetupGroupItemA);
$oMenuSetupGroup->addMenuItem($oSetupGroupItemB);

  
$oMenuBuilder->validate();

return $oMenuBuilder;

```

## Using A Menu

Before a menu can be rendered must use the url visitor to convert the route names into urls, also a good time to pass any extra query parameters.

```php

class ExampleController
  
   public function onHomeAction()
   {
      $oMenuBuilder = $this->getMenu('home');

      $this->bindMenuParameters($oMenuBuilder,['option1' => 'value1']);
  
      // Render template passing builder
      return $app['twig']->render('@BookMe/home.twig', ['title' => 'BookMe Home','menubuilder'=> $oMenuBuilder], []);
   }

    /**
     * Load a menu builder from DI container 
     *  
     *  Must be defined under the namespace bm.menu
     * 
     * @return Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuBuilder
     * @param string    $sMenuKey   The di name
     */
    protected function getMenu($sMenuKey)
    {
        return $this->oContainer->offsetGet('bm.menu.'.$sMenuKey);
    }

   /**
     * Bind menu params to a given MenuBuilder.
     * 
     * @return void
     * @param   Bolt\Extension\IComeFromTheNet\BookMe\Menu\MenuBuilder $oMenuBuilder
     * @param   array                                                  $aParams   
     * 
     */ 
    protected function bindMenuParameters(MenuBuilder $oMenuBuilder, array $aParams)
    {
        $oGenerator = $this->oContainer->offsetGet('url_generator');
        
        
        $oVisitor = new \Bolt\Extension\IComeFromTheNet\BookMe\Menu\UrlVisitor($oGenerator, $aParams);
        
        
        $oMenuBuilder->visit($oVisitor);
        
    }

```




