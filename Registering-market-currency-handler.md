# How to register a market currency?
You can add support for some custom currency to the market point (e.g. some special points that your players can earn).

1. You will need to add MarketPoint as a dependency.

2. Create a class in your plugin:

```java
class YourCurrencyHandler implements IMarketCurrencyHandler {
    private Plugin plugin;
    
    // type of your currency, used by the plugin to distinguish currencies, can be anything 
    @Override
    public String getType() {
        return "AWESOME_CURRENCY";
    }

    // Name of the currency, will be used to display in the market view
    @Override
    public String getName() {
        return "Awesomeness";
    }
   
    @Override
    public Plugin getPlugin() {
        return plugin;
    }

    @Override
    public boolean playerHasAmount(Player player, double amount) {
        // code to determine whether player has enough of the currency for a purchase, return true if yes and vice versa
        return MyCurrency.has(player, amount); 
    }

    @Override
    public boolean subtractAmountFromPlayer(Player player, double amount) {
        // method will called once player purchases an item and currency has to be substracted
        // if false is returned here, that means transaction was unsuccessful
        if(MyCurrency.has(player, amount)){
           MyCurrency.remove(player, amount);
           return true;
        }

        return false;
    }
}
```

3. After creating your currency handler, register it with on start up
```java
MarketPointAPI.inst().registerCurrencyHandler(new YourCurrencyHandler(this));
```