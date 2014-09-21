**Resources**
* [Maven Repository](http://www.ryanliptak.com/maven/)
* [drone.io Build Server](https://drone.io/github.com/squeek502/AppleCore/files)

#### Option 1: Building against the API using Maven/Gradle
If you only want to add some integration with AppleCore to your mod but don't want AppleCore itself in your dev environment, you can use Gradle to automatically download and include the AppleCore API in your build path by doing the following:
* [Add the Maven repository to your build.gradle script](http://www.ryanliptak.com/maven/) (copy and paste the code at the top of the linked page into your build.gradle script).
* Include the [Gradle ```dependencies``` declaration of the AppleCore API](http://www.ryanliptak.com/maven/) in your build.gradle.

#### Option 2: Building against AppleCore using Maven/Gradle
You can add the AppleCore mod itself into your dev environment by doing the following:
* [Add the Maven repository to your build.gradle script](http://www.ryanliptak.com/maven/) (copy and paste the code at the top of the linked page into your build.gradle script).
* Include the [Gradle ```dependencies``` declaration of either the latest build or the last release version of AppleCore](http://www.ryanliptak.com/maven/) in your build.gradle.

#### Option 3: Building against the API/AppleCore without using Maven
If you don't want to use the Maven repository, you can do the following instead:
* [Download either the API jar or the deobf jar from drone.io](https://drone.io/github.com/squeek502/AppleCore/files).
* Put the downloaded file in a folder called ```libs``` in your mod's root directory. [ForgeGradle](https://github.com/MinecraftForge/ForgeGradle/) will add ```.jar```'s found in the ```libs``` folder to the build path automatically.

#### The Next Step
> [[Using the AppleCore API]]