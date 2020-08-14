<p>The BIDS Rename Function is used to rename all the files into BIDS format.</p>

<h4>Prerequisite<h4>
<p>This function is usually implemented after another bisweb function, ???, with the bids option on. </p>
<p>If you didn't use the bisweb function aforementioned, please make sure your dataset is organized into a data structure shown below:</p>

<img src="https://user-images.githubusercontent.com/21129893/90298583-ce719b80-de60-11ea-9a7f-b638ebba9751.png" width = "200" height = "500">

<p>where the blue and green indicate the required folders in your date structure. At least one of the <samp>anat</samp> folder and <samp>func</samp> folder should be contained in your structure. The BIDS Rename Function can only process the data in the <samp>anat</samp> folder and <samp>func</samp> folder, so the data in other folders with the black names will not be processed. In either <samp>anat</samp> folder or <samp>func</samp> folder, only the NIFTI files are necessarily required. </p>

<p><b>Note that:</b> </p> 
<ul>
<li><samp>ses-</samp> subfolders is optional. If your data structure doesn't include that folder, the final filename will not contain the <samp>ses</samp> information. </li>
<li>Although the <samp>.json</samp> files are optional in either <samp>anat</samp> folder and <samp>func</samp> folder, you will still need to contain them in any of the upper folders by following the bids requirement, e.g., <samp>my_dataset</samp>, <samp>sub-*</samp> and <samp>ses-*</samp> if they are absent in either <samp>anat</samp> folder and <samp>func</samp> folder.</li>
<li>The original filenames should contain run number information, e.g., *_run-12_*</li>
</ul>

&nbsp;
<h4>Run the function</h4>
<p>Before using this function, please make sure that your computer has installed <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configured its running environment. </p>

<p>Next run the command line below:</p>
<code>
python3 biswebpy.py bidsRename -dgr /path/to/demographics --bidspath /path/to/dataset -elog error_log -log log_file -o output_command_file
</code>

<p>where the <code>--bidspath</code> specifies the path to the dataset you want to rename into bids format. <code>-dgr</code> specifies the demographic file that contains the task order information for renaming the fMRI images with tasks. <code>-elog</code> flag denotes the output error log file, which contains all the warning/error messages during the function running. <code>-log</code> flag denotes the output log file, which records if the rename operation of each subject is completed.  <code>-o</code> flag denotes the output command file.  <code></code></p>