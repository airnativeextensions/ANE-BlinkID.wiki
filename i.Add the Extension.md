
## Add the Extension

First step is always to add the extension to your development environment. 
To do this use the tutorial located [here](https://airnativeextensions.github.io/tutorials/getting-started).


### AIR SDK


This ANE currently requires at least AIR 33+. This is required in order to support versions of Android > 9.0 (API 28) and iOS 13. We always recommend using the most recent build with AIR especially for mobile development where the OS changes rapidly.





## Dependencies

Many of our extensions use some common libraries, for example, the Android Support libraries.

We have to separate these libraries into separate extensions in order to avoid multiple versions of the libraries being included in your application and causing packaging conflicts. This means that you need to include some additional extensions in your application along with the main extension file.

You will add these extensions as you do with any other extension, and you need to ensure it is packaged with your application.


### Core 

The Core extension is required by this extension. You must include this extension in your application.

The Core extension doesn't provide any functionality in itself but provides support libraries and frameworks used by our extensions.
It also includes some centralised code for some common actions that can cause issues if they are implemented in each individual extension.

You can access this extension here: [https://github.com/distriqt/ANE-Core](https://github.com/distriqt/ANE-Core).




## iOS


### Info Additions / Entitlements

There are no additional info additions or entitlements required.


### Frameworks

>
> IMPORTANT
>

Add the `Frameworks` folder to your application package (located alongside the extension), ensuring the dynamic `Microblink.framework` is included along with the swift libraries (`dylib` files). The `Frameworks` folder needs to be added to your application at the root level.

You will need to resign your application following the [[guide|i.Signing]] otherwise your build will likely fail signing validation.





## Extension IDs

The following should be added to your `extensions` node in your application descriptor to identify all the required ANEs in your application:

```xml
<extensions>
	<extensionID>com.distriqt.BlinkID</extensionID>
	<extensionID>com.distriqt.Core</extensionID>
</extensions>
```





## Checking for Support

You can use the `isSupported` flag to determine if this extension is supported on the current platform and device.

This allows you to react to whether the functionality is available on the device and provide an alternative solution if not.


```as3
if (BlinkID.isSupported)
{
	// Functionality here
}
```

