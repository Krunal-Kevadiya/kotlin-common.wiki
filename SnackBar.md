# SnackBar
A highly customizable, powerful and easy-to-use alerting library for Android.

This library allows you to show messages or alerts in your app **quickly and easily**. It can be used as an alternative to `Snackbar` or `Toast` and offers a plethora of useful features and customization options for you to play with.

It has been written **100% in Kotlin**. ❤️

# Table of Contents
* [Download](#download)
* [Sample Project](#sample-project)
* [Usage](#usage)
    * [Basics](#basics)
    * [Gravity](#gravity)
    * [Title](#title)
    * [Message](#message)
    * [Background & Overlay](#background-overlay)
      * [Background](#background)
      * [Overlay](#overlay)
    * [Actions](#actions)
      * [Primary](#primary)
      * [Positive/Negative](#positivenegative)
    * [Icon & Progress](#icon-progress)
      * [Icon](#icon)
      * [Progress](#progress)
    * [Animations](#animations)
      * [Enter/Exit](#enterexit)
      * [Icon](#icon)
    * [Event Listeners](#event-listeners)
      * [Show](#show)
      * [Dismiss](#dismiss)
      * [Taps](#taps)
    * [Miscellaneous](#miscellaneous)
      * [Swipe-to-dismiss](#swipe-to-dismiss)
      * [Shadow](#shadow)
      * [Vibration](#vibration)
* [Roadmap](#roadmap)
* [Contribution](#contribution)
* [License](#license)

# Download

This library is available in **jitpack** which is the default jitpack repository used in Android Studio. You can also import this library from source as a module.
 
# Sample Project
We have an exhaustive sample project demonstrating almost every feature of the library in Kotlin language.

# Usage
It is recommended to check the sample project to get a complete understanding of all the features offered by the library.

The library offers a huge amount of customization options and leverages the `Builder` pattern for ease of use. You will find details of each of these features described below.

## Basics
Snackbar attaches a full-height, full-width view (`SnackbarContainerView`) to the decor view of the `Activity` and places a full width, dynamic height view(`SnackView`) inside it. These classes are internal classes and are not exposed for public use.

Here's an example of showing a basic snackbar,

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .message("This is a basic snackbar")
        .build()
```
 You can specify the duration (in millis) for which you want the snackbar to be displayed. The default duration is infinite, i.e. it won't dismiss automatically if you do not specify any duration. You can also use these constants, `DURATION_SHORT` or `DURATION_LONG` for convenience.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .duration(500)
        .message("This is a snackbar with duration")
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_bacis.png"
 width="500" height="200" />
## Gravity
You can show the snackbar either at the top or at the bottom of the screen using the gravity property. By default, it is shown at the bottom.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .message("Snackbar is shown at the top")
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_gravity_top.png"
 width="500" height="200" />
Or,
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .message("Snackbar is shown at the bottom")
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_gravity_bottom.png"
 width="500" height="200" />
## Title
You can show an optional title in the snackbar. You can also customize the color, size, typeface and appearance of it.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .build();
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_title.png"
 width="500" height="200" />
You can change the color using `titleColor()`, size using `titleSizeInSp()`, `titleSizeInPx()`, typeface using `titleTypeface()` and appearance using `titleAppearance()`. Also, look out for other variants of this methods.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .titleColorRes(R.color.white)
        .titleSizeInSp(12f)
        .titleAppearance(R.style.CustomTextStyle)
        .titleTypeface(Typeface.createFromAsset(getAssets(), "ShineBright.ttf"))
        .build();
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_title.png"
 width="500" height="200" />
## Message
You can show an optional message in the snackbar. You can also customize the color, size and appearance of it.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .message("This is a short message. But your message can be of any length and the view will dynamically adjust itself.")
        .build();
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_message.png"
 width="500" height="200" />
You can change the color using `messageColor()`, size using `messageSizeInSp()`, `messageSizeInPx()`, typeface using `messageTypeface()` and appearance using `messageAppearance()`. Also, look out for other variants of this methods.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .message("This is a short message")
        .messageColor(ContextCompat.getColor(this, R.color.white))
        .messageSizeInSp(16f)
        .messageTypeface(Typeface.createFromAsset(assets, "BeautifulAndOpenHearted.ttf"))
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_message.png"
 width="500" height="200" />
## Background & Overlay
You can change the background color of the snackbar and add a modal overlay as well.
####  Background
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("The background color can be changed to any color of your choice.")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_background.png"
 width="500" height="200" />
You can also change the background using drawables, like the above, to have a cool gradient effect.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can have gradients by setting background drawable.")
        .backgroundDrawable(R.drawable.bg_gradient)
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_background.png"
 width="500" height="200" />
####  Overlay
The overlay creates a dim effect over the entire screen bringing more focus on the snackbar and its content. It is automatically added/removed along with the snackbar.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show a modal overlay to give a dim effect in the entire screen.")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .showOverlay()
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_overlay.png"
 width="500" height="200" />
You can also customize the overlay color using `overlayColor()` and also make the overlay block any click/touch events using `overlayBlockable()`.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show a modal overlay to give a dim effect in the entire screen.")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .showOverlay()
        .overlayColorRes(R.color.modal)
        .overlayBlockable()
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_overlay.png"
 width="500" height="200" />
## Actions
There are three types of action buttons available - primary (placed at the right side), positive and negative (placed at the bottom).
### Primary
You can customize the primary action button's text color, size, typeface, appearance and also listen to its tap events.

The quickest way to show an action button is to put some text into it.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can click on the primary action button.")
        .primaryActionText("TRY NOW")
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_primary_button.png"
 width="500" height="200" />
You can also customize its appearance in a lot of ways,
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .message("You can click on the primary action button.")
        .primaryActionText("TRY")
        .primaryActionTextColorRes(R.color.colorAccent)
        .primaryActionTextSizeInSp(20f)
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_cutom_primary_button.png"
 width="500" height="200" />

You can also listen to its tap/click events through the `OnActionTapListener`,
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can click on the primary action button.")
        .primaryActionText("TRY")
        .primaryActionTapListener(object : Snackbar.OnActionTapListener {
            override fun onActionTapped(bar: Snackbar) {
                bar.dismiss()
            }
        })
        .build()
```
### Positive/Negative
You can customize the positive and negative buttons in the same way as the primary button. These buttons appear at the bottom part of the view. You can show the positive, or negative or both the buttons. You can also listen to the tap events in the same way as before.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show either or both of the positive/negative buttons and customize them similar to the primary button.")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .positiveActionText("YES")
        .negativeActionText("NO")
        .positiveActionTextColorRes(R.color.colorAccent)
        .negativeActionTextColorRes(R.color.colorAccent)
        .positiveActionTapListener(object : Snackbar.OnActionTapListener {
            override fun onActionTapped(bar: Snackbar) {
                bar.dismiss()
            }
        })
        .negativeActionTapListener(object : Snackbar.OnActionTapListener {
            override fun onActionTapped(bar: Snackbar) {
                bar.dismiss()
            }
        })
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_positive_negative_button.png" width="500" height="200" />

## Icon & Progress
You can show icon (left) and progress bar (left or right) in the snackbar. You can also customize their look & feel in a lot of ways.

### Icon
You can show an icon on the left side of the view using `showIcon()` which will show the default icon.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show a default icon on the left side of the withView")
        .showIcon()
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_default_icon.png"
 width="500" height="200" />

You can show any custom icon (drawable or bitmap) and apply color filters (change modes too) on it. You can also scale the icon up/down and specify scale type using the variants of `showIcon(scale, scaleType)`.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show a default icon on the left side of the withView")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .showIcon(0.8f, ScaleType.CENTER_CROP)
        .icon(R.drawable.ic_drop)
        .iconColorFilterRes(R.color.colorAccent)
        .build()

```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_icon.png"
 width="500" height="200" />

### Progress
You might also want to show indeterminate progress bars to indicate that you are fetching some data, downloading a file, etc. The progress bar can be shown at either the left or the right hand side of the view.

**Caveat**: If the progress bar is shown on the left side, then you cannot show the icon with it. If the progress bar is shown on the right side, then you cannot show the action button along with it.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show the progress bar on either the left or right side of the view")
        .showProgress(Snackbar.ProgressPosition.LEFT)
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_progress.png"
 width="500" height="200" />

You can change the color of the progress bar to any color of your choice.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show the progress bar on either the left or right side of the view")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .showProgress(Snackbar.ProgressPosition.RIGHT)
        .progressTintRes(R.color.colorAccent)
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_custom_progrees.png"
 width="500" height="200" />
## Animations
You can customize the enter/exit animation of the snackbar. You can also add custom animations to the icon for drawing attention towards it. The library provides a fluent API-styled animation framework to customize these animations.

### Enter/Exit
You can start animating the bar using `SnackAnim.with(this).animateBar()`. You can change the duration of the animation using `duration()`, apply custom interpolators using `interpolator()` or choose from a set of interpolators available, add alpha transition using `alpha()`, etc.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can change the enter/exit animation of the snackbar")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .enterAnimation(SnackAnim.with(this)
                .animateBar()
                .duration(750)
                .alpha()
                .overshoot())
        .exitAnimation(SnackAnim.with(this)
                .animateBar()
                .duration(400)
                .accelerateDecelerate())
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_top_anim.gif"
 width="500" height="200" />

You can also make the snackbar enter/exit from the left/right side of the screen,
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can change the enter/exit animation of the snackbar")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .enterAnimation(SnackAnim.with(this)
                .animateBar()
                .duration(400)
                .slideFromLeft()
                .overshoot())
        .exitAnimation(SnackAnim.with(this)
                .animateBar()
                .duration(250)
                .slideFromLeft()
                .accelerate())
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_left_anim.gif"
 width="500" height="200" />
**Note** - You can configure the animations with your desired specifications in the builder and pass it on. You can not call `build()` on these animations as it is reserved to be used internally from inside the library only.

### Icon
You can start animating the icon using `SnackAnim.with(this).animateIcon()`. You can change the duration of the animation using `duration()`, apply custom interpolators using `interpolator()` or choose from a set of interpolators available, add pulsating effect using `pulse()` and alpha transition using `alpha()`, etc.
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can show a default icon on the left side of the with view.")
        .backgroundColorRes(R.color.colorPrimaryDark)
        .showIcon()
        .icon(R.drawable.ic_drop)
        .iconColorFilterRes(R.color.colorAccent)
        .iconAnimation(SnackAnim.with(this)
                .animateIcon()
                .pulse()
                .alpha()
                .duration(750)
                .accelerate())
        .build()
```
<img src="https://github.com/Krunal-Kevadiya/kotlin-common/blob/master/settings/screen-shot/ic_icon_anim.gif"
 width="500" height="200" />
## Event Listeners
You can listen to events like when the snackbar is showing, or dismissing. You can also listen to progress updates when the snackbar is being shown or dismissed to perform animations on other views if needed.

You can also listen to tap events inside or outside the bar.

### Show
You can listen to events on `OnBarShowListener` like `onShowing`, `onShowProgress` and `onShown`. The progress ranges from from 0.0 to 1.0. But in some special cases (like with bounce interpolator) it can go below 0.0 or above 1.0.
 
```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .message("You can listen to events when the snackbar is shown")
        .barShowListener(object : Snackbar.OnBarShowListener {
            override fun onShowing(bar: Snackbar) {
                Log.d(TAG, "Snackbar is showing")
            }

            override fun onShowProgress(bar: Snackbar, progress: Float) {
                Log.d(TAG, "Snackbar is showing with progress: $progress")
            }

            override fun onShown(bar: Snackbar) {
                Log.d(TAG, "Snackbar is shown")
            }
        })
        .build()
```
### Dismiss
You can listen to events on `OnBarDismissListener` like `onDismissing`, `onDismissProgress` and `onDismissed`. The progress ranges from from 0.0 to 1.0. But in some special cases (like with bounce interpolator) it can go below 0.0 or above 1.0. 

You can also specifically get to know the reason behind the bar dismiss action - `TIMEOUT`, `MANUAL`, `TAP_OUTSIDE` and `SWIPE`.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .duration(500)
        .message("You can listen to events when the snackbar is dismissed")
        .barDismissListener(object : Snackbar.OnBarDismissListener {
            override fun onDismissing(bar: Snackbar, isSwiped: Boolean) {
                Log.d(TAG, "Snackbar is dismissing with $isSwiped")
            }

            override fun onDismissProgress(bar: Snackbar, progress: Float) {
                Log.d(TAG, "Snackbar is dismissing with progress $progress")
            }

            override fun onDismissed(bar: Snackbar, event: Snackbar.DismissEvent) {
                Log.d(TAG, "Snackbar is dismissed with event $event")
            }
        })
        .build()
```

### Taps
You can listen to tap events inside or outside of the bar.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can listen to tap events inside or outside tap bar.")
        .listenBarTaps(object : Snackbar.OnTapListener {
            override fun onTap(snackbar: Snackbar) {
                Log.d(TAG, "Bar tapped")
            }
        })
        .listenOutsideTaps(object : Snackbar.OnTapListener {
            override fun onTap(snackbar: Snackbar) {
                Log.d(TAG, "Outside tapped")
            }
        })
        .build()
```

## Miscellaneous
A quick look at some of the miscellaneous features available in snackbar.

### Swipe-to-dismiss
![](/settings/screen-shot/swipe_bar.gif)

You can enable this feature to dismiss the snackbar by swiping it left/right. By default this feature is disabled. You can also know if the bar was dismissed by a swipe from the `DismissEvent` as `SWIPE`.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.TOP)
        .title("Hello World!")
        .message("You can swipe the snackbar to dismiss it.")
        .enableSwipeToDismiss()
        .build() 
```

### Shadow
You can show a synthetically generated shadow on the snackbar irrespective of its position - top or bottom. By default the shadow is always shown.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .message("You can swipe the snackbar to dismiss it.")
        .castShadow(true, 4)
        .build()
```

### Vibration
The snackbar can produce a short vibration to seek the attention of the user when it is shown, dismissed or both.

```kotlin
Snackbar.Builder(this)
        .gravity(Snackbar.Gravity.BOTTOM)
        .title("Hello World!")
        .message("You can swipe the snackbar to dismiss it.")
        .vibrateOn(Snackbar.Vibration.SHOW, Snackbar.Vibration.DISMISS)
        .build()
```