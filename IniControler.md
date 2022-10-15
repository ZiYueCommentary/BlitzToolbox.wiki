IniControler is a library for read/write .ini files.

# Buffers

*IniControler* has a buffer for read ini value quickly, called **IniBuffer**.

IniBuffer suggest use for some work that need read a big ini file for a lot of times, such as localized file.

IniBuffer is a *static std::map*, which it defined with `std::map<std::string, std::map<std::string, std::map<std::string, std::string>>>`

IniBuffer's construct like:

- *IniBuffer*
  - File1 *(file buffer)*
    - Section1 *(section buffer)*
      - Key1 *(key buffer)*
        - Value
      - Key2
        - Value
    - Section2
      - Key1
        - Value

IniBuffer also allows import & export buffers, and modify manually.

IniBuffer won't write buffer automaticly, you need invoke `IniWriteBuffer` function to write a ini file into buffer.

**Note:** IniBuffer's file path is store with a string instead of path, it means `Data/options.ini` and `Data\options.ini` will store in different file buffers.

# Write ini

IniControler use Windows API's `WritePrivateProfileStringA` function to write ini files.

# Read ini

IniControler use custom read-file function so that values can saved in buffers, please see source codes.

Also, `foo = bar` will equals `foo=bar`.

# Comments

IniControler will skip all lines that begin with `;`, any comments that didn't begin from head-of-line will not be comment.

# Export ini files

IniControler allows you export ini files to other file types.

Now IniControler can export ini to `.json`, `.html`, and `.xml`.

IniControler will replace some characters with *predefined entities*.

Note that sequence of values maybe different with ini files, because `std::map` don't follow ini file's sequence.

## Export to Json

`IniExportJson` and `IniBufferExportJson` functions can export ini to json.

### Parameters

|Parameter|Description|
|---|---|
|path$|The path of ini file.|
|json$|The path of exported json.|
|isMin%|If equals `True`, then ignore all un-necessary spaces and newlines when exporting.|
|stringOnly%|If equals `False`, then infer the type of value. For example, `123.456` will infered and save with float, `123456` will infered and save with integer, other will infered and save with string. If equals `True`, then save all values with string.|
|allowBuffer%|If equals `True`, then get ini values from buffer first.|

### Construct

Construct of json will be like...

```json
{
    "This is a section": {
        "This is a key": "This is a value",
        "This is a key with a integer value": 123456
    },
    "This is another section": {
        "This is a key with a float value": 123.456
    }
}
```

## Export to Html

`IniExportHtml` and `IniBufferExportHtml` functions can export ini to html.

There are two styles of html: first is **table-style**, second is **list-style**.

### Parameters

|Parameter|Description|
|---|---|
|path$|The path of ini file.|
|html$|The path of exported html.|
|isMin%|If equals `True`, then ignore all un-necessary spaces and newlines when exporting.|
|isList%|If equals `True`, then export with **list-style**.|
|allowBuffer%|If equals `True`, then get ini values from buffer first.|

### Table-Style

![](https://user-images.githubusercontent.com/63241389/195991523-093e80f5-ba41-41c9-91eb-2836031061a4.png)

### List-Style

![](https://user-images.githubusercontent.com/63241389/195993171-618f9652-09ff-43e9-8a0c-6e7836f2d72a.png)

## Export to Xml

`IniExportXml` and `IniBufferExportXml` functions can export ini to xml.

### Parameters

|Parameter|Description|
|---|---|
|path$|The path of ini file.|
|xml$|The path of exported xml.|
|isMin%|If equals `True`, then ignore all un-necessary spaces and newlines when exporting.|
|allowBuffer%|If equals `True`, then get ini values from buffer first.|

### Construct

Construct of json will be like...

```xml
<?xml version="1.0"?>
<section>
    <name>This is a section</name>
    <key>
        <name>This is a key</name>
        <value>This is a value</value>
    </key>
    <key>
        <name>foo</name>
        <value>bar</value>
    </key>
</section>
<section>
    <name>This is another section</name>
    <key>
        <name>This is another key</name>
        <value>I&apos;m different...</value>
    </key>
</section>
```

# Functions List

|Function|Description|
|---|---|
|IniClearBuffer(path$)|Clear a buffer.|
|IniClearAllBuffer()|Clear all buffers.|
|IniSetBufferValue(path$, section$, key$, value$)|Set a value in buffer.|
|IniGetBuffer%(path$)|Get a *file buffer*.|
|IniGetAllBuffer%()|Get *IniBuffer*.|
|IniSetBuffer(path$, buffer%)|Set a file buffer.|
|IniSetAllBuffer(buffer%)|Set IniBuffer.|
|IniBufferSectionExist%(path$, section$)|Check is that section exist in buffer.|
|IniBufferKeyExist%(path$, section$, key$)|Check is that key exist in buffer.|
|IniWriteBuffer(path$, clearPrevious% = 1)|Write a ini into IniBuffer. If `clearPrevious%` equals `True`, then clear the buffer before write.|
|IniGetString$(path$, section$, key$, defaultValue$ = "", allowBuffer% = 1)|Get string from ini file. If `allowBuffer%` equals `True`, then get value from buffer first.|
|IniGetInt%(path$, section$, key$, defaultValue% = 0, allowBuffer% = 1)|Get integer from ini file. If `allowBuffer%` equals `True`, then get value from buffer first.|
|IniGetFloat#(path$, section$, key$, defaultValue# = 0.0, allowBuffer% = 1)|Get float from ini file. If `allowBuffer%` equals `True`, then get value from buffer first.|
|IniGetBufferString$(path$, section$, key$, defaultValue$ = "")|Get string from buffer.|
|IniGetBufferInt%(path$, section$, key$, defaultValue%)|Get integer from buffer.|
|IniGetBufferFloat#(path$, section$, key$, defaultValue# = 0.0)|Get float from buffer.|
|IniWriteString(path$, section$, key$, value$, updateBuffer% = 1)|Write a string into ini file. If `updateBuffer%` equals `True`, then update buffer at same time.|
|IniWriteInt(path$, section$, key$, value%, updateBuffer% = 1)|Write a integer into ini file. If `updateBuffer%` equals `True`, then update buffer at same time.|
|IniWriteFloat(path$, section$, key$, value#, updateBuffer% = 1)|Write a float into ini file. If `updateBuffer%` equals `True`, then update buffer at same time.|
|IniSectionExist%(path$, section$, allowBuffer% = 1)|Check is that section exist in ini file. If `allowBuffer%` equals `True`, then check is that exist in buffer first.|
|IniKeyExist%(path$, section$, key$, allowBuffer% = 1)|Check is that key exist in ini file. If `allowBuffer%` equals `True`, then check is that exist in buffer first.|
|IniExportJson(path$, json$, isMin% = 0, stringOnly% = 0, allowBuffer% = 1)|See [Export to Json](#export-to-json).|
|IniBufferExportJson(path$, json$, isMin% = 0, stringOnly% = 0)|Export a buffer's values, see [Export to Json](#export-to-json).|
|IniExportHtml(path$, html$, isMin% = 0, isList% = 0, allowBuffer% = 1)|See [Export to Html](#export-to-html).|
|IniBufferExportHtml(path$, html$, isMin% = 0, isList% = 0)|Export a buffer's values, see [Export to Html](#export-to-html).|
|IniExportXml(path$, xml$, isMin% = 0, allowBuffer% = 1)|See [Export to Xml](#export-to-xml).|
|IniBufferExportXml(path$, xml$, isMin% = 0)|Export a buffer's values, see [Export to Xml](#export-to-xml).|

# Changelogs

|Version|Changes|
|---|---|
|v1.04|Added export ini file feature.|
|v1.03|Optimization for *IniBuffer*.|
|v1.02|Added functions for check is section/key exist in ini file.|
|v1.01|Added `clearPrevious%` parameter for `IniWriteBuffer` function, if equals `True`, then clear buffer before writing.|