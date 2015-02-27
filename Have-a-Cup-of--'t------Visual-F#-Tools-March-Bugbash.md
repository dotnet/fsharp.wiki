#Visual F# Tools March Bug bash

![Cup<'t>](http://s5.postimg.org/j91yuyqk7/WP_20150212_001.jpg)

We are having a bug bash and you can win an F# contributors mug Cup<'t> .

[Install VS 2015 CTP 6](http://www.visualstudio.com/downloads/visual-studio-2015-ctp-vs), find bugs, report them on the [Visual F# Tools Issues page](https://github.com/Microsoft/visualfsharp/issues)

***
##Testing Ideas:
__Compatibility / VS Side by Side and Project round tripping with VS2012 & VS 2013__

> _There are often easy to find bugs due to the complexity of getting SxS and Round tripping working correctly.  These scenarios are very important for to ensure that developers are comfortable installing and using the latest versions of F#_

* Load your existing F# 3.0 and 3.1 projects 
  * Do they build correctly with F# 4.0?
  * Does the resulting program run correctly?
* If you have VS2013 on your computer side by side with VS2015 
  * Do your existing VS2012/VS2013 projects still build and run correctly with VS 2013
* Do your existing FSI scripts run correctly on VS2015?
* If you create a Project with F# VS2013 and then open the project in VS2015, modify it and save it 
  * Does the program still build correctly with VS 2013?
* If you have F# libraries that you call from C# code, if you build the F# and C# projects with VS2015
  * Does it build correctly?
  * Does the resulting program work correctly?

__Project and Item Templates__
>For this release we did a lot of work on Templates, installation via VSIX rather than MSI, VSIX localization, added Assembly Metadata, Additional portable libraries

* Create new projects using each template type
  * Is the version Number correct?
  * Are the metadata defaults as you expect, any spelling mistakes
* Try out auto version number generation [AssemblyVersionAttribute](https://msdn.microsoft.com/en-us/library/system.reflection.assemblyversionattribute%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396)
  * Is the generated version number correct?
* Build projects using the portable libraries templates
  * Can the portable libraries be referenced from C# and VB projects for the appropriate platforms?
 
  