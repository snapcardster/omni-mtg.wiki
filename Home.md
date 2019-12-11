# What is this?
 
This is a sync tool that uses the cardmarket api operations load stock,
get extensions,
get products,
delete from stock, ...

# desktop?
we discontinued the desktop app, use the play server app instead


# How to deploy
open the server project and run

`sbt dist`

then extract the

`server/target/universal/omni-snapshotXY.zip`

rename the folder to `omni-mtg` and right click compress (the zip must contain exactly that `omni-mtg` folder)
and the zip must be named `omni-mtg.zip`.

upload that zip in 

[https://github.com/snapcardster/omni-mtg/releases/new](https://github.com/snapcardster/omni-mtg/releases/new)

then the new update should be fetched from the updater :)