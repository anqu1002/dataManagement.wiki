<p>The Time Interval Calculator is used to assistant calculating the age information of your demographic file, <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a>.</p>

<p>Currently, the Time Interval Calculator provides functions to calculate three types of age:</p>
<ul>
<li>age in days</li>
<li>age in months</li>
<li>age in years</li>
</ul>

<p>Before using this function, please make sure that your computer has installed <a href="https://github.com/bioimagesuiteweb/bisweb">BioImage Suite Web</a> library and configured its running environment. </p>

<p>To use this function, first of all, open a terminal and go to the <samp>bisweb/biswebpython</samp> directory.</p>
<p>Next, run the command line below:</p>
<code>
python3 biswebpy.py timeInterval -dgr /path/to/demographics -sd startdate -ed enddate -oupk output_key -id "month" -o path/to/output
</code>

&nbsp;
<p>where the <code>-dgr</code> flag specifies the input demographic file. <code>-sd</code>flag specifies the keyword of the start date. <code>-ed</code> flag specifies the keyword of the end date. <code>-oupk</code> flag specifies the keyword of the output age. <code>-o</code> flag specifies the output directory. This flag is optional, the outputs will be automatically saved to the same folder of your input demographic file if not specified. If specified output folder, there will be 2 files in the output directory, an updated demographic file new_demogr_file.txt and a log file new_demogr_file_error.txt. If you also specified the output filename in the output path, the updated demographic file will be saved as you defined. The new demographic file is organized into the same format as the input demographic file. And the errors.txt contains all the failed conditions during this procedure. You will also need to specify the identifier flag<code>-id</code> to indicate which type of age you want to calculate, such as day, month and year.</p>

&nbsp;
<p>Below is an example screenshot of the input demographic file.</p>
<img src="https://user-images.githubusercontent.com/21129893/90294164-c95a1f80-de53-11ea-9ee2-d19a0b4710b4.png" width = "600" height = "180">
<p>For the format of the demographic file, please find the detailed information in demographic file, <a href="https://github.com/anqu1002/dataManagement/wiki/Configuration-Files">Configuration Files</a></p>
<p>In the picture, the second line denotes the keywords and the lines after it denote the demographics of the subjects. To use this function, two columns are required at least. One is the column indicates the start date (see data labeled in the yellow rounded rectangular) and anther is the column indicates the end date (see data labeled in the green rounded rectangular). Other columns which are non-relevant to this function are okay to keep and will not be overrode, e.g., GUID, subj and sex in the picture. </p>

<p>This function will not operate directly on your original demographic file.It will save the output file with the filename and the output path you specified. The age information will be saved into the column with the keyword you specified in the command line. If the keyword of the output age is already exist, that column will be overrode in the output result.</p>

&nbsp;
<p>Below are two example screenshots of the output result:</p>

<img src="https://user-images.githubusercontent.com/21129893/90296052-85b5e480-de58-11ea-80e2-920f5af16d09.png" width = "429" height = "129">
<img src="https://user-images.githubusercontent.com/21129893/90296054-88183e80-de58-11ea-80be-90bdd28a100a.png" width = "429" height = "129">

<p>Both examples calculate the age in months info. The left image shows the result when the keyword we specified for the output age already exists in the demographic file, e.g., age. The previous age column will be overrode. The right image shows that result when the keyword we specified for the output age is not existed in the current keywords, e.g., age_mo. Then there will be a new column created and appended to the right most. </p>

<p>For some reasons, there will be warning/error messages even if the function can run successfully. Please check the error log file every time and try to eliminate all the warnings and errors in it. </p>
