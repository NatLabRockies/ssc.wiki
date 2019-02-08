# Software Development Kit
The SAM software development kit is a library which allows users of other languages to interface with the underlying functionality in SAM.  A common use case is to use Python (or MATLAB, Java, C#, or PHP) to set up the inputs to SAM, call SAM through the SDK, and then generate custom plots or analysis using the tools available in the calling language.

More information about the software development kit can be found [here.](https://sam.nrel.gov/node/69515)

## Debugging with the SDK on Windows
When using the SDK, it's possible that you will want more information about the underlying operation of the code.  Since SAM is open-source it is possible to do this by following the processes outlined [here.](https://stackoverflow.com/questions/27154325/how-to-debug-a-windows-dll-used-inside-python)

The process is:

1. Download Visual Studio Community 2017
2. Using PyCharm as an example, start a project containing sscd.dll in Debug mode and set a break point
3. Within Visual Studio, go to the Debug menu and click "Attach to process":
4. Find the `python.exe` process and attach to it.
5. There may be exceptions which pop up, click to ignore all
6. Go back to Pycharm and 
