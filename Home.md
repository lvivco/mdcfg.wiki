## User Guide
The MDC (Multidimensional Configurations) library is designed to help developers manage complex configurations in Java applications. It allows configurations to be organized in a structured manner, supporting multiple dimensions for examples environment-specific settings, feature toggles, and application modes. This enables developers to easily manage and apply the right configurations in the right context, leading to more efficient and flexible configuration management.

## Key Features
* Different Sources of Configuration:
  * [Builder](https://github.com/lvivco/mdcfg/wiki/Initialization#initialize-configuration-source): Support different method of initialization
  * [Hooks](https://github.com/lvivco/mdcfg/wiki/Initialization#hooks): Customizable methods to modify or process configuration values.
  * [Multi file source](https://github.com/lvivco/mdcfg/wiki/Initialization#multi-file-source): Capability to load configuration from multiple files.
  * [Auto-reloads](https://github.com/lvivco/mdcfg/wiki/Initialization#automatic-configuration-update): Automatic updating of configuration upon changes.
* Multidimensional Configuration:
  * [Selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#multidimensional-configuration): Configure different values that depends on context provided
  * [Nested Properties](https://github.com/lvivco/mdcfg/wiki/Configuration#nested-properties): Support for organizing configuration in nested structures.
  * [Numeric and Range Selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#numeric-and-range-selectors): Ability to select configurations based on numeric values or ranges.
  * [Multi-Value Selectors](https://github.com/lvivco/mdcfg/wiki/Configuration#multi-value-selectors): Support for configurations with multiple values.
  * [References in Values](https://github.com/lvivco/mdcfg/wiki/Configuration#references-in-values): Ability to refer to other configuration values within a value.
  * [Aliases](https://github.com/lvivco/mdcfg/wiki/Configuration#aliases): Simplification of configuration referencing through defined aliases.
* Casting Configuration Values:
  * [Casting to Primitives](https://github.com/lvivco/mdcfg/wiki/Retrieving#casting-configuration-values): Conversion of configuration values to primitive types.
  * [Custom Value Conversion](https://github.com/lvivco/mdcfg/wiki/Retrieving#custom-value-conversion): Customized conversion of configuration values.
  * [Optionals](https://github.com/lvivco/mdcfg/wiki/Retrieving#optionals): Return of Optional values for configurations, allowing for handling of potential null values.
* Compound Properties:
  * [Reading as a Map](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-compound-properties-as-a-map): Capability to read compound properties as a map.
  * [Reading as JSON](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-compound-properties-as-json): Ability to interpret compound properties as JSON strings.
  * [Reading as Custom Java Objects](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-properties-as-custom-java-objects): Support for reading properties as custom Java objects.
  * [Reading Lists of Custom Java Objects](https://github.com/lvivco/mdcfg/wiki/Compound-properties#reading-list-of-custom-java-objects): Ability to read lists of custom Java objects from properties.
