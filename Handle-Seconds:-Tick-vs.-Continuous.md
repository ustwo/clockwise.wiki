One of the first decisions you'll want to make before designing and creating a watch face is whether to have the seconds tick or animate when in Interactive mode. The first thing you'll want to do is set the rate at which the watch face redraws itself by overriding `getInteractiveModeUpdateRate()` and returning the desired period in milliseconds. Animating watch faces with sweeping second hands, for example, is going to be more costly to battery life than ticking seconds hands, so be extremely cautious when deciding on your design and implementation strategy.

for ticking second hand:

```java
@Override
protected long getInteractiveModeUpdateRate() {
    return DateUtils.SECOND_IN_MILLIS;
}
```

for continuous second hand:

```java
private static final long CONTINUOUS_UPDATE_RATE = 33L;
    
@Override
protected long getInteractiveModeUpdateRate() {
    return CONTINUOUS_UPDATE_RATE;
}
```

This will tell Clockwise how often to invalidate your watch face and call `onTimeChanged()` and `onDraw()` while in Interactive mode. One thing to keep in mind is that these callbacks aren't guaranteed to fire at even intervals (i.e. right on the second, etc.), so you will want to handle that appropriately when drawing your watch face components. For example, for an analog clock watch face with ticking second hands, `onDraw()` might fire at 03:45:18.400, but you want to draw your hand directly on the 18 second mark. The Clockwise `TimeUtil` provides methods for both scenarios:

for ticking second hand:

```java
private void drawTickingSecondHand(Canvas canvas) {
    WatchFaceTime currentTime = getTime();
    // cast second value to int and pass value to utility to get degrees 
    // to draw ticking second hand
    float secondDegrees = TimeUtil.getSecondDegrees((int) currentTime.second);

    canvas.save();
    canvas.rotate(secondDegrees, mWatchFaceCenter.x, mWatchFaceCenter.y);
    canvas.drawLine(mWatchFaceCenter.x, mWatchFaceCenter.y, mWatchFaceCenter.x,
            mWatchFaceCenter.y - mSecondHandLength, mSecondHandPaint);
    canvas.restore();
}
```

for continuous second hand:

```java
private void drawContinuousSecondHand(Canvas canvas) {
    WatchFaceTime currentTime = getTime();
    // pass WatchFaceTime instance to utility to get degrees 
    // to draw continuous second hand
    float secondDegrees = TimeUtil.getSecondDegrees(currentTime);

    canvas.save();
    canvas.rotate(secondDegrees, mWatchFaceCenter.x, mWatchFaceCenter.y);
    canvas.drawLine(mWatchFaceCenter.x, mWatchFaceCenter.y, mWatchFaceCenter.x,
            mWatchFaceCenter.y - mSecondHandLength, mSecondHandPaint);
    canvas.restore();
}
```
