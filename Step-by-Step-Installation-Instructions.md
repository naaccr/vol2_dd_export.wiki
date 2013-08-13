## Getting Python

To use the vol2_dd_export script, you will need to install the runtime environment for a programming language called Python. To download Python, visit [http://www.python.org/getit/](http://www.python.org/getit/). Download the appropriate installer for your operating system (Windows/Mac OS/Linux) of Python 3 (versions starting with 3, as opposed to 2). Do not download an alpha or beta version as these may be unstable.

Once you have downloaded the installer, open it. The installation process will vary depending upon your operating system. However, you should, at some point during the installation, have the option to "Add python.exe to Path" (Windows) or "Add python to $PATH" (Mac OS/Linux). Make sure to select or install this option.

When the installation is complete, you will need to download the vol2_dd_export script.

## Getting vol2_dd_export

There are three ways to get the vol2_dd_export script:

1. Download from the NAACCR Website<br />
Visit http://www.naaccr.org/StandardsandRegistryOperations/VolumeII.aspx which contains a link to a zipped version of the script and all associated files.

2. Download from Github<br />
Click on the "vol2_dd_export" link above, then click "Download ZIP" in the bottom-right of the page.

3. Clone the Github Repository (ADVANCED)<br />
If you have git installed on your system, you can clone the repository by issuing the command:
`git clone https://github.com/naaccr/vol2_dd_export.git`

**If you have downloaded the script as a zip file, extract it to the location of your choice.**

## Using vol2_dd_export

The script needs only Python and a comma-separated list of files to run. An example list has been provided for you in the file example_items.csv. To use the script, open a terminal or command prompt and navigate to the folder where the script is located. For Windows, type:

`Vol2DDExport.py example_items.csv`

On Mac OS or Linux, you will need to make the script executable and run it like this:

`chomd +x Vol2DDExport.py`

`./Vol2DDExport.py example_items.csv`

**For more information about how to use the script, see the README.md file or type:**

Windows: `Vol2DDExport.py -h`

Mac OS/Linux: `./Vol2DDExport.py -h`