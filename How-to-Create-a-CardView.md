### 1. Start with a `Model`
*eg. `BalanceModel`*

- Create a new Java class, and decide what values your model is going to have.
- Your new class should extend `CardView`, to make it suitable for showing on a card. Use a `public static final int` to set this - calling it `TYPE` - and make sure that this value isn't repeated by any of the other models. It could cause some strange errors.

### 2. Create a layout
*eg. `cardview_balance`*

- Design an XML view layout to display the values in your model. If you've never done this before, the best place to start is to copy-paste existing implementations. These can be as simple (or complex) as you like. 
- Don't forget to add ID's to every view, and make sure you don't duplicate them.

### 3. Create the `CardView`
*eg. `BalanceCard`*

- Create a private constructor, and a static `newInstance` method. You'll need this for later. Make sure to set the right layout name here as well, it's easy to forget.
- `Bind` your views! We're using [Butterknife](http://jakewharton.github.io/butterknife/) (a popular Android view binding library made by Square) to do this. Make sure you bind to the right types (`TextViews` in the XML layout are actually `TextViews` in the code) or else you'll likely crash on startup.