To install the linear algebra library and use it in your project:

1. Make sure you use Windows x64.

2. Add a reference to the project ISAAR.MSolve.LinearAlgebra (right click on your project -> Add -> Reference -> tick LinearAlgebra). ISAAR.MSolve.LinearAlgebra.Tests is not needed.

3. Install the NuGet package "Compute.Bindings.IntelMKL" via the NuGet Package Manager (right click on the project in the solution explorer -> Manage NuGet Packages...

4. If your project is a Console Application then you will also need the native .dll files. 
   1. A Console Application project is meant to be executed, as opposed to Class Library projects that only provide classes to use in other projects. Test and sample projects are usually Console Applications.
   2. The .dlls for IntelMKL can be downloaded from https://software.seek.intel.com/performance-libraries. 
      * Register, download the software and install it on your machine (Windows only as of September 2018).
      * Copy the installed .dlls to the same folder as your executable. E.g for .NET core and a debug build, that would be: ProjectName\bin\Debug\netcoreapp2.0.
   3. Alternatively to the manual installation and copy, you can use an older version provided by the NuGet package "Compute.Winx64.IntelMKL":
      * Open the Package Manager Console: Tools -> NuGet Package Manager -> Package Manager Console
      * Select your project from the drop down menu "Default project"
      * Type: PM> Install-Package Compute.Winx64.IntelMKL -Version 2018.1.156.1 -Source https://www.myget.org/F/computedotnet/api/v3/index.json 

5. If anything doesn't work as explained, contact https://github.com/SerafeimBakalakos.