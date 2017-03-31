# +UI+

**Name:** create
**Type:** function
**Return type:** bool

{code:javascript}
// create a UI panel for this script

Events.onload(function (ui)
{
    ui.create();
});
{code:javascript}

**Name:** createUserListMenuOption
**Type:** function
**Return type:** bool
**Argument 1:** string
**Argument 2:** function

{code:javascript}
// create an additional right-click menu option for the user list

Events.onload(function (ui)
{
    ui.createUserListMenuOption("my option", function (roomobj, userobj)
    {
        alert("you clicked on " + userobj.name + " in " + roomobj.name);
    });
});
{code:javascript}

**Name:** createRoomMenuOption
**Type:** function
**Return type:** bool
**Argument 1:** string
**Argument 2:** function

{code:javascript}
// create an additional option for the room options menu

Events.onload(function (ui)
{
    ui.createRoomMenuOption("my option", function (roomobj)
    {
        alert("you clicked on my option");
    });
});

// create an additional option for the room options menu with a check state

Events.onload(function (ui)
{
    var initial_state = false; // option starts unchecked

    ui.createRoomMenuOption("my option", function (roomobj, state)
    {
        alert("current check state is: " + (state == 1 ? "checked" : "unchecked"));
    }, initial_state);
});
{code:javascript}

**Name:** createTextBox
**Type:** function
**Return type:** [UITextBox](UITextBox)

{code:javascript}
// add a textbox to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var textbox = ui.createTextBox();
});
{code:javascript}

**Name:** createTextArea
**Type:** function
**Return type:** [UITextArea](UITextArea)

{code:javascript}
// add a multi-line textbox to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var textarea = ui.createTextArea();
});
{code:javascript}

**Name:** createCheckBox
**Type:** function
**Return type:** [UICheckBox](UICheckBox)

{code:javascript}
// add a checkbox to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var checkbox = ui.createCheckBox();
});
{code:javascript}

**Name:** createGroupBox
**Type:** function
**Return type:** [UIGroupBox](UIGroupBox)

{code:javascript}
// add a group box to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var groupbox = ui.createGroupBox();
});
{code:javascript}

**Name:** createLabel
**Type:** function
**Return type:** [UILabel](UILabel)

{code:javascript}
// add a label to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var label = ui.createLabel();
});
{code:javascript}

**Name:** createButton
**Type:** function
**Return type:** [UIButton](UIButton)

{code:javascript}
// add a button to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var button = ui.createButton();
});
{code:javascript}

**Name:** createRadioButton
**Type:** function
**Return type:** [UIRadioButton](UIRadioButton)
**Argument 1:** string

{code:javascript}
// add a radio button to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var group_ident = "my_buttons";
    var button1 = ui.createRadioButton(group_ident);
    var button2 = ui.createRadioButton(group_ident);
});
{code:javascript}

**Name:** createListBox
**Type:** function
**Return type:** [UIListBox](UIListBox)

{code:javascript}
// add a listbox to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var listbox = ui.createListBox();
});
{code:javascript}

**Name:** createComboBox
**Type:** function
**Return type:** [UIComboBox](UIComboBox)

{code:javascript}
// add a combobox to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var combobox = ui.createComboBox();
});
{code:javascript}

**Name:** createImage
**Type:** function
**Return type:** [UIImage](UIImage)

{code:javascript}
// add an image to your UI panel

Events.onload(function (ui)
{
    ui.create();
    var image = ui.createImage();
});
{code:javascript}

