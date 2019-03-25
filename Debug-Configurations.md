The Debug Configuration specifies the executable image is to be programed on the device, executed and debugged. In addition, you can specify additional GDB commands to be executed at connect time as shown below in Figure 62.

![](https://raw.githubusercontent.com/mips-open-ide/manual_resources/master/wiki/images/MIPS_IDE_User_Guide.1.61.1.png)

Figure 62 - Startup Tab in Debug Configuration Dialog

By default, MIPS Open IDE initialize the debug configuration with values appropriate for the selected project when you create a new debug configuration. If a project is not selected, or if the selected project has more than one active build configuration, you will need to explicitly specify the project executable to be used at debug time.