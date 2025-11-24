# UI

## Layout

### Prefabs Elements
***

#### Root
* canvas

#### Panels
* panel
* eventsTrigger
* panelVerticalLayout
* panelHorizontalLayout
* panelGridLayout
* scrollView
* scrollViewContent

#### Text Info
* header
* info
* text
* sessionTime

#### Spacing
* padding
* spaceFiller

#### Interactive Elements
* simpleButton
* buttonIcon
* buttonToggleGroup (Group for required button toggles.)
* buttonToggle (These button requires button toggle group as a parent.)
* slider
* inputField
* dropDown

### Prefab Components
***

If in the layout file the component is used on the element prefab, its value "isEnabled" should be set to "true". Otherwise component is ignored.

#### General
* commnet(x) - The comment may contain any string. It has no functionality, besides only for an information purpose. The (x) value indicates, that there may be multiple comments in one prefab. But must names must be differn. For an example comment1, commment2 etc.

#### Events
* eventsTrigger - Allows to reference trigger events, which are responsible for detecting on pointer enter and on pointer exit. This then is used for marking when pointer is over UI.
* overlayLayers - An overlay categories of UI panel, which can be controlled by lua. For an example opening Menu Options UI overlay panel, which deactivates temporarly other lower layer UIs.
* categories - Custom categories, which can be controlled by lua. Mainly dedicated to be used on panels prefabs. But can be used on other type of prefabs as well, if needed.

#### Layout Groups
- If one of following components are used on panel element prefab, this component will be added to the element. Do not mix with other layouts types. Only one layout type can exists on a given panel element prefabs.
* verticalLayoutGroup - Allows to override defualt settings of panelVerticalLayout element prefab. 
* horizontalLayoutGroup - Allows to override defualt settings of panelHorizontalLayout element prefab. 
* gridLayoutGroup - Allows to override defualt settings of panelGridLayoutelement prefab. 

#### Display elements
* localisation - Set the base text field if applicable and adds the tooltip description. Also supports languages changes.
* displayData - Defines if and what icon should be used.

#### Interactive components
* simpleButton - WIP.
* buttonIcon
* buttonToggleGroup
* slider
* inputField
* textArea - Set text auto resizing and its margins.
* sessionTime
* dropDown

#### Other components
* rectTransform - Should be used rarely. In some cases can allow adjust layout. But in most cases is defined on the engine side.
* layoutElement - Defines margines, padding, stretching of the element prefab. If component exists on elmenent prefab, it overrides defualt values. Otherwise new component is added.
* scrollRect - Defines scroll bar, Sets if it should be horizontal, or vertical.

### Prefabs Components - Elements Matrix Table
***
WIP
***

| Prefab Components \ Prefabs Elements | canvas |
|---|---:|
| **comment(x)** | x |
| **eventsTrigger** | x |
| **categories** | x |
| **rectTransform** | x |
| **layoutElement** | x |


| Prefab Components \ Prefabs Elements | panel | eventsTrigger | panelVerticalLayout | panelHorizontalLayout | panelGridLayout | scrollView | scrollViewContent |
|---|---:|---:|---:|---:|---:|---:|---:|
| **comment(x)** | x | x | x | x | x | x | x |
| **eventsTrigger** | x | x | x | x | x | x | x |
| **overlayLayers** | x |  |  |  |  |  |  |
| **categories** | x | **X** | x | x | x | x |
| **verticalLayoutGroup** | x |  |  |  |  |  |  |
| **horizontalLayoutGroup** | x |  |  |  |  |  |  |
| **gridLayoutGroup** | x |  |  |  |  |  |  |
| **rectTransform** | x | x | x | x | x | x | x |
| **layoutElement** | x | x | x | x | x | x | x |
| **scrollRect** |  |  |  |  |  | x |  |



| Prefab Components \ Prefabs Elements | header | info | sessionTime | padding | spaceFiller |
|---|---:|---:|---:|---:|---:|
| **comment(x)** | x | x | x | x | x |
| **eventsTrigger** | x | x | x | x | x |
| **categories** | x | x | x | x | x | x |
| **localisation** | x | x | x |  |  |
| **displayData** |  |  |  |  |  |
| **simpleButton** |  |  |  |  |  |
| **buttonIcon** |  |  |  |  |  |
| **rectTransform** | x | x | x | x | x |
| **layoutElement** | x | x | x | x | x |
| **textArea** | x | x | x |  |  |
| **sessionTime** |  |  | x |  |  |


| Prefab Components \ Prefabs Elements | simpleButton | buttonIcon | buttonToggleGroup | buttonToggle | slider | inputField | text | dropDown |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **comment(x)** | x | x | x | x | x | x | x | x |
| **eventsTrigger** | x | x | x | x | x | x | x | x |
| **categories** | x | x | x | x | x | x | x | x |
| **localisation**  x | x |  | x | x | x | x | x |
| **displayData** | x |  | x |  |  |  |  |  |
| **simpleButton** | x |  |  |  |  |  |  |  |
| **buttonIcon** |  | x |  |  |  |  |  |  |
| **buttonToggleGroup** |  |  | x |  |  |  |  |  |
| **slider** |  |  |  |  | x |  |  |  |
| **inputField** |  |  |  |  |  | x |  |  |
| **rectTransform** | x | x | x | x | x | x | x | x |
| **layoutElement** | x | x | x | x | x | x | x | x |
| **textArea** | x |  |  |  |  | x | x |  |
| **dropDown** |  |  |  |  |  |  |  | x |
