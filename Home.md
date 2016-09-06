# Overview

The cfboom-lang module provides classes that are fundamental to the design of the <cfboom/> objects and services. The most important class is Object, which is the root of the <cfboom/> class hierarchy. Future features depend on community feedback.

## Installation Instructions

Just drop into your **modules** folder or use CommandBox to install

`box install cfboom-lang`


## Object Methods

Any object that inherits cfboom.lang.Object will have these methods for your enjoyment:

```
var obj = new cfboom.lang.Object();
obj.equals( [any other] );
obj.getIdentityHashCode();
obj.getIdentityString();
obj.getComponentName();
obj.getMeta();
obj.hashCode();
obj.toString();
```

See the API docs for a more detailed description of each method.