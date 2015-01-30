One of the most powerful features of the Android Wear platform is the ability to integrate any data you can get your hands on. This goes for watch faces as well. Google provides some documentation on how to [Add Data to Your Watch Face][1]. Clockwise makes this a bit simpler by managing the data layer on the watch side as well as providing some extra capabilities for accessing calendar data. As mentioned on the [Home][2] page, we plan to extend the data integration capabilities of Clockwise even more in an upcoming version.  

There are 2 types of data that you can integrate into your watch face - data that is available on the watch (e.g. calendar data) and data that is acquired by a mobile app and synchronized to the watch over the [Wearable Data Layer][3] (e.g. weather data). Clockwise is more focused on how to integrate data from the phone, but also provides some helper classes to create a calendar-integrated watch face. We will cover both in this section:

### Mobile App Data Integration  

To get started, you will need both _mobile_ and _wearable_ modules, described [here][4]. You will also want to understand how the [Wearable Data Layer][3] works and how to send messages/data back and forth.

#### Wearable

First, have your watch face extend `ConnectedWatchFace`. You then have the following data layer methods:

```java
void putDataItem(String path, DataMap dataMap, ResultCallback<DataApi.DataItemResult> callback)
```
```java
void putMessage(String path, byte[] payload, ResultCallback<MessageApi.SendMessageResult> callback)
```

and callbacks:

```java
void onDataChanged(DataEventBuffer dataEvents)
```
```java
void onMessageReceived(MessageEvent messageEvent)
```

The connection to the `GoogleApiClient` is managed by the base class. Once your watch face has been created, you presumably will want to request data at some interval and handle failures to get data. You can utilize the `onTimeChanged()` callback for this:

```java
/**
 * How often we want to retrieve data updates. In millis.
 */
private static final long UPDATE_INTERVAL = 30 * DateUtils.MINUTE_IN_MILLIS;
/**
 * How frequently we will re-request if the current request does not return data. In millis.
 */
private static final long MIN_REQUEST_INTERVAL = 30 * DateUtils.SECOND_IN_MILLIS;

private long mLastRequested;
private long mLastUpdated;

@Override
protected void onTimeChanged(WatchFaceTime oldTime, WatchFaceTime newTime) {
    // Check if we are waiting for an update.
    if (System.currentTimeMillis() - mLastUpdated > UPDATE_INTERVAL) {
        // Do not request more frequently than the min interval.
        if (System.currentTimeMillis() - mLastRequested > MIN_REQUEST_INTERVAL) {
            requestWeatherData();
        }
    }
}
```

To tell your mobile app that you are requesting data, you will want to send a message over the data layer with a path to specific endpoint:

```java
private void requestWeatherData() {
    mLastRequested = System.currentTimeMillis();

    // request weather data
    String weatherRequestPath = getString(R.string.data_path_weather_request);
    putMessage(weatherRequestPath, null, null);
}
```

Once your mobile app has received the request and acquired the data, it will send the response back as a `DataMap`, which you can access by overriding the `onDataChanged()` method:

```java
@Override
public void onDataChanged(DataEventBuffer dataEvents) {
    super.onDataChanged(dataEvents);

    for (DataEvent event : events) {
        Uri uri = event.getDataItem().getUri();
        if (uri.getPath().equals(getString(R.string.data_path_weather_response))) {
            DataMap response = DataMapItem.fromDataItem(event.getDataItem()).getDataMap();
            handleWeatherDataMap(response);
        }
    }
}
```

Once you have updated your data model, you can `invalidate()` the watch face to redraw with new data:

```java
private void handleWeatherDataMap(DataMap dataMap) {
    // parse data and update view models
    // ...
    
    // redraw watch face
    invalidate();
}
```

#### Mobile

Now you can write the mobile app code to acquire the data that your wearable is requesting. Again, the plan is to have much of this mobile side functionality available in Clockwise, but for now, you'll need to handle it yourself. You will first need to create your own `WearableListenerService` and declare it in your manifest. You can also utilize the `WearableAPIHelper` class in Clockwise to manage the `GoogleApiClient`. 

```java
public class CompanionService extends WearableListenerService {
    private WearableAPIHelper mWearableAPIHelper;

    @Override
    public void onCreate() {
        super.onCreate();

        mWearableAPIHelper = new WearableAPIHelper(this, new WearableAPIHelper.WearableAPIHelperListener() {
            @Override
            public void onWearableAPIConnected(GoogleApiClient apiClient) {
            }

            @Override
            public void onWearableAPIConnectionSuspended(int cause) {
            }

            @Override
            public void onWearableAPIConnectionFailed(ConnectionResult result) {
            }
        });
    }

    @Override
    public void onDestroy() {
        mWearableAPIHelper.onDestroy();
        super.onDestroy();
    }

    @Override
    public void onDataChanged(DataEventBuffer dataEvents) {
    }

    @Override
    public void onMessageReceived(MessageEvent messageEvent) {
    }
}
```
```xml
<service
    android:name=".CompanionService"
    android:enabled="true"
    android:exported="true" >
    <intent-filter>
        <action android:name="com.google.android.gms.wearable.BIND_LISTENER" />
    </intent-filter>
</service>
```

The request from the wearable will come through the `onMessageReceived()` override, at which point you can go fetch the requested data:

```java
@Override
public void onMessageReceived(MessageEvent messageEvent) {
    // Route the incoming message event to the correct handler.
    final String path = messageEvent.getPath();
    final String weatherRequestPath = getString(R.string.data_path_weather_request);
    if (path.equals(weatherRequestPath)) {
        // go fetch weather data from web service
        // ...        
    }
}
```

Once you've fetched the requested data, you can send back to the wearable in a `DataMap`:

```java
private void handleWeatherWebServiceDataReceived() {
    final DataMap dataMap = new DataMap();
    // populate data map with weather data
    // ...

    mWearableAPIHelper.putDataMap(getString(R.string.data_path_weather_response), dataMap, null);
}
```

### Calendar Integration  

Calendar data is available directly on the wearable using the [`WearableCalendarContract`][5], which is automatically synced from the [`CalendarContract`][6] on the paired device. To integrate calendar data into your watch face, you can utilize Clockwise's `CalendarWatchFaceHelper`:

```java
public class MyCalendarWatchFace extends WatchFace implements OnCalendarDataChangedListener {
    // the amount of time into the future to retrieve calendar events
    private static final long TIME_LIMIT =  12 * DateUtils.HOUR_IN_MILLIS;

    private final CalendarWatchFaceHelper mCalendarWatchFaceHelper = new CalendarWatchFaceHelper(TIME_LIMIT);

    @Override
    public void onCreate() {
        super.onCreate();

        mCalendarWatchFaceHelper.onCreate(getApplicationContext(), this);
    }

    @Override
    public void onDestroy() {
        mCalendarWatchFaceHelper.onDestroy();

        super.onDestroy();
    }

    @Override
    public void onCalendarDataChanged(List<CalendarEvent> calendarEvents) {
        // update view models
        // ...

        // redraw watch face
        invalidate();
    }
}
```

The `onCalendarDataChanged()` callback will automatically be called anytime new calendar data is synced with your wearable. Currently, the following properties are supported for a `CalendarEvent`:

```java
String getTitle()
```
```java
Date getStart()
```
```java
Date getEnd()
```
```java
boolean isAllDay()
```
```java
String getDisplayColor()
```

Having the calendar integration available via a helper class will make it simpler to create a hybrid watch face that integrates calendar data while also being a `ConnectedWatchFace`.

[1]:http://developer.android.com/training/wearables/watch-faces/information.html#AddData
[2]:https://github.com/ustwo/Clockwise/wiki#whats-coming
[3]:http://developer.android.com/training/wearables/data-layer/index.html
[4]:http://developer.android.com/training/wearables/watch-faces/service.html#CreateProject
[5]:http://developer.android.com/reference/android/support/wearable/provider/WearableCalendarContract.html
[6]:http://developer.android.com/reference/android/provider/CalendarContract.html
