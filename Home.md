
[[images/hero.png]]

# BlinkID

The [BlinkID](https://airnativeextensions.com/extension/com.distriqt.BlinkID) extension gives you access to the BlinkID SDK for iOS which enables scanning of over 150 international identity documents including driving licenses, national identity cards, passports and others.

- Real-time data extraction
- Offline, on-device processing for maximum security


### Features:

- Scan of over 150 international identity documents
- Single API interface - your code works across supported platforms with no modifications
- Sample project code and ASDocs reference



## Documentation

The [Wiki](https://github.com/distriqt/ANE-BlinkID/wiki) forms the best source of detailed documentation for the extension along with the [asdocs](https://distriqt.github.io/ANE-BlinkID/asdocs). 

Quick Example: 

```actionscript
BlinkID.instance.initialise( Config.LICENSE_KEY );

BlinkID.instance.addEventListener( BlinkIDEvent.RESULT, resultHandler );

BlinkID.instance.showRecogniser();

function resultHandler( event:BlinkIDEvent ):void 
{
    trace( event.result.fullName );
}
```

## Native Extensions

The highest quality and widest range of Native Extensions for Adobe AIR

With many native extensions available, we are the largest provider of native extensions for AIR developers. 
Our mobile solutions allow developers to fast-forward development and focus on building great games and apps.

[https://airnativeextensions.com](https://airnativeextensions.com)




[[images/promo.png]]
