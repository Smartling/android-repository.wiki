Frequently asked questions.

#### What URLs does the SDK connect to?

The SDK will connect only to https://mdn-cdn.smartling.com and https://mdn.smartling.com to check for localization updates and report SDK event activity to Smartling.

#### What failures may occur?

The SDK does not cause any user visible failures. If connections to Smartling's services (as detailed above) fail or a request cannot be satisfied the the current time, the SDK will simply try again later. 