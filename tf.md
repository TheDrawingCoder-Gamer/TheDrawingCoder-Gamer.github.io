---
title: Team Fortress 2 Classified
---

HELLO! If you got here you happened to enter pr.bulbyvr.net/tf into your address bar!

IF YOU DID THAT, you want more information on the server I'm running!

This server is inspired by + copies some features of Bangerz.tf. However it comes with its own custom VScript plugins special built
for Classified! It being VScript means if you download the source code and install it into your install, you could play solo yourself
in a local server, or even host your own server (of course I won't really help with this, it took a lot of effort to get it up and running).

EXPECT BUGS! If you play with the plugin and find bugs, leave issues on the code repo and I MIGHT get around to fixing it.

If you want to predownload my files, the only file currently available for predownload is the [New-Old Weapons Pack](https://gamebanana.com/mods/40389).
MAKE SURE TO ONLY INSTALL THE ASSETS TO PLAY ON THE SERVER! I add custom weapons and edit the file so you can't have anything that overrides my scripts
or else it will break. You'll still end up downloading some files; don't worry, these are models for some weapons I've added + the scripts.

Server commands (for normal players):
* `/homo_upgrades` or `/hupg` (or a secret third command!): Open upgrade menu or vote for upgrades if they aren't available
* `/hbal`: Print your current balance
* `/hpay <target> <amount>`: Pay a _single_ target between 50-30000 (Note you don't need to type out their whole name; a prefix is fine.) Spaces are NOT accepted. Tough luck "A Cute Bear", you probably can't be paid!
* `/votedifficulty`: Opens a menu that lets you select a difficulty to call a vote on. Our server currently has Very easy, easy, normal, hard, and extreme.

Admin commands you can spam to see if I did the sourcemod security correctly:
* `/hadd_money <money> [<target>]` Give yourself or a target a bonus. Note: The target can either be a single, unambiguous target like `/hpay`, or, a "target" group of players:
  * `@all`: all players
  * `@blu`: blu team
  * `@red`: red team
  * `@ylw`: ylw team
  * `@grn`: grn team
* `/homo_enable` Enable upgrades if they aren't already enabled
* `/homo_disable` Disable upgrades if they aren't already disabled

I WILL get upset if you do admin commands with a non-silent (`!`) prefix. I will NOT get upset if you do them with a silent prefix.

  

If you want the source code for the plugins, have them [here](https://github.com/TheDrawingCoder-Gamer/tf2classified_pve_vplugin)!
Read more about the plugins in the above repo.

Thanks to these people:
* Dynamilk, for hosting Bangerz.tf
* murderousIntent, for giving me access to the Rock the Upgrades code for 3 days
* MoonlyDays, for programming the original One Thousand Engineers sourcemod plugin
* Uncle Dane, for making me aware of this gamemode and commissoning MoonlyDays in the first place

