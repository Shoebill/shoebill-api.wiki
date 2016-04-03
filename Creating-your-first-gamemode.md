After you successfully started the example gamemode, you can now start developing your own gamemode. First, you will need an integrated development environment, or also called IDE. Personally, I recommend JetBrain’s IntelliJ IDEA, but you can also use Eclipse.

# Download IDEs

- [JetBrain’s IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/#chooseYourEdition)
- [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2)

# Getting Started

After you started your IDE, you will have to create a Maven project. The process of creating a project is different on each IDE. We made two videos on how to create a full Shoebill project on Eclipse and IDEA. You can take a look at them here:

- [Eclipse](https://www.youtube.com/watch?v=Bg0pNhY1vgE)
- [IDEA](https://www.youtube.com/watch?v=g2SOqax3Euw)

# Long Story Short

1. You will need to create a Maven Project
2. Add the [Shoebill Repository](http://repo.gtaun.net/content/groups/public) to your pom.xml
3. Add the shoebill-api dependency to your dependencies
4. Add an gamemode.yml into your resources folder with a class, buildNumber, name and description attribute (as shown in the video).
5. Let your main class extend the Gamemode class from Shoebill API.
6. Build your artifact and deploy it to your local repository.