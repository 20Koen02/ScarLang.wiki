## Syntax
Here, `name` is the variable name and `val` is the value you want to assign
```
var name = val
```

## Types
Supported types are: `string, integer, float, array, function`  
Booleans are implemented as integers, where `1` is true and `0` is false

## Example
```
# Assign
var stringVariable = "Hello!"
var integerVariable = 1
var floatVariable = 1.0
var arrayVariable = ["Hello", "world"]
var anonymousFuncVariable = func(prefix) -> prefix + "!"
var anonymousMultiFuncVariable = func(prefix) {
    return prefix + "!"
} 
var resolvedExpression = 123 == 123  # 1

# Reassign
var stringVariable = "Hey!"
```

## More on types
### String
```
var str = "hell"

# Reassign extended string
var str = str + "o"  # "hello"

# Reassign repeated string
var str = str * 2  # "hellohello"

# Check if type is string
isString(str)  # 1

# Check if empty (falsy or truthy)
isTrue(str)  # 0
```