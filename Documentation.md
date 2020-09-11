Below you can find programmers documentation.

## Program documentation

### T:PhotoEditor.Queue

Queue of restore points implementation

### F:PhotoEditor.Queue.free

Index of first free cell in restore point array

### F:PhotoEditor.Queue.length

Restore point array size

### F:PhotoEditor.Queue.data

Restore point array

### M:PhotoEditor.Queue.#ctor

Initialization of queue to its defaults

### M:PhotoEditor.Queue.Add(PhotoEditor.RestorePoint)

Adds restore point to free cell to restore point array

Params:
* restorePoint - Restore point to add

### M:PhotoEditor.Queue.RemoveLast

Removes and returns last restore point from queue

Returns:
> Last added restore point from queue

### M:PhotoEditor.Queue.Flush

Removes each restore point from queue

### M:PhotoEditor.Queue.IsEmpty

Determines whether queue contains valid data

Returns:
> Boolean whether queue is empty

### T:PhotoEditor.RestorePoint

Restore point for undo/redo queue

### F:PhotoEditor.RestorePoint.mode

Image mode on restore point creation

### F:PhotoEditor.RestorePoint.taskType

Image modification type

### F:PhotoEditor.RestorePoint.image

Deep copy of main image on restore point creation

### F:PhotoEditor.RestorePoint.thumb

Deep copy of thumbnail image on restore point creation

### F:PhotoEditor.RestorePoint.saturation

Saturation level on restore point creation

### F:PhotoEditor.RestorePoint.brightness

Brightness level on restore point creation

### F:PhotoEditor.RestorePoint.clarity

Clarity level on restore point creation

### M:PhotoEditor.RestorePoint.#ctor(PhotoEditor.ImageMode,PhotoEditor.ImageModification,System.Drawing.Bitmap,System.Drawing.Bitmap,System.Int32,System.Int32,System.Int32)

Create restore point and initialize values from current image set

Params:
* mode - Image view mode
* taskType - Task type
* image - Main image
* thumb - Thumbnail image
* saturation - Saturation level
* brightness - Brightness level
* clarity - Clarity level

### T:PhotoEditor.MainForm

Main form - edit menu events

### M:PhotoEditor.MainForm.button8_Click(System.Object,System.EventArgs)

Show app menu under 'Edit' - Undo, Redo, Export LUT, Settings

### M:PhotoEditor.MainForm.button17_Click(System.Object,System.EventArgs)

Edit -> Undo menu button - undo last action

### M:PhotoEditor.MainForm.button16_Click(System.Object,System.EventArgs)

Edit -> Redo menu button - redo last action if it was undone

### M:PhotoEditor.MainForm.ActionHandlersActive

Determines whether Undo and Redo buttons should be enabledUse by adding to the end of "RedrawMainImage" method

### M:PhotoEditor.MainForm.button15_Click(System.Object,System.EventArgs)

Edit -> Export LUT menu button - exports LUT file from changes made onto currently opened image

### M:PhotoEditor.MainForm.ExportLUT

Exports look-up table file

### M:PhotoEditor.MainForm.button14_Click(System.Object,System.EventArgs)

Edit -> Apply LUT file menu button - prompts LUT file choice

### M:PhotoEditor.MainForm.button28_Click(System.Object,System.EventArgs)

Edit -> Apply LUT file -> Apply menu button - applies choosen LUT file

### M:PhotoEditor.MainForm.button7_Click(System.Object,System.EventArgs)

Show app menu under 'File' - Open new, Save, Save as..., Multiple apply

### M:PhotoEditor.MainForm.button10_Click(System.Object,System.EventArgs)

File -> Open menu button - promt warning if previous image is not saved or open a new image

### M:PhotoEditor.MainForm.button22_Click(System.Object,System.EventArgs)

File -> Open -> Yes, I am sure button - open new image

### M:PhotoEditor.MainForm.button18_Click(System.Object,System.EventArgs)

File -> Open -> No, take me back button - hide newly visible components

### M:PhotoEditor.MainForm.button11_Click(System.Object,System.EventArgs)

File -> Save menu button - saves changes made to the image with origin name

### M:PhotoEditor.MainForm.button12_Click(System.Object,System.EventArgs)

File -> Save as... menu button - saves chnages made to the object with custom name

### M:PhotoEditor.MainForm.button9_Click(System.Object,System.EventArgs)

Show app menu under 'Help' - User manual, Documentation, Report issue

### M:PhotoEditor.MainForm.button21_Click(System.Object,System.EventArgs)

Help -> User manual menu button - opens user manual in user default web browser

### M:PhotoEditor.MainForm.button20_Click(System.Object,System.EventArgs)

Help -> Documentation menu button - opens program documentation in user default web browser

### M:PhotoEditor.MainForm.button19_Click(System.Object,System.EventArgs)

Help -> Report issue menu button - opens report issue website in user default web browser

### M:PhotoEditor.MainForm.OpenNewImage

Opens dialog window to choose image andprepares main form for image load

### M:PhotoEditor.MainForm.LoadNewImage(System.Object)

Loads new image, prepares thumnails andshows everything in the main form

Params:
* data - Image file name (from parallel thread runner)

### M:PhotoEditor.MainForm.numericUpDown1_ValueChanged(System.Object,System.EventArgs)

Synchronizes appropriate track bar value on numeric up/down value change

### M:PhotoEditor.MainForm.trackBar1_MouseUp(System.Object,System.Windows.Forms.MouseEventArgs)

Synchronizes appropriate numeric up/down value on track bar value change

### M:PhotoEditor.MainForm.numericUpDown2_ValueChanged(System.Object,System.EventArgs)

Synchronizes appropriate track bar value on numeric up/down value change

### M:PhotoEditor.MainForm.trackBar2_MouseUp(System.Object,System.Windows.Forms.MouseEventArgs)

Synchronizes appropriate numeric up/down value on track bar value change

### M:PhotoEditor.MainForm.numericUpDown3_ValueChanged(System.Object,System.EventArgs)

Synchronizes appropriate track bar value on numeric up/down value change

### M:PhotoEditor.MainForm.trackBar3_MouseUp(System.Object,System.Windows.Forms.MouseEventArgs)

Synchronizes appropriate numeric up/down value on track bar value change

### M:PhotoEditor.MainForm.OnSyncValues(PhotoEditor.ImageModification,System.Int32)

Processes adjustment of saturation, brightness and clarity

Params:
* mod - adjustment type
* newValue - new value from numeric field

### M:PhotoEditor.MainForm.button23_Click(System.Object,System.EventArgs)

Invert color

### M:PhotoEditor.MainForm.button24_Click(System.Object,System.EventArgs)

Change two colors

### M:PhotoEditor.MainForm.button25_Click(System.Object,System.EventArgs)

Apply gray style

### M:PhotoEditor.MainForm.button26_Click(System.Object,System.EventArgs)

Flip image over axe X

### M:PhotoEditor.MainForm.button27_Click(System.Object,System.EventArgs)

Flip image over axe Y

### M:PhotoEditor.MainForm.ChangePreview

Changes main image for some other miniature

### M:PhotoEditor.MainForm.RedrawMainImage

Redraws main image with currently active color filter

### M:PhotoEditor.MainForm.RedrawImageSet

Redrwas whole image set (main image and all thumbnails)

### M:PhotoEditor.MainForm.ApplyRestorePoint(PhotoEditor.RestorePoint)

Applies image restore point from undo/redo queue andpropagates to thumbnails also

Params:
* restorePoint - Restore point to be applied

### M:PhotoEditor.MainForm.button3_Click(System.Object,System.EventArgs)

Maximize miniature with all colors

### M:PhotoEditor.MainForm.button4_Click(System.Object,System.EventArgs)

Maximize miniature with red color

### M:PhotoEditor.MainForm.button5_Click(System.Object,System.EventArgs)

Maximize miniature with green color

### M:PhotoEditor.MainForm.button6_Click(System.Object,System.EventArgs)

Maximize miniature with blue color

### F:PhotoEditor.MainForm.toolGrey

Color used for navbar, toolbar and inactive picture buttons

### F:PhotoEditor.MainForm.pictureGrey

Color used behind main picture box and on active picture button

### F:PhotoEditor.MainForm.imageSet

Set of all displayed branches (RGB, R, G, B) of current image

### F:PhotoEditor.MainForm.taskControl

Control poin for all running and scheduled tasks

### F:PhotoEditor.MainForm.log

PhotoEditor logger

### M:PhotoEditor.MainForm.#ctor

Initialize form, image set, log file and rendom generator to its defaults

### M:PhotoEditor.MainForm.Form1_Load(System.Object,System.EventArgs)

Loads form and calculate size and location of responsive objects

### M:PhotoEditor.MainForm.ResetSettings

Resets all image task controls to its defaultsUse only when loading new image

### M:PhotoEditor.MainForm.button1_Click(System.Object,System.EventArgs)

Close button click event handler

### M:PhotoEditor.MainForm.button2_Click(System.Object,System.EventArgs)

Minimize button click event handler

### M:PhotoEditor.MainForm.CloseAllPopUps(System.Object,System.EventArgs)

Closes all menu panels (main menu and its popups)

### F:PhotoEditor.MainForm.components

Required designer variable.

### M:PhotoEditor.MainForm.Dispose(System.Boolean)

Clean up any resources being used.

Params:
* disposing - true if managed resources should be disposed; otherwise, false.

### M:PhotoEditor.MainForm.InitializeComponent

Required method for Designer support - do not modifythe contents of this method with the code editor.

### T:PhotoEditor.Tasks.ApplyLUT

Task for look-up table applying

### F:PhotoEditor.Tasks.ApplyLUT.size

LUT file accuracy

### F:PhotoEditor.Tasks.ApplyLUT.map

LUT color map

### M:PhotoEditor.Tasks.ApplyLUT.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.String)

Constructor caller of base constructorAlso reads a saves LUT file by its filename

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* name - LUT filename

### M:PhotoEditor.Tasks.ApplyLUT.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate RGB value from current value after mapping colors according to LUT file

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.BrightnessEdit

Color brigthness edit task

### F:PhotoEditor.Tasks.BrightnessEdit.c

Edit coeficient based on current and desired brightness

### M:PhotoEditor.Tasks.BrightnessEdit.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.Int32)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* value - Particular edit level

### M:PhotoEditor.Tasks.BrightnessEdit.Process

Override of ancestors Process() methodImplements determination of edit coeficient

### M:PhotoEditor.Tasks.BrightnessEdit.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate new RGB saturation value from current value

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.ClarityEdit

Color clarity edit task

### F:PhotoEditor.Tasks.ClarityEdit.c

Edit coeficient based on current and desired clarity

### M:PhotoEditor.Tasks.ClarityEdit.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.Int32)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* value - Particular edit level

### M:PhotoEditor.Tasks.ClarityEdit.Process

Override of ancestors Process() methodImplements determination of edit coeficient

### M:PhotoEditor.Tasks.ClarityEdit.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate new RGB clarity value from current value

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.ColorChange

Task for swapping two colors

### F:PhotoEditor.Tasks.ColorChange.first

Index of first color in exchange

### F:PhotoEditor.Tasks.ColorChange.second

Index of second color in exchange

### M:PhotoEditor.Tasks.ColorChange.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.String,System.String)

Constructor caller of base constructor and color exchange parser

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* first - First color
* second - Second color

### M:PhotoEditor.Tasks.ColorChange.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate RGB value from current value after swapping two colors

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.ColorEdit

Common ancestor for sauration/brightness/clarity changes

### F:PhotoEditor.Tasks.ColorEdit.value

Level of saturation/brightness/clarity

### M:PhotoEditor.Tasks.ColorEdit.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.Int32)

Constructor caller of base constructorInicialize also edit value

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* value - Particular edit level

### T:PhotoEditor.Tasks.ColorInvert

Task to invert image color

### M:PhotoEditor.Tasks.ColorInvert.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.Tasks.ColorInvert.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate RGB inverted value from current value

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.FlipHorizontal

Task for horizontal image flip

### M:PhotoEditor.Tasks.FlipHorizontal.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.Tasks.FlipHorizontal.MaxCoordinates(System.Int32,System.Int32)

Determines iterate array size based on image size

Params:
* x - Image width
* y - Image height

Returns:
> Iterate array size as tuple (x, y)

### M:PhotoEditor.Tasks.FlipHorizontal.MixLayout(System.Int32,System.Int32)

Delegate for layout change

Params:
* x - X coordinate of pixel
* y - Y coordinate of pixel

Returns:
> New coordinates as tuple (x, y)

### T:PhotoEditor.Tasks.FlipTask

Common ancestor for flipping tasks

### F:PhotoEditor.Tasks.FlipTask.width

Image pixels width

### F:PhotoEditor.Tasks.FlipTask.height

Image pixels height

### M:PhotoEditor.Tasks.FlipTask.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.Tasks.FlipTask.Process

Task common processing override

### M:PhotoEditor.Tasks.FlipTask.MaxCoordinates(System.Int32,System.Int32)

Determines iterate array size based on image size

Params:
* x - Image width
* y - Image height

Returns:
> Iterate array size as tuple (x, y)

### M:PhotoEditor.Tasks.FlipTask.MixLayout(System.Int32,System.Int32)

Delegate for layout change

Params:
* x - X coordinate of pixel
* y - Y coordinate of pixel

Returns:
> New coordinates as tuple (x, y)

### T:PhotoEditor.Tasks.FlipVertical

Tsk for vertical image flip

### M:PhotoEditor.Tasks.FlipVertical.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.Tasks.FlipVertical.MaxCoordinates(System.Int32,System.Int32)

Determines iterate array size based on image size

Params:
* x - Image width
* y - Image height

Returns:
> Iterate array size as tuple (x, y)

### M:PhotoEditor.Tasks.FlipVertical.MixLayout(System.Int32,System.Int32)

Delegate for layout change

Params:
* x - X coordinate of pixel
* y - Y coordinate of pixel

Returns:
> New coordinates as tuple (x, y)

### T:PhotoEditor.Tasks.ApplyGreyStyle

Grey style filter for image

### F:PhotoEditor.Tasks.ApplyGreyStyle.redBrightness

Red color brightness ratio

### F:PhotoEditor.Tasks.ApplyGreyStyle.greenBrightness

Green color brightness ratio

### F:PhotoEditor.Tasks.ApplyGreyStyle.blueBrightness

Blue color brightness ration

### M:PhotoEditor.Tasks.ApplyGreyStyle.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.Tasks.ApplyGreyStyle.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate new RGB value from current value after greystyle applying

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Tasks.SaturationEdit

Color saturation edit task

### F:PhotoEditor.Tasks.SaturationEdit.c

Edit coeficient based on current and desired saturation

### M:PhotoEditor.Tasks.SaturationEdit.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet,System.Int32)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine
* value - Particular edit level

### M:PhotoEditor.Tasks.SaturationEdit.Process

Override of ancestors Process() methodImplements determination of edit coeficient

### M:PhotoEditor.Tasks.SaturationEdit.ColorMixer(System.Byte,System.Byte,System.Byte)

Calculate new RGB saturation value from current value

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.ColorTask

Common ancestor for all types of image tasks whichprocesses image color pixel by pixel

### M:PhotoEditor.ColorTask.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Constructor caller of base constructor

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.ColorTask.ColorMixer(System.Byte,System.Byte,System.Byte)

Function which defines color mapping of particular change in image setMust use the same interface as color mixer delegate, because it is used as delegate

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### M:PhotoEditor.ColorTask.Process

Common processing (can be overriden later)

### M:PhotoEditor.ColorTask.ReturnWithFilter(System.Byte,System.Byte,System.Byte,System.Int32,System.Int32,System.Int32)

Color filter based on image mode - returns only edits ofcurrently shown color spectre

Params:
* red - Input red value in RGB format
* green - Input green value in RGB format
* blue - Input blue value in RGB format
* r - Processed red value in RGB format
* g - Processed green value in RGB format
* b - Processed blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format with filter applied

### T:PhotoEditor.ColorMixerPipeline

Pipiline of color mixer delegates for color calculation

### F:PhotoEditor.ColorMixerPipeline.jobs

List of delegates for pixel color calculation

### M:PhotoEditor.ColorMixerPipeline.#ctor

Initialize pipeline with defaults

### M:PhotoEditor.ColorMixerPipeline.Add(PhotoEditor.ColorMixer)

Adds color mixer to the pipeline

Params:
* job - Color mixer function

### M:PhotoEditor.ColorMixerPipeline.Run(System.Byte,System.Byte,System.Byte)

Pipeline runner - executes jobs in the color mixer list in orderusing output of some color mixer as input to another color mixer

Params:
* r - Red value in RGB format
* g - Green value in RGB format
* b - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.Log

Base logger

### F:PhotoEditor.Log.path

Log file path

### F:PhotoEditor.Log.timeFormat

Time format in log file

### F:PhotoEditor.Log.counter

ID of next log file row

### M:PhotoEditor.Log.#ctor

Initialize new log file or continue logging inside existing log file

### M:PhotoEditor.Log.Add(System.String)

Entry point to log addition

Params:
* message - Log message

### M:PhotoEditor.Log.Add(System.String,System.String,System.String)

Log addition and formating

Params:
* id - Log identificator
* time - Time of addition
* message - Log message

### T:PhotoEditor.ColorFilters

Spectra color filters

### M:PhotoEditor.ColorFilters.NoFilter(System.Byte,System.Byte,System.Byte)

Calculate new RGB value from current value after filter applying

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of unchanged color

### M:PhotoEditor.ColorFilters.RedFilter(System.Byte,System.Byte,System.Byte)

Calculate new RGB value from current value after filter applying

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, 0, 0) values from source color

### M:PhotoEditor.ColorFilters.GreenFilter(System.Byte,System.Byte,System.Byte)

Calculate new RGB value from current value after filter applying

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (0, green, 0) values from source color

### M:PhotoEditor.ColorFilters.BlueFilter(System.Byte,System.Byte,System.Byte)

Calculate new RGB value from current value after filter applying

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (0, 0, blue) values from source color

### T:PhotoEditor.ImageModification

Provided image modifications

### F:PhotoEditor.ImageModification.Saturation

Level of image saturation changed

### F:PhotoEditor.ImageModification.Brightness

Level of image brightness changed

### F:PhotoEditor.ImageModification.Clarity

Level of image clarity changed

### F:PhotoEditor.ImageModification.InvertColor

Image color inverted

### F:PhotoEditor.ImageModification.FlipHorizontally

Image flipped by axis x

### F:PhotoEditor.ImageModification.FlipVertically

Image flipped by axis y

### F:PhotoEditor.ImageModification.ColorRotate

Swap two or more image colors from RGB

### F:PhotoEditor.ImageModification.ApplyGreyStyle

Grey style applied

### F:PhotoEditor.ImageModification.ApplyLUT

Look-up table applied

### T:PhotoEditor.ImageTask

Abstract class which provides common ancestor of all types of image tasks

### F:PhotoEditor.ImageTask.taskType

One of provided image modificationsProvides easy access to image task type

### F:PhotoEditor.ImageTask.ongoing

Boolean indicator whether task is in processing or in waiting list

### F:PhotoEditor.ImageTask.previous

Pointer to previous image taskRequired as linked list implementation

### F:PhotoEditor.ImageTask.next

Pointer to next image taskRequired as linked list implementation

### F:PhotoEditor.ImageTask.iSet

Pointer to image set from engine

### F:PhotoEditor.ImageTask.iMode

Deep coppy of current mode in image set

### M:PhotoEditor.ImageTask.#ctor(PhotoEditor.ImageModification,PhotoEditor.ImageSet)

Initialize image task type, image color filter (as image view mode), image set andother variables with defaults

Params:
* mod - One of provided image modifications
* imageSet - Pointer to image set from engine

### M:PhotoEditor.ImageTask.Process

Task entry point for task controlImplements logic how to properly execute this type of image task

### T:PhotoEditor.LookUpTable

Static class for LUT file methods

### M:PhotoEditor.LookUpTable.List

Lists all imported LUT files

Returns:
> Array of LUT files names

### M:PhotoEditor.LookUpTable.Read(System.String)

Reads LUT from file to memory

Params:
* name - LUT filename

Returns:
> Tuple of LUT size and color 3D map

### M:PhotoEditor.LookUpTable.Export(System.Collections.Generic.Stack{PhotoEditor.ImageTask})

Creates color map based on chanes made

Params:
* tasks - Task list

Returns:
> Tuple of LUT size and color map

### M:PhotoEditor.LookUpTable.Write(System.String,System.Collections.Generic.Stack{PhotoEditor.ImageTask})

Writes memory stream to LUT file

Params:
* filename - Filename of LUT file
* tasks - List of tasks LUT should be generated from

### T:PhotoEditor.ColorMixer

Calculate new RGB value from current value

Params:
* red - Red value in RGB format
* green - Green value in RGB format
* blue - Blue value in RGB format

Returns:
> Tuple of (red, green, blue) values of new color in RGB format

### T:PhotoEditor.LayoutMixer

Determines new coordinates of the pixel

Params:
* x - x coordinate of pixel
* y - y coordinate of pixel

Returns:
> New coordinates in tuple

### T:PhotoEditor.LayoutCoordinatesMaxValue

Determines maximal values of controls in array traversal

Params:
* x - Number of raws
* y - Number of columns

Returns:
> Tuple (x, y) where x is length of raw traversal and y length of column traversal

### T:PhotoEditor.Matrix

Matrix which can be multiplied by constant, vector or other matrix

### F:PhotoEditor.Matrix.Width

Width - Number of matrix columnsHeight - Number of matrix rows

### F:PhotoEditor.Matrix.Height

Width - Number of matrix columnsHeight - Number of matrix rows

### F:PhotoEditor.Matrix.Data

Matrix cells values

### M:PhotoEditor.Matrix.#ctor(System.Double,System.Double,System.Double)

Creates vector with 3 rows and 1 column

Params:
* x - Matrix[0, 0] value
* y - Matrix[1, 0] value
* z - Matrix[2, 0] value

### M:PhotoEditor.Matrix.#ctor(System.Int32,System.Int32,System.Double[0:,0:])

Creates matrix with 'height' rows and 'width' columns

Params:
* width - Number of matrices columns
* height - Number of matrices rows
* data - Values which will be putted into the matrix, array must have 'width' columns and 'height' raws

### M:PhotoEditor.Matrix.Multiply(System.Double)

Multiplies matrix with a constant

Params:
* n - Number to multiply matrix with

Returns:
> Matrix of same dimensions as origin but with multiplied values

### M:PhotoEditor.Matrix.Multiply(System.Double,System.Double,System.Double)

Multiplies matrix with vector from right

Params:
* x - Vector[0, 0] value
* y - Vector[1, 0] value
* z - Vector[2, 0] value

Returns:
> Product of matrix and vector with width 1 and height 3

### M:PhotoEditor.Matrix.Multiply(PhotoEditor.Matrix)

Multiplies origin matrix with passed matrix from right

Params:
* matrix - Matrix which will be multiplied with origin matrix from left

Returns:
> Product of matrices with origin height raws and parameter matrix width columns

### T:PhotoEditor.ImageMode

Available image modes

### T:PhotoEditor.ImageSet

Main engine for application

### F:PhotoEditor.ImageSet.filename

Image original filename

### F:PhotoEditor.ImageSet.origin

Original image

### F:PhotoEditor.ImageSet.image

Main image - resized original

### F:PhotoEditor.ImageSet.imageMode

Image view mode

### F:PhotoEditor.ImageSet.rectangle

Image area

### F:PhotoEditor.ImageSet.thumb

Image thumbnail

### F:PhotoEditor.ImageSet.thumbRed

Image thumbnail with red color filtered

### F:PhotoEditor.ImageSet.thumbGreen

Image thumbnail with green color filtered

### F:PhotoEditor.ImageSet.thumbBlue

Image thumbnail with blue color filtered

### F:PhotoEditor.ImageSet.thumbRectangle

Image thumbnail area

### F:PhotoEditor.ImageSet.saturation

Image saturation level

### F:PhotoEditor.ImageSet.brightness

Image brightness level

### F:PhotoEditor.ImageSet.clarity

Image clarity level

### M:PhotoEditor.ImageSet.#ctor

Initialize image set variables to its defaults

### M:PhotoEditor.ImageSet.Load(System.String,System.Int32,System.Int32,System.Int32,System.Int32)

Loads new image to application components

Params:
* file - Image name
* width - Width of canvas in pixels
* height - Height of canvas in pixels
* thumbWidth - Width of thumbnail canvas in pixels
* thumbHeight - Height of thumbnail canvas in pixels

### M:PhotoEditor.ImageSet.Resize(System.Boolean)

Resizes source image (main or thumbnail) to required size

Params:
* toThumbnail - Boolean indicator whether resizing thumbnail or main image

Returns:
> Resized bitmap

### M:PhotoEditor.ImageSet.ShowWithFilter(PhotoEditor.ColorMixer)

Shows main image with color filter

Params:
* mixer - Color filter

Returns:
> Bitmap with color filtered by filter from main image

### M:PhotoEditor.ImageSet.CopyThumbnailWithFilter(PhotoEditor.ColorMixer)

Copies thumbnails for red, green and blue colors from main thumbnail

Params:
* mixer - Color filter

Returns:
> Thumbnail with filtered color

### M:PhotoEditor.ImageSet.PreserveAspectRation(System.Int32,System.Int32,System.Int32,System.Int32)

Resizes width and height preserving original aspect ration

Params:
* width - Canvas width in pixel
* height - Canvas height in pixels
* pWidth - Image width in pixels
* pHeight - Image height in pixels

Returns:
> Tuple of new image width and height

### M:PhotoEditor.ImageSet.Dispose

Dispose all sub images

### M:PhotoEditor.ImageSet.ProcessColor(PhotoEditor.ColorMixer)

Changes RGB value of each pixel according to the defined rules

Params:
* mixer - Function which calculate new RGB values

### M:PhotoEditor.ImageSet.ProcessThumbnailColor(PhotoEditor.ColorMixer)

Changes RGB value of each pixel according to the defined rules

Params:
* mixer - Function which calculate new RGB values

### M:PhotoEditor.ImageSet.ProcessLayout(PhotoEditor.LayoutMixer,PhotoEditor.LayoutCoordinatesMaxValue)

Changes layout of pixels in image according to defined rules in 'mixer'

Params:
* mixer - Method which returns new coordinates of pixel
* changer - Method which returns controls for image traverse

### M:PhotoEditor.ImageSet.ProcessThumbnailLayout(PhotoEditor.LayoutMixer,PhotoEditor.LayoutCoordinatesMaxValue)

Changes layout of pixels in image according to defined rules in 'mixer'

Params:
* mixer - Method which returns new coordinates of pixel
* changer - Method which returns controls for image traverse

### T:PhotoEditor.Program

Application

### M:PhotoEditor.Program.Main

The main entry point for the application

### T:PhotoEditor.TaskControl

Control engine for image set processors

### F:PhotoEditor.TaskControl.form

Pointer to main app form

### F:PhotoEditor.TaskControl.head

Head of linked list of image tasks

### F:PhotoEditor.TaskControl.tail

Tail of linked list of image tasks

### F:PhotoEditor.TaskControl.headWaiting

Head of linked list of image tasks waiting for execution

### F:PhotoEditor.TaskControl.tailWaiting

Tail of linked list of image tasks waiting for execution

### F:PhotoEditor.TaskControl.undoQueue

Circle queue of restore points of image set in appHandles states BEFORE current state

### F:PhotoEditor.TaskControl.redoQueue

Circle queue of restore points of image set in appHandles states AFTER current state

### F:PhotoEditor.TaskControl.tasks

All tasks done to the image set

### F:PhotoEditor.TaskControl.removed

All undone tasks done to the image set

### M:PhotoEditor.TaskControl.#ctor(PhotoEditor.MainForm)

Initialize task control variables to defaults andstarts parallel thread for image processing

Params:
* form - Pointer to main app form

### M:PhotoEditor.TaskControl.Add(PhotoEditor.ImageTask)

Adds image task to the tasks and linked list for image processing

Params:
* task - Task which should edit image set

### M:PhotoEditor.TaskControl.Process

Infinite function which calls itself each time it is doneProcesses all tasks in main (not waiting) linked list andcreates restore point to undo queue

### M:PhotoEditor.TaskControl.CheckAndProcess

Puts every task from waiting linked list to main linked list

