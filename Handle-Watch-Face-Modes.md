Clockwise consolidates the watch face display modes and the special screen hardware considerations into the `WatchMode` enum, with the following values:

* `INTERACTIVE`
 * user-defined update rate
 * can show seconds
 * full color
 * full animation
* `AMBIENT`
 * once/minute update rate
 * do not show seconds
 * grayscale permitted
* `LOW_BIT`
 * once/minute update rate
 * do not show seconds
 * black/white only
* `BURN_IN`
 * once/minute update rate
 * do not show seconds
 * mainly black, small areas of "on" pixels
* `LOW_BIT_BURN_IN`
 * combination of LOW_BIT and BURN_IN techniques

A watch face will only ever be 2 of the above modes - `INTERACTIVE` and one of the other four while in ambient mode, depending on the specific watch. Refer to the design guidelines on [Display Modes][1] and [Special Screens][2] for particulars on how to optimize your design for each mode.

To react to changes in the watch face mode, override `onWatchModeChanged()` and update your watch face elements (e.g. bitmaps) accordingly.

```java
@Override
protected void onWatchModeChanged(WatchMode watchMode) {
    switch(watchMode) {
        case INTERACTIVE:
            // update view to full color, animations, and
            // a second hand
            applyInteractiveState();
            break;
        case AMBIENT:
            // update view to grayscale and no second hand
            applyAmbientState();
            break;
        case LOW_BIT:
            // update view to black/white only and disable
            // antialiasing
            applyLowBitState();
            break;
        case BURN_IN:
        case LOW_BIT_BURN_IN:
            // update view to limit non-black pixels by drawing
            // outlined shapes
            applyBurnInState();
            break;
    }
}

private void applyInteractiveState() {
    mHourHandPaint.setStyle(Paint.Style.FILL);
    mHourHandPaint.setAntiAlias(true);
    mHourHandPaint.setColor(Color.RED);
    drawHourHand();
}

private void applyAmbientState() {
    mHourHandPaint.setStyle(Paint.Style.FILL);
    mHourHandPaint.setAntiAlias(true);
    mHourHandPaint.setColor(Color.GRAY);
    drawHourHand();
}

private void applyLowBitState() {
    mHourHandPaint.setStyle(Paint.Style.FILL);
    mHourHandPaint.setAntiAlias(false);
    mHourHandPaint.setColor(Color.WHITE);
    drawHourHand();
}

private void applyBurnInState() {
    mHourHandPaint.setStyle(Paint.Style.STROKE);
    mHourHandPaint.setAntiAlias(true);
    mHourHandPaint.setStrokeWidth(1.0f);
    mHourHandPaint.setColor(Color.WHITE);
    drawHourHand();
}

private void drawHourHand() {
    mHourHandCanvas.drawRect(mHourHandRect, mHourHandPaint);
}
```

If you do all of your logic within the `onDraw()` method (not recommended), then you can use the `getCurrentWatchMode()` to determine the current watch face mode and draw accordingly.

[1]:https://developer.android.com/design/wear/watchfaces.html#DisplayModes
[2]:https://developer.android.com/design/wear/watchfaces.html#SpecialScreens