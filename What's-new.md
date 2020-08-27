What's new

Highlights of this Release
==========================

In version 4.6.8 we implement new nodes from the upcoming X3D V4 standard. The PointProperties node is now available, with which the points of a PointSet node can be controlled in size. We also implement the ProjectiveTextureMapping component with its two nodes TextureProjectorParallel and TextureProjectorPerspective.

Version 4.6.5
=============

In version 4.6.5 we fully implement the VolumeRendering component, and Texture3D component. Examples are on the X\_ITE web site. ImageTexture3D can now load [NRRD](http://teem.sourceforge.net/nrrd/format.html), and [DICOM](https://en.wikipedia.org/wiki/DICOM) files, which should fit your needs.

Version 4.5.8
=============

There is now a »Remove« menu item if you open the context menu of a prototype in the Outline Editor, the menu item is sensitive when the prototype is not used in the scene. This enables you to remove prototypes one by one. The »Remove Unused Prototypes« function in the File menu, to quickly remove all unused prototypes, is still available.

![remove-proto-menu-item](https://create3000.github.io/titania/images/remove-proto-menu-item.png)

»Remove« prototype menu item

Version 4.5.7
=============

There is a new menu item »Add Node« available within the Outline Editor. Select the menu item and a popover will appear, where you can type in the node type name you want to create. Auto competition makes it easy for you to select the desired node. The node can be create in the current scene or in the selected prototype.

![remove-proto-menu-item](https://create3000.github.io/titania/images/add-node-popover.png)

»Add Node« Popover

Version 4.5.4
=============

With this version we implemented [MultiTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#MultiTexture), [MultiTextureTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#MultiTextureTransform), and [MultiTextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#MultiTextureCoordinate) and also [FillProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#FillProperties) is now working.

![remove-proto-menu-item](https://create3000.github.io/titania/images/multi-texture.png)

Example with MultiTexture node, earth image and animated clouds image.

Version 4.4.5
=============

This version comes with a fresh implementation of the [TextureCoordinateGenerator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#TextureCoordinateGenerator) node and we could make the VisibilitySensor more precise.

Version 4.4.3
=============

This version comes with the first implementation of the Picking component. We implemented [LinePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html#LinePickSensor), [PickableGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html#PickableGroup), [PointPickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html#PointPickSensor), [PrimitivePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html#PrimitivePickSensor), and [VolumePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html#VolumePickSensor), which are fully implemented. That means collision detection is now fully supported.

Version 4.3.3
=============

With this version we implement the [FogCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/enveffects.html#FogCoordinate) node. FogCoordinate nodes can also be edited, if the geometry node is an IndexedFaceSet, by using the Fog Coordinate Editor, which can be found at *Geometry &gt; Edit Fog Coordinates*. To edit the fog depth, a geometry selection must be active, this can be done by using the Geometry Editor's edit button.

![remove-proto-menu-item](https://create3000.github.io/titania/images/fog-coordinate-editor.jpg)

Fog Coordinate Editor

Version 4.3.11
==============

With this version we release the first version of the [H-Anim component](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/hanim.html).

Version 4.3.10
==============

The Scene Properties Editor has now a tab where the profile and components of the scene can be edited. If you have no need to do that, there is a check button »Infer Profile and Components«. Your can acces the Scene Properties Editor under *File &gt; Properties*. Titania also implements with this release the [NURBS](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html) component, which is fully supported.

![remove-proto-menu-item](https://create3000.github.io/titania/images/profile-and-components-editor.jpg)

Profile and Components Editor

Version 4.3.9
=============

Titania in its latest version uses now the latet SpiderMonkey JavaScript engine. But this means that the node handling is different than with the old version. This leads to that the new JavaScript engine implements the Script node *directOutput* field. See: <https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/scripting.html#directoutputs>. That means if you do something like this:

```js
function foo (node)
{
   print (node .translation) // direct access node's translation field for reading
   node .translation = new SFVec3f (); // direct access node's translation field for writing
}
```

You must now set the Script nodes *directOutput* field to TRUE, either by changing the value in the Outline Editor or by toggling the Script Editor's *directOutput* button.

![remove-proto-menu-item](https://create3000.github.io/titania/images/script-editor-direct-output-button.png)

Script Editor's *directOutput* button

Version 4.3.8
=============

Color fields displayed in the OutlineEditor have a color circle next to its name which displays now on click a Color Selection Dialog to directly edit the color.

![remove-proto-menu-item](https://create3000.github.io/titania/images/outline-editor-color-selection-dialog.png)

Outline Editor's Color Selection Dialog

Version 4.3.5
=============

As with every version we are working towards to fix all bugs found. But not only bugs are fixed also some small improvements arise.

The first improvement is, that the browser tabs are displaying now a screenshot of the world as small icon next to the filename.

![remove-proto-menu-item](https://create3000.github.io/titania/images/browser-tabs-with-image-icons.png) Browser tabs with image icons

Also the Outline Editor has become some new features. Hovering a Material node's, Texture node's, or Text node's icon, will display a preview of the node. SFColor and SFColorRGBA fields will display its color as small circle next to the field name.

![remove-proto-menu-item](https://create3000.github.io/titania/images/outline-editor-material-preview.png) Material preview within Outline Editor

Version 4.3.2
=============

This version is mainly a bug fix release. With the help of our ambitious bug reporters we could fix loads of bugs, some of them critical. As new features we can say that the Outline Editor's selection handling is completely reworked, it has now a better handling of cloned nodes including a new context menu item »Create Clone« for nodes, it will create a clone of the node right next to them. Shortcut Keys will now work even when the Titania is in full-screen mode and the menu bar is hidden and also External Tools can now have shortcut keys. Menu options for Primitive Quality, Texture Quality, and Shading are now stored in the configuration file and restored on startup. The Render Panel Options window has now a new option to select the shading for rendering and we could implement for X\_ITE mode the FLAT shading now.

![remove-proto-menu-item](https://create3000.github.io/titania/images/shortcut-keys-for-external-tools.png)

Shortcut keys for External Tools

Version 4.3.1
=============

[DirectionalLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html#DirectionalLight), [SpotLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html#SpotLight), and [PointLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html#PointLight) are now able to cast shadows. Let’s details them. A directional light is when light rays are parallel. A bit like when you look at the sun rays on the left. It mostly behaves like a light source very far from us. A spot light is when light rays seems to originate from a single point, and spreads outward in a coned direction, like in a dance club. To enable the shadow casting on a light, just adjust *shadowIntensity* of the light.

```js
X3DLightNode {
  ...
  shadowIntensity 0
  shadowColor 0 0 0
  shadowBias 0.005
  shadowMapSize 1024
}
```

You can tune the *shadowIntensity*. It is the intensity of the shadow. 0 means no shadow, 1 means pure black shadow.

![remove-proto-menu-item](https://create3000.github.io/titania/images/dynamic-shadows.png)

Dynamic Shadows

Version 4.2.0
=============

*Leipzig, 24th May 2018:* We finally released version 4.2.0. Thank's to [Bullet physics engine](http://bulletphysics.org/wordpress/) we have implemented a lot of new nodes of the [RigidBodyPhysics component](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigid_physics.html). Not all nodes are complete but the documentation pages show you which field is supported. Most of the documentation pages of this component have a live example for this node.

New Features
------------

- [RigidBodyPhysics component](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigid_physics.html)

![remove-proto-menu-item](https://create3000.github.io/titania/images/rigid-body-physics.png)

Rigid Body Physics

Version 4.1.1
=============

The Sidebar has been reorganized and has now a new Projects Editor tab. Any folder can be added for quick access to your files. The tree view has a drag &amp; drop feature. Also a context menu is implemented with useful menu items like »Open With ...« to open the files in an external application, copy, paste, move to trash, and the files can be imported into the current scene.

![remove-proto-menu-item](https://create3000.github.io/titania/images/ProjectsEditor.png)

Sidebar with Projects Editor

Next to the Layout menu item there is now a brand new »External Tools« menu item. This enables script authors to write their own tools to modify the whole scene or current selection. The external tools menu items can be rearranged using drag &amp; drop to create a custom menu layout. A [D-Bus interface](https://github.com/create3000/titania/wiki/How-to-Create-External-Tools#d-bus-interface) to control Titania is in preparation which can be inspected with [D-Feet](https://wiki.gnome.org/Apps/DFeet).

![remove-proto-menu-item ](https://create3000.github.io/titania/images/ExternalToolsEditor.png)

External Tools Editor

Version 4.0.3
=============

If you create scenes for a web page your X3DCanvas tag has probably a fixed size but the Titania browser main widget not, now the browser size can be specified. Under *Layout &gt; Browser Size* there is a new menu item, if when clicked a small window appears where the browser ratio can be specified. This feature can be toggled on/off. Second there is now a new node [BlendMode](http://create3000.de/users-guide/components/x_ite/blendmode/) where the WebGL blend modes can be specified for a node. The node is a X3DAppeareanceChild node and can be assigned to the corresponding Appearance field *blendMode*.

![remove-proto-menu-item](https://create3000.github.io/titania/images/browser-size.png)

BlendMode node in action

We have implemented the whole [ParticleSystems](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particle_systems.html#ParticleSystem) component now as software implementation, ie. the ParticleSystems component is now available if the Ubuntu default graphics card driver Nouveau is enabled. This gives X3D authors the ability to create scenes with particle systems for X\_ITE in Titania.

Version 4.0.2
=============

There is now support for the whole [ParticleSystems](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particle_systems.html#ParticleSystem) component with the default graphics card driver Nouveau. NVIDIA was already longer supported but now there is a software implementation of this component.

![remove-proto-menu-item](https://create3000.github.io/titania/images/particle-systems.png)

ParticleSystem node in action.

Version 4.0.1
=============

Units Handling
--------------

Units handling is now fully implemented. Units can be edited in the **Units Editor** and can be accessed under *File &gt; Properties.* Every field value is then displayed in the right unit. This affects the Outline Editor and the various other possibilities to edit a node. Additionally now all field values can be specified and are also saved in the right unit, for instance angles in degrees.

![remove-proto-menu-item ](https://create3000.github.io/titania/images/unit-editor.png)

Units Editor

Misc
----

There are also some bug fixes and we could optimize X3DGroupingNode.removeChildren. It is now up to 20 % faster, especially if there are many children.

Version 3.1
===========

Multi View
----------

![remove-proto-menu-item](https://create3000.github.io/titania/images/multi-view.png)

In this version there is now a new feature called »Multi View« available to view a scene from different viewpoints at the same time for editing. The scene can be viewed from top, left, right, front and perspective view. It can be easily switched between Multi View and Single View by pressing the *Spacebar* the active view becomes then maximized. The active view is now highlighted by a border in the selection color of your Gtk theme.

Route Graph Editor
------------------

![remove-proto-menu-item](https://create3000.github.io/titania/images/route-graph.png)

Besides the Outline Editor which also has a route editing facility there is now a new Route Graph Editor included within Titania. Existing route graphs can be imported at once. A route can be created by clicking at a input or output connector, then the connectors that are not possible to route to disappear, and a click onto your desired connector creates the route. If your routing graph is greater than the visible area hold down the middle mouse button and drag move the area.

Much more better Prototype editing
----------------------------------

Prototype editing comes now to a new level. In the Outline Editor nodes within a prototype can now be selected, rearranged by just drag &amp; drop the node within the prototype, or from the scene to the prototype and vice versa. The Script Editor lets you edit scripts within the prototype now without switching into the prototype. The same feature is available in the Animation Editor. If you edit a prototype all instances are now updated automatically and the result can be seen in the browser panel.

![remove-proto-menu-item](https://create3000.github.io/titania/images/selected-node-in-proto.png)

Selected Script node within the Outline Editor

In the Prototype Editor there are two new buttons available. One to convert a prototype into an extern proto and to fold an extern proto back into the scene.

![remove-proto-menu-item](https://create3000.github.io/titania/images/proto-editor.png)

Prototype Editor

Better Support for default Graphics Card Driver »Nouveau«
---------------------------------------------------------

We spend a lot of time to optimize Titania for Nouveau. This means it is now not necessarily needed to install a different graphics card driver. The default shader creating time has been minimized and there is also MovieTexture support.

Version 3.0
===========

![remove-proto-menu-item ](https://create3000.github.io/titania/images/geometry-tools.png)

Geometry Tools

The selection of the geometry is reworked and now more intuitive. It is now possible to select one geometry and than another without leaving the geometry editing mode. Additionally it is now possible to change material and texture when in geometry editing mode. Editable geometry is the IndexedFaceSet node, all other geometry nodes are now visually highlighted, their polygons are displayed in dark blue. All primitive geometry nodes can be smashed with the »Hammer Button« into an editable IndexedFaceSet node. Copy &amp; paste of faces does now work seamlessly between different IndexedFaceSet nodes regardless whether the node has negative scale or different *ccw* values and the »Transform Tool« of points, edges, and faces does now snap to the grid.

![remove-proto-menu-item ](https://create3000.github.io/titania/images/height-map.png)

Height Map Expander

ElevationGrid nodes and GeoElevationGrid nodes come now with the ability to set an »Height Map« over the grid. Any black and white image can be used as height map. It is possible to modify the height even after the image is set.

![remove-proto-menu-item ](https://create3000.github.io/titania/images/sculp-tool.png)

Sculp Tool

Geometry can now be edited via the »Sculp Tool«. Different brushes exists like »Pull«, »Push«, »Roughten«, »Smooth«, and »Undo Brush«. The brush geometry can be adjusted as you need and saved in a palette for later use.

The »File Open Dialog« does now provide new file formats. Now, all X3D file formats are supported, even the brand new JSON format and VRML1, either compressed or uncompressed. Besides this Autodesk's 3DS file format, Alias Wavefront's OBJ format, SVG documents, and PDF documents are supported by now. JSON format is completely supported and it is not only possible to open JSON files but also JSON files can be saved.

Prior to this version Titania has come with some command line tools like x3dtidy. As of this version it only exists »titania« which includes now all other commands. Have a look at the [titania man page](https://github.com/create3000/titania/wiki/Titania-as-Terminal-Command) to get more information about its use.
