How to build a Rails App, in a few easy steps:


1.  `gem install rails`
2. `rails new <app-name> -d postgresql -T` 
  * This will create your app directory.
3. `bin/rake db:create` - create development database
4. `bin/rake db:create RAILS_ENV=test` - create test database 
5. Testing - add to gem file
 ``` group :test do
    gem 'rspec-rails'
    gem 'capybara'
  end```
6. bundle
7. bin/rails g rspec:install
8. Add to .rspec file
  * [copy this](https://github.com/timoxman/-General-Stuff/blob/master/.rspec)