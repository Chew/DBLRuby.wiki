So, you want to post your server count for 1 specific shard? Check it out


```ruby
require 'discordrb'
require 'dblruby'

Bot = Disc...andBot.new num_shards: CONFIG['shards'],
                        shard_id: ARGV[0].to_i
```

This is obviously how you make a new bot with CONFIG['shards'] shards and ARGV[0] shard id.

Now that Bot is instantiated, there's a very nifty method called #shard_key in Bot that returns the current shard id as well as the number of shards. For example, my bot has 8 shards, a bot running on shard 5 will do this:

```ruby
Bot.shard_key
# => [5, 8]
```

It's an array of integers. The first number is the ID, the second is the number of shards. With this, we can implement it into our server count code.

```ruby
Bot.server_create do |event|
  DBL.stats.updateservercount(event.bot.servers.count, Bot.shard_key[0], Bot.shard_key[1])
end

Bot.server_delete do |event|
  DBL.stats.updateservercount(event.bot.servers.count, Bot.shard_key[0], Bot.shard_key[1])
end
```

`event.bot.servers.count` will only return the number of servers this bot's shards are on. My bot may be on 336 servers total, but shard 6 only has 30 servers. Therefore I'm submitting 30 servers under shard 6, oh by the way there's 8 shards.