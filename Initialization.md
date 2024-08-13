## Initialize configuration source
You can use YAML or JSON as the configuration source.
#### **`Main.java`**
``` java
MdcProvider providerYaml = MdcBuilder.withYaml(YAML_PATH).build();
MdcProvider providerJson = MdcBuilder.withJson(JSON_PATH).build();
```
We plan to support other configuration sources, such as XML or HOCON formats, for more flexible managing of application configurations.

## Hooks
Hooks are functions that modify or process values at specific points when reading configuration files. The configuration builder allows you to add multiple hooks, including hooks based on a pattern, to modify or process configuration values before the library returns them. This can be useful for tasks such as transforming values based on certain conditions or decrypting secret keys.

The following example demonstrates how to decrypt AWS Secret Key:

#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml(YAML_PATH)
        .loadHook("secret_aws_key", value -> decrypt(value))
        .loadHook(Pattern.compile("^aws_.*$"), value -> decrypt(value))
        .build();
```

## Multi file configuration source
Initialize configuration from the folder containing multiple configuration files. Subfolders are not supported.

Example: 
#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml(CONFIG_FOLDER_PATH).build();
```
Also, MDC allows you to include the contents of other configuration files within your main configuration file. This can be useful for organizing and reusing configuration values across multiple files.
To include another configuration file, use the **'includes'** key and specify the path to the needed file. 

Example:
#### **`config.yaml`**
``` yaml
includes:
  prices: price-conf.yaml
  aliases: aliases-conf.yaml
```

## Automatic configuration update
MDC can automatically update the configuration when the source file changes. This can be useful when the configuration changes need to be applied without restarting the application.

To enable automatic update, use the **'autoReload'** method when building the MdcProvider. You can specify the interval at which the configuration file should be checked for changes and provide a callback function to handle the configuration reload attempts.

Example:

#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml("path/to/config.yaml")
                .autoReload(500, MdcCallback.<Integer, MdcException>builder()
                        .onSuccess(count -> {
                            // Handle updated configuration
                        })
                        .onFailure(ex -> {
                            // Handle update failure
                        })
                        .build())
                .build();
```

## Case sensitivity
You can enable case sensitivity for keys and selectors to ensure a consistent case of retrieved configuration values. This may be helpful when case sensitivity is used to handle consistency across different platforms, configuration errors, security measurement, or data integrity. 

To enable case sensitivity, you can use the **'caseSensitive'** method when building the MdcProvider. 

#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml(YAML_PATH).caseSensitive().build();
``` 