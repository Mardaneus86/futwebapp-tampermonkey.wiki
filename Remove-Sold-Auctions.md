Removes sold auctions and presents a desktop notification that an item was sold.

## IFTTT (requires the [settings.user.js](https://github.com/Mardaneus86/futwebapp-tampermonkey/raw/master/settings.user.js) script to be installed)
Can provide a trigger to IFTTT so you can keep track of your sold items, and in most cases also the profit you made on sales. Read more on [[how to use IFTTT|settings]].

**Event Name: market_action**

The provided values are:
- value1: sale price
- value2: profit (sale price * 95% - buy price)
- value3: debug info