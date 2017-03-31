# **Registry**

**Name:** exists
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// returns true if a value exists for a specified key

alert(Registry.exists("foo"));
{code:javascript}

**Name:** getValue
**Type:** function
**Return type:** string
**Argument 1 type:** string

{code:javascript}
// returns value for a specified key

alert(Registry.getValue("foo"));
{code:javascript}

**Name:** getKeys
**Type:** function
**Return type:** [RegistryKeyCollection](RegistryKeyCollection)

{code:javascript}
// returns a collection of keys associated with your script

var keys = Registry.getKeys();
alert("there are " + keys.length + " keys");
{code:javascript}

**Name:** setValue
**Type:** function
**Return type:** bool
**Argument 1 type:** string
**Argument 2 type:** string

{code:javascript}
// set the value for a specified key

Registry.setValue("foo", "bar");
{code:javascript}

**Name:** deleteValue
**Type:** function
**Return type:** bool
**Argument 1 type:** string

{code:javascript}
// delete the value for a specified key

Registry.deleteValue("foo");
{code:javascript}

**Name:** clear
**Type:** function
**Return type:** bool

{code:javascript}
// delete all keys and values for your script

Registry.clear();
{code:javascript}

