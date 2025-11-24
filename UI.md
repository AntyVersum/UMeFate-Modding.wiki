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

#### General
* commnet(x) - The comment may contain any string. It has no functionality, besides only for an information purpose. The (x) value indicates, that there may be multiple comments in one prefab. But must names must be differn. For an example comment1, commment2 etc.

#### Events
* eventsTrigger - Allows to reference trigger events, which are responsible for detecting on pointer enter and on pointer exit. This then is used for marking when pointer is over UI.
* overlayLayers - An overlay categories of UI panel, which can be controlled by lua. For an example opening Menu Options UI overlay panel, which deactivates temporarly other lower layer UIs.
* categories - Custom categories, which can be controlled by lua. Mainly dedicated to be used on panels prefabs. But can be used on other type of prefabs as well, if needed.

#### Layout Groups
* verticalLayoutGroup
* horizontalLayoutGroup
* gridLayoutGroup

#### Display elements
* localisation
* displayData

#### Interactive elements
* simpleButton
* buttonIcon
* buttonToggleGroup
* slider
* inputField
* textArea
* dropDown

#### Other elements
* rectTransform
* layoutElement
* scrollRect

### Prefabs Components - Elements Matrix Table
***
WIP
***

| Prefab Components \ Prefabs Elements | canvas | panel | eventsTrigger | panelVerticalLayout | panelHorizontalLayout | panelGridLayout | scrollView | scrollViewContent | header | info | padding | spaceFiller | simpleButton | buttonIcon | buttonToggleGroup | buttonToggle | slider | inputField | text | dropDown |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **comment(x)** | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x |
| **eventsTrigger** | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x |
| **overlayLayers** |  | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **categories** | | x | <ins>**x**</ins> | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x | x |
| **verticalLayoutGroup** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **horizontalLayoutGroup** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **gridLayoutGroup** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **localisation** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **displayData** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **simpleButton** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **buttonIcon** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **buttonToggleGroup** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **slider** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **inputField** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **rectTransform** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **layoutElement** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **scrollRect** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **textArea** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| **dropDown** | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

