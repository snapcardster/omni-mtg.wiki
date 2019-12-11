# What is this?
 
This is a sync tool that uses the cardmarket api operations load stock,
get extensions,
get products,
delete from stock, ...

# How to deploy
`sbt assembly`

then extract
/universal/omni-snapshotXY.zip
rename the folder to omni-mtg and right click compress (the zip must contain exactly that omni-mtg folder)
and the zip must be named omni-mtg.zip.

upload that zip in 

https://github.com/snapcardster/omni-mtg/releases/new

then the new update should be fetched from the updater :)