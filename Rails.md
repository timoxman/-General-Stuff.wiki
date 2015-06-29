How to build a Rails App, in a few easy steps:

1.  `gem install rails`
2. `rails new <app-name> -d postgresql -T` 
  * This will create your app directory.
3. `bin/rake db:create` - create development database
4. `bin/rake db:create RAILS_ENV=test` - create test database 
5. Testing - add to gem file

```group :test do
       gem 'rspec-rails'
       gem 'capybara'
     end```

6. `bundle`
7. `$ bin/rails g rspec:install`
8. Add to `.rspec` file
  * [copy this](https://github.com/timoxman/-General-Stuff/blob/master/.rspec)
9. Then, in your spec/rails_helper.rb file add the following require statement below the other require statements:
`require 'capybara/rails'` - This lets you use Capybara in your testing environment for the purpose of writing end user acceptance tests.
10. Build feature tests here: `spec/features/restaurants_feature_spec.rb`:

```ruby
require 'rails_helper'

feature 'restaurants' do
  context 'no restaurants have been added' do
    scenario 'should display a prompt to add a restaurant' do
      visit '/restaurants'
      expect(page).to have_content 'No restaurants yet'
      expect(page).to have_link 'Add a restaurant'
    end
  end
end
```