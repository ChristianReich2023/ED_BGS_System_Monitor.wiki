## Welcome to the ED_BGS_System_Monitor wiki!

The ED BGS Systems Monitor is a tool designed for players of the video game Elite Dangerous. The bot can monitor a list of systems and generate four reports that show the state and influence of factions in those systems. In addition, the bot has additional commands that can be helpful for players who are interested in the Background Simulation (BGS) of the game.

One of the key features of the ED BGS Systems Monitor is its integration with Discord. The bot can publish the reports to a Discord channel, making it easy for a group of players to monitor the state of factions in various systems.

Setting up the EDSM Systems Monitor bot is easy, and most of the configuration can be done by editing an INI file without any programming experience. The bot is customizable, and players with coding experience can make individual changes by modifying the Python code.

Overall, the EDSM Systems Monitor bot is a powerful tool for players of Elite Dangerous who want to stay informed about the state of factions in various systems. With its easy setup and customization options, the bot is a valuable asset for anyone involved in the game's BGS.

## The available commands are:

* $hello: Greets the bot.
* $help: Shows the available bot commands.
* $version: Shows the current version of the bot.
* $tick: Shows the latest BGS tick info form Elite BGS.
* $status: Shows the latest info about the time between tick and last update for the systems.
* $report: Shows the latest BGS report for the systems.

When the $status command is executed, the bot sends the latest tick info and then generates and sends a report on the BGS system update info. The report is generated using EDSM_generate_reports.EDSM_get_system_update_status function and sent as a file.

When the $report command is executed, the bot sends the latest tick info and then generates and sends three reports on the BGS system overview, faction overview, and influence history. The reports are generated using EDSM_generate_reports.EDSM_get_report_system_overview, EDSM_generate_reports.EDSM_get_report_faction_overview, and EDSM_generate_reports.EDSM_get_report_inf_history functions and sent as files.

The bot can be stopped using the $stop command.