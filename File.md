# +Global+

**Name:** append
**Type:** function
**Return type:** bool
**Argument 1 type:** string
**Argument 2 type:** string

{code:javascript}
// add text to an existing data file

File.append("file.txt", "hello world");
{code:javascript}

**Name:** browse
**Type:** function
**Return type:** void

{code:javascript}
// open the script's data folder in File Explorer

File.browse();
{code:javascript}

**Name:** dataPath
**Type:** function
**Return type:** string

{code:javascript}
// returns the physical path to the data folder for this script

var path = File.dataPath();
{code:javascript}

**Name:** delete
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// delete a data file

File.delete("file.txt");
{code:javascript}

**Name:** exists
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// return true if a data file exists

alert(File.exists("file.txt") ? "file exists" : "file does not exist");
{code:javascript}

**Name:** getFiles
**Type:** function
**Return type:** array

{code:javascript}
// return an array containing all the filenames in the script's data folder

var files = File.getFiles();
alert("there are " + files.length + " files in the data folder");
{code:javascript}

**Name:** load
**Type:** function
**Return type:** string
**Argument 1 type:** string

{code:javascript}
// return the contents of a data file

var str = File.load("file.txt");
alert(str);
{code:javascript}

**Name:** playSound
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// play an audio data file
File.playSound("mySound.mp3");
{code:javascript}

**Name:** save
**Type:** function
**Return type:** bool
**Argument 1 type:** string
**Argument 2 type:** string

{code:javascript}
// save or overwrite an existing data file

File.save("file.txt", "hello world");
{code:javascript}

