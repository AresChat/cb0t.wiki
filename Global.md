# +Global+

**Name:** alert
**Type:** function
**Return type:** void
**Argument 1 type:** string

```js
// show a message box with OK button

alert("hello world");
```

**Name:** canHTML
**Type:** function
**Return type:** bool

```js
// show a message box if HTML is enabled

if (canHTML())
    alert("cb0t is configured to receive HTML from chatrooms");
```

**Name:** clearInterval
**Type:** function
**Return type:** bool
**Argument 1 type:** int

```js
// delete a reoccurring timer

clearInterval(timer_id);
```

**Name:** clearTimeout
**Type:** function
**Return type:** bool
**Argument 1 type:** int

```js
// delete a timer
clearTimeout(timer_id);
```

**Name:** clientVersion
**Type:** function
**Return type:** string

```js
// get the version of cb0t

var version = clientVersion();
alert("you are using " + version);
```

**Name:** confirm
**Type:** function
**Return type:** bool
**Argument 1 type:** string

```js
// show a message box with OK and Cancel buttons

var result = confirm("click a button");

if (result == true)
    alert("you clicked OK");
else
    alert("you clicked cancel");
```

**Name:** getControlById
**Type:** function
**Return type:** ICustomUI
**Argument 1 type:** string

```js
// get a UI control by it's id

var textbox = getControlById("my_textbox");
textbox.value = "hello world";
```

**Name:** include
**Type:** function
**Return type:** bool
**Argument 1 type:** string

```js
// load additional source code into a script

var result = include("extra_code.js");

if (result == true)
    alert("it loaded successfully");
```

**Name:** openBrowser
**Type:** function
**Return type:** bool
**Argument 1 type:** string

```js
// open the default web browser

var result = openBrowser("http://www.google.com/");

if (result == true)
    alert("it opened successfully");
```

**Name:** room
**Type:** function
**Return type:** [Room](https://cb0t.codeplex.com/wikipage?title=Room)
**Argument 1 type:** string

```js
// find a Room object

var my_room = room("noobs");
alert("topic is " + my_room.topic);
```

**Name:** rooms
**Type:** function
**Return type:** void
**Argument 1 type:** function

```js
// action all rooms currently open

rooms(function (roomobj)
{
    var name = roomobj.name;
    var topic = roomobj.topic;
    alert(name + "'s topic is " + topic);
});
```

**Name:** scriptName
**Type:** function
**Return type:** string

```js
// get the name of the current script

var name = scriptName();
alert("this script is called " + name);
```

**Name:** scriptVersion
**Type:** function
**Return type:** string

```js
// get the version of the script model

var version = scriptVersion();
alert("your client supports " + version + " and below");
```

**Name:** setInterval
**Type:** function
**Return type:** int
**Argument 1 type:** function
**Argument 2 type:** int

```js
// create a reoccurring timer

var timer_id = setInterval(function ()
{
    alert("this message appears every 1 second");
}, 1000);
```

**Name:** setTimeout
**Type:** function
**Return type:** int
**Argument 1 type:** function
**Argument 2 type:** int

```js
// create a timer

var timer_id = setTimeout(function ()
{
    alert("your timer has completed");
}, 1000);
```