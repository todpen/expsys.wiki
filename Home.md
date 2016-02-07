What is expsys?
---
As stated previously in the README.md, this Garry's mod framework is meant to provide a way for a developer to build a game mode with an experience system that is fully customizable. The ability for this framework to adapt to any game mode comes form the fact that it is simple and compact. All functions are straightforward functions such as adding experience and levels, which are meant to be combined with other components to create a fully functioning game mode. The relational database system for keeping track of all the data (e.x:SteamID, experience, levels ) is the default one for Garry's Mod, SQLite.

Workflow
---
Typically, developers usually starts off by defining their XP and levels. To do this, simply edit the XPSYS.XPTable table. The way that that table works is that it is used for levels and experience. For example, the first value is the amount that is needed to reach level 1. Considering that players start at level 1, this value isn't really needed. The second value would be the amount needed to reach level 2. This pattern remains throughout the entire table and is extensible for as many levels as required.

After assigning the proper levels, it's onto developing. Use the functions as you may and make an awesome game mode! :)

Graphical Representation
---
The experience bar and level counter that are drawn by default although functional, are very crude and definitely not the best. To replace these components with a custom write up of such a bar, edit the XPSYS.XPBarDraw function and the "LevelDraw" HUDPaint hook respectively. The variables used for drawing such data are networked to the client every time there is an update so do not worry about having to update those.
