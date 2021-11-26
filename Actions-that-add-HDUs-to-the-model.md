The following actions result in the adding of some HDUs in the model:
- _Run Result_
- _Load Fits Images_
- _Load OIFitsFile_
- _Load Result_
- _Create Image_
- _Modify Image_

### Data and behaviour associated to each action:

#### Run Result

Source code: `IRModel.addServiceResult`

Data is a `ServiceResult` containing an OIFitsFile. The primary HDU contains the result images. The `LAST_IMG` output keyword contains the `HDU_NAME` of the primary HDU. The OIFitsFile may also contain HDUs for the initial images and the regulation images, respectively pointed to by the input keywords `INIT_IMG` and `RGL_PRIO`.

- The `ServiceResult` is added to the list of `ServiceResult`. Thus it appears in the result table. 
- We add every HDUs containing images to the image library, but we try to avoid adding INIT_IMG and RGL_PRIO HDUs to the image library.
- We also prepare the input form for the next Run, this is called the _semi-interactive behaviour_. It consists in copying the OIFitsFile from the `ServiceResult`, and using it as the OIFitsFile associated to the input form. We use the result HDU as the new initial image HDU. We keep the regulation image HDU. We then remove any other HDU from the OIFitsFile of the input form.


#### Load Fits Images

Source code: `IRModel.addFitsImageFile`

Data is a FitsImageFile. We consider every HDU containing images.

- We add every HDUs containing images to the image library.
- We use the first HDU containing images, as the initial image HDU (in the input form and its associated OIFitsFile).