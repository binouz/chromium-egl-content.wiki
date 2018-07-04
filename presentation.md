The goal of this project is to provide an HTML5 based user interface library using chromium content module and aura. Its main feature is to provide the ability to create native applications with (at least) all the UI handled using web technologies. There is mainy other project today to do so but mainly for desktop, therefore this project will be focusing on embedded multimedia devices with a GPU supporting OpenGLES and EGL. As there is a lot of different chipsets and devices in the world today, this library will have to be portable easily, that's why we propose such an architecture for the resulting app :

`̀̀ `
+-----------+
| HTML5 APP |
+-----------+
|  LIBRARY  |
+-----------+
| LAUNCHER  |
+-----------+
`̀̀ `

The goal of this architecture is to leave the SoC specific code out of the library : A set of delegates will be exposed to the launcher to be implemented by the end developer, such as EGL specifics but also media acceleration if available. The launcher is not part of the library but we will try to provide as mainy examples as possible.

