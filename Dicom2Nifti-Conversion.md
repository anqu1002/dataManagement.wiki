<p>The Dicom2Nifti Conversion can be used to convert the images from dicom format into nifti format. This function is implemented based on the biswebnode function, dicomconversion. Please make sure your biswebnode functions can be called correctly on your computer before using this function.</p>

<h4>Prerequisite<h4>
<p>Currently this function can only be used on the dataset that is already organized into BIDS structure, which is shown as below:</p>
<img src="https://user-images.githubusercontent.com/21129893/93249359-2ef54080-f75f-11ea-8ad3-1c86f250939e.png" width = "330" height = "450">

<p>Before using this function, please make sure that your computer has installed <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configured its running environment. </p>

<p>First, go to the <samp>biswebpython</samp> folder. Next, run the command line below:</p>
<code>
python3 biswebpy.py dicom2nii -dp /path/to/dicom/dicoms_in_BIDS_format/ -np /path/to/ouput/directory
</code>

<p>where <code>-dp</code> specifies the directory where your dicom files are and <code>-np</code> specifies the output directory that you want to put your nifti files. </p>

<p>Please test a small amount of dataset before usage to make sure everything works correct.</p>