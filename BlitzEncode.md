BlitzEncode is a library for converting encoding.

[Blitz3D TSS](https://github.com/ZiYueCommentary/Blitz3D) is UTF-8 support, but this also made "[mojibake](https://en.wikipedia.org/wiki/Mojibake)" when interacting with Windows system.

This library can convert encoding, making the engine can interact with the system.

Although code page `0` is mean **ACP** too, but we still suggest you use `GetCodePage()` function.

**Note:** For [Blitz3D TSS (ZiYueCommentary)](https://github.com/ZiYueCommentary/Blitz3D), this library can remove. For interacting with the system, text only need convert between UTF-8 and ANSI. **Blitz3D TSS (ZiYueCommentary)** already had `ConvertToUTF8` and `ConvertToANSI` function.

# Header file

`BlitzEncode.bb` contains almost ALL code pages, `ConvertANSItoUTF8` and `ConvertUTF8toANSI` are defined in header file too.

# Functions List

|Function|Description|
|---|---|
|ConvertEncoding$(txt$, sourceCodePage%, destCodePage%)|Convert a string to a specify encoding. `sourceCodePage%` is current text's encoding, `destCodePage%` is that string will be convert to.|
|GetCodePage%()|Get current code page (ACP).|
|ConvertANSItoUTF8$(txt$)|Convert an ANSI string to UTF-8 string.|
|ConvertUTF8toANSI$(txt$)|Convert a UTF-8 string to ANSI string.|


