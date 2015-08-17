Routes are held in:
`appname/config/routes.rb`

####Set up standard routes
`resources :<entity>s`

####Root Routes
* Default location for the start of your application.
* `root to: "<entity>s#index"`

####Named Routes
* `get '/all' => '<entity>s#index' as: 'all_tweets'`
  * Then your link_to helper can look like this: `<%= link_to "All <Entity>s", all_<enity>s_path %>`

#####Redirect Routes
* `get '/all' => redirect('/<entity>s')`
  * This redirects the all path to the `entitys` path
* `get '/google' => redirect('http://www.google.com/')`

####Routes with parameters
* `get '/local_<entity>s/:zipped' => '<entity>s#index' as: 'local_<entity>s'`
  * the `params[:zipcode]` field will be available in the controller file.
  * allows you to have a link_to helper: `<%= link_to "Tweets in 90210", local_<enitity>s_path(90210) %>`
