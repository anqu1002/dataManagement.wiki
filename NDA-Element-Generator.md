<p>The NDA Element Generator is used to automatically generate the required elements, which are defined in the NDA data dictionary structure, for your data submission. </p>

&nbsp;
<h3>How To Use:</h3>
<ul>
<li>Decide your NDA data dictionary structure for the data submission.</li>
<li>Prepare the configuration files.</li>
<li>Run the bisweb ndaElementGenerator function.</li>
<li>Fix all the warnings and errors, and get your data file.</li>
</ul>

&nbsp;
<h4>1. Decide the NDA data dictionary structure.</h4>
<p>Go to the <a href="https://nda.nih.gov/data_dictionary.html">NDA data dictionary structure</a> website and find the proper data dictinary structure for you data submission. If you are not sure about that, please contact the <a href="mailto:ndahelp@mail.nih.gov">NDA Help Desk</a> experts for assistance.</p>

<p>Once you figure out which data dictionary should be used for the data submission, click into that page and download its Definition and Submission Template. </p>
<p>Below is an example of one of the data dictionary structures, image03. You can find its Definition and Submission Template in the red rounded rectangle. </p>

<img src="https://user-images.githubusercontent.com/21129893/90281075-fbf71e80-de39-11ea-986c-126600dd0296.png" width="1000" height="417" />

&nbsp;
<p><b>Note that:</b></p>
<p>The current NDA Element Generator has only been tested on the image03 data dictionary strucure. If you want to apply it on any other nda data dictionary structures, please use with caution as it has not been extensively tested. </p>



&nbsp;
<h4>2. Prepare the configuration files.</h4>
<p>In order to use this function, you will need to prepare the following files:</p>
<ul>
<li>Data dictionary structure template file</li>
<li>Configuration file: lookup table</li>
<li>Configuration file: appendix</li>
<li>Configuration file: demographic File</li>
<li>BIDS format dataset</li>
</ul>
<p>For the configuration files, please find the detailed information in <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a>.</p>
<p>If you want to organize your dataset into BIDS format dataset, please find the detailed information in <a href="https://github.com/anqu1002/dataManagement/wiki/BIDS-Rename-Function">BIDS Rename Function</a>.</p>

&nbsp;
<h4>3. Run bisweb ndaElementGenerator function</h4>
<p>First of all, you need to install the <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configure its running environment.</p>
<p>After everything is well configured, open a terminal and go to the <samp>bisweb/biswebpython</samp> directory.</p>
<p>Next, run the command line below:</p>
<code>
python3 biswebpy.py ndaElementsGenerator -tpl /path/to/template -lut /path/to/lookUpTable -appx /path/to/appendix -demogr /path/to/demographics -bp /path/to/bidsDataset -o /path/to/output/directory
</code>

&nbsp;
<p>where <code>-bp</code> flag specifies the path of the dataset where all the files are organized into BIDS format. <code>-tpl</code>, <code>-lut</code>, <code>-appx</code> and <code>-dgr</code> are the configuration files. You can find detailed information in <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a>. <code>-o</code> flag specifies the output directory. This flag is optional, the outputs will be automatically saved to the parent folder of your input BIDS dataset if not specified. In the output directory, you can find 3 files, the data dictionary file, errors.txt and the checklist.txt. The data dictionary file is organized into the same format as the input NDA template file, <code>-tpl</code>. The errors.txt contains all the failed conditions during the procedure. The checklist.txt contains the information of which json file the function will use to write elements' values for every image. Especially, the checklist.txt should be carefully checked if the json files in the top levels in your NIDS dataset.</p>


<code>-elog</code> flag denotes the output error log file, which contains the warning/error messages during the function running.



<p> <b>NOTE</b> that the input dataset <b>MUST</b> be organized into BIDS format. And currently this function can only work with NIFTI images. </p>

<p>If you are able to invoke the function successfully, congratulations and you are very close to seeing the light at the end of the tunnel! Move to the next step and you can get your result soon!</p>
<p>If, unfortunately, the function failed, please carefully read the error message on your terminal and debug. Most of the time, a small spelling error / an unexpected space in your configuration files can result in the failure. Please double check your files and make sure everything is correct. </p>
<p>You are also very welcomed to report issues of this repository. You can help improve this function by reporting issues in the Issue Tracker(under repository name). </p>

&nbsp;
<h4>4. Fix all the warnings and errors and get your result</h4>
<p>After successfully run the ndaElementsGenerator function, you will get two output files. One is an error message file and another is the output file you want.</p>
<p>Sometimes, although the function can successfully run, there are still some elements which are not able to write into the output file for some reasons. The error message file records all these types of failures. Please carefully check all the warnings and errors in the error message file and try to eliminate all of them unless you are 100% sure that some of the warnings are okay. </p>
<p>The last step is to carefully check the output file in order to make sure all the contents and their formats are correct.</p>
