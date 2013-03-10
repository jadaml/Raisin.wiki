The way Raisin is versioned may change over time.

## Versioning ##
The version structure is &lsquo;{Major}.{Minor}[.{Revision}[ {Build#}.]] {Build}&rsquo; and they represent the followings:

+ **Major** &ndash; Roughly: Increment when the new version changes the design&mdash;provides new concept/features/functionality to the user without braking backward compatibility.
+ **Minor** &ndash; Roughly: Increment when the new version adds functionality without changing the design of the version&mdash;Like from a major refactoring, that is usually *does not* impacts user experience; under the hood changes.
+ **Revision** &ndash; Roughly: Differetiates between minor fixes
+ **Build#** &ndash; This number is only valid for compiled software, but it is stored in the source, and should be increased every time when a &ldquo;build&rdquo; is made. (A build is when the code is compiled to be distributed either for the public or for over-all testing. Compiling for different system is not considered to be a separate build if the code remains the same, and pushing the updated source here also counts as a new build.)
+ **Build** &ndash; This is usually an empty string, however it is used to mark &ldquo;hotware,&rdquo; (build that is freshly&mdash;barely more than a day&mdash;came from the developers fingertips) alpha, beta or other special release.

If the Major version is incremented Minor and Revision should be zeroed. If Minor version is zeroed, Revision should be zeroed.

## Tools ##
Version incrementing is only needed when a change is made and published (to github), it is not needed to increment every time you do a build, however the version maybe needed for other resources&mdash;like in a resource file for Windows executable; or for Autotools for tarball and other kind of packages; and so on&mdash;there will be a [version incrementer tool](Version Incrementer) provided for that.