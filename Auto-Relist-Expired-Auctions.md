When auctions expire, this script relists them automatically at the same price they were listed before. You also get a desktop notification when relisting occurs.

## IFTTT (requires the [settings.user.js](https://github.com/Mardaneus86/futwebapp-tampermonkey/raw/master/settings.user.js) script to be installed)
**Event Name: market_action**

The provided values are:
- value1: sale price
- value2: profit (sale price * 95% - buy price)
- value3: debug info