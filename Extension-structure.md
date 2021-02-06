`__init__.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/__init__.py>
- basically just the bootstrap for loading the cog into the bot
- the `add_configured_cog` function is a wrapper around discord.py's `bot.add_cog` that:
    - checks if the bot is an instance of CommanderBot
    - if it is, it grabs config options and uses them to initialize an instance of the cog
    - it then calls `bot.add_cog` with the configured cog object
	- see: <https://github.com/CommanderBot-Dev/commanderbot-lib/blob/main/commanderbot_lib/utils.py#L10>

`faq_cog.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_cog.py>
- `FaqCog(Cog)` is the entry-point: as a sub-class of discord.py's own `Cog`, this class defines a discord.py extension
- this class defines the listeners (line 25) and commands (line 38) but forwards all of the actual logic for these things to an instance of `FaqState` that's lazily-initialized the first time the bot hits ready state
- there's some boilerplate code still present here (like the lazy-init of the state container) because i haven't worked out how to make it reusable (inheritance vs composition, etc)

`faq_options.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_options.py>
- `FaqOptions(CogOptions)` is just a data container that defines all of the hard-coded configuration options for this extension that might be in the bot's config file
- fun fact: this is basically what cogbot uses for everything because it lacks a live database
- however, we're moving towards a dynamic system that allows things to change at run-time with bot commands
- if you're about to put something in these options, first think "does it make sense to be able to change this at run-time with a bot command?"
- if it does, then do that instead and use a database to persist the changes
- in the case of `faq` i decided that both the location of the database file and the "quick prefix" should be hard-coded into the config.

`faq_state.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_state.py>
- `FaqState(CogState)` is where all of the listeners (on-message, etc) and commands from the `Cog` are forwarded for frther processing
- this class is basically just responsible for determining whether a particular listener/command is global or guild-specific
- if it's global, the logic can just happen here (this is not the case for faq, since everything in faq is guild-specific)
- if it's guild-specific, then it further forwards any processing to an instance of `FaqGuildState`
- (we know it's guild-specific if `self.get_guild_state(ctx.guild)` returns an instance of `GuildState`)

`faq_guild_state.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_guild_state.py>
- `FaqGuildState(CogGuildState)` is where the logic actually happens for guild-specific listeners/commands
- everything in here is tied to a specific guild, as per `self.guild`
- if you don't need a database for anything, then this is the last class you'll need to worry about

`faq_store.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_store.py>
- `FaqStore(VersionedCachedStore)` acts as an interface between the business logic of the cog and the database persistence layer
- the idea is that the extension logic interacts with the data, without having to know/care about how to interact with the underlying database
- you call methods on this class, it changes the contained data (within `FaqCache)`, and updates/synchronizes the database as necessary
- note that there re different types of `Store` classes available; `VersionedCachedStore` uses data versioning so that it can migrate data automatically

`faq_cache.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_cache.py>
- `FaqCache` is just a stand-alone data container (no inheritance)
- in theory it could just be a dict or any other class, but i implemented it as a dataclass for field access, auto-completion, type-checking, etc
- essentilly, this class is meant to act as a convenient in-memory representation of what's in the database

`faq_migrations.py` <https://github.com/CommanderBot-Dev/commanderbot-ext/blob/main/commanderbot_ext/faq/faq_migrations.py>
- contains functions for converting data from an older version of the database to a newer version
- if a database is loaded from an older version of the extension, it may need to go through and update all of that data before it can use it
- this isn't necessary if you're 100% certain your data format will never change
- ... but since you can never be 100% certain, it's recommended to use these with `VersionedCachedStore`