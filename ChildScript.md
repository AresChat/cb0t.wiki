# +ChildScript+

**Name:** eval
**Type:** function
**Return type:** string
**Argument 1 type:** string

{code:javascript}
// each script has it's own child script which can
// be used to perform calculations and functions
// outside of the scope of your main script.

var src = "1 + 2";
var result = ChildScript.eval(src);
alert(result);
{code:javascript}

**Name:** reset
**Type:** function
**Return type:** void

{code:javascript}
// reset the child script to it's original state

ChildScript.reset();
{code:javascript}

