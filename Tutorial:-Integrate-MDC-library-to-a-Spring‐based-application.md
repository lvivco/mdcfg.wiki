## Overview


## 1. Set up project environment
Before integrating the MDC library into our project, let’s do some initial setup. For our web application, we’ll be using Maven as a project management tool. If you haven't downloaded it yet, you can install it from [Maven's official website](https://maven.apache.org/).

Then, you’ll have to create a Maven project and install basic Spring libraries to generate a basic Spring project.

Now, we can install the MDC library dependency:

**`Main.java`**
``` java
<dependency>
    <groupId>io.github.lvivco</groupId>
    <artifactId>mdcfg</artifactId>
    <version>1.0.0</version>
</dependency>
```

To ensure the correct work of the library, let's install Apache Commons and Lombok, to simplify our code:

**`Main.java`**
``` java
 <dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.14.0</version>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```
We have officially prepared our environment for future application.

## 2. Add a web controller
Our future web application needs a RESTful webserver to handle web requests. So, let’s it:
**`Main.java`**
``` java
package io.github.lvivco.mdcfg.sample.rest;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class SimpleRestService {
    @GetMapping("/info")
    public String info() {
        return "Hello world";
    }
}
```
Now, test the controller. Open any browser and visit http://localhost:8080/info.
Your current output should be:
```console
Hello world
```
## 3. Integrate the MDC library and create the application (1st iteration)
Firstly, let's set up our web controller in the configuration of our future application. For this, we need to create a simple YAML config:

**`config.yaml`**
``` yaml
simple-service:
  name: "MDC Spring"
```
To integrate the MDC library, input the **MdcConfig** method that will be initialized in the configuration file:

**`Main.java`**
``` java
package io.github.lvivco.mdcfg.sample.config;

import lombok.AllArgsConstructor;
import org.mdcfg.builder.MdcBuilder;
import org.mdcfg.exceptions.MdcException;
import org.mdcfg.provider.MdcProvider;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.context.annotation.ApplicationScope;

@Configuration
@AllArgsConstructor
public class MdcConfig {

    @Bean
    @ApplicationScope
    public MdcProvider getMdConfig() throws MdcException {
        return MdcBuilder.withYaml(getClass().getClassLoader().getResource("config/config.yaml").getPath()).build();
    }
}
```
Then, modify the server so that it returns values from config:

**`Main.java`**
``` java
package io.github.lvivco.mdcfg.sample.rest;

import io.github.lvivco.mdcfg.sample.config.MdcConfig;
import lombok.AllArgsConstructor;
import org.mdcfg.exceptions.MdcException;
import org.mdcfg.provider.MdcContext;
import org.mdcfg.provider.MdcProvider;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@AllArgsConstructor
public class SimpleRestService {

    private MdcProvider provider;

    @GetMapping("/info")
    public String info() throws MdcException {
        return "App: " + provider.getString(new MdcContext(), "simple-service.name");
    }
}
```
It's time to test the output! If the library has successfully integrated, your output will be:
```console
App: MDC Spring
```