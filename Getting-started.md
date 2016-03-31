## Introduction

This tutorial will help you to create an application using chameleon framework.

## Setup

In this step you will be able to start using chameleon. To see how install chalemeon in Maven please see the [[Getting Started with Maven|Getting-Started-with-Maven]] guide, or if you prefer to use Gradle please visit [[Getting Started with Gradle|Getting-Started-with-Gradle]].

## Prepare the app

After install chameleon framework dependency is necessary to configure the application to work propertly, the first step is configure the main class. So with need to extend the class [[AbstractChameleonInitializer|https://github.com/JJaraM/chameleon/blob/ecf016077e72a3e5219d3fd7b091aef5d615e3d3/src/main/java/com/jjm/chameleon/init/AbstractChameleonInitializer.java]].

> **Why extends?** The idea to extend is to create a support to _Spring framework_ because we need to inject our _DTO repositories_ into the context.

```java
package com.jjm.example.init;

import com.jjm.chameleon.init.AbstractChameleonInitializer;

public class Application extends AbstractChameleonInitializer {

}
```

Now we need to run our [[ChameleonApplication|https://github.com/JJaraM/chameleon/blob/master/src/main/java/com/jjm/chameleon/context/ChameleonApplication.java]] into the main.

```java
package com.jjm.example.init;

import com.jjm.chameleon.init.AbstractChameleonInitializer;
import com.jjm.chameleon.context.ChameleonApplication;

public class Application extends AbstractChameleonInitializer {
     ChameleonApplication.run(Application.class);
}
```
> ChameleonApplication will run a series of process to create our repositories


