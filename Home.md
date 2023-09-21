## Introduction to WiX toolset
### What is WiX?
Wix stands for Windows Installer XML. It is a set of tools that allows you to create Windows installer-based deployment packages for your application. It supports the following types of Windows installer files:
- Installer (.msi)
- Patches (.msp)
- Merge Modules (.msm)
- Transforms (.mst)

### How does it Work?
The WiX source code uses XML format, utilising files with a .wxs extension. The WiX tools adhere to a conventional approach involving compilation and linking, akin to creating executables from source code. During the build phase, the WiX source files undergo validation against the core WiX schema. Subsequently, they pass through a series of stages involving preprocessing, compilation, and linking to produce the ultimate outcome.

### Fundamental Tools and Concepts
Here are some key components and features of the WiX Toolset:

- Compiler (candle.exe): This tool is used to compile WiX source code files (XML files with a .wxs extension) into Windows Installer packages (.msi files). It processes the WiX source code and generates the necessary database files for the installer.

- Linker (light.exe): The linker takes the output from the compiler and generates the final Windows Installer package. It combines all the necessary components, files, and settings into a single .msi file that can be distributed to users.

- Extensions: WiX is highly extensible, allowing developers to create custom actions and behaviors during the installation process. There are numerous extensions available that can be added to WiX to handle specific requirements, such as installing prerequisites, configuring services, or customizing user interfaces.

- XML-based Authoring: WiX uses XML files to define the components, files, registry entries, shortcuts, and other elements of an installation package. This approach provides a high level of control and flexibility in defining the installation process.

- Localization: WiX supports localization, allowing developers to create multilingual installers easily. This is essential for software that is distributed to a global audience.

- Integration with Visual Studio: The WiX Toolset provides extensions for Microsoft Visual Studio, making it easier for developers to create and maintain WiX projects within the Visual Studio development environment.

- Customization: Developers can customize every aspect of the installation process, from the user interface to the behavior of the installer. This level of control is especially valuable when creating complex software installations.

- Versioning: WiX allows for versioning of installation packages, ensuring that users can upgrade their software seamlessly while maintaining compatibility.