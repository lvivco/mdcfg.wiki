## Selectors
Selectors check the environment, platform, or other relevant conditions in which the application is running and establish proper configuration values. The library enables you to define configuration values with the selectors as follows:

1. **Definition:** In your configuration file, provide the selectors for the configuration values within nested structures. Selectors are defined using the **@** symbol followed by the dimension or condition. For example, **`environment@development`**, **`platform@ios`**, **`region@us`**, etc.

3. **Selection:** At run-time, the library evaluates the current application context and selects the appropriate value based on the provided selector.

4. **Priority:** If multiple selectors match the current context, the selector with the most specific match takes precedence using priority given from bottom to top (configurations lower down can override earlier ones). 

5. **Fallback:** You can provide fallback values to handle cases where no selector matches the current context. This ensures that a default value is always available for not specified conditions.

### Example 1

**`config.yaml`**
``` yaml
database:
  type: "mysql"
  connection:
    any@: "default-connection"
    environment@production: "prod-connection"  
    environment@development: 
      any@: "dev-connection" 
      platform@ios: "dev-ios-connection"
      platform@android: "dev-android-connection"
```
The example above illustrates the following selectors:
* **'any@' selector:** Represents the default value when no specific selector matches: **"default-connection"** for **'connection'**.
* **'environment@' selector:** Specifies values based on environments (e.g. development or production): **"prod-connection"** for **"production"** environment.
* **'platform@' selector:** Specifies values based on platforms (e.g., Android or iOS): **"dev-android-connection"** for **"android"** platform.

### Example 2

Providing we have the following context:

* **"environment": "development"**
* **"platform": "ios"**

When retrieving **'connection'**, the MDC follows these steps:

1. Checks whether there is a match for **"development"** environment and **"ios"** platform. Retrieves **"dev-ios-connection"** if found.
2. If no results, then it checks for a match only for **"development"**. Retrieves **"dev-connection"** if found.
3. Falls back to **"default-connection"** if no success.


## Multi-value selectors
Multi-value selectors in the configuration represent lists of values. This is useful when certain properties depend on combinations of values, so a single selector might need to handle multiple inputs or ranges to match those values. The multi-value selectors are denoted with an asterisk (*) after the selector name.

### Example

Let's consider the following configuration for a software product, where the subscription type is based on the selected features:

**`config.yaml`**
``` yaml
subscription:
  any@: basic
  features*@[encryption, audit-logging]: standard
  features*@advanced-analytics: premium
  features*@multi-tenancy: ultra
```

This configuration contains the following selectors:
- **'any@' selector:** Defines the default subscription level as "basic".
- **'features\*@[encryption, audit-logging]'**: Adds the "standard" subscription level if the "encryption" or "audit-logging" features are selected.
- **'features\*@advanced-analytics'**: Upgrades the subscription level to "premium" if the "advanced-analytics" feature is selected.
- **'features\*@multi-tenancy'**: Upgrades the subscription level to "ultra" if the "multi-tenancy" feature is selected.

Such configuration provides flexibility in defining subscription levels based on the selected features:

**`Main.java`**
``` java
MdcContext ctx = ContextBuilder.init().features(List.of("audit-logging")).build()
String subscription = provider.getString(ctx, "subscription");
```

## Numeric and range selectors
Numeric and range selectors in the configuration define different values or behaviors based on numeric conditions. These selectors provide a flexible way to define behavior or values based on numeric conditions, allowing for more dynamic and adaptable configurations.

The numeric and range selectors are defined as follows: 
- **Numeric selector: 'selector@value'**: Selects the value based on the exact numeric value of the selector.
- **Range selector: 'selector@[start..end]'**: Selects the value for a range of values, including both the start and end values.
- **Excluding range selector: 'selector@[!start..end]'**: Selects the value for a range of values, excluding the start value but including the end value.

### Example

**`config.yaml`**
``` yaml
final_grade:
  score@[..50]: "F"
  score@[!50..60]: "D"
  score@[!60..70]: "C"
  score@[!70..80]: "B"
  score@[!80..100]: "A"
```
## Grouped selectors
You can group several dimensions or conditions under one selector if they match the same configuration value. This allows for a more concise and elegant structure of the configuration. The priority for retrieving values is set from bottom to top.

### Example
**`config.yaml`**
``` yaml
database:
  any@: "MySQL"
  environment@[prod, stage]: "MongoDB"
  environment@dev: "PostgreSQL"
```
In this example, both the **`prod`** and **`stage`** environments are assigned to the same database. Based on the provided context, the library will retrieve the value for the appropriate environment.

## Nested properties
The MDC library supports nested properties in the configuration, allowing you to organize related settings under a common hierarchy.

### Example

**`config.yaml`**
``` yaml
project:
  name: "Awesome Project"
  type: "Web Application"
  stack:
    frontend: "React"
    backend: "Java"
    database: "MongoDB"
```
You can access nested properties using dot (.) notation. For example, to retrieve the front-end framework:

**`Main.java`**
``` java
String frontend = provider.getString(new MdcContext(), "project.stack.frontend");
```

## References in values
References allow you to use the value of one key as the value of another key in the configuration file. This makes the configuration more flexible and adaptable to different contexts.

### Example
In this configuration, **theme-info** and **language-info** keys use the values of **theme** and **language** keys from the **settings** section:

**`config.yaml`**
``` yaml
settings:
  theme: "dark"
  language: "en"

labels:
  welcome-message: "Welcome to our app!"
  theme-info: "Current theme is ${settings.theme}"
  language-info: "Selected language is ${settings.language}"
```
This feature allows you to easily create dynamic messages and text strings using values from other keys in the configuration:

**`Main.java`**
``` java
String themeInfo = provider.getString(new MdcContext(), "labels.theme-info");
// themeInfo = "Current theme is dark"

String languageInfo = provider.getString(new MdcContext(), "labels.language-info");
// languageInfo = "Selected language is en"
```

## Aliases
Aliases allow you to define shorthand names for configuration keys, making it easier to reference and maintain configuration files.

Aliases are defined in the **`aliases`** section of the configuration file. Each alias maps a short, easy-to-remember name to a longer, more complex key. 

### Example

**`config.yaml`**
``` yaml
aliases:
  region@US:
    subscription@standard: plan@us-standard
    subscription@premium: plan@us-premium

storage-capacity:
  plan@us-standard: 500
  plan@us-premium: 1000    
```
Here, the alias **'region@US'** is defined to simplify the reference to subscription plans in the US region. By using aliases for the subscription plans (**'subscription@standard'** and **'subscription@premium'**), you can easily reference these storage capacities in your code.

## Case sensitivity for keys and selectors
The MDC library recognizes and handles case sensitivity for keys and selectors to ensure the correct retrieval of configuration values. This enables data integrity and prevents configuration errors.

### Example

**`config.yaml`**
``` yaml
supported-languages:
  any@: en
  region@CA: en, fr
  region@DE: de
```

The provided selector, **'region@ca'**, does not match the case of any specified selectors in the configuration. As a result, the library will return the default value specified under the **'@any'** selector, which is **en**.