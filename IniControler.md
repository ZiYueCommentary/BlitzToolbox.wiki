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
  - File2
    - Section1
      - Key1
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