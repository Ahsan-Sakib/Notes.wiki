# Basic
`var newVariable ` for variable name `newVariable`

`let newConst` for constant name `newConst`
## Declaring Constants and Variables
> let maximumNumberOfLoginAttempts = 10

>  var currentLoginAttempt = 0

> var x = 0.0, y = 0.0, z = 0.0
### Type Annotations
> var welcomeMessage: String

> var red, green, blue: Double
### Print function
print(_:separator:terminator:)
``
print("ahsanul",terminator:"")

print("kabir",terminator:"")
``
* output will be `ahsanulkabir`
* String Interpolation
> print("The current value of friendlyWelcome is \\(friendlyWelcome)")
### Integer Bounds

> let minValue = UInt8.min
***

Double has a precision of at least 15 decimal digits, whereas the precision of Float can be as little as 6 decimal digits. The appropriate floating-point type to use depends on the nature and range of values you need to work with in your code. In situations where either type would be appropriate, Double is preferred
***

## Tuple
* Tuples group multiple values into a single compound value

`
let http = (404,"not found")
print(http.0)//for printing 404
`

let (statusCode, statusMessage) = http404Error
2 print("The status code is \(statusCode)")
3 // Prints "The status code is 404"
4 print("The status message is \(statusMessage)")
5 // Prints "The status message is Not Found"


let http200Status = (statusCode: 200, description: "OK")

***

You can’t use nil with non-optional constants and variables. If a constant or variable in your code needs to work with the
absence of a value under certain conditions, always declare it as an optional value of the appropriate type.

***

Trying to use ! to access a nonexistent optional value triggers a runtime error. Always make sure that an optional contains a non-
nil value before using ! to force-unwrap its value



