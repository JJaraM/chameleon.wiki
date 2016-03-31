## Introduction

This tutorial will help you to create an application using chameleon framework.

## Setup

In this step you will be able to start using chameleon. To see how install chalemeon in Maven please see the [[Getting Started with Maven|Getting-Started-with-Maven]] guide, or if you prefer to use Gradle please visit [[Getting Started with Gradle|Getting-Started-with-Gradle]].

## Prepare the app

After install chameleon framework dependency is nessary to configure the application to work propertly, the first step is configure the main class. So with need to extend the class [[AbstractChameleonInitializer|https://github.com/JJaraM/chameleon/blob/ecf016077e72a3e5219d3fd7b091aef5d615e3d3/src/main/java/com/jjm/chameleon/init/AbstractChameleonInitializer.java]].

```java
package com.jjm.example.init;

import com.jjm.chameleon.init.AbstractChameleonInitializer;

public class Application extends AbstractChameleonInitializer {

}
```