## Library overview
The Multidimensional Configurations (MDC) library is designed to manage complex configurations in Java applications. It allows configurations to be organized in a structured manner, supporting multiple dimensions for environment-specific settings, feature toggles, and application modes. This enables developers to easily apply the right configurations in the right context, leading to more efficient and flexible configuration management.

## Key features
* Sources of configuration
  * [Builder](https://github.com/lvivco/mdcfg/wiki/Initialization#initialize-configuration-source): Initialize configuration source with different methods.
  * [Hooks](https://github.com/lvivco/mdcfg/wiki/Initialization#hooks): Modify or process configuration values while reading the configuration.
  * [Multi file source](https://github.com/lvivco/mdcfg/wiki/Initialization#multi-file-source): Load configuration from multiple files.
  * [Auto-reloads](https://github.com/lvivco/mdcfg/wiki/Initialization#automatic-configuration-update): Enable automatic configuration update upon changes.

* Multidimensional configuration
  * [Selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#multidimensional-configuration): Configure different values that depends on a provided context.
  * [Nested properties](https://github.com/lvivco/mdcfg/wiki/Configuration#nested-properties): Organize configuration in nested structures.
  * [Numeric and range selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#numeric-and-range-selectors): Select configurations based on numeric values or ranges.
  * [Multi value selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#multi-value-selectors): Handle configurations with multiple values.
  * [References in values](https://github.com/lvivco/mdcfg/wiki/Configuration#references-in-values): Refer to other configuration values within a value.
  * [Aliases](https://github.com/lvivco/mdcfg/wiki/Configuration#aliases): Simplify configuration reference through defined aliases.

* Casting configuration values
  * [Casting to primitives](https://github.com/lvivco/mdcfg/wiki/Retrieving#casting-configuration-values): Converse configuration values to primitive types.
  * [Custom value conversion](https://github.com/lvivco/mdcfg/wiki/Retrieving#custom-value-conversion): Customize conversion of configuration values.
  * [Optionals](https://github.com/lvivco/mdcfg/wiki/Retrieving#optionals): Handle potential null values.

* Compound properties
  * [Reading as a map](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-compound-properties-as-a-map): Read compound properties as a map.
  * [Reading as JSON](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-compound-properties-as-json): Interpret compound properties as JSON strings.
  * [Reading as custom Java objects](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-properties-as-custom-java-objects): Read properties as custom Java objects.
  * [Reading lists of custom Java objects](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-list-of-custom-java-objects): Read lists of custom Java objects from properties.
