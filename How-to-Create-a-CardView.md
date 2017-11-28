**Note that these are only guidelines, and should be taken with a pinch of salt. Nothing here _has_ to be done this way, but we've tried it, and it works.**

### 1. Start with a `Model`
*eg. `BalanceModel`*

- Create a new Java class, and decide what values your model is going to have.
- Your new class should extend `CardModel`, to make it suitable for showing on a card. Use a `public static final int` to set this - calling it `TYPE` - and make sure that this value isn't repeated by any of the other models. It could cause some strange errors. Try starting at 7!

### 2. Create a layout
*eg. `cardview_balance`*

- Design an XML view layout to display the values in your model. If you've never done this before, the best place to start is to copy-paste existing implementations. These can be as simple (or complex) as you like. 
- Don't forget to add ID's to every view, and make sure you don't duplicate them.

### 3. Create the `CardView`
*eg. `BalanceCard`*

- Start by extending `BaseCardView`
- Create a private constructor, and a static `newInstance` method. You'll need this for later. Make sure to set the right layout name here as well, it's easy to forget.
- `Bind` your views! We're using [Butterknife](http://jakewharton.github.io/butterknife/) (a popular Android view binding library made by Square) to do this. Make sure you bind to the right types (`TextViews` in the XML layout are actually `TextViews` in the code) or else you'll likely crash on startup.
- Override the `setup` method. This is where you can use all the logic you've set up in your model, and display it. I find the `instanceof` operator incredibly useful here.

### 4. Link it all together

- Open up the correct `Fragment` class (on the 'My Account' page? You'd want `MyAccountFragment`), and in the `setupCards` method, create, initialise, and add in your models. For streaming, constantly updating models make sure to look at the existing implementations for an idea of how to get it working.
- Open up `CardViewFactory`, and add in a new mapping. We're using Android's super-powerful [`RecyclerView`](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html) widget here, so note that this isn't the best practice (these lists sometimes end up hundreds of cases long), but for our small app it works just fine.