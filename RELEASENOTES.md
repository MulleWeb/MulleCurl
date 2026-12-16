### 0.19.4




* MulleCurl no longer requires MulleFoundationBase to build or link



* MulleCurl no longer declares, imports or links against MulleFoundationBase
* fewer external libraries required to build and use MulleCurl

### 0.19.3











* internal curl option table now wraps its intentional use of deprecated curl options in a diagnostic push/pop, so builds no longer emit -Wdeprecated-declarations warnings

### 0.19.2

Various small improvements

### 0.19.1


feature: add MulleObjCFuture protocol conformance to MulleCurl

* MulleCurl now conforms to the MulleObjCFuture protocol
