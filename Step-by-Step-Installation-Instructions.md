## Getting Python

### Windows

To download Python, visit [http://www.python.org/getit/](http://www.python.org/getit/) **in a new window**. Download Python 3.x.x Windows (x86/x86-64) MSI Installer. If you do  not know if your machine is 32-bit (x86) or 64-bit (x86-64), the x86 version will work fine on both. Do not download an alpha or beta version as these may be unstable.

Once you have downloaded the installer, open it and install it, **making sure to select the option to "Add python.exe to Path"** by clicking the red X next to it and choosing "Will be installed on local hard drive."

When the installation is complete, see the section below called **Getting vol2_dd_export**.

### Mac OS

To download Python, visit [http://www.python.org/getit/](http://www.python.org/getit/) **in a new window**. Download Python 3.x.x Mac OS X (architecture) Installer (version). Select the appropriate installer based on your version of Mac OS. Do not download an alpha or beta version as these may be unstable.

Once you have downloaded the installer, open it and install it, **making sure to select the option for "Shell Profile Updater."**

When the installation is complete, see the section below called **Getting vol2_dd_export**.

### Linux

Python 3.x is available in the repositories of most major Linux distributions. You will need the following packages to run this script:

`python3 python3-tk`

The installation instructions for different distributions of Linux will vary but most can be installed from the terminal with your package manager in a similar manner to the following example (using APT):

`apt-get install python3 python3-tk`

This may require elevated privileges using `sudo`. When the installation is complete, see the section below called **Getting vol2_dd_export**.

## Getting vol2_dd_export

### Downloading

There are three ways to get the vol2_dd_export script:

1. Download from the NAACCR Website<br />
Visit http://www.naaccr.org/StandardsandRegistryOperations/VolumeII.aspx which contains a link to a zipped version of the script and all associated files. Once it has been downloaded, see the section below called **Extracting**.

2. Download from Github<br />
Right-click on the link "vol2_dd_export" at the top of this page and choose "Open in New Tab" or "Open in New Window" and then click "Download ZIP" in the bottom-right of that page. Once it has been downloaded, see the section below called **Extracting**.

3. Clone the Github Repository (ADVANCED)<br />
If you have git installed on your system, you can clone the repository by issuing the command (in a terminal or command prompt):
`git clone https://github.com/naaccr/vol2_dd_export.git`

### Extracting

#### Windows / Mac OS / Linux

Most new versions of Windows, Mac OS, and Linux come with archiving (zip/unzip) software built-in. When you double-click on the file, it will open in a new window in the archiving software. **Windows/Linux:** At the top of that window, click "Extract" and then "Extract All." Choose the location to extract the files to and click Finish. **Mac OS:** The extraction will happen automatically in the same location as the original zip file. **All:** If a new window did not open with the extracted files, navigate to the place where you extracted them and continue to the section below titled **Using vol2_dd_export**.

## Using vol2_dd_export

The script needs only Python and a comma-separated list of item numbers to run. An example list has been provided for you in the file example_items.csv but you should create your own comma-separated list of item numbers to generate your custom Data Dictionary. The script can either be used with a user interface or from the command line.

### With a User Interface

#### Windows

Double-click on Vol2CustomDD.py.

#### Mac OS

_Coming soon._

#### Linux

Right-click on Vol2CustomDD.py and choose Open With... Click the Custom Command Line tab and type `python3`. Click OK. From this point forward, you can right-click on a .py file and choose Open With > python3.

For more information on usage, see the [Usage](https://github.com/naaccr/vol2_dd_export/wiki/Usage) page.

### From the Command Line

To use the script from the command line, open a terminal or command prompt and navigate to the folder where the script is located and then into the Vol2 folder.

#### Windows

`Vol2DDExport.py ..\example_items.csv`

#### Mac OS / Linux

`python3 Vol2DDExport.py ../example_items.csv`

For more information about how to use the script, see the README.md file or the [Usage](https://github.com/naaccr/vol2_dd_export/wiki/Usage) page.