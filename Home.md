Welcome to the dnmm wiki!

* Roadmap 
 * minimal Vulkan hello world
    * research c# wrappers
    * write with .net standard subset
    * cross target for platform specific code
    * discuss project structure

* game idea (spaceship, dungeon, maze)
* process pipeline 
 * write things in a unit testable way
 * every merge is a request subject to code review, no unit tests == rejected
* goals 
 * portable (Windows first)
   * rule of thumb, write everything as .NET Standard libraries unless it is a library that needs to do platform specific calls or is an application project, then cross target .NET Framework and .NET Core
 * get to 1.0 and done, no more features after
 * have post mortem after 1.0
* features
 * audio (OpenAL)
 * machine learning AI enemies 
   * discuss this in detail
    * use implementation details in a meaningful way as gameplay elements
* particular tasks
  * everyone implements [Sample: Drawing a triangle](https://vulkan-tutorial.com/Drawing_a_triangle) in C#
  * everyone works on their branch in a subdirectory (for the initial Hello World)

# Guidelines #

* master branch: commit does not break build (AppVeyor CI)
* master branch: functionality is covered by unit tests (NUnit)
* use tabs instead of spaces for indentation

# Resources #

[Visual Studio 2017 Community](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)

[Vulkan Tutorial](https://vulkan-tutorial.com)

[Vulkan Resources Page](https://github.com/KhronosGroup/Khronosdotorg/blob/master/api/vulkan/resources.md)

[Vulkan Wikipedia page](https://en.wikipedia.org/wiki/Vulkan_(API))