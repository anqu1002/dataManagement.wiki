<p>The BIDS Rename Function is used to rename your dataset into BIDS format.</p>

<h4>Prerequisite<h4>
<p>This function should be implemented after another biswebnode function, dicomconversion, with the bids option on. </p>
<p>If you didn't use the bisweb function aforementioned, please make sure your dataset is organized into a data structure shown below:</p>

<img src="https://user-images.githubusercontent.com/21129893/93230727-fb59ec80-f745-11ea-82d0-3166b48cb220.png" width = "220" height = "450">

<p>where the blue indicates the necessarily required elements in your date structure. Currently our function is only able to deal with the anatomical and functional MR images and their metadata files, such as .json file and .tsv file, therefore at least one of the <samp>anat</samp> folder and <samp>func</samp> folder should be contained in your data structure. The data in other folders, such as  <samp>code</samp>,  <samp>dwi</samp> and so on, will not be processed. In either <samp>anat</samp> folder or <samp>func</samp> folder, only the NIFTI images are necessarily required. </p>

<p><b>Note that:</b> </p> 
<ul>
<li><samp>ses-</samp> subfolders are optional. If your data structure doesn't contain that folder, the final filename will not contain the <samp>ses</samp> information. </li>

<li>Although the <samp>.json</samp> files are optional in either <samp>anat</samp> folder and <samp>func</samp> folder, you will still need to contain them in any of the upper folders, e.g., <samp>my_dataset</samp>, <samp>sub-*</samp> and <samp>ses-*</samp>, by following the bids data strucutre requirement, if they are not contained in either <samp>anat</samp> folder and <samp>func</samp> folder.</li>

<li>The original filenames <b>MUST</b> contain run number information, e.g., *_run-12_*. In addition, the original filenames should contain strings to identify the image type. For example, the original filenames of T1w images should contain either <samp>mprage</samp> or <samp>T1w</samp>. The original filenames of T2w images should contain either <samp>space</samp> or <samp>T2w</samp>. the original filenames of FLASH images should contain either <samp>flash</samp>. The original filenames of fMRI images should contain <samp>bold</samp>. All the identifiable strings are non case sensitive.</li>
<li>There should be no bad runs in either <samp>anat</samp> folder or <samp>func</samp> folder. In other words, this function is not able to filter the bad-run images. If there are bad runs that you want to discard, please manually remove them out of your data structure in advance. </li>
</ul>

&nbsp;
<h4>Run the BIDS Rename Function</h4>
<p>Before using this function, please make sure that your computer has installed <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configured its running environment. </p>

<p>Next, run the command line below:</p>
<code>
python3 biswebpy.py bidsRename -dgr /path/to/demographics --bidspath /path/to/dataset -elog /path/to/error_log.txt -log /path/to/log_file.txt -o /path/to/output_command_file.txt
</code>

<p>where the <code>--bidspath</code> specifies the path to the dataset you want to rename into bids format. <code>-dgr</code> specifies the demographic file that contains the task order information for renaming the fMRI images with tasks. For detailed information of it, please check the Demographic File, <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a>. <code>-elog</code> flag denotes the output error log file, which contains all the warning/error messages during the function running. <code>-log</code> flag denotes the output log file, which records if the rename operation of each subject is completed.  <code>-o</code> flag denotes the output command file.  <code></code></p>


&nbsp;
<h4>Debug</h4>
<p>After successfully running the BIDS Rename Function, you will get two output log files, error log file and log file. Please carefully read every warning/error messages in the error log and try to eliminate all of them. You can also check the log file to find which subjects are ready to go and which are not. </p>

&nbsp;
<h4>Rename Your Data Structure</h4>
<p>After eliminating all the errors/warnings, now you can move to the final step, check the command file and rename your data structure.</p>
<p>The command file contains all the commands that will be used to rename your data structure. Please carefully check it to make sure everything is correct, otherwise your dataset is possibly to be renamed wrong.</p>
<p>Finally, you can run the command file:</p>
<code>
sh /path/to/output_command_file.txt
</code>

<p>You will get your BIDS format data then!</p>