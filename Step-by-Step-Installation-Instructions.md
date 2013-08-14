## Getting Python

To use the vol2_dd_export script, you will need to install Python. To download Python, visit [http://www.python.org/getit/](http://www.python.org/getit/). Download the appropriate installer for your operating system (Windows/Mac OS/Linux) of Python 3 (versions starting with 3, as opposed to 2). You may need to ask your IT or IS department if your machine is 32-bit (x86) or 64-bit (x64). Do not download an alpha or beta version as these may be unstable.

Once you have downloaded the installer, open it. The installation process will vary depending upon your operating system. However, you should, at some point during the installation, have the option to "Add python.exe to Path" (Windows) or "Add python to $PATH" (Mac OS/Linux). **Make sure to select or install this option.**

When the installation is complete, you will need to download the vol2_dd_export script.

## Getting vol2_dd_export

There are three ways to get the vol2_dd_export script:

1. Download from the NAACCR Website<br />
Visit http://www.naaccr.org/StandardsandRegistryOperations/VolumeII.aspx which contains a link to a zipped version of the script and all associated files. Once it has been downloaded, open it and extract it to the location of your choice.

2. Download from Github<br />
Click on the "vol2_dd_export" link above, then click "Download ZIP" in the bottom-right of the page. Once it has been downloaded, open it and extract it to the location of your choice.

3. Clone the Github Repository (ADVANCED)<br />
If you have git installed on your system, you can clone the repository by issuing the command:
`git clone https://github.com/naaccr/vol2_dd_export.git`

## Using vol2_dd_export

The script needs only Python and a comma-separated list of files to run. An example list has been provided for you in the file example_items.csv. The script can either be used with a GUI or from the command line.

### With a GUI

In Windows or Mac OS, double-click on Vol2CustomDD.py.

In Linux, right-click on Vol2CustomDD.py and choose Open With... Click the Custom Command Line tab and type `python`. Click OK. If nothing happens, you may have Python 2 as your default `python` instead of Python 3. To work around this temporarily, right-click on Vol2CustomDD.py and chose Open With... Click the Custom Command Line tab and type `python3`. Click OK.

For more information on usage, see the [Usage](https://github.com/naaccr/vol2_dd_export/wiki/Usage) page.

### From the Command Line

To use the script from the command line, open a terminal or command prompt and navigate to the folder where the script is located and then into the Vol2 folder.

For Windows, type:

`Vol2DDExport.py ..\example_items.csv`

On Mac OS or Linux, how you run it depends on which version of python is provided by the `python` command. You can check this at the command line with:

`python --version`

If your default `python` is Python 3.0 or greater:

`python Vol2DDExport.py ../example_items.csv`

Otherwise, replace `python` with `python3`.

For more information about how to use the script, see the README.md file or the [Usage](https://github.com/naaccr/vol2_dd_export/wiki/Usage) page.