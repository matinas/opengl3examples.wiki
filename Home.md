Welcome to the opengl3examples wiki!

# Considerations
* The project is a full VS solution developed on Windows 8.1 and Visual Studio 2012.
* It's recommended to add the following environment variables: GLM_HOME, SOIL_HOME. Check the included VS property sheet and project's C/C++ include properties to get the correct paths that should be defined.
* The default compiling/linking configuration should be Release. Debug configuration was not tested and there should be some undefined properties for this case.
* The different examples are controlled by the RENDER_XX_YY preprocessor definition in scene_manager.cpp. It may be also necessary to make few changes at shader level for some examples (uncomment few lines, etc).