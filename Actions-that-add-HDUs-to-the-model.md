The following actions result in the adding of some HDUs in the model:
- _Run's Result_
- _Load Fits Images_
- _Load OIFitsFile_
- _Load Result_
- _Create Image_
- _Modify Image_

## Data and behaviour associated to each action:

### Run's Result

The goal is to add a result to the table of results.

Data is a `ServiceResult` containing an OIFitsFile. The primary HDU contains the result images. The `LAST_IMG` output keyword contains the `HDU_NAME` of the primary HDU. The OIFitsFile may also contain HDUs for the initial images and the regulation images, respectively pointed to by the input keywords `INIT_IMG` and `RGL_PRIO`.

- The `ServiceResult` is added to the list of `ServiceResult`. Thus it appears in the result table. 
- We add every HDUs containing images to the image library, but we try to avoid adding INIT_IMG and RGL_PRIO HDUs to the image library.
- We also prepare the input form for the next Run, this is called the _semi-interactive behaviour_. It consists in copying the OIFitsFile from the `ServiceResult`, and using it as the OIFitsFile associated to the input form. We use the result HDU as the new initial image HDU. We keep the regulation image HDU. We then remove any other HDU from the OIFitsFile of the input form.

Source code: `IRModel.addServiceResult`

### Load Fits Images

The goal is to add images to the image library.

Data is a FitsImageFile. We consider every HDU containing images.

- We add every HDUs containing images to the image library.
- We use the first HDU containing images, as the initial image HDU (in the input form and its associated OIFitsFile).

Source code: `IRModel.addFitsImageFile`

### Load OIFitsFile

The goal is to fill the input form with an OIFitsFile given in parameter.

Data is an OIFitsFile. We consider every HDU containing images, and we identify the ones pointed to by INIT_IMG and RGL_PRIO.

- We copy the OIFitsFile param in place of the OIFitsFile of the input form.
- We then modify it (according to Laurent, we should not do this and it should be fixed). For example, we modify the Target if there is none, and we update the wavelength bounds.
- We add every HDUs containing images to the image library.
- We keep the INIT_IMG and RGL_PRIO and their associated HDU. We remove any other HDU (including the result HDU for example). Note that the removed HDUs are not removed from the image library.

Source code: `IRModel.loadOIFits(OIFitsFile)`

### Load Result

The goal is to load a result which come not from a run, but from an OIFitsFile. We need to rebuild a full ServiceResult from it.

Data is an OIFitsFile in an "empty-shell" ServiceResult object.

- We read the OIFitsFile to add some missing information in the ServiceResult
- We add the ServiceResult with `IRModel.addServiceResult`, like the Run's Result action.
- We complete the last missing informations in the ServiceResult

Source code: `DevMode.craftServiceResult(ServiceResult)`

### Create Image

The goal is to create a gaussian image from nothing and add it to the library.

Data is nothing (apart from some numbers given by a dialog with the user).

- We create the gaussian image in a HDU
- We add it to the image library
- if the input form radio button was focused on initial image, we put the new image as initial image. Otherwise, we put the new image as regulation image.

Source code: `ViewerPanel.createImage()`

### Modify Image

The goal is to modify the currently displayed image.

Data is the currently displayed image in the viewer panel.

- We copy the currently displayed image HDU
- We copy the data and apply the transformation
- We recompute the checksum
- We recompute keywords
- We add it to the image library
- If the original image was the current regulation image in the input form, we use the modified image as the new regulation image. In any other case, we use the modified image as the new initial image.

Source code: `ViewerPanel.processFitsImage`
