## Initialize configuration source
You can use yaml or json as configuration source.
#### **`Main.java`**
``` java
MdcProvider providerYaml = MdcBuilder.withYaml(YAML_PATH).build();
MdcProvider providerJson = MdcBuilder.withJson(JSON_PATH).build();
```
In the future we plan to add support for additional types of configuration sources, such as XML or HOCON formats, to provide more flexibility in managing application configurations.

## Hooks
Config builder allows you to use hooks to modify or process configuration values before they are returned by the library. This can be useful for tasks such as decrypting secret keys or transforming values based on certain conditions.
Example:

### Decrypting AWS Secret Key
Hooks are functions that are called when reading properties from the configuration file, allowing you to modify or process the values. Builder allows you to add multiple hooks and also add hooks based on a pattern. For example:
#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml(YAML_PATH)
        .loadHook("secret_aws_key", value -> decrypt(value))
        .loadHook(Pattern.compile("^aws_.*$"), value -> decrypt(value))
        .build();
```

## Multi file source
Initialize config with a path to the folder containing configuration files. Subfolders are not supported.
#### **`Main.java`**
``` java
MdcProvider provider = MdcBuilder.withYaml(CONFIG_FOLDER_PATH).build();
```
Also, MDC allows you to include the contents of other configuration files within your main configuration file. This feature can be useful for organizing and reusing configuration values across multiple files.
To include another configuration file, use the includes directive followed by the path to the file you want to include. For example:
#### **`config.yaml`**
``` yaml
includes:
  prices: price-conf.yaml
  aliases: aliases-conf.yaml
```

## Automatic Configuration Update
MDC provides a feature for automatically updating the configuration when the source file changes. This can be useful in situations where the configuration needs to be reloaded dynamically without restarting the application.

Usage:

To enable automatic configuration update, use the autoReload method when building the MdcProvider. You can specify the interval at which the configuration file should be checked for changes and provide a callback function to handle the updated configuration.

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
