This page lists all the actions that are available in OImaging. 

An action has a goal that describes its achievement, it has a scenario that defines the steps, pre and post-conditions, branches, failures, and it is realized by some source code.

## Sources of actions

The source of the action is the entity that called the action.

#### User & graphical user interface

This is the most common source of action. Typically the user clicks on a button, for example the "Create Image" button. Almost every widget use leads to an OImaging action, for example drag & drop a column in the *results table* triggers an action.

#### End of an asynchronous action

Some actions take a long time, for example the `Start Run` action asks a computation on a distant server. \
These actions are split in two parts: the *start* part and the *end* part. The split reflects better the behaviour of the program, and also reflects the fact that the user can trigger other actions between *start* and *end*.

A good example of an end of an asynchronous action is the `End Run` action. It is triggered when the server answers with a final reconstructed image that is going to be displayed in the interface.

#### SAMP & other JMMC softwares

*JMMC* softwares are able to communicate by the *SAMP* system. For example the user can trigger an action on another *JMMC* software that will send an image to OImaging by *SAMP*, this will trigger an OImaging action.

#### Composite actions

Some actions implies other actions. For example, the `End Run` action implies the `Add result` action to add the result to the table, and the `Select input image` to set the new initial image in the input form.\
Some actions are not directly available from the graphical interface and are solely called by other actions.

#### Automatic

Some actions are triggered more or else automatically by the OImaging software. For example OImaging tries to connect to the *SAMP* hub by the action *Register SAMP*. 

## List of actions

Non-strictly grouped by theme:

### File loading

- `Load OIFitsFile`: load an OIFits file and fill the input form with it
- `Load FitsImageFile`: load an OIFits file and add call `Add Image` for each image
- `Load Result`: load an OIFits file and add it to the result table

### File saving

- `Save OIFitsFile`: save an OIFits file (from a result or from the input form) to the disc memory
- `Save FitsImageFile`: save an image in an OIFits file (image from library of from result) to the disc memory

### SAMP communication

- `Register SAMP`: register to the *SAMP hub*
- `SAMP Status:`: display *SAMP hub* status
- `Send OIFitsFile`: send an OIFits file containing mainly data by *SAMP*
- `Send FitsImageFile`: send an OIFits file containing mainly images by *SAMP*
- `Receive OIFitsFile`: receive an OIFits file by *SAMP* and call `Load OIFitsFile`
- `Receive FitsImageFile`: receive an OIFits file by *SAMP* and call `Load FitsImageFile`

### Images and Image Library

- `Add Image`: add an image to the library, respecting no duplicates, and gives back an equivalent image from library
- `Remove Image`: remove an image from the library
- `Create Image`: create a gaussian image and add call `Add Image`
- `Modify Image`: modify *FOV* and *scale* of an image (from a result or from library) and call `Add Image`

See also the `Load FitsImageFile` action.

### Input form

- `Start Run`: start a *run* with the current input form. Call the asynchronous action `End Run`
- `Select Target`: select a target among the list of targets
- `Select Min Wave`: set effective minimum wavelength 
- `Select Max Wave`: set effective maximum wavelength
- `Select Vis`: enable *visibilities*
- `Select software`: select a reconstruction software among the list of software
- `Software Help`: display basic help about selected software
- `Select Init Image`: select initial image among the image library
- `Select Regul Image`: select regulation image among the image library
- `Set Manual Options`: set manual options for the software

This list is not exhaustive as the software parameters are somewhat dynamic. It always consists of some buttons, list of selections, text input...

### Results table

- `Select Result`: select a result (line) in the table
- `Select Several Results`: select several results (lines) in the table
- `Edit Cell`: edit the value of an editable cell
- `Drag & Drop Column`: move a column by drag & drop
- `Delete Result`: delete the selected result(s)
- `Compare Results`: display the *grid view* with selected results
- `Select Columns`: select the columns to display (and set their order), and the columns to hide

### Viewer Panel

- `Display Image`: display the image view of the currently selected OIFitsFile
- `Display OIfits`: display the oifits data of the currently selected OIFitsFile
- `Display Parameters`: display parameters of the currently selected OIFitsFile
- `Display Execution Log`: display execution log of the currently selected OIFitsFile
- `Select Displayed Image`: select the image to display among the images of the currently selected OIFitsFile
- `Zoom Image`: zoom or dezoom the currently displayed image
- `Select LUT Table`: select *LUT table* 
- `Select Color Scale`: select *color scale*
- `Display Keywords`: display the keywords associated to the currently displayed image
- `Ruler`: draw a ruler on the image and display computed length

See also `Modify Image`.

### General

- `Reset`: clear all data and reset interface
- `Quit`: quit OImaging
- `Preferences`: display and edit OImaging preferences
- `Copyrights`: display copyrights
- `Feedback`: send feedback
- `Log Console`: display and tune log console
- `Release Notes`: display release notes
- `About`: display general information