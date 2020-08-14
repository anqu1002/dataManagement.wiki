<p>The Time Interval Calculator is used to assistant calculating the age information of your demographic file???.</p>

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
python3 biswebpy.py timeInterval -dgr /path/to/demographics -sd startdate -ed enddate -oupk output_string -elog error_log -o output_demographics
</code>

&nbsp;
<p>where the <code>-dgr</code> flag denotes the input demographic file. <code>-sd</code>flag denotes the keyword of the start date. <code>-ed</code> flag denotes the keyword of the end date. <code>-oup</code> flag denotes the keyword of the output age. <code>-elog</code> flag denotes the output error log file, which contains all the warning/error messages during the function running <code>-o</code> flag denotes the output result, which is organized in the same format as the input demographic file.</p>

