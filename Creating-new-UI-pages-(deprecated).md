# Deprecated information (FIFA 18 method)

If you want to create a new page within the FUT UI, there are some steps you have to be aware of. This article will explain how to do these things.

## Creating a page
To create a new page, you create an object on the `pages` object:

```js
pages.NewScreen = function () {
};
```
After this you need to at least call the constructor function of a base screen. The most basic screen is `pages.ScreenBase`, but it can be any other screen (find a list of options by typing `pages.` in the Chrome developer console). You can give that page a title and specific layout by calling the `updateHeader` function.

Usually a `_generate` method is called to create components on the page. But it's up to you if you want to use the same techniques.

```js
pages.NewScreen = function () {
  pages.ScreenBase.call(this);
  this.updateHeader(components.Header.DEFAULT_CHILD_PAGE, "Title");
  this._generate(); // Generate UI components
};
```
Now that you have your page created, you also need to make sure it inherits from the correct base page:
```js
utils.JS.inherits(pages.NewScreen, pages.ScreenBase);
```

Every page also has to have a associated controller. How this is glued together, you can read in the section [Registering a screen](#registering-a-screen) below.

## Creating a controller
In order to create a controller, you also need to create a `Controller` function on the `pages.controllers` object with the same name as the screen, followed by the word `Controller`:
```js
pages.controllers.NewScreenController = function (view) {
  pages.controllers.ScreenControllerBase.call(this, view);
};
```
Keep in mind that if you inherit from another `Controller` it might require you to setup some more objects. For example, the `SearchController` requires you to provide a `_viewmodel` property linked to a `viewmodels.BucketedItemSearch` object.

Once again you need to setup the correct inheritance chain:
```js
utils.JS.inherits(pages.controllers.NewScreenController, pages.controllers.ScreenControllerBase);
```
You can connect to lifecycle hooks by overriding the prototype function for the corresponding lifecycle events. For example to do something when the screen is started:
```js
pages.controllers.NewScreenController.prototype.onScreenStarted = function () {
  Object.getPrototypeOf(this.constructor.prototype).onScreenStarted.call(this);

  // other actions when the screen starts
};
```

## Registering a screen
To be able to navigate to a screen, is has to be registered on the `Screens` object. You can do this by calling the `Register` function, which takes 3 parameters. The first is the index by which you can retrieve the screen. The second parameter is the page name, which corresponds to the name you used on the `pages` object. The third is the section it belongs to (see `Screens.APP_SECTION` for possibilities or create a complete new one).
```js
Screens.Register('NEWSCREEN', 'NewScreen', "NEW_SCREEN");
```
When you navigate to a page, it first creates a new `page` instance. Then it tries to find an object with the same name as the page followed by the word `Controller`.

Keep in mind that if you register a page over an existing screen ID, you will effectively replace that UI.

## Creating a navigation button in the sidebar
You have to add a new property to the `gFooter` object of type `components.FooterButton`. Then you need to add the root element of that component to the `__root` property of `gFooter`. After that you have to `init` that button, and you can set the text.
```js
gFooter._btnNewScreen = new components.FooterButton();
gFooter._btnNewScreen.getRootElement().classList.add("btnNewScreen");
gFooter.__root.appendChild(gFooter._btnNewScreen.getRootElement());
gFooter._btnNewScreen.init();
gFooter._btnNewScreen.setText("New Screen");
```

## Binding the page to the navigation button
In order to navigate to the specific screen when you click the button, you have to add a handler:

```js
gFooter._btnNewScreen.addTarget(gFooter, function () {
  gNavManager.requestRootScreen(Screens.getView('NEWSCREEN'));
}, enums.Event.TAP);
```

## Showing the item as selected
I haven't found a good way to handle with this in every case. My current solution is very brittle since it completely replaces the `_onScreenRequested` method of the Footer. Therefore it will not work properly when multiple scripts are using this approach. If you happen to find a better solution, please create an issue in the [issue list](https://github.com/Mardaneus86/futwebapp-tampermonkey/issues).

```js
  // Override default selection logic for side navigation bar
  components.Footer.prototype._onScreenRequested = function _onScreenRequested(t, i, s, o) {
    return s === NavManager.SCREEN_TYPE.ROOT ? (this._btnHome.toggleClass(enums.UIState.SELECTED, i === Screens.getView("HOME")),
      this._btnSquads.toggleClass(enums.UIState.SELECTED, i === Screens.getView("SQUADS_HUB")),
      this._btnSBC.toggleClass(enums.UIState.SELECTED, i === Screens.getView("SBC_HUB")),
      this._btnTransfers.toggleClass(enums.UIState.SELECTED, i === Screens.getView("TRANSFERS_HUB")),
      this._btnStore.toggleClass(enums.UIState.SELECTED, i === Screens.getView("STORE_HUB")),
      this._btnClub.toggleClass(enums.UIState.SELECTED, i === Screens.getView("CLUB_HUB")),
      this._btnSettings.toggleClass(enums.UIState.SELECTED, i === Screens.getView("APP_SETTINGS")),
      this._btnNewScreen.toggleClass(enums.UIState.SELECTED, i === Screens.getView("NEWSCREEN"))) : o !== Screens.APP_SECTION.SETTINGS;
  };
```
