<p>The BIDS Rename Function is used to rename your dataset into BIDS format.</p>
<p><b>IMPORTANT: If you intended to share the bids format dataset in the future, please make sure that all the personal identifiable information is correctly removed. biswebpy bidsRename does not provide that feature.</b> </p>

<h2>Prerequisite<h2>

<p>This function should be implemented after another biswebnode function, dicomconversion, with the bids option on. </p>
<p>If you didn't use the bisweb function aforementioned, please make sure your dataset is organized into a data structure shown below:</p>

<img src="https://user-images.githubusercontent.com/21129893/93230727-fb59ec80-f745-11ea-82d0-3166b48cb220.png" width = "220" height = "450">

<p>where the blue indicates the necessarily required elements in your date structure. Currently our function is only able to deal with the anatomical and functional MR images and their metadata files, such as .json file and .tsv file, therefore at least one of the <samp>anat</samp> folder and <samp>func</samp> folder should be contained in your data structure. The data in other folders, such as  <samp>code</samp>,  <samp>dwi</samp> and so on, will not be processed. In either <samp>anat</samp> folder or <samp>func</samp> folder, only the NIFTI images are necessarily required. </p>





<p><b>Note that:</b> </p> 
<ul>
<li>sub-folders, <samp>ses-</samp>, are optional. If the <samp>ses-</samp> sub-folder is not specified in your data structure, our function can still understand your data structure but the new filenames will not contain any information of <samp>ses</samp> section. </li>

<li>Although the <samp>.json</samp> files are optional in either <samp>anat</samp> folder and <samp>func</samp> folder, we still recommend you to keep them with your NIFTI images in the data structure. Otherwise, you will need to manually add them in any upper level of the parent folders, e.g., <samp>my_dataset/</samp>, <samp>sub-*/</samp> and <samp>ses-*/</samp>, by following the requirement of bids data structure.</li>

<li>The original filenames <b>MUST</b> contain the information of run number, e.g., *_run-12_*. In addition, the original filenames should also contain strings to identify the scan type of this image. For example, the filenames of T1w images in your data structure should contain either <samp>mprage</samp> or <samp>T1w</samp>. The filenames of T2w images in your data structure should contain either <samp>space</samp> or <samp>T2w</samp>. the filenames of FLASH images in your data structure should contain <samp>flash</samp>.</li>

<li>As there is no common standard to define what a bad-run is, our function is not able to filter the bad-runs automatically and we highly recommend users to manually check your dataset before usage. More importantly, the bad runs in <samp>func/</samp> folder must be removed and the number of fMRI images should be consistent with the number of its task order in your demographic file.</li>
</ul>






&nbsp;
&nbsp;
<h2>Run the BIDS Rename Function</h2>
<p>Before using this function, please make sure that your computer has installed <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configured its running environment. </p>

<p>First, go to the <samp>biswebpython</samp> folder(/path/to/bisweb/library/biswebpython/). Next, run the command line below:</p>
<code>
python3 biswebpy.py bidsRename -i /path/to/my_dataset/ -dgr /path/to/demographic/file/ -o /output/path/
</code>
<p>If the biswebpython package has already installed globally(mrrc:cuda5), you can run the command line below instead:</p>
<code>
biswebpy bidsRename -i /path/to/my_dataset/ -dgr /path/to/demographic/file/ -o /output/path/
</code>

<p>where the <code>-i</code> specifies the path of your dataset. <code>-dgr</code> specifies the demographic file with task order information, which is used to add the missing task name information of your fMRI images. For detailed information of the demographic file, please check the Demographic File, <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a>. <code>-o</code> flag specifies where to put your output files. This flag is optional, the outputs will be automatically saved to the parent folder of your input dataset if not specified. </p>. 

&nbsp;
<h4>Debug</h4>
<p>The command line above is for debugging mode, the function will only read files in your dataset and then generate 3 debugging files, checklist.txt, errors.txt and log.txt, in the output folder. The checklist.txt contains the information of how this function will rename your dataset by providing all the renaming pairs, original_filename ---> new_filename. errors.txt contains the failure information during the supposed renaming procedure. log.txt records which folders will complete the renaming procedure with your dataset.</p>

<p>Please carefully check all the debugging files in the output folder, eliminate all the warnings and errors in the errors.txt and make sure the status of all the files in the log.txt is complete.</p>


&nbsp;
<h4>Rename Your Data Structure</h4>
<p>When you finish debugging and make sure everything is correct, you can move to the final step, rename your dataset. During the rename procedure, our function will use hard links to rename the files in your dataset and save the bids dataset in the output folder, which means it will not consume extra space in your computer. The linked files can still find the correct files even if you rename your original files in the future. But, if you perform any operations on the file content such as modifying headers of NIFTI image or deleting any elements in your json files, the linked BIDS dataset will be operated in the same way.</p>

<p>The command line for executing the rename procedure is as below:</p> 
<code>
python3 biswebpy.py bidsRename -i /path/to/your/dataset/ -dgr /path/to/demographic/file/ -exe True -o /output/path/
</code>

<p>Again, <code>-o</code> flag is optional. Now you can find your BIDS format dataset in the output folder!</p>
