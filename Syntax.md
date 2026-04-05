TODO: Describe syntax of Laskin language here.

# Symbols

TODO: Describe symbols here and how they are converted into numbers when they seem to contain numerical data.

## Supported measurement units

### Length

|Symbol|Unit      |
|------|----------|
|`mm`  |millimeter|
|`cm`  |centimeter|
|`m`   |meter     |
|`km`  |kilometer |

### Mass

|Symbol|Unit     |
|------|---------|
|`mg`  |milligram|
|`g`   |gram     |
|`kg`  |kilogram |

### Time

|Symbol|Unit       |
|------|-----------|
|`ms`  |millisecond|
|`s`   |second     |
|`min` |minute     |
|`h`   |hour       |
|`d`   |day        |

# Strings

TODO: Describe string literal syntax here.

# Vector literals

TODO: Describe vector literal syntax here.

For example a vector of numbers:

```
[1, 2, 3]
```

And vector of strings:

```
["foo", "bar", "baz"]
```

Vector of mixed data:

```
[1, "foo", true]
```

# Record literals

TODO: Describe record literal syntax here.

# Quotes

TODO: Describe what quotes are and how they are constructed here.

# Definitions

TODO: Describe definitions and how they are used here.

Example of simple variable definition:

```
5 -> some-number
```

And function definition:

```
( ( "Hello, World" . ) 3 times ) -> say-hello-3-times
```