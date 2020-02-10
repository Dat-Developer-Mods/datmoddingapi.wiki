No, not a device for teleporting.

This is a very simple class for handling placing the player after they move dimensions, used in place of the default minecraft teleporter (which would look for a place to put them and build a portal there) to just place the player at an exact location.

An example of using [Dat Teleporter](https://jtljac.github.io/DatModdingAPI/com/demmodders/datmoddingapi/util/DatTeleporter.html):
```java
EntityPlayer.changeDimension(Location.dim, new DatTeleporter(Location));
```