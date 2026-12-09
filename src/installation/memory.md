# Adjust memory

<div style='text-align: justify;'>

<details open><summary>openLCA versions newer than 2.7.1</summary>

Starting with openLCA 2.7.1, memory allocation is managed dynamically by openLCA and automatically adapts to the application's requirements. In normal use, users no longer need to adjust memory settings manually.

The new memory management has a soft memory limit of 4 GB. openLCA attempts to stay below this limit but can use more memory when necessary, up to 75% of the available system memory. Certain operations, such as matrix calculations, may also require additional memory outside the Java memory allocation. openLCA periodically checks whether allocated memory can be released back to the system. This helps manage memory usage more efficiently, particularly when working with large databases and performing memory-intensive calculations.

>_**Note:**_ The memory settings are no longer available on the configuration page. Advanced users who need to modify them can still do so in the openLCA.ini file in the openLCA installation directory. Changing these settings is generally not necessary and is not recommended for regular use.

</details>

<details><summary>openLCA versions older 2.7.1</summary>


After the installation, openLCA can use a moderate amount of memory (RAM) from your computer, to allow use and installation on many, also weaker, computers. It is typically useful, however, to expand the memory, especially if you plan to use modern, larger background databases such as ecoinvent 3. The approach for expanding the memory is slightly different in Windows and Apple systems. 
Check please the minimum requirements for allocated memory here (#link); as a general rule, 16GB RAM is sufficient. 

>_**Note:**_ You cannot allocate more memory than what is installed on your computer. You need to leave some memory for the operation system and other software as well. In order to see the available memory, check e.g the task manager in Windows.

## Expanding memory under Windows

To increase memory allocation on Windows, open "File" then "Preferences" and the tab "Configuration". Here you can select the maximum memory usage. It is recommended to increase this value for calculating very complex product systems. In the picture below, we show how to assign 30 GB to openLCA on a system that has 64 GB of accessible memory. >Any changes made to the configuration settings will require restarting openLCA to apply. 
	
![](../media/settings_configuration.png)  
_Preferences Configuration_

>_**Note**_: Increasing the memory allocation does not necessarily improve performance. When openLCA is assigned a large amount of memory, the Java garbage collector may run less frequently. Hence, the collection cycle can take longer and may temporarily affect the application. As a result, openLCA may appear slower for short periods even when more memory has been allocated. You can check memory usage in the Task Manager. Finally, memory should be increased only as needed.  
>


## Expanding memory under macOS 

>_**Note:**_ This procedure is new with openLCA 2 (old version below)!

To increase the memory allocation on a Mac, start by launching openLCA. Then after clicking on "File" open "Preferences".

![](../media/mac_openlca_1.png)  
_How to access the "Preferences" in openLCA under macOS_

>_**Note**_: It is NOT under "openLCA" and "Settings"! And then the tab "Configuration":

![](../media/mac_openlca_2.png)  
_Preferences Configuration_

Adjust your memory accordingly!

</details>

<details>
<summary> macOS (old procedure) </summary>

Start by launching the "Finder" and navigate to the "Applications" folder. Locate openLCA in the Applications folder. Next, right-click on openLCA and choose the option "Show package contents". Once you have accessed the "Show package contents" option, navigate further by opening the "Contents" file. Within the "Contents" file, locate and open the "MacOS" file. You can do this by double-clicking on the file named "openLCA.ini". If the text editor does not open automatically, you can manually select the "Text Edit" program to open it.

Within the text editor, you can manually modify the memory allocation by changing the value. For instance, you can set it to 4096M. After making the desired changes, save the file, close all windows, and proceed to restart openLCA.

![](../media/e431f6fc9db2bf8f6ffcfac6b583fe0a.png)  
_Expanding the memory on macOS_

![](../media/646429a9def24a78892f6a77415fc2b0.png)
<br>_Expanding the memory on macOS_


</details> 



</div>

