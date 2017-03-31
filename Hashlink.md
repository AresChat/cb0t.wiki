# **Hashlink**

**Name:** decode
**Type:** function
**Return type:** [HashlinkResult](HashlinkResult)
**Argument 1 type:** string

{code:javascript}
// decode a hashlink into it's individual components

var hashlink = "arlnk://chatroom:1.2.3.4:1234|myroom";
hashlink = Hashlink.decode(hashlink);
alert(hashlink.name);
{code:javascript}

**Name:** encode
**Type:** function
**Return type:** string
**Argument 1 type:** json

{code:javascript}
// encode individual components into a hashlink

var hashlink = {
    name: "myroom",
    ip: "1.2.3.4",
    port: 1234
};

hashlink = Hashlink.encode(hashlink);
alert(hashlink);
{code:javascript}

