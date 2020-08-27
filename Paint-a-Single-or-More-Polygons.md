Paint a Single or More Polygons
===============================

Coloring polygon can make interesting effects including simulated shadows, lighting, and creative art.

Poylgon Color Editor
====================

**Find it:** Click the *Paint Polygons* button ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/color-per-vertex-editor-button.png) in the Toolbar while a object is selected.

![color-per-vertex-editor-button](https://create3000.github.io/titania/images/color-editor.png)

Drag the cursor over the buttons in the editor for quick help (a message appears right beside the cursor describing what the button does).

The Polygon Coloring Editor works with the Color Editor. The Color Editor appears when you click the large color button.

Use Pick mode ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/select.png) to select and load a color to the Polygon Coloring Editor or select a color within the palette.

Use the paint mode to add color to polygons. **Note:** Paint works continuously during a drag.

Use the Edit menu to undo and redo color changes (or use *Ctrl-z* and *Shift-Ctrl-z*).

Adding Color to Models
======================

The Polygon Coloring Editor lets you add color to models. You must convert your model to an IndexedFaceSet node before you can edit it with the Polygon Coloring Editor. Use the *Hammer* ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/hammer.png) button from the Geometry Editor palette to convert. You can also edit color that you have already added to a IndexedFaceSet node.

To learn how to add color to a model, follow the basic steps below.

1. **Select the object** you want to color (click on it).
2. **Open the Color Editor** by clicking its button on the Toolbar: ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/color-per-vertex-editor-button.png)
3. **Reposition the object.**
  - *Drag* over empty space to **reposition** the object.
  - *Click-drag* and let go to spin the object. Click to stop spinning.
  - *Scroll* up or down to **»zoom«**, or dolly in or out.
4. **Choose how you want the color to be applied.**  
  ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/color-editor-colorize-polygon-buttons.png)  
  Drag your cursor over each button for quick help – a description of the button appears in the editor window. The icons describe how the color will appear on the selected vertex: 
  - The first two icons produce a fade effect. The first icon changes the color of a single vertex. The second icon changes the color of adjoining vertices.
  - The third icon changes the color of the entire face. This results in solid color.
  - The fourth icon colors the whole object.
5. Click the arrow ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/color-editor-pick-color-from-vertex-button.png) to **select a color** from a vertex, or select a color from the palette.
6. ***Click-drag* over the object to apply color.**
7. **Click *Apply*** when done.

Notes
=====

- You must convert your model to an IndexedFaceSet node before you can edit it with the Color Editor. Use the *Hammer* ![color-per-vertex-editor-button](https://create3000.github.io/titania/images/hammer.png) button from the Geometry Editor palette to convert.
- Before you click *Apply*, you can remove all unused color if you select *Edit &gt; Remove Unused Colors*.
- If your polygon object has so many polygons that applying color to multiple vertices becomes a problem, consider editing the polygon object so that it has fewer polygons.
