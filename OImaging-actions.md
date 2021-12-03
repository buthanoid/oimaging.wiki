This page lists all the actions that are available in OImaging. 

An action has a goal that describes its achievement, it has a scenario that defines the steps, pre and post-conditions, branches, failures, and it is realized by some source code.

## Sources of actions

The source of the action is the entity that called the action.

### User & graphical user interface

This is the most common source of action. Typically the user clicks on a button, for example the "Create Image" button. Almost every widget use leads to an OImaging action, for example drag & drop a column in the *results table* triggers an action.

### End of an asynchronous action

Some actions take a long time, for example the `Start Run` action asks a computation on a distant server. \
These actions are split in two parts: the *start* part and the *end* part. The split reflects better the behaviour of the program, and also reflects the fact that the user can trigger other actions between *start* and *end*.

A good example of an end of an asynchronous action is the `End Run` action. It is triggered when the server answers with a final reconstructed image that is going to be displayed in the interface.

### SAMP & other JMMC softwares

*JMMC* softwares are able to communicate by the *SAMP* system. For example the user can trigger an action on another *JMMC* software that will send an image to OImaging by *SAMP*, this will trigger an OImaging action.

### Composite actions

Some actions implies other actions. For example, the `End Run` action implies the `Add result` action to add the result to the table, and the `Select input image` to set the new initial image in the input form.\
Some actions are not directly available from the graphical interface and are solely called by other actions.

### Automatic

Some actions are triggered more or else automatically by the OImaging software. For example OImaging tries to connect to the *SAMP* hub by the action *Register SAMP*. 

## List of actions

### File loading

- `Load OIFitsFile`: load an OIFits file and fill the input form with it
- `Load FitsImageFile`: load an OIFits file and add call `Add Image` for each image
- `Load Result`: load an OIFits file and add it to the result table

### File saving

- `Save OIFitsFile`: save an OIFits file (from a result or from the input form) to the disc memory
- `Save FitsImageFile`: save an image in an OIFits file (image from library of from result) to the disc memory

### SAMP communication

- `Register SAMP`: register to the *SAMP* hub
- `Send OIFitsFile`: send an OIFits file containing mainly data by *SAMP*
- `Send FitsImageFile`: send an OIFits file containing mainly images by *SAMP*
- `Receive OIFitsFile`: receive an OIFits file by *SAMP* and call `Load OIFitsFile`
- `Receive FitsImageFile`: receive an OIFits file by *SAMP* and call `Load FitsImageFile`

### Images and Image Library

- `Add Image`: add an image to the library, respecting no duplicates, and gives back an equivalent image from library
- `Remove Image`: remove an image from the library
- `Create Image`: create a gaussian image and add call `Add Image`
- `Modify Image`: modify *FOV* and *scale* of an image (from a result or from library) and call `Add Image`
