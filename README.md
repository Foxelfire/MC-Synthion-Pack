## ShionSMP Combined Resource + Datapack
### In development! Do not actually use yet!
### Hi, this is Foxelfire's pack, designed for Synthion's Minecraft server.
This combined data and resource pack adds, among other things,
- Synthion Discord emotes in Minecraft chat!
- New craftable music discs with all my favorite Synthion songs!
### Installation Instructions (for server owners) (that's you, Shion!)
#### Step 1:
- Download the .zip of Shioncraft from the releases page (when it releases)
- Open/find your server files, and go to [your-world-name]/datapacks
- Place the .zip in that folder
#### Step 2:
- Upload the .zip you just placed (but keep it there!) to [MCPacks](https://mcpacks.dev/)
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
### Known ~~issues~~ quirks
- While the emotes are visible to players, and can be typed either directly through the [Symbol Chat Mod](https://modrinth.com/mod/symbol-chat) or with the datapack's server-side auto substitution (ex. :shionSob: → 16x16 image), the discord bot ShionSMP and all external programs (including copying and pasting from MC chat) will see them as white squares. This is a limitation of Minecraft's text system, and will likely not be fixed.
- The emotes are super low-res! Again, Minecraft's text system not allowing better ways to do them like direct image insertion or text ligatures. Sorry!