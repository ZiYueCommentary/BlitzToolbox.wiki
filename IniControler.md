IniControler is a library for read/write .ini files.

# Buffers

*IniControler* has a buffer for reading ini value quickly, called **IniBuffer**.

IniBuffer suggests use for some work that needs to read a big ini file a lot of times, such as the localized file.

IniBuffer's definition depends on the editions of IniControler, see [Unordered Map Edition](#Unordered-Map-Edition).

IniBuffer's construct is like this:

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

IniBuffer also allows import & export buffers, and modification manually.

IniBuffer won't write buffer automatically, you need to invoke the `IniWriteBuffer` function to write an ini file into the buffer.

**Note:** IniBuffer's file path is stored with a string instead of the path, which means `Data/options.ini` and `Data\options.ini` will store in different file buffers.

# Unordered Map Edition

IniControler has two editions: the normal edition and the *Unordered Map Edition*.

Just like its name, *unordered map* means IniBuffer defines with `std::unordered_map` instead of `std::map`.

`std::unordered_map` is slightly different from `std::map`, developers can choose different editions for their demand for the IniBuffer.

In the normal edition, IniBuffer is a *static std::map*, which it defined with `std::map<std::string, std::map<std::string, std::map<std::string, std::string>>>`.

*Unordered Map Edition*'s file description will append "Unordered Map Edition" to notice developers.

<details>
<summary>Difference between <code>std::unordered_map</code> and <code>std::map</code></summary>
<br/>

|Difference|std::map|std::unordered_map|
|:-:|---|---|
|Internal Implementation|Red-Black Tree|Hash Table|
|Time Complexity|`O(logn)`|`O(1)` in the best case|
|Summary|High performance, high space occupancy.|Very High performance, hash tables are more time-consuming to build.|

</details>

# Write ini

IniControler uses Windows API's `WritePrivateProfileStringA` function to write ini files.

# Read ini

IniControler uses a custom read-file function so that values can be saved in buffers, please see source codes.

Also, `foo = bar` will equal `foo=bar`.

# Comments

IniControler will skip all lines that begin with `;`, any comments that didn't begin from head-of-line will not be commented.

# Export ini files

IniControler allows you to export ini files to other file types.

Now IniControler can export ini to `.json`, `.html`, `.xml`, and `.ini`.

IniControler will replace some characters with *predefined entities*.

Note that the sequence of values may be different with ini files because `std::map` and `std::unordered_map` don't follow the ini file's sequence.

## Export to Json

`IniExportJson` and `IniBufferExportJson` functions can export ini to json.

### Parameters

|Parameter|Description|
|---|---|
|path$|The path of the ini file.|
|json$|The path of exported json.|
|isMin%|If equals `True`, then ignore all unnecessary spaces and newlines when exporting.|
|stringOnly%|If equals `False`, then infer the type of value. For example, `123.456` will be inferred and saved with float, `123456` will be inferred and saved with integer, and others will be inferred and saved with string. If equals `True`, then save all values with string.|
|allowBuffer%|If equals `True`, then get ini values from buffer first.|

### Construct

The construct of json will be like this...

```json
{
    "This is a section": {
        "This is a key": "This is a value",
        "This is a key with an integer value": 123456
    },
    "This is another section": {
        "This is a key with a float value": 123.456
    }
}
```

## Export to Html

`IniExportHtml` and `IniBufferExportHtml` functions can export ini to html.

There are two styles of html: the first is **table-style**and the second is **list-style**.

### Parameters

|Parameter|Description|
|---|---|
|path$|The path of the ini file.|
|html$|The path of exported html.|
|isMin%|If equals `True`, then ignore all unnecessary spaces and newlines when exporting.|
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
|isMin%|If equals `True`, then ignore all unnecessary spaces and newlines when exporting.|
|allowBuffer%|If equals `True`, then get ini values from buffer first.|

### Construct

The construct of json will be like this...

```xml
<?xml version="1.0"?>
<file name="Name of ini file">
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
</file>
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
|IniBufferSectionExist%(path$, section$)|Check if that section exists in the buffer.|
|IniBufferKeyExist%(path$, section$, key$)|Check if the key exists in the buffer.|
|IniWriteBuffer(path$, clearPrevious% = 1)|Write a ini into IniBuffer. If `clearPrevious%` equals `True`, then clear the buffer before writing.|
|IniGetString$(path$, section$, key$, defaultValue$ = "", allowBuffer% = 1)|Get string from ini file. If `allowBuffer%` equals `True`, then get the value from the buffer first.|
|IniGetInt%(path$, section$, key$, defaultValue% = 0, allowBuffer% = 1)|Get integer from ini file. If `allowBuffer%` equals `True`, then get the value from the buffer first.|
|IniGetFloat#(path$, section$, key$, defaultValue# = 0.0, allowBuffer% = 1)|Get float from ini file. If `allowBuffer%` equals `True`, then get the value from the buffer first.|
|IniGetBufferString$(path$, section$, key$, defaultValue$ = "")|Get string from buffer.|
|IniGetBufferInt%(path$, section$, key$, defaultValue%)|Get integer from buffer.|
|IniGetBufferFloat#(path$, section$, key$, defaultValue# = 0.0)|Get float from buffer.|
|IniWriteString(path$, section$, key$, value$, updateBuffer% = 1)|Write a string into ini file. If `updateBuffer%` equals `True`, then update the buffer at the same time.|
|IniWriteInt(path$, section$, key$, value%, updateBuffer% = 1)|Write a integer into ini file. If `updateBuffer%` equals `True`, then update the buffer at the same time.|
|IniWriteFloat(path$, section$, key$, value#, updateBuffer% = 1)|Write a float into ini file. If `updateBuffer%` equals `True`, then update the buffer at the same time.|
|IniSectionExist%(path$, section$, allowBuffer% = 1)|Check is that section exist in ini file. If `allowBuffer%` equals `True`, then check if that exists in the buffer first.|
|IniKeyExist%(path$, section$, key$, allowBuffer% = 1)|Check is that key exist in ini file. If `allowBuffer%` equals `True`, then check if that exists in the buffer first.|
|IniExportJson(path$, json$, isMin% = 0, stringOnly% = 0, allowBuffer% = 1)|See [Export to Json](#export-to-json).|
|IniBufferExportJson(path$, json$, isMin% = 0, stringOnly% = 0)|Export a buffer's values, see [Export to Json](#export-to-json).|
|IniExportHtml(path$, html$, isMin% = 0, isList% = 0, allowBuffer% = 1)|See [Export to Html](#export-to-html).|
|IniBufferExportHtml(path$, html$, isMin% = 0, isList% = 0)|Export a buffer's values, see [Export to Html](#export-to-html).|
|IniExportXml(path$, xml$, isMin% = 0, allowBuffer% = 1)|See [Export to Xml](#export-to-xml).|
|IniBufferExportXml(path$, xml$, isMin% = 0)|Export a buffer's values, see [Export to Xml](#export-to-xml).|
|IniCreateSection(path$, section$)|Create a section in the ini file.|
|IniRemoveSection(path$, section$, updateBuffer%)|Remove a section in the ini file.|
|IniRemoveBufferSection(path$, section$)|Remove a section from the buffer.|
|IniRemoveKey(path$, section$, key$, updateBuffer%)|Remove a key from the buffer.|
|IniRemoveBufferKey(path$, section$, key$)|Remove a key from the buffer.|
|IniSetExportBufferValue(buffer%, section$, key$, value$)|Set a value of the exported buffer.|
|IniExportIni(path$, ini$, isMin%, allowBuffer%)|Export an ini to another ini file.|
|IniBufferExportIni(path$, ini$, isMin%)|Export a buffer to an ini file.|

# Changelogs

|Version|Changes|
|---|---|
|v1.06|Added *Unordered Map Edition*.
|v1.05|Added functions for removing sections and keys, and functions for exporting ini files.|
|v1.04|Added export ini file feature.|
|v1.03|Optimization for *IniBuffer*.|
|v1.02|Added functions for checking if section/key exists in the ini file.|
|v1.01|Added `clearPrevious%` parameter for `IniWriteBuffer` function, if equals `True`, then clear buffer before writing.|