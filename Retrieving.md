## Retrieving of configuration values
The MDC library provides a context-based approach to reading configuration values. You can define a context that specifies the conditions or criteria for retrieving configuration values. The context can include information such as environment settings, application modes, or any other relevant parameters. Using this context, the library retrieves the appropriate configuration values, allowing for dynamic and context-aware configuration management in Java applications.

### Example

**`config.yaml`**
``` yaml
database:
  url:
    env@development: "jdbc:mysql://localhost:3306/dev_db"
    env@production:
      region@us-west: "jdbc:mysql://prod-db-us-west.example.com:3306/prod_db"
      region@us-east: "jdbc:mysql://prod-db-us-east.example.com:3306/prod_db"
  username:
    env@development: "dev_user"
    env@production:
      region@us-west: "prod_user_us_west"
      region@us-east: "prod_user_us_east"
  password:
    env@development: "dev_password"
    env@production:
      region@us-west: "prod_password_us_west"
      region@us-east: "prod_password_us_east"
```

Let's retrieve configuration parameters according to the specified context:

**`Main.java`**
``` java
/ Define a context for the configuration
MdcContext context = new MdcContext();
context.put("environment", "production");
context.put("region", "us-west");

// Retrieve a configuration value using the context
String databaseUrl = provider.getString(context, "database.url");

System.out.println("Database URL for production environment in US-West region: " + databaseUrl);
```

## Casting configuration values
To convert configuration values into more specified types, the library provides methods that simplify the retrieval of configuration values in a desired format. Additionally, the library provides methods that return values wrapped in **Optional** for better handling of potential null values. 

These methods allow you to work with configuration values more safely and concisely.

## Casting to primitives
The library includes methods for easy conversion of configuration values to primitive types, such as strings, doubles, booleans, etc. 

### Example
**`Main.java`**
``` java
Double value = provider.getDouble(new MdcContext(), "key");

List<String> list = provider.getStringList(new MdcContext(), "key");

Float optional = provider.getFloat(new MdcContext(), "key");
```

## Casting to map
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

## Custom value conversion
To easily handle non-standard or complex configuration value conversions, you can specify your custom conversion logic for the values. The **'getValue'** method accepts a **'Function<String, T> converter'**, which is applied to the retrieved configuration value before returning it. This enables you to define custom parsing or transformation logic tailored to your specific needs.

### Example
**`Main.java`**
``` java
Function<String, Integer> customConverter = value -> {
    switch (value) {
        case "low":
            return 1;
        case "medium":
            return 2;
        case "high":
            return 3;
        default:
            return 0;
    }
};

// Retrieve the configuration value and apply the custom converter
Integer priority = provider.getValue(new MdcContext(), "priority", customConverter);
```
The **'getValue'** method retrieves the configuration value and applies a custom converter function to it.

## Optionals
The library provides methods that return **'Optional'** values to handle cases where a property may not exist, cannot be found for the given context, or if an exception occurs during retrieval. In such cases, the **'Optional'** will be returned as empty (**'Optional.empty()'**). This enables you to maintain more robust and cleaner code.

### Example
**`Main.java`**
``` java
Optional<String> optionalString = provider.getStringOptional(context, "key");
optionalString.ifPresent(value -> {
    // Process the value
});
```