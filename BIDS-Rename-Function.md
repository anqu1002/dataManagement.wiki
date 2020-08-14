<p>The BIDS Rename Function is used to rename all the files into BIDS format.</p>

<h4>Prerequisite<h4>
<p>This function is usually implemented after another bisweb function, ???, with the bids option on. </p>
<p>If you didn't use the bisweb function aforementioned, please make sure your dataset is organized into a data structure shown below:</p>

<img src="https://user-images.githubusercontent.com/21129893/90298583-ce719b80-de60-11ea-9a7f-b638ebba9751.png" width = "200" height = "500">

<p>where the blue and green indicate the required folders in your date structure. At least one of the <samp>anat</samp> folder and <samp>func</samp> folder should be contained in your structure. The BIDS Rename Function can only process the data in the <samp>anat</samp> folder and <samp>func</samp> folder, so the data in other folders with the black names will not be processed. In either <samp>anat</samp> folder or <samp>func</samp> folder, only the NIFTI files are necessarily required. </p>

<p><b>Note</b> that:</p> 
<ul>
<li><samp>ses-</samp> subfolders is optional. If your data structure doesn't include that folder, the final filename will not contain the <samp>ses</samp> information. </li>
<li>Although the <samp>.json</samp> files are optional in either <samp>anat</samp> folder and <samp>func</samp> folder, you will still need to contain them in any of the upper folders by following the bids requirement, e.g., <samp>my_dataset</samp>, <samp>sub-*</samp> and <samp>ses-*</samp> if they are absent in either <samp>anat</samp> folder and <samp>func</samp> folder.</li>
</ul>