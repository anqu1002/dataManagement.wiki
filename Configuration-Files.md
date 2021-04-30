<h2>Demographic File</h2>

<p>Below is an example of the demographic file:</p>
<img src="https://user-images.githubusercontent.com/21129893/90301332-3a5a0100-de6d-11ea-8582-b1ec5d1ef011.png">

&nbsp;
<p>where: </p> 
<ul>
<li>The first line denotes the defined tasks of your fMRI images. The <samp>taskIntpn</samp> is a fixed placeholder, which cannot be modified. The task names should be written after the placeholder, delimited by spaces. The order of the task names corresponds to the number in the taskOrder column. For example, in the above image, the tasks are arranged in the order, <samp>rest card eyes gradCPT movies nBack SST</samp>, Then the first task, <samp>rest</samp>, corresponds to number 0 in the taskOrder column, the second task, <samp>card</samp>, corresponds to number 1 in the taskOrder column and etc. The taskOrder is defined during the fMRI scanning in order to record the order of the fMRI scanning. For example, the <samp>taskOrder</samp> of <samp>sub-pb0000</samp> is <samp>0 3 4 1 2 6 5 0</samp>, which means the subject <samp>sub-pb0000</samp> did the rest task first, and then gradCPT, movies, card, eyes, SST, nBack and rest. </li>
<li>The second line denotes the keywords of different types of the demographics. You can self-define all the keywords whatever you want except for the <samp>subj</samp> and <samp>taskOrder</samp>. You can decide how many columns you want to include according to your own needs. </li>
<li>The rest lines are the content of the demographics information. Numbers in the taskOrder column should be delimited by spaces.</li>
</ul>


<p><b>Note that:</b></p>
<ul>
<li>To use BIDS Rename Function, <samp>subj</samp>, <samp>taskIntpn</samp> and <samp>taskOrder</samp> are necessarily required. The total number of the <samp>taskOrder</samp> should be consistent with the total number of fMRI images for every subject. BIDS Rename Function will first sort the func images with their run number from small to large, and then match the taskOrder from left to right with the sorted files. For example, the taskOrder of subject <samp>sub-pb0000</samp> is <samp>0 3 4 1 2 6 5 0</samp>, which means the func image with smallest run number in its func folder will match taskOrder 0 rest task and the func image with second largest run number in its func folder will match taskOrder 5 nBack task. If there is any number, e.g., number 7, exceeds the maximum index number of the existed tasks, e.g., task <samp>SST</samp>-index number 6, then the BIDS Rename Function will ignore the corresponding image and json files. The subjectIDs in the <samp>subj</samp> column should be consistent with the subjectIDs in your original data structure. You can find the detailed data structure information in Prerequisite, <a href="https://github.com/anqu1002/dataManagement/wiki/BIDS-Rename-Function">BIDS Rename Function</a></li>
<li>To use NDA Element Genarator, please make sure that all the keywords are consistent with the matched elements in your lookup table. In addition, the subjectIDs in the <samp>subj</samp> column should be consistent with the subjectIDs in your original data structure. You can find the detailed data structure information in Prerequisite, <a href="https://github.com/anqu1002/dataManagement/wiki/BIDS-Rename-Function">BIDS Rename Function</a>. </li>
<li>In the demographic file, we use <samp>---</samp> as the deliminator, which is not replaceable. </li>
</ul>

&nbsp;
<h2>Lookup Table</h2>
<p>Below is an example of the lookup table:</p>
<img src="https://user-images.githubusercontent.com/21129893/90303116-611e3480-de79-11ea-96af-6eff6b4df4a0.png">
<p>where:</p>
<ul>
<li>The first column denotes the nda defined element names. You can find the detailed information of how to decide the nda defined elements in the Decide the NDA data dictionary structure, <a href="https://github.com/anqu1002/dataManagement/wiki/NDA-Element-Generator">NDA Element Generator</a>. The lookup table is created based on both the Definitions and the template file.</li>
<li>The second column denotes the required condition, which is defined by the nda element, scan_type. Here are some examples of the nda scan_type value range: fMRI; MR structural (MPRAGE); MR structural (T1); MR structural (T2); MR structural (FLASH); MR structural (MP2RAGE); MR structural (TSE); MR structural (T1, T2).</li>
<li>The third column denotes the matched_elements and the forth column denotes the finding_source files. The abbreviations in the fourth column are fix placeholders, which cannot be modified. For example, the nda element, <samp>subjectkey</samp>, can be found in the demographic file by the keyword <samp>GUID</samp>. the nda element, <samp>image_modality</samp>, can be found in the image-corresponding json file by the keyword Modality. The matched_element can be NULL if the finding_source is appx.</li>
<li>The fifth column denotes the required data type for that element.</li>
</ul>

<p><b>Note that:</b></p>
<ul>
<li>The row with the demographics-search-key, <samp>*&demogr</samp> <b>MUST</b> be placed in the first row. The demographics-search-key is necessarily required if you will use a demographic file to assistant with your file generation. </li>
<li>The blue texts are the annotations of the lookup table contents, they should not be included into the lookup table.</li>
<li>In the lookup table, we use <samp>---</samp> as the deliminator, which is not replaceable. </li>
</ul>


<h2>Appendix</h2>
<p>Below is an example of the appendix:</p>
<img src="https://user-images.githubusercontent.com/21129893/90304328-8a908d80-de84-11ea-8195-248298b34cf8.png">
<p>where:</p>
<ul>
<li>The texts highlighted by the pink rounded rectangular are fixed placeholders, which cannot be modified.</li>
<li>The first column denotes the nda elements and the subsequent columns denotes its values.</li>
<li>The rows after the keyword <samp>Constant</samp> define the constant values. For example, the values of the nda element, <samp>scan_object</samp> for all the images are always Live. The values of the nda element, <samp>image_orientation</samp> are Sagittal for all the <samp>T1w</samp> and <samp>T2w</samp> images and axial for <samp>FLASH</samp> and <samp>bold</samp> images. <samp>T1w</samp>, <samp>T2w</samp>, <samp>FLASH</samp> and <samp>bold</samp> are the identifiable strings in the filenames.</li>
<li>The rows after the keyword <samp>Variable</samp> define the fixed parameters in the NDA Element Generator, which should not be touched.</li>
</ul>