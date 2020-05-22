In order to work on this bot you will need the following Environment variables defined either in your visual studio instance or on the machine running the executable. 

## BOT_TOKEN
This is the bot token that you get from the Discord developer page. If you don't know what I'm talking about then go to https://dsharpplus.github.io/articles/getting_started/bot_application.html and follow the tutorial outlined there. This will introduce you to developing Discord bots using D#+ which is the API wrapper that Handy Hansel uses to communicate with Discord. 

## POSTGRESQL_CONN_STRING
This bot uses a PostgreSql Database on the backend for all of the database requests. If you want to use a different database then you can fork this bot and use your preferred database. You will need to switch the EF Core tooling that you are using to use the new database connector though.