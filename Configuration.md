In order to work on this bot, you will need the following configuration set up on your dev machine and the server machine running the instance of your bot.

You will need a file name "config.json" that contains all of the following found also in this [config example file](https://github.com/Handy-Hangout-Studios/HandyHanselCSharp/blob/master/HandyHansel/config-example.json).

## BotToken
This is the bot token that you get from the Discord developer page. If you don't know what I'm talking about then go to https://dsharpplus.github.io/articles/getting_started/bot_application.html and follow the tutorial outlined there. This will introduce you to developing Discord bots using D#+ which is the API wrapper that Handy Hansel uses to communicate with Discord. 

## DevId
This bot has a functionality where if an actual error makes its way all the way through the exception handling pipeline the exception is sent in a message to the bot developer. Which in this case is @fireflamemm. You can make that developer id whoever you'd like though. 

## Database
This variable is loaded into a DatabaseConfig object which is used to generate the database connection string consumed by the database connector. If you need help further understanding what is going on here I would recommend looking at the code [here](https://github.com/Handy-Hangout-Studios/HandyHanselCSharp/blob/master/HandyHansel/BotDatabase/BotAccessProviderBuilder.cs) and [here](https://github.com/Handy-Hangout-Studios).

This bot uses a PostgreSQL Database on the backend for all of the database requests. If you want to use a different database then you can fork this bot and use your preferred database. You will need to switch the EF Core tooling that you are using to use the new database connector though.

### Host
The hostname where your database is accessible from. 

### Port
The port to connect to the database on.

### Name
The name of the database to connect to

### Username
The username to connect to the database with

### Password
The password to connect to the database with

### Pooling
This specifies whether to use pooling or not

## HangfireConfig
This bot uses Hangfire to schedule callbacks that are safe even through bot crashes. However, this does require a database as well so this config contains another instance of a Database variable. 