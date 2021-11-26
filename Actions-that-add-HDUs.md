The following actions result in the adding of some HDUs in the model:
1. _Run_
2. _Load Fits Images_
3. _Load OIFitsFile_
4. _Load Result_
5. _Create Image_
6. _Modify Image_

Here is the data associated to each action:
1. Run\
Data is a `ServiceResult` containing an OIFitsFile. The primary HDU contains the result images. The `LAST_IMG` output keyword contains the `HDU_NAME` of the primary HDU. The OIFitsFile may also contain HDUs for the initial images and the regulation images, respectively pointed to by the input keywords `INIT_IMG` and `RGL_PRIO`.
2. Load Fits Images\
Data is an OIFitsFile. Every HDU containing images is considered. We identify the first HDU containing images.
3. Load OIFisFile\
Data is an OIFitsFile. Every HDU containing images is considered. We indentify the HDUs that are pointed to by `INIT_IMG` and `RGL_PRIO` input keywords.
4. Load Result\
Data is an OIFitsFile. We identify the HDUs exactly like the action Run.
5. Create Image\
Data is a HDU containing exactly one image.
6. Modify Image\
Data is a HDU containing images.
