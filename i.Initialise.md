
## Initialise BlinkID SDK

In order to initialise the SDK you must call `initialise()` passing your license key.

A valid license key is required to initalize scanning. You can generate a free trial license key, after you register, at [Microblink developer dashboard](https://microblink.com/login).

You can include the license key in your app by passing a string or a file with license key. Note that you need to set the license key before starting the recogniser. 

In your developer dashboard, setup a key for your application and then copy the Base64 license key. This Base64 license key string is the value you need to pass to the `initialise()` function. 

[[images/blinkid-licensekey.png]]


```as3
var LICENSE_KEY:String = "sRwAAAElY29tLmRpc3RyaXF0LmFpcm5hdGl2ZWV4dGVuc2lvbnMuZGVtb+22e2u0XJ+hKr5baVwo9V4iSCQ9q2s+lCJ6PyuIdnVfx40mavMNeJPgnzK0/65sjmjoaQ/kelMQf9Jas4JUAp9lKOkoFNREW4PbeLNJjHtPRSxLnsFgMW9H1l3W1aNZmZpM/4XsppNwN+HduR+f1cZc2ewTQHRBf0flpvGNQsMCFxrsgtoOcAX3v9tudFMWLU8FBDJyyX43NNMoT1d7kS5DaPp9zJEN1TyQujzPoIh+RlWKU/W5cQwEmqFXkpH0d1iYzYF18bO2Og==";
		
        
BlinkID.instance.initialise( Config.LICENSE_KEY );
```



