The `WatchFace` class has some methods that assist in making your watch face compatible with both 12 and 24 hour time formats. The user is able to set this option on their phone, and that setting will be synced automatically with the watch. You can override the `on24HourFormatChanged()` to get notified of this event. There is also an `is24HourFormat()` property that is exposed for easy access to the current setting. Below is a common handling of 12 vs. 24 hour time formats:

```java
// format 12 hour time (e.g. 3:45)
private SimpleDateFormat mTimeFormat12 = new SimpleDateFormat("KK:mm");
// format 24 hour time (e.g. 15:45)
private SimpleDateFormat mTimeFormat24 = new SimpleDateFormat("HH:mm");

@Override
protected void onTimeChanged(WatchFaceTime oldTime, WatchFaceTime newTime) {
    if (newTime.hasHourChanged(oldTime) || newTime.hasMinuteChanged(oldTime)) {
        updateTimeText(newTime);
    }
}

@Override
protected void on24HourFormatChanged(boolean is24HourFormat) {
    updateTimeText(getTime());
}

private void updateTimeText(WatchFaceTime time) {
    // get the current formatted time string
    mDate.setTime(time.toMillis(true));
    String timeText = is24HourFormat() ? mTimeFormat24.format(mDate) : 
                                         mTimeFormat12.format(mDate);
    
    mTimeCanvas.drawText(timeText, mTimeOffsetX, mTimeOffsetY, mTimePaint);
}
```