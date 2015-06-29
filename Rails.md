How to build a Rails App, in a few easy steps:

1.  `$ gem install rails`
2. `$ rails new <app-name> -d postgresql -T` 
  * This will create your app directory.
3. `$ bin/rake db:create` - create development database
4. `$ bin/rake db:create RAILS_ENV=test` - create test database 
5. Testing - add to gem file
```sh
group :test do
  gem 'rspec-rails'
  gem 'capybara'
end
```
6. `$ bundle` - install gems
7. `$ bin/rails g rspec:install` - create rspec files and folders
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
11. Changes in config/routes
`get 'locations' => 'locations#index'` - which links up the '/restaurants' URL to the index action on the restaurants controller.
`resources :locations` - shortcut for creating all the commonly used routes associated with a resource
12. bin/rails g controller <entity>s - create controller
13. `app/views/<entity>s/index.html.erb` - Create View 
14. `$ bin/rails g model <entity> name:string`

15. 

<% if @locations.any? %>
  <% @locations.each do |location| %>
    <h2><%= location.name %></h2>
  <% end %>
<% else %>
  <h1>No locations yet</h1>
<% end %>

<%= link_to "Add a location", new_location_path %>


16. form (using simple forms gem)

<% if @location.errors.any? %>
  <section id="errors">
    <h2> <%= pluralize(@location.errors.count, "error") %> prohibited this location from being saved: </h2>
    <ul>
      <% @location.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </section>
<% end %>


<%= simple_form_for @location do |f| %>
  <%= f.input :name, label: 'The name of your location' %>
  <%= f.input :description, placeholder: 'fill description of location here' %>
  <%= f.input :film, label: 'What film is it from' %>
  <%= f.input :latitude %>
  <%= f.input :longitude %>
  <%= f.input :address, hint: 'this will be auto populated from the map'%>
  <%= f.submit %>
<% end %>


You might also find it useful to know generally what these data types are used for:

:string - is for small data types such as a title. (Should you choose string or text?)
:text - is for longer pieces of textual data, such as a paragraph of information
:binary - is for storing data such as images, audio, or movies.
:boolean - is for storing true or false values.
:date - store only the date
:datetime - store the date and time into a column.
:time - is for time only
:timestamp - for storing date and time into a column.(What's the difference between datetime and timestamp?)
:decimal - is for decimals (example of how to use decimals).
:float - is for decimals. (What's the difference between decimal and float?) - preferable to use floats!
:integer - is for whole numbers.
:primary_key - unique key that can uniquely identify each row in a table


Other common commands to be used:

1. `$ bin/rake routes` - view all routes.
2. `$ bin/rails server` starts rails server
3. `$ rails d` - destroy what you have done before. 

