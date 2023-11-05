> [!WARNING]
> This library has known bugs. It doesn't deal with non-ASCII filenames correctly. It doesn't deal with passwords correctly.

**Blib** is a library for compressing/uncompressing files, based on [Zip Utils](https://www.codeproject.com/Articles/7530/Zip-Utils-Clean-Elegant-Simple-Cplusplus-Win).

# Classes

## HZIP

**HZIP** is a zip file instance, that represents a zip file.

## ZIPENTRY

**ZIPENTRY** is an instance that stores information of the zip file.

<!--
A ZIPENTRY's construction is like this:

|Variant|Type|Description|
|---|---|---|
|index|int|The index of the file.|
|name|TCHAR|The filename.|
|attr|DWORD|The attributes.|
|atime|FILETIME|Last access time.|
|ctime|FILETIME|Creation time.|
|mtime|FILETIME|Last write time.|
|comp_size|
-->

# Functions List

|Function|Description|
|---|---|
|BlibCreateZip%(file$, password$ = "")|Create `file$` as a zip file with the specific password. `password$ = ""` represents no password. Returns a [HZIP](#hzip) instance.|
|BlibOpenZip%(file$, password$ = "")|Open `file$` as a zip file with the specific password. `password$ = ""` represents no password. Returns a [HZIP](#hzip) instance.|
|BlibZipAdd(hzip%, dst$, src$)|Add a file into the zip file. `src$` is the source file's path, and `dst$` is the path of `src$` in the zip file.|
|BlibZipRemove(hzip%, dst$)|Remove a file from the zip file. `dst$` is the file path in the zip file.|
|BlibZipAddFolder(hzip%, dst$)|Add an empty folder in the zip file. `dst$` is the folder path in the zip file.|
|BlibCloseZip(hzip%)|Close a [HZIP](#hzip) instance. All [HZIP](#hzip) must be closed after the operation.|
|BlibGetZipItem%(hzip%, index%)|Get a file from index. Returns a [ZIPENTRY](#zipentry) instance.|
|BlibUnzipItem(hzip%, index%, zipentry%, dst$)|Extract a file by [ZIPENTRY](#zipentry) instance. `dst$` is the extracted file's path.|
|BlibFindZipItem%(hzip%, name$, ic%, zipentry%)|Find a file by filename. If the filename is not case-sensitive, set `ic%` as `True`. Returns the index of the file.|
|BlibSetUnzipBaseDir(hzip%, dir$)|Set the base directory in the zip file.|
|BlibZipEntryName$(zipentry%)|Get the filename by a [ZIPENTRY](#zipentry) instance.|
|BlibUnzip(zip$, dst$, password$ = "")|Extract a zip file. `password$ = ""` represents no password.|

# Changelogs

|Version|Changes|
|---|---|
|v1.01|Removed `BlibZipEntryIndex%(zipentry%)`, `BlibZipEntryAttr%(zipentry%)`, `BlibZipEntryComSize%(zipentry%)`, `BlibZipEntryUncomSize%(zipentry%)`, and `BlibHzipUnused%(hzip%)`.|