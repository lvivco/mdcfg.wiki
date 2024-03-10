## User Guide
The MDC (Multidimensional Configurations) library is designed to help developers manage complex configurations in Java applications. It allows configurations to be organized in a structured manner, supporting multiple dimensions for examples environment-specific settings, feature toggles, and application modes. This enables developers to easily manage and apply the right configurations in the right context, leading to more efficient and flexible configuration management.

## Key Features
* Different Sources of Configuration:
* Hooks: Customizable methods to modify or process configuration values.
  * Multi-file Source: Capability to load configuration from multiple files.
  * Auto-reloads: Automatic updating of configuration upon changes.
  * Multidimensional Configuration:
* Nested Properties: Support for organizing configuration in nested structures.
  * Numeric and Range Selectors: Ability to select configurations based on numeric values or ranges.
  * Multi-Value Selectors: Support for configurations with multiple values.
  * References in Values: Ability to refer to other configuration values within a value.
  * Aliases: Simplification of configuration referencing through defined aliases.
* Casting Configuration Values:
  * Casting to Primitives: Conversion of configuration values to primitive types.
  * Custom Value Conversion: Customized conversion of configuration values.
  * Optionals: Return of Optional values for configurations, allowing for handling of potential null values.
* Compound Properties:
  * Reading as a Map: Capability to read compound properties as a map.
  * Reading as JSON: Ability to interpret compound properties as JSON strings.
  * Reading as Custom Java Objects: Support for reading properties as custom Java objects.
  * Reading Lists of Custom Java Objects: Ability to read lists of custom Java objects from properties.
