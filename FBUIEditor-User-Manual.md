# FBUIEditor User Manual

## Preparations
1. Compile fastbird engine.
2. Download fastbird UI Editor from [http://blog.naver.com/jungwan82](http://blogattach.naver.com/ed78f14a506667d0fc1d77497b95e893376d9b30/20150529_151_blogfile/jungwan82_1432887272014_F2xK9q_zip/FBUIEditor.zip?type=attachment)

The zip-file contains 'FBUIEditor.dll' and 'FBUIEditorScript folder' which has editor script files. Put them into the game folder which is the same path level with Engine.dll

## Staring and Exiting

Press \` key to open the console and type 'StartUIEditor' to start the fastbird UI Editor. You can see the ui editor in the seperated window.

![](http://jungwan.net/imgs/may/FBUIEditor.png)<br>
[fastbird UI Editor]

To exit, type 'KillUIEditor' in the console.


## Locating Components

1. Select the component type you want to locate in the Components ListBox. Usually you need an Window component at the starting of the new ui.
2. Click and drag in the main screen to position and size the component.
3. If you press and hold `Shift` key, you can locate the same type of components several times.


## Selecting components

1. You can select a component with `left mouse button click`.
2. When you want to select the parent of the currently selected component, press `P` key.
3. You can select multiple components with `Shift + Left mouse button`.


## Positioning and sizing

* With input text field
  1. Select components you want to modify.
  2. Input desired value in the Pos&Size text field. After you input the value, press `Tab` or `Enter` to apply the value.
  3. You can use relative coordinates(0.0~1.0) by checking the 'nposX', 'nposY', 'nsizeX', 'nsizeY' check boxes. The pros of using relative coordinates is that the components will adapt the screen resolution changes. Default coordinate is absolute(0~screen size in pixel).<br>
![](http://jungwan.net/imgs/may/pos&size.png)

* With your keyboard
  1. Select components you want to modify.
  2. Press `left, right, top, down arrow keys` to move the componets by 1 pixel.
  3. If you press `Shift key + arrow key`, you can move the components by 4 pixels..
  4. You can align the position of serveral components bt pressing `Ctrl+ArrowKeys`. The last selected compoentns will be the basis.<br>
![](http://jungwan.net/imgs/may/topalign.png)
  5. You can position several compoents with the same gap to the certain direction by pressing `Ctrl+Alt+Arrow` Keys. If you hold down `Shift` Key additionally, the gap will be shrinken.
  6. Press `Ctrl+NUMPAD5` to match the components size to the basis.
  7. Press `Ctrl+NUMPAD6` to match the components width to the basis.
  8. Press `Ctrl+NUMPAD8` to match the components height to the basis.

* With your mouse
  1. You can size the selected componets by dragging the edge of one of selected components.
  2. You can position the selected components by dragging the center of the cmoponent.


## Setting property

1. Select the components and click 'Property' tab in the UI Editor.
2. Set the property you want to modify. If you select multiple components, the property will be set to every components if possible.
3. You can iterate properties fast with `Tab` key.
4. When the property name has the focus, you can type the name of the property to search the property you want. When you search the properties, the character '_' in the property names will be ignored.


## Setting events

1. Click 'Events' tab in the UI Editor.
2. Input the lua function name in the event field. For example, if you input 'CalcUI:OnClicked' in the OnMouseLClick event, the function will be called when the user clicks the component. <br>
![](http://jungwan.net/imgs/may/inputevent.png)
3. Input the path of the lua script file in the field in the following screenshot, and click Edit button to edit the script.<br>
![](http://jungwan.net/imgs/may/scriptpath.png)
4. After you write the function, you can test by `Alt+Click` the component.


## Video demonstration

* Creating a calculator with FBUIEditor : https://youtu.be/mqRVpdHehmQ
* Run-time UI editing with FBUIEditor : https://youtu.be/Ro78-_SX7-k