

## Start recognising 

To initiate the scanning process, first decide where in your app you want to add scanning functionality. Usually, users of the scanning library have a button which, when tapped, starts the scanning process. 


To start the scanning process simply call the `showRecogniser()` function:

```as3
BlinkID.instance.showRecogniser();
```


You can also pass optional settings the to scanning process by passing an instance of `BlinkIDSettings` to the `showRecogniser()` function.


```as3
// Create BlinkID settings
var settings:BlinkIDSettings = new BlinkIDSettings();

BlinkID.instance.showRecogniser( settings );
```

After calling this the scanning UI will be presented to the user and can be used to scan cards.


## Controlling the scan process

### Pause

You can pause the scanning process by calling `pauseScanning()`:

```as3
BlinkID.instance.pauseScanning();
```

This will temporarily pause the scanning process without dismissing the scanning view.


### Resume

After you have paused the scanning process, you can resume scanning by calling `resumeScanning()`.


```as3
BlinkID.instance.resumeScanning();
```

By default calling `resumeScanning()` will reset the internal state of the recogniser. If you wish to continue scanning the same object, for example, the same slip, or the same MRTD document, to get result with higher confidence, then pass `false` as the parameter to `resuneScanning()`.


```as3
BlinkID.instance.resumeScanning( false );
```

### Dismiss 

You can close or dismiss the scanning process by calling `dismissRecogniser()`.

This will close the scan UI and return control to your application:

```as3
BlinkID.instance.dismissRecogniser();
```




## Scanning events

There are 2 events that may get dispatched from the scanning process:

- `BlinkIDEvent.CLOSED`: Indicates the scanning process was closed by the user;
- `BlinkIDEvent.RESULT`: An identification result was found and the `event.result` will contain the details;


You should add listeners for these events before initiating the scanning process:


```as3
BlinkID.instance.addEventListener( BlinkIDEvent.CLOSED, closedHandler );
BlinkID.instance.addEventListener( BlinkIDEvent.RESULT, resultHandler );

BlinkID.instance.showRecogniser();
```

When the `BlinkIDEvent.CLOSED` event is dispatched it indicates that the scanning UI has been closed (either by the user or via a call to `dismissRecogniser()`) and you should resume your application:

```as3
function closedHandler( event:BlinkIDEvent ):void
{
    // Scanning UI Closed 

    // Remove event listeners 
    BlinkID.instance.removeEventListener( BlinkIDEvent.CLOSED, closedHandler );
    BlinkID.instance.removeEventListener( BlinkIDEvent.RESULT, resultHandler );

    // Resume your application
}
```


When the `BlinkIDEvent.RESULT` event is dispatched, a card was identified by the scanning process and you should process the recognised result. You should pause scanning while you process the result and then resume once completed: 

```as3
function resultHandler( event:BlinkIDEvent ):void
{
    BlinkID.instance.pauseScanning();

    // Process the RecogniserResult in event.result 

    BlinkID.instance.resumeScanning( false );
}
```

This event contains a `RecogniserResult` instance with all the details on the scanned result. 







