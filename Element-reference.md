# Alfred Element Reference

>**Important note**: This guide has not yet been updated to correspond to Alfred v0.3b1. This is important, because we changed the naming style of function parameters from `lowerCamelCase` to `underscore_case` and renamed some important classes. A list of all name changes can be retrieved here: [[New names in Alfred v0.3b1|names_changelog]]. An up-to-date version of Alfred's basic input elements can be found in the [demo experiment](http://bit.ly/alfred-demo).

This reference contains information on every element directly accessible by end users. Elements can be used as part of a CompositeQuestion. Parent meta classes and element classes which cannot be accessed directly by end users will be documented separately for developers and advanced users.

For each of the presented elements a table lists all possible call arguments with their respective variable types and default value. **If an argument has no default value it is mandatory to set this argument when using the respective element!** Omitting mandatory arguments will always lead to an exception on initialization.

#### Naming of input and data elements

**If name argument is omitted a standard name will be given to the element** which by default is the element type followed by a number depending on number of elements of the same type and their order in the current question. Users should be aware that this will also be the variable name in the experiment data set. Generally, it is recommended to name elements manually to ease data analysis after conducting an experiment. It can be much more difficult to find wanted information in variables with standard names.

**Caution: Element names may only contain following characters: A-Z a-z 0-9 _ -**

#### Standard vs. custom noInputCorrectiveHint in input elements

Each type of element has a standard noInputCorrectiveHint, which can be altered in **config.conf** but users can also define custom noInputCorrectiveHints for any TextEntryEement by using the noInputCorrectiveHint argument on initialization.

#### Using custom debug values in input elements

Users can define custom default values in debug mode by first adding a variable to **config.conf**. The debugString element can then point to this variable, using its value as debug default value for the respective element.  

#### Known issue using rich text in instructions for qt

The qt version allows the use of rich text in element instructions which allows for compatibility of qt and web versions of elements. **There is, however, a constraint on qt input elements which users need to be aware of!** Since the automatic element display size calculation does not interpret rich text tags (like html tags: <>) correctly, users will sometimes need to manually set the width and height of instruction texts. This can be achieved by using **instructionWidth** and **instructionHeight** arguments. 

**\<br\>** tags are automatically replaced with **\\n** line breaks in qt versions of input element instructions, but automatic size calculation might still fail in some cases. Only plain text (not using any tags) will always be calculated correctly.

**This issue does not extend to web versions of input elements!**

## HorizontalLine

HorizontalLine draws a simple separator between elements. For qt the width of the separator is based on maximumWidgetWidth, which is set by layout.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
strength|int|Line thickness in pixels|1
color|str|Line color (supports different types of color arguments)|black

## ProgressBar

ProgressBar allows users to create a custom progress bar in which progression can be set manually. Automatic progression calculation has proven itself unreliable in the past and is therefore not implemented into ProgressBar elements. 

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
barRange|tpl|Minimum and maximum bar values stated in a tuple (min,max)|(0,100)
barValue|int|Current progress value (must be within barRange)|50
barWidth|int|Width of bar element (instruction excluded) in pixel|None
instruction|str|Instruction text shown left of progress bar|''
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
alignment|str|Text alignment on screen (left, center or right)|left
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None

###### Changing bar value on runtime in qt experiments

ProgressBar elements have a property barValue, which can be accessed and changed at any time. In qt experiments changing the barValue will result in an immediate repaint event, allowing to change ProgressBar progression on runtime.

**Caution: This feature is only accessible in qt experiments!**

###### Animated indefinite loading bar in qt experiments

If users set barRange to (0,0) and barValue to 0, ProgressBar elements will be shown as indefinite loading bars which may be useful i.e. on delay screens.

**Caution: This feature is only accessible in qt experiments!**

## TextElement

TextElement is the standard component for text display. Text in TextElement is automatically wrapped based on element width. If no width is set, text will stretch to maximumWidgetWidth, which is defined by the layout.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
text|str|Text to be displayed by element (can be rich text)|
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
textWidth|int|Sets a fixed width for text elements in pixels|None
textHeight|int|Sets a fixed height for text elements in pixels|None

###### Changing text on runtime in qt experiments

TextElements have a property text, which can be accessed and changed at any time. In qt experiments changing the text will result in an immediate repaint event, allowing to change TextElement text on runtime.

**Caution: This feature is only accessible in qt experiments!**

###### Known issue using rich text in TextElement for qt

The qt version of TextElement allows the use of rich text which allows for compatibility of qt and web versions of this element. **There is, however, a constraint on qt TextElement which users need to be aware of!** Since the automatic element display size calculation does not interpret rich text tags (like html tags: <>) correctly, users will sometimes need to manually set the width and height of the element. This can be achieved by using **testWidth** and **textHeight** arguments. 

**\<br\>** tags are automatically replaced with **\\n** line breaks in qt versions of TextElement, but automatic size calculation might still fail in some cases. Only plain text (not using any tags) will always be calculated correctly.

**This issue does not extend to web versions of TextElement!**

## DataElement

DataElement allows users to store any information into experiment data sets. The stored variable or object is not restricted to specific types, so that users can store whatever information they need.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
variable|\*|Variable contains the data to be stored

## TextEntryElement

TextEntryElement allows subject input into an standard edit field. Answers are stored as strings in experiment data. An instruction has to be added on calling the element.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
default|str|Defines a preset default value|None
forceInput|bool|Input can be set to mandatory (True or False)|False
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## TextAreaElement

If subject input has to be a longer string (i.e. a short statement) users can add an TextAreaElement instead of a TextEntryElement. TextAreaElement contains a larger text edit field and users can manually control field size using **xSize** and **ySize** arguments.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
xSize|int|Horizontal size of text edit field in pixels|300
ySize|int|Vertical size of text edit field in pixels|150
default|str|Defines a preset default value|None
forceInput|bool|Input can be set to mandatory (True or False)|False
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## RegEntryElement

RegEntryElement allows users to specify a custom regular expression to be matched against subject input into the text entry field. RegEntryElement can be used i.e. to control for correct input of e-e-mail adresses.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
regEx|str| Regular expression against which input will be matched|.\*
default|str|Defines a preset default value|None
forceInput|bool|Input can be set to mandatory (True or False)|False
matchHint|str|Hint to be shown if input does not match regEx|None
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

###### Standard vs. custom match hint

RegEntryElement has a standard match hint, which can be altered in **config.conf** (by setting corrective_regentry variable) but users can also define custom match hints for any RegEntryElement.

## NumberEntryElement

NumberEntryElement is a special type of RegEntryElement, restricting subjects to enter numeric values.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
decimals|int|Number of allowed decimals|0
min|int/float|Minimum allowed value to be entered|None
max|int/float|Maximum allowed value to be entered|None
default|str|Defines a preset default value|None
forceInput|bool|Input can be set to mandatory (True or False)|False
matchHint|str|Hint to be shown if input does not match allows Values|None
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

###### Standard vs. custom match hint

NumberEntryElement has a standard match hint, which can be altered in **config.conf** (by setting corrective_numberentry variable) but users can also define custom match hints for any NumberEntryElement.

## PasswordElement

PasswordElement is a special type of TextEntryElement, allowing for password entry without seeing the actual characters.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
password|str|Password to be matched|''
default|str|Defines a preset default value|None
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## LikertMatrix

LikertMatrix allows multiple items to be rated on separate likert scales. Scale levels are equal for each item and item order can be shuffled. Users can define labels on each side of the matrix. 

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
levels|int|Number of levels for likert scales|7
items|int|Number of separate items in matrix|4
default|int|Defines a preset default value which is equal for each item (must be in range of 0 and n=levels)|None
itemLabels|str|Labels for items on left and right sides of each scale (must be a list with n=items*2 labels)|None
topScaleLabels|str|Labels above each level of the likert scale (must be a list with n=levels labels)|None
bottomScaleLabels|str|Labels under each level of the likert scale (must be a list with n=levels labels)|None
transpose|bool|Set vertical items and horizontal levels|False
tableStriped|bool|Shows items in alternating colors|False
shuffle|bool|Randomize items in matrix|False
itemLabelWidth|int|Manually set a fixed size for labels on right and left side of likert scales|None
spacing|int|Space between radio buttons of likert scales (also space for scale labels)|30
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## LikertElement

LikertElement is equal to a LikertMatrix with just one item. This is the standard likert scale item.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
levels|int|Number of levels for likert scales|7
default|int|Defines a preset default value which is equal for each item (must be in range of 0 and n=levels)|None
itemLabels|str|Labels for items on left and right sides of the scale (a list of 2 labels)|None
topScaleLabels|str|Labels above each level of the likert scale (must be a list with n=levels labels)|None
bottomScaleLabels|str|Labels under each level of the likert scale (must be a list with n=levels labels)|None
transpose|bool|Set horizontal layout for scale|False
itemLabelWidth|int|Manually set a fixed size for labels on right and left side of likert scales|None
spacing|int|Space between radio buttons of likert scales (also space for scale labels)|30
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## SingleChoiceElement

SingleChoiceElements allow subjects to choose a single item from a list which is layouted vertically.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
default|int|Defines a preset default value (must be in range of 0 and n=items)|None
tableStriped|bool|Shows items in alternating colors|False
itemLabels|str|Text for items (must be a list of str)|[]
itemLabelWidth|int|Manually set a fixed width for labels|None
itemLabelHeight|int|Manually set a fixed height for labels|None
shuffle|bool|Randomize items in matrix|False
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

###### Number of Items

In earlier versions of alfred the number of items in SingleChoiceElements hat to be set manually. In current versions of alfred the number of items is set according to the number of specified item labels. The old **items** argument will be ignored.

## MultipleChoiceElement

MultipleChoiceElements allow subjects to choose one or more items from a list which is layouted vertically.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
default|int|Defines preset default values (must be a list of n=items values of either "0" or "1")|None
tableStriped|bool|Shows items in alternating colors|False
itemLabels|str|Text for items (must be a list of str)|[]
itemLabelWidth|int|Manually set a fixed width for labels|None
itemLabelHeight|int|Manually set a fixed height for labels|None
shuffle|bool|Randomize items in matrix|False
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

###### Number of Items

In earlier versions of alfred the number of items in MultipleChoiceElements hat to be set manually. In current versions of alfred the number of items is set according to the number of specified item labels. The old **items** argument will be ignored.

###### Default and debug values

Since it is only possible to check or uncheck all boxes at once through settings, users of debug values need to define a boolean value in config files (for both global debug values and custom debug string values), either checking or unchecking all items in MultipleChoiceElement. However, it is possible to precisely define each box as either checked or unchecked via the **default** argument. Users can define a list of "0" or "1" values to check or uncheck single boxes by default. This specific list must have the same length as the list of item labels.

## LikertListElement

LikertListElements allow users to create multiple likert items which are layouted vertically. LikertListElement is in some points similar to LikertMatrix but allows for more complex item labels comparable to SingleChoiceElement and MultipleChoiceElement.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
instructionWidth|int|Sets a fixed width for instruction text in pixels|None
instructionHeight|int|Sets a fixed height for instruction text in pixels|None
alignment|str|Text alignment on screen (left, center or right)|left
fontSize|str/int|Size of text in point (pt) or string value (normal, big or huge)|normal
default|int|Defines a preset default value (must be in range of 0 and n=levels)|None
tableStriped|bool|Shows items in alternating colors|False
levels|int|Number of levels for likert scales|7
itemLabels|str|Text for items (must be a list of str)|[]
itemLabelWidth|int|Manually set a fixed width for labels|None
itemLabelHeight|int|Manually set a fixed height for labels|None
itemLabelAlignment|str|Text alignment for item labels (left, center or right)|left
topScaleLabels|str|Labels above each level of the likert scale (must be a list with n=levels labels)|None
bottomScaleLabels|str|Labels under each level of the likert scale (must be a list with n=levels labels)|None
spacing|int|Space between radio buttons of likert scales (also space for scale labels)|30
shuffle|bool|Randomize items in matrix|False
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None

## ImageElement

Users can load image files from disk and show them with ImageElement. In web experiments users can set ImageElements maximizable, allowing subjects to expand images by clicking on them.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
path|str|File path or url to image file (relative or absolute path)|
xSize|int|Horizontal size of image element|None
ySize|int|Vertical size of image element|None
alignment|str|Text alignment on screen (left, center or right)|left
alt|str|Alternativ description if image cannot be loaded **(web experiments only!)**|None
maximizable|bool|Allowing subjects to expand images **(web experiments only!)**|False

###### Sizing of image elements

ImageElement by default shows images in their native size. Users can however decide to manually adjust image sizes by using **xSize** and **ySize** arguments. If only one of both values is set, the other will be set automatically to keep a contant aspect ratio. If both sizes are set the image can be distorted.

## TableElement

TableElement allows users to layout multiple Elements horizontally in rows which are shown in a vertical layout. This way users can create complex layouts for multiple elements.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be added as a prefix to sub element variable name in experiment data (separated from sub element name by "_"|None
alignment|str|Table alignment on screen (left, center or right)|left
elements|obj|List containing lists of elements (each inner list is a separate horizontal row)|[]

## ExperimenterMessages

Alfred has a experimenter message interface allowing to send messages which are not shown on top of each page like normal messages from MessageManager. Instead, experimenter messages can only be shown through the ExperimenterMessages element. I.e. users can place this element in questions which are not visible to subjects. ExperimenterMessages will disappear after leaving a question so that they are only shown once. 

Experimenter messages can be posted like normal messages but instead of using an experiments MessageManager users will have to use the ExperimenterMessageManager.

## WebLikertImageElement

WebLikertImageElement displays a likert item with images as labels. Instructions are shown above the element.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
instruction|str|Instruction text to be displayed (can be rich text)|''
imageLeft|str|File path or url to left image file (relative or absolute path)|None
imageRight|str|File path or url to right image file (relative or absolute path)|None
levels|int|Number of levels for likert scale|7
spacing|int|Space between radio buttons of likert scale (also space for scale labels)|30
xSize|int|Horizontal size of both image elements|None
ySize|int|Vertical size of both image elements|None
alignment|str|Element alignment on screen (left, center or right)|left
forceInput|bool|Input can be set to mandatory (True or False)|True
noInputCorrectiveHint|str|Custom hint to be shown if left empty by subject|None
debugString|str|Name of custom debug value variable in config|None
default|int|Defines a preset default value (must be in range of 0 and n=levels)|None

## WebTripleBarChartElement

WebTripleBarChartElement displays a custom triple bar chart where each bar can be manually adjusted in their relative height.

Argument|Type|Description|Default
---|---|---|---
name|str|Name will be used as variable name in experiment data|None
factorA|int|Value of left bar|100
factorB|int|Value of middle bar|100 
factorC|int|Value of right bar|100