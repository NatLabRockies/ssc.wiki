The SAM Software Development Kit is a set of developer tools for interfacing with SSC. The SAM SDK comes with an application called SDKtool that you can use to explore SSC compute modules and write test programs in its built-in LK scripting language. These instructions explain how to use LK in SDKtool with Microsoft Visual Studio 2017 Community (VS 2017) to debug the SSC C++ code.

### Overall steps:

**Step 1.** Use SAM to generate LK for SDKtool.

**Step 2.** Set breakpoints in VS 2017.

**Step 3.** Run the LK script in SDKtool.

**Step 4.** Trace through the C++ code in VS 2017.

### Before you begin:

* [Set up your computer to build SAM](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions).

* [Build debug versions of LK, WEX, and SSC](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-set-debug-and-release-configurations?view=vs-2017), in that order.

## Step 1: Use SAM to generate LK for SDKtool

1. Start SAM, and either create or open a file that uses the compute module you want to debug. For this example, we are debugging the geothermal compute module, so we generated code from a Geothermal/No Financial Model case in SAM.

2. On the Case menu, click **Generate Code**.

	![SAM Generate Code command on case menu](images/sam-generate-code.png)

3. Choose **LK for SDKtool** and click **OK**. SAM saves an LK script file `.lk` along with several supporting files. The LK file name is the same as the case name, which by default is “untitled.”

	![Choose LK for SDKtool](images/lk-for-sdktool.png)
 
## Step 2: Set breakpoints in VS2017

1. Start VS 2017 and open the solution file `ssc_vs2017.sln,` for example `.../ssc/build_vs2017/ssc_vs2017.sln`.

2. Open the C++ file for the compute module to debug. You can do this from the Solution Explorer, by expanding the `ssc` list, and choosing the file to debug. Compute module names are preceded by `cmod_`. For this example, to debug the geothermal compute module, we chose the `cmod_geothermal.cpp` file.
 
	![List of C++ files for SSC compute modules](images/vs2017-cmod-list.png) 
 
3. [Set a breakpoint](https://tutorials.visualstudio.com/vs-get-started/debugging) in the code.

4. Choose **Debug** and start the Windows debugger, which automatically starts SDKtool.

	![Run Visual Studio debugger](images/vs2017-run-debug.png)
 
## Step 3: Run the LK Script in SDKtool

1. When SDKtool opens, go to the Module Browser and click **Load/unload library** to load the SSC debug library `sscd.dll`, for example `…/ssc/build_vs2017/x64/Debug/sscd.dll`. Be sure to load the same library as the one being used by the VS 2017 debugger. After you load the library, you can see the library path and version number at the bottom of the SDKtool window.

	![Load SSC library in SDKtool](images/sdktool-load-library.png)
 
2. When the library loads, the SDKtool Module Browser displays the list of compute modules in the library. Choose the module you are debugging from the list. This module should be the same as the C++ file you chose in VS 2017 above. For this example, the `cmod_geothermal.cpp` file is for the `geothermal` compute module.

	![List of compute modules in SDKtool module browser](images/sdktool-compute-modules.png)

3. In the Script Editor, open the LK file you created from SAM’s Code Generator in Step 1 above.

	![Open LK file in SDKtool script editor](images/sdktool-open-script.png)
 
4. Click **Run**.

	![Run LK script in SDKtool](images/sdktool-run-script.png)
 
## Step 4: Trace through C++ in VS 2017

1. If you set a breakpoint in Step 2 above, the VS 2017 window will appear. Use your mouse to hover over any variable in the code to see its current value.

	![Display variable value in Visual Studio](images/vs2017-variable-value.png)

2. For other debugging tools, right-click a line in the code, 

	![Visual Studio debugging tools](images/vs2017-debug-tools.png)
 
	or use the buttons in the toolbar.

	![Visual Studio debugging toolbar](images/vs2017-debug-toolbar.png)
 
3. To end the debugging session, close SDKtool or click **Stop** in VS2017.

	![Stop the Visual Studio debugging session](images/vs2017-stop-debug.png)
