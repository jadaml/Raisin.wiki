# Enhancer Paths #

It is a very important feature to be able to retrieve path of a certain kind of file. For that, the module must be capable to work as the following.

## Paths ##

It must be capable to retrieve the following paths:

- User app data
- User settings
- System app data
- System settings

It maybe capable to retrieve the following paths:
- System apps
- System libraries

## Values ##
These should behave as follows:

### Windows ###

| Location | System | User |
| --: | :-: | :-: |
| Data | .\ | *version dependent* |
| Config | .\ | *version dependent* |

### Mac ###

| Location | `NSLocalDomainMask` | `NSUserDomainMask` |
| --: | :-: | :-: |
| Data | `NSApplicationSupportDirectory`/data ||
| Config | `CFBundleCopyResourcesDirectoryURL(bundle)`[^1] | `NSApplicationSupportDirectory`/config |

For further information we can examine the Apple Developer Library‘s [`NSFileManager` class][1] that needs a [Directory specifier][3] and a [Domain specifier][4], and `CFBundle` to [get the resource folder for the Bundle][5], that also can be used from simple C code.—[There is an example usage on StackOverflow][2].

### Unix ###

| Location | System | User |
| --: | :-: | :-: |
| Data |  XDG_DATA_DIRS/ *app* | XDG_DATA_HOME/ *app* |
| Config | XDG_CONFIG_DIRS/ *app* | XDG_CONFIG_HOME/ *app* |

### Fall-back ###

| Location | System | User |
| --: | :-: | :-: |
| Data |  ./ ||
| Config | ./ ||

## Appendix ##

User configuration files always checked first. The developer can choose whether he/she interested in user or system data.
*System data/configuration should never be written by the application.* It always should be shipped with the program.

### Windows ###

Microsoft changed the location of these user paths. In fact, they also changed some system paths.

[From Wikipedia on environment variables][6], it seems, that %APPDATA%\ *Company* \ *App* \ is the best that can be used for configuration and custom data storage. On Windows Vista & 7, data could be stored in %LOCALAPPDATA%\ *Company* \ *App* \, however it is not set on XP (and earlier).

### Mac ###

Where the Mac columns refers to the `[NSFileManager URLForDirectory: #1 inDomain: #2 appropriateForURL: nil create: YES error: err]` call where the `#2` parameter is defined at “Location,” and `#1` is usually `NSApplicationSupportDirectory`.

### Linux ###

The Linux paths are environment variables defined by FreeDesktop.org as follows:

| Env name | Default |
| --: | :-- |
| XDG_CONFIG_DIRS | /etc *(The standard defines it as /etc/xdg)* |
| XDG_CONFIG_HOME | ~/.config |
| XDG_DATA_DIRS | /usr/local/share:/usr/share |
| XDG_DATA_HOME | ~/.local/share |

*Other info on the topic (Linux Foundation FHS)*  
[Variables A][5]  
[Variables B (the relevant one)][6]  
[configure.ac][7]

### Fall-back ###

Fall-back values are always checked and always as a final attempt.

[^1]: See: [Apple Developer Library][1] and [StackOverflow][2]

[1]: https://developer.apple.com/library/mac/#documentation/CoreFoundation/Reference/CFBundleRef/Reference/reference.html#//apple_ref/doc/uid/20001191
[2]: http://stackoverflow.com/questions/7461318/getting-relative-paths-within-a-mac-app-bundle
[3]: https://developer.apple.com/library/mac/#documentation/Cocoa/Reference/Foundation/Classes/NSFileManager_Class/Reference/Reference.html#//apple_ref/occ/instm/NSFileManager/URLForDirectory:inDomain:appropriateForURL:create:error:
[4]: https://developer.apple.com/library/mac/#documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Constants/Reference/reference.html#//apple_ref/c/tdef/NSSearchPathDirectory
[5]: https://developer.apple.com/library/mac/#documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Constants/Reference/reference.html#//apple_ref/c/econst/NSAllDomainsMask
[6]: http://en.wikipedia.org/wiki/Environment_variable

[7]: http://www.gnu.org/software/automake/manual/html_node/Flag-Variables-Ordering.html
[8]: http://www.gnu.org/prep/standards/html_node/Directory-Variables.html
[9]: http://www.adp-gmbh.ch/misc/tools/configure/configure_in.html