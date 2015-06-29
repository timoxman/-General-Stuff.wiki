How to build a Rails App, in a few easy steps:


1.  `gem install rails`
2. `rails new <app-name> -d postgresql -T` 
  * This will create your app directory.
3. `bin/rake db:create` - create development database
4. `bin/rake db:create RAILS_ENV=test` - create test database 
5. Testing
