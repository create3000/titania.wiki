Imported and Exported Nodes
===========================

Importing nodes from an Inlined file is accomplished with two statements: IMPORT and EXPORT. The IMPORT statement is used in the containing file to define which nodes of an Inline are to be incorporated into the containing file''s namespace. The EXPORT statement is used in the file being Inlined, to control access over which nodes within a file are visible to other files. EXPORT statements are not allowed in prototype declarations.

Example
=======

Here is a simple example of including a EXPORT statement in a X3D file (Export.x3dv):

```js
#X3D V3.3 utf8

DEF XFORM Transform {
  children Shape {
    geometry Cone { }
  }
}

EXPORT XFORM
```

And now the appropriate file with the IMPORT statement (Import.x3dv):

```js
#X3D V3.3 utf8

DEF INLINE Inline {
  url "Export.x3dv"
}

DEF TIMER TimeSensor { }

DEF INTERP PositionInterpolator {
  key [0, 1]
  keyValue [0 0 0, 3 0 0]
}

IMPORT INLINE.XFORM
ROUTE TIMER.fraction_changed TO INTERP.set_fraction
ROUTE INTERP.value_changed TO XFORM.set_translation
```

Node Properties Editor
======================

**Find it:** Click the Node Properties Editor icon ![node-properties-editor-icon ](https://create3000.github.io/titania/images/node-properties-editor-icon.png). The IMPORT feature allows authors to incorporate content defined within Inline nodes or created programmatically into the namespace of the containing file for the purposes of event routing. In contrast with external prototyping, which allows access to individual fields of nodes defined as prototypes in external files, IMPORT provides access to all the fields of an externally defined node with a single statement.

Here is a quick reference to the Export and Import sections within the Node Properties Editor.

**Exported Nodes:**

![node-properties-editor-icon ](https://create3000.github.io/titania/images/exported-nodes.png)

**Export**

- **Add/Remove:**when you export a node you can specify a new name that will be used as identifer.
- **Edit:** double click a exported node in the list view to changed its exported name.

**Imported Nodes:**

![node-properties-editor-icon ](https://create3000.github.io/titania/images/imported-nodes.png)

**Imported Nodes:**

- **Check button:** activate the check button left from the node type name to import an exported node.
- **Imported Name:** click into the imported name field to give your imported node a new name to identify this node within your scene.

Imported &amp; Exported Nodes within the Outline Editor
=======================================================

To enable the display of imported &amp; exported nodes choose *View &gt; Imported Nodes* and *View &gt; Exported Nodes* within the context menu of the Outline Editor.

![node-properties-editor-icon ](https://create3000.github.io/titania/images/outline-editor-import-export.png)

Imported nodes have an icon left beside the node type name with two spheres and a small arrow at the top left corner indicating that this node comes from another scene.

Exported nodes have an icon with a small arrow at the bottom right corner of the image left beside the node type name indicating that this node is an exported node and probably incorporated into another scene.
