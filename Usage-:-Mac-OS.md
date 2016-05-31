# Usage : Mac OS
(other platforms: Linux | Windows)

There are two options here, depending on how you decided to do the Installation. If you elected to just use the built-in gradle wrapper, you can run commands with `./gradlew <command>`. If you installed gradle yourself (show-off!) you can run commands with `gradle <command>`. For the purposes of this guide, we'll assume use of the gradle wrappers.

###### Importing Sprite Sheets
The art assets for this game are stored in the [cgc-art](https://github.com/ChainGangChase/cgc-art) repository. When updated, cgc-art will get a new release tag. You can include those changes by updating the version number to match in `package.json`, and then running `./gradlew updateTextures`.

###### Running the Project
The can be run with the command `./gradlew desktop:run`. Android support coming soon.