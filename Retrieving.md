## Retrieving config
The library provides a context-based approach to reading configuration values. Developers can define a context that specifies the conditions or criteria for retrieving configuration values. The context can include information such as environment settings, application modes, or any other relevant parameters. Using this context, the library retrieves the appropriate configuration values, allowing for dynamic and context-aware configuration management in Java applications.
Example:
#### **`config.yaml`**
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
Reading a configuration with context:
#### **`Main.java`**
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
The library provides methods to cast configuration values to different types. These methods simplify the retrieval of configuration values in the desired format. In addition to that the MDC library provides methods that return values wrapped in Optional for better handling of potential null values. These methods allow developers to work with configuration values in a safer and more concise way.

## Casting to primitives
The library includes methods for easy conversion of configuration values to primitive types, such as strings, doubles, booleans, etc. Below are examples
#### **`Main.java`**
``` java
Double value = provider.getDouble(new MdcContext(), "key");

List<String> list = provider.getStringList(new MdcContext(), "key");

Float optional = provider.getFloat(new MdcContext(), "key");
```

## Custom value conversion
There is method for custom value conversion, allowing developers to specify their own conversion logic for configuration values. The **'getValue'** method accepts a **'Function<String, T> converter'**, which is applied to the retrieved configuration value before returning it. This enables developers to define custom parsing or transformation logic tailored to their specific needs.

Example:

The **'getValue'** method retrieves a configuration value and applies a custom converter function to it.
#### **`Main.java`**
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
By providing a custom converter function, developers can easily handle non-standard or complex configuration value conversions in a flexible and reusable manner.

## Optionals
The library provides methods that return **'Optional'** values to handle scenarios where a property may not exist, cannot be found for the given context, or if an exception occurs during retrieval. In such cases, the **'Optional'** returned will be empty (**'Optional.empty()'**).

Usage:

#### **`Main.java`**
``` java
Optional<String> optionalString = provider.getStringOptional(context, "key");
optionalString.ifPresent(value -> {
    // Process the value
});
```
By using **Optional**, you can gracefully handle cases where property values are missing or inaccessible, leading to more robust and cleaner code.