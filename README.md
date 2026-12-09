## ShionSMP Resource and Datapack
### Hi, this is Foxelfire's pack, designed for Synthion's Minecraft server.
This combined data and resource pack currently adds,
- Synthion Discord emotes in Minecraft chat!
- New craftable music discs with all my favorite Synthion songs!

Note about the emotes: they're only easily typable if you have the [Symbol Chat Mod](https://modrinth.com/mod/symbol-chat) installed, but they're viewable by everyone. This is a limitation of Minecraft's text system and will likely not be fixed.
### Installation Instructions (for singleplayer use or testing)
- Download both .zips from the releases page (when it releases)
- Go to your .minecraft folder
- Put ShionPack-resource.zip into the resourcepacks folder
- Put ShionPack-data.zip into your saves/[your world's name]/datapacks folder
- That's it!
### Installation Instructions (for server owners) (that's you, Shion!)
#### Step 1:
- Download both .zips from the releases page (when it releases)
- Open/find your server files, and go to [your world's name]/datapacks
- Place the ShionPack-data.zip in that folder
#### Step 2:
- Upload the other one, ShionPack-resource.zip, to [MCPacks](https://mcpacks.dev/)
- You should get back two things you'll need:
  - #1: A direct download URL for Minecraft to use
  - #2: A really big number (called a SHA-1 Hash) representing the resource pack
#### Step 3:
- Go back to your server files, and look for one named "server.properties". 
- Open that file with any text editor (so, like Notepad or something)
- On the line that says "resource-pack=", directly after the equals sign (no spaces), paste in the direct download URL.
- On the "resource-pack-sha1=" line, do the same thing with the number.
- Make sure to save your changes!
#### Step 4 (recommended, but technically optional):
- If you want to force players to download the pack when they join the server to avoid glitches,
- Go back into server.properties, look for the line "require-resource-pack=" and add "true"
- If it's not there, just hit paste in "require-resource-pack=true" on a new line.