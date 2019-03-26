To build the executable, first ensure that the Console tab is selected. If not, the Console window can be enabled by selecting “Window -Show View -Console.” The Console window displays the progress of the library build – including the actual MIPS C compiler invocation for each source file in the library. Next, simply select the project Build button to build the executable as shown in Figure 38.

![](https://raw.githubusercontent.com/mips-open-ide/manual_resources/master/wiki/images/MIPS_IDE_User_Guide.1.34.1.png)

Figure 38 - Build Menu Selection

Note that the default project settings are for the device and hw tools selected at project creation time. For other settings, please refer to the subsequent section in this chapter titled Modifying Projects.

Once selected, observe compilation commands in the Console window as shown below in Figure 39. This project products a standalone executable by the name of MIPS\_MTI\_LINUX\_SAMPLE.elf:

![](https://raw.githubusercontent.com/mips-open-ide/manual_resources/master/wiki/images/MIPS_IDE_User_Guide.1.34.2.png)

Figure 39 - Build Output in Console View