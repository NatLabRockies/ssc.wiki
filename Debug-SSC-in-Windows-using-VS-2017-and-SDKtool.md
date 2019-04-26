The SAM Software Development Kit is a set of developer tools for interfacing with SSC. The SAM SDK comes with an application called SDKtool that you can use to explore SSC compute modules and write test programs in its built-in LK scripting language. These instructions explain how to use LK in SDKtool with Microsoft Visual Studio 2017 Community (VS 2017) to debug the C++ code for an SSC compute module.

The overall steps are:

1. Use SAM to generate LK for SDKtool.
2. Set breakpoints in VS 2017.
3. Run the LK script in SDKtool.
4. Trace through the C++ code in VS 2017.

# Step 1: Use SAM to Generate LK for SDKtool

1. Start SAM, and either create or open a file that uses the compute module you want to debug. For this example, we are debugging the geothermal compute module, so we will generate code from a Geothermal/No Financial Model case in SAM.

2. On the Case menu, click **Generate Code**.



3. Choose **LK for SDKtool** and click **OK**. SAM will save an LK script file `.lk` along with several supporting files containing data for array and table inputs. The LK file name is based on the case name in SAM, which by default is “untitled.”
 
## Step 2: Set Breakpoints in VS2017

1. Start VS 2017 and open the solution file `ssc_vs2017.sln.`

2. From the Solution Explorer, expand the `ssc` list, and choose the file to debug. Compute module names are preceded by `cmod_`. For this example, to debug the geothermal compute module, we chose the `cmod_geothermal.cpp` file.
 
3. Set a breakpoint in the code.

4. Choose **Debug** and start the Windows debugger, which will automatically start SDKtool.
 
# Step 3: Run the Compute Module in SDKtool
1. When SDKtool opens, go to the Module Browser and click **Load data file** to load the SSC library. 
 
2. Be sure to load the same library as the one being used by the VS 2017 debugger, in this case, `…/ssc/build_vs2017/x64/Debug/sscd.dll`.
 
3. When the library loads, the SDKtool Module Browser displays the list of compute modules in the library. Choose the module you are debugging from the list. This module should be the same as the C++ file you chose in VS 2017 above. For this example, the `cmod_geothermal.cpp` file is for the `geothermal` compute module.
 
4. In the Script Editor, open the LK file you created from SAM’s Code Generator in Step 1 above.
 
5. Click **Run**.
 
# Step 4: Trace through C++ in VS 2017

1. If you set a breakpoint in Step 2 above, the VS 2017 window will appear. Use your mouse to hover over any variable in the code to see its current value.
 
2. For other debugging tools, right-click a line in the code…
 
… or use the buttons in the toolbar:
 
3. To end the debugging session, close SDKtool or click **Stop** in VS2017.

