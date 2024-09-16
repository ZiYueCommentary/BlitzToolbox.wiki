![](https://img.shields.io/badge/RapidBson%20is-In%20developing%20stage-orange?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEgAAABICAMAAABiM0N1AAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAK7OHOkAAABRUExURUdwTAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAP+6AOlFVoFcANHR0fLXyubm5nRxcL6so3ogKejDYNuMlCYUE9M9TV5eXjY2NpsrN3eIC8wAAAAKdFJOUwBhfdU6shLvMvLfnZVbAAABOUlEQVRYw+3Y3XKDIBAFYKLhT40RTdXk/R+0sCECvWiGXTqddjiXXnyzB2UcYKzmh6KaVnaSN4LGCN756IY0TtuFcPxQSnZxOM1ZH9uwLSA1FGcZINvq1kmQHSthR/riDINr12Kd/SNAbiSJdcYxktwTnGPGMZIwE3lnmmLpkb9Gr3mmRFqz39qxPokEn6TKdy63MZGW7D3inb5PJHBagXESaXcPpcI5kWRoziGRHS8VcEAq4lipkNNffs056+pUpzp/2NGlnHN1/q3zzf8iy2G8kCMKOezkzhdXG6IDzUwKoRxoNicQygnNrjQnNHthSCc08xDSgWYxhHWg2d0cEtqBZrt5SrNZsc6zmbGZvYJ0fDOz348zuEQ5zG38SLHnFIVymE5vBE7oywVeRIkuKWgKSFxLulLzJp/tEkQNEvblvwAAAABJRU5ErkJggg==)

RapidBson is a library that introduced [RapidJSON](http://rapidjson.org/) to Blitz3D.

RapidBson allows comments, you can use `//` or `/* */` to leave comments.

# Glossary

## Object

**Object** represents *any classes* (`void*`), which means the variant type may be [Document](#document) or [Value](#value).

The parameter `object%` allows developers to pass the document or value.

## Document

**Document** is a JSON document instance.

## Value

**Value** is a JSON value. It can be a string, number, array, JSON object, or null.

# Functions List

|Function|Description|
|---|---|
|JsonParseFromString%(json$)|Get a [Document](#document) instance by parsing a string.|
|JsonParseFromFile%(json$)|Get a [Document](#document) instance by parsing a file.|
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