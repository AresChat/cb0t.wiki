# +Global+

**Name:** alert
**Type:** function
**Return type:** void
**Argument 1 type:** string

{code:javascript}
// show a message box with OK button

alert("hello world");
{code:javascript}

**Name:** canHTML
**Type:** function
**Return type:** bool

{code:javascript}
// show a message box if HTML is enabled

if (canHTML())
    alert("cb0t is configured to receive HTML from chatrooms");
{code:javascript}

**Name:** clearInterval
**Type:** function
**Return type:** bool
**Argument 1 type:** int

{code:javascript}
// delete a reoccurring timer

clearInterval(timer_id);
{code:javascript}

**Name:** clearTimeout
**Type:** function
**Return type:** bool
**Argument 1 type:** int

{code:javascript}
// delete a timer

clearTimeout(timer_id);
{code:javascript}

**Name:** clientVersion
**Type:** function
**Return type:** string

{code:javascript}
// get the version of cb0t

var version = clientVersion();
alert("you are using " + version);
{code:javascript}

**Name:** confirm
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// show a message box with OK and Cancel buttons

var result = confirm("click a button");

if (result == true)
    alert("you clicked OK");
else
    alert("you clicked cancel");
{code:javascript}

**Name:** getControlById
**Type:** function
**Return type:** ICustomUI
**Argument 1 type:** string

{code:javascript}
// get a UI control by it's id

var textbox = getControlById("my_textbox");
textbox.value = "hello world";
{code:javascript}

**Name:** include
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// load additional source code into a script

var result = include("extra_code.js");

if (result == true)
    alert("it loaded successfully");
{code:javascript}

**Name:** openBrowser
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// open the default web browser

var result = openBrowser("http://www.google.com/");

if (result == true)
    alert("it opened successfully");
{code:javascript}

**Name:** room
**Type:** function
**Return type:** [Room](https://cb0t.codeplex.com/wikipage?title=Room)
**Argument 1 type:** string

{code:javascript}
// find a Room object

var my_room = room("noobs");
alert("topic is " + my_room.topic);
{code:javascript}

**Name:** rooms
**Type:** function
**Return type:** void
**Argument 1 type:** function

{code:javascript}
// action all rooms currently open

rooms(function (roomobj)
{
    var name = roomobj.name;
    var topic = roomobj.topic;
    alert(name + "'s topic is " + topic);
});
{code:javascript}

**Name:** scriptName
**Type:** function
**Return type:** string

{code:javascript}
// get the name of the current script

var name = scriptName();
alert("this script is called " + name);
{code:javascript}

**Name:** scriptVersion
**Type:** function
**Return type:** string

{code:javascript}
// get the version of the script model

var version = scriptVersion();
alert("your client supports " + version + " and below");
{code:javascript}

**Name:** setInterval
**Type:** function
**Return type:** int
**Argument 1 type:** function
**Argument 2 type:** int

{code:javascript}
// create a reoccurring timer

var timer_id = setInterval(function ()
{
    alert("this message appears every 1 second");
}, 1000);
{code:javascript}

**Name:** setTimeout
**Type:** function
**Return type:** int
**Argument 1 type:** function
**Argument 2 type:** int

{code:javascript}
// create a timer

var timer_id = setTimeout(function ()
{
    alert("your timer has completed");
}, 1000);
{code:javascript}