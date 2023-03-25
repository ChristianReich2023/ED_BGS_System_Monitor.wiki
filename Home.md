## Welcome to the ED_BGS_System_Monitor wiki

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

## Installation and Setup
To use the EDSM Systems Monitor bot, players must first have a Python compiler installed on their system. Once Python is installed, players can download the bot's source files and copy them to a folder along with the included ini file. The ini file contains all the information needed to set up the bot's reports and connection to Discord. Players can customize the ini file to add or remove systems and factions they wish to monitor. To connect the Discord bot, follow the instructions on Discord to get a bot token and the channel IDs for where the bot should listen and post reports.

There are two ways to start the bot: 
1. by running EDSM_discord_bot.py to start the Discord bot or 
2. by running EDSM_manual_reports.py to generate reports manually

The ini file is structured into three sections: Report_Data, Non_Native_factoins, and Discord_Data.

* Report_Data: This section contains the data for the content of the reports, including the list of systems to monitor and the main faction to track.
* Non_Native_factoins: This section contains a list of non-native factions in the monitored systems that players may want to track.
* Discord_Data: This section contains the data needed to set up the Discord integration, including the bot name, Discord channel IDs where the bot should listen and post reports, and the Discord token.

## Reports
The bot generates four reports to monitor the selected systems and factions:

1. System Overview: This report provides an overview of the monitored systems and their current influence levels for the main faction.
2. Influence History: This report provides a historical overview of the influence levels of the main faction in the monitored systems.
3. Non-Native Factions: This report lists the non-native factions in the monitored systems and their current influence levels.
4. System Update Status: This report shows the status of the monitored systems in terms of BGS goals and whether they have been cleared for player activity.