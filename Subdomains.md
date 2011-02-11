Override sign_in in your application controller. Start with what it looks like in [authentication.rb](https://github.com/thoughtbot/clearance/blob/master/lib/clearance/authentication.rb), but add this key/value pair:

    :domain => ".#{request.host}"