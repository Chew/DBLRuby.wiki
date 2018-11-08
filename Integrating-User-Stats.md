To instantiate a user stat variable, run the following (assuming DBL has also been properly instantiated)

```ruby
user = DBL.loaduser(user_id)
```

Now, you can run the [various User info methods](http://www.rubydoc.info/github/Chewsterchew/DBLRuby/master/DBLRuby/User) to get more stats.

Examples:

```ruby
user.username
=> "Chew"
```

```ruby
user.bio
=> "me me bot boy"
```

```ruby
user.mod?
=> false
```

And more!