To instantiate a bot stat variable, run the following (assuming DBL has also been properly instantiated)

```ruby
boat = DBL.loadbot(bot_id)
```

Now, you can run the [various Bot info methods](http://www.rubydoc.info/github/Chewsterchew/DBLRuby/master/DBLRuby/Bot) to get more stats.

Examples:

```ruby
boat.server
=> 298
```

```ruby
boat.votes
=> 39
```

```ruby
boat.certified?
=> false
```

And more!