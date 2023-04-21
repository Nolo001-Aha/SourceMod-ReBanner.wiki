
# General requirements and availability for games

Re-Banner depends on the following:

  - SourceMod 1.11+
  - It's own gamedata
  - [My fork of File Network](https://github.com/Nolo001-Aha/File-Network) (original plugin by Batfoxkid) with it's own gamedata.
  - A FastDownloads web server with PHP enabled and available. Your server's **sv_downloadurl** must be configured to use your FastDownloads address, preferably inside your server.cfg config file.


Optional dependencies:
  - SourceBans++ (please note that Re-Banner is yet unable to hook WebUI-invoked bans).


Currently, Re-Banner gamedata is available for the following OSes and games:

  - Team Fortress 2 Windows and Linux
  - Counter Strike: Global Offensive Windows and Linux


Re-Banner was tested in the following environments:

  - Team Fortress 2 Windows Dedicated Server
  - Counter Strike: Global Offensive Windows dedicated server.


***


# Plugin compatibility

Re-Banner should generally be able co-exist with other plugins pretty well.

Be careful when combining Re-Banner with plugins that modify sv_downloadurl or with custom FastDownloads solutions. Refer to the Plugin Logic and the FastDownloads logic sections for more information.