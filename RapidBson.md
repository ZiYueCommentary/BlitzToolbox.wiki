> [!WARNING]
> RapidBson is underdeveloping for now. The features which it should have are not fully implemented yet.

> [!Important]
> RapidBson is a Blitz3D TSS exclusive library.
>
> It contains [Userlib Exception Capturing](https://github.com/ZiYueCommentary/Blitz3D/blob/main/EXTENDING.md#throwing-exceptions-in-dlls) for handling errors.  This feature will help developers to catch and handle exceptions, but in non-Blitz3D-TSS-engine, throws "Unknown runtime exception", even exceptions that should not crash the program.
>
> If you want to use this library in other engines, you have to make sure that your codes are very stable and always run as expected.

RapidBson is a library that introduced [RapidJSON](http://rapidjson.org/) to Blitz3D.

RapidBson allows comments, you can use `//` or `/* */` to leave comments.

# Glossary

## Handle

Handle is an abstract [reference](https://en.wikipedia.org/wiki/Reference_(computer_science)) to a [resource](https://en.wikipedia.org/wiki/System_resource) that is used when [application software](https://en.wikipedia.org/wiki/Application_software) references [blocks](https://en.wikipedia.org/wiki/Block_(data_storage)) of [memory](https://en.wikipedia.org/wiki/Memory_(computing)) or objects.

See also: https://en.wikipedia.org/wiki/Handle_(computing)

## JsonVariable

**JsonVariable** is an object which contains handle's type ([VariableType](#variabletype)) and data. `JsonParseFromString`, `JsonParseFromFile`, `JsonGetValue`, and `JsonGetArrayValue` returns JsonVariable.

## VariableType

**VariableType** is an enum which contains in [JsonVariable](#jsonvariable) for indicating the type of handle. There are four types available in RapidBson.

### Document

**Document** is a JSON document.

### Value

**Value** is a JSON value. It can be a string, number, array, another JSON value, or null.

### Array

**Array** is a JSON array.

### Null

**Null** is a placeholder that the function returns when it meets an error. This makes sure that RapidBson won't crash the program.

# Parsing the JSON

## Parse errors

|Name|Code|Message|
|:--:|:--:|---|
|JsonParseErrorInvalidDocumentHandle|-1|Invalid JSON document handle.|
|JsonParseErrorNone|0|No error.|
|JsonParseErrorDocumentEmpty|1|The document is empty.|
|JsonParseErrorDocumentRootNotSingular|2|The document root must not be followed by other values.|
|JsonParseErrorValueInvalid|3|Invalid value.|
|JsonParseErrorObjectMissName|4|Missing a name for object member.|
|JsonParseErrorObjectMissColon|5|Missing a colon after a name of object member.|
|JsonParseErrorObjectMissCommaOrCurlyBracket|6|Missing a comma or '}' after an object member.|
|JsonParseErrorArrayMissCommaOrSquareBracket|7|Missing a comma or ']' after an array element.|
|JsonParseErrorStringUnicodeEscapeInvalidHex|8|Incorrect hex digit after `\u` escape in string.|
|JsonParseErrorStringUnicodeSurrogateInvalid|9|The surrogate pair in string is invalid.|
|JsonParseErrorStringEscapeInvalid|10|Invalid escape character in string.|
|JsonParseErrorStringMissQuotationMark|11|Missing a closing quotation mark in string.|
|JsonParseErrorStringInvalidEncoding|12|Invalid encoding in string.|
|JsonParseErrorNumberTooBig|13|Number too big to be stored in double.|
|JsonParseErrorNumberMissFraction|14|Miss fraction part in number.|
|JsonParseErrorNumberMissExponent|15|Miss exponent in number.|
|JsonParseErrorTermination|16|Terminate parsing due to Handler error.|
|JsonParseErrorUnspecificSyntaxError|17|Unspecific syntax error.|

# Functions List

|Function|Description|
|---|---|
|JsonParseFromString%(json$)|Get a [Document](#document) instance by parsing a string.|
|JsonParseFromFile%(json$)|Get a [Document](#document) instance by parsing a file.|
|JsonParseFromStream%(stream%)|Get a [Document](#document) instance by parsing a Blitz3D stream.|
|JsonHasParseError%(document%)|Check whether the document is being parsed correctly.|
|JsonGetParseErrorCode%(document%)|Get parse-error-code of the document.|
|JsonGetParseErrorMessage$(code%)|Get the parse-error-message from the code.|
|JsonHasMember%(object%, name$)|Check whether the value exists in the object.|
|JsonGetValue%(object%, name$)|Get a [Value](#value) instance by an [Object](#object).|
|JsonIsString%(value%)|Check the value is a string.|
|JsonIsInt%(value%)|Check the value is an integer.|
|JsonIsFloat%(value%)|Check the value is a float.|
|JsonIsBoolean%(value%)|Check the value is a boolean.|
|JsonIsArray%(value%)|Check the value is an array.|
|JsonIsObject%(value%)|Check the value is a JSON object.|
|JsonIsNull%(object%)|Check the [Object](#object) is null.|
|JsonGetString$(value%)|Returns the value as a string, or returns `0` if the value is not a string.|
|JsonGetInt%(value%)|Returns the value as an integer, or returns `0` if the value is not an integer.|
|JsonGetFloat#(value%)|Returns the value as a float, or returns `0` if the value is not a float.|
|JsonGetBoolean%(value%)|Returns the value as a boolean, or returns `0` if the value is not a boolean.|
|JsonGetArray%(value%)|Returns the value as an array, or returns `0` if the value is not an array.|
|JsonGetArraySize%(value%)|Get the size of the array.|
|JsonGetArrayValue%(array%, index%)|Get the specific value from the array. The index starts from `0`.|
|JsonGetArrayCapacity%(array%)|Get the capacity of the array.|