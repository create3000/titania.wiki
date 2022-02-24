Using the Outline Editor
========================

The Outline Editor lets you

- browse and edit the X3D source file for your scene
- edit field values
- create routes between fields
- make precise selections within the scene file

It shows the entire scene hierarchy, including nodes, fields, field values and types, as well as the routes between events. Node type names are in boldface type. Field types and field names are in roman type. Routes are shown to the right of fields and events.

![sidebar-outline-editor](https://create3000.github.io/titania/images/sidebar-outline-editor.png)

When you select an object in the main window, the Outline Editor highlights the parts of the X3D file that define those objects. Clones (multiple instances) of an object are indicated with the notation \[N\], where N indicates how many instances of a node have been created in the file. Edits to one instance affect all instances of the object. If you select an object that has multiple instances, all are highlighted.

Each node or field has a small expander arrow to its left. When the arrow is clicked once, the information is in its condensed form. The condensed form shows only changed fields. When the arrow is *Shift*-clicked, the information is in its expanded version. The expanded version shows all fields of a node. Click the arrow next to a node to reveal the fields within that node. Click the arrow next to a field name to reveal the field's values. Each node type has a particular icon that is associated with it.

Each node shows a context menu while hovering the mouse over the node or a field of the node. The node must not be selected just move the mouse over the node and right click. There are various operations what you can do depending on the type of the node (extern proto, proto, node).

![outliner-node-context-menu](https://create3000.github.io/titania/images/outliner-node-context-menu.png)

Context menu of a node

There is a context menu for each field value which can be displayed. To do that, expand the field, click the value of the field to edit the value, then right click to open the context menu, then choose your desired action.

![outliner-field-value-context-menu](https://create3000.github.io/titania/images/outliner-field-value-context-menu.png)

Field value context menu for a SFBool field

See Also
========

- [Keyboard Shortcuts and Tricks](https://github.com/create3000/titania/wiki/A-Quick-Look-at-the-User-Interface#keyboard-shortcuts-and-tricks)
