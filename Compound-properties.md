## Compound properties overview
The library allows for reading compound properties, which are represented as nested objects or maps. To read such properties, you need to read the top-level key.

### Example

**`config.yaml`**
``` yaml
appearance:
  theme: "dark"
  font:
    family: "Arial"
    size: 12
  colors:
    background: "#333"
    text: "#fff"
    accent: "#ff0000"   
```
This example illustrates settings for the **'appearance'** of an application, such as **'theme'**, **'font'**, and **'colors'**. All these settings are nested, which assures structured organization.

## Reading properties as a map
You can define a single property as a map in your configuration file for a more concise representation.

### Example
**`config.yaml`**
``` yaml
software-versions:
  version@software: |
    Windows 10 : 2015
    macOS Mojave : 2018
    Ubuntu 20.04 : 2020
    Fedora Linux 34 : 2021   
```
When reading this configuration, each new string entry will be treated as a key-value pair in the map:

**`Main.java`**
``` java
MdcContext ctx = ContextBuilder.init().build();
Map<String, String> softwareVersions = provider.getMap(ctx, "software-versions.version@software");
``` 

## Reading compound properties as a map
The library supports reading compound properties as a map. This allows you to organize your settings in a structured manner.

### Example
**`config.yaml`**
``` yaml
app-settings:
  colors:
    primary:
      theme@light: "#FFFFFF"
      theme@dark: "#333333"
    secondary: 
      theme@light: "#CCCCCC"
      theme@dark: "#666666"
  fonts:
    heading:
      theme@light: "#Arial"
      theme@dark: "#Roboto"
    body:
      theme@light: "#Helvetica"
      theme@dark: "#Open San"

selected-theme: "light"
```
To read the **'app-settings'** as a map, you can use the following code:

**`Main.java`**
``` java
String selectedTheme = provider.getString(new MdcContext(), "selected-theme");

MdcContext ctx = new MdcContext();
ctx.put("theme", selectedTheme);

Map<String, String> appSettings = provider.getCompoundMap(ctx, "app-settings");
```
In this code, **'getString'** firsrtly retrieves **'selectedTheme'**. Then, it is added to the context **'ctx'**. After that, the **'getCompoundMap'** method reads the **'app-settings'** property as a map.

## Reading compound properties as JSON
The library allows you to read compound properties as JSON strings using the **'getCompoundJSON'** method.

### Example

**`config.yaml`**
``` yaml
service:
  name: "My service"
  url: "https://service1.example.com"
  timeout: 5000
```
To read this configuration as a JSON string, you can use the following code:

**`Main.java`**
``` java
// Read the compound property as a JSON string
String jsonString = provider.getCompoundJSON(new MdcContext(), "service");
```
**'getCompoundJSON'** retrieves the compound property service as the following JSON string:

**`object.json`**
``` json
{
  "service": {
    "name": "My service",
    "url": "https://service1.example.com",
    "timeout": 5000
  }
}
```

## Reading compound properties as custom java objects
The library provides functionality to read properties as custom Java objects. This allows you to easily map database configuration properties to a Java object, making it easier to work with database configurations in your applications.

### Example

**`config.yaml`**
``` yaml
database:
  url: 
    env@test: "jdbc:mysql://localhost:3306/test_db"
    env@prod: "jdbc:mysql://prod-db.example.com:3306/prod_db"
  username:
    env@test: "test_user"
    env@prod: "prod_user"
  password:
    env@test: "test_password"
    env@prod: "prod_password"
```
To represent this configuration in Java, you can create a **'DatabaseConfig'** POJO class:
**`DatabaseConfig.java`**
``` java
// Read the compound property as a JSON string
String jsonString = provider.getCompoundJSON(new MdcContext(), "service");
```
You can use the **'getCompoundObject'** method to read the database configuration properties as a **'DatabaseConfig'** object:
**`Main.java`**
``` java
MdcContext ctx = new MdcContext();
ctx.put("env", "prod");

DatabaseConfig databaseConfig = provider.getCompoundObject(ctx, "database", DatabaseConfig.class);
```

## Reading list of custom java objects
This feature enables reading an array of compound objects, which can be used as an example for configuring pipelines. Each object in the array represents a stage in the pipeline, allowing for a structured configuration of multi-stage processes. The pipeline configuration can be read into Java objects, providing a flexible and organized way to define complex processing pipelines.

### Example

**`config.yaml`**
``` yaml
pipeline: ["${stage1}", "${stage1}", "${stage3}"]
stage1:
  type: "data-processing"
  mode: "batch"
  input: "data/input.csv"
  output: "data/output1.csv"
stage2:
  type: "data-processing"
  mode: "real-time"
  endpoint: "http://example.com/api"
stage3:
  type: "reporting"
  format: "pdf"
  recipients: ["user1@example.com", "user2@example.com"]
```
This configuration defines a pipeline with three stages. Each stage is represented as the object with specific settings. Here are the corresponding Java classes for each stage:

**`Stage1Config.java`**
``` java
public class Stage1Config {
    private String type;
    private String mode;
    private String input;
    private String output;

    // Getters and setters
}
```

**`Stage2Config.java`**
``` java
public class Stage2Config {
    private String type;
    private String mode;
    private String endpoint;

    // Getters and setters
}
```

**`Stage3Config.java`**
``` java
public class Stage3Config {
    private String type;
    private String format;
    private List<String> recipients;

    // Getters and setters
}
```
To read this configuration into Java objects, you can use the following code:

**`Main.java`**
``` java
Function<String, Class<? extends Object>> classResolver = key -> {
    switch (key) {
        case "stage1": return Stage1Config.class;
        case "stage2": return Stage2Config.class;
        case "stage3": return Stage3Config.class;
        default: throw new IllegalArgumentException("Unknown stage: " + key);
    }
};

List<Object> pipeline = provider.getCompoundObjectListByClass(
    new MdcContext(),
    "pipeline",
    classResolver
);
```
This code uses th **'classResolver'** function to map each stage key to its corresponding Java class. The **'getCompoundObjectListByClass'** method reads the **'pipeline'** key from the configuration and returns a list of objects, each representing a stage in the pipeline.