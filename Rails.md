How to build a Rails App, in a few easy steps:

### Setup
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

### CRUD - list/Index
10. Build feature tests here: `spec/features/<entity>s_feature_spec.rb`:
```ruby
require 'rails_helper'

feature '<entity>s' do
  context 'no <entity>s have been added' do
    scenario 'should display a prompt to add a <entity>' do
      visit '/<entity>s'
      expect(page).to have_content 'No <entity>s yet'
      expect(page).to have_link 'Add a <entity>'
    end
  end
end
```
11. Changes in config/routes
  * `get 'locations' => 'locations#index'` - which links up the '/restaurants' URL to the index action on the restaurants controller.
  * `resources :locations` - shortcut for creating all the commonly used routes associated with a resource
12. `$ bin/rails g controller <entity>s` - Create controller
13. `$ touch app/views/<entity>s/index.html.erb` - Create view 
14. `$ bin/rails g model <entity> name:string` - Create model
15. Create .erb file
  * contains link to show records
```erb
<% if @<entity>s.any? %>
  <% @<entity>s.each do |location| %>
    <%= link_to <entity>.name, <entity>_path(<entity>) %>
  <% end %>
<% else %>
  <h1>No <entity>s yet</h1>
<% end %>
<br>
<%= link_to "Add a <entity>", new_<entity>_path %>
```
16. Update controller
```ruby
  def index
    @locations = Location.all
  end
```

### CRUD - new & show
16. new form (using simple forms gem) `app/views/<entity>/new.html.erb`
```erb
<%= simple_form_for @location do |f| %>
  <%= f.input :name, label: 'The name of your location' %>
  <%= f.input :description, placeholder: 'fill description of location here' %>
  <%= f.input :film, label: 'What film is it from' %>
  <%= f.input :latitude %>
  <%= f.input :longitude %>
  <%= f.input :address, hint: 'this will be auto populated from the map'%>
  <%= f.button :submit %>
<% end %>
```

17. show form `app/view/<entity>/show.html.erb`
```erb
<p><%= @location.name %></p>
<p><%= @location.description %></p>
<p><%= @location.film %></p>
<p><%= @location.latitude %></p>
<p><%= @location.longitude %></p>
<p><%= @location.address %></p>
```

18. Update controller `app/controllers/<entity>sController.rb
```ruby
def new
    @location = Location.new
  end

  def create
    Location.create(location_params)
    redirect_to '/locations'
  end

  # define which params we are going to allow us to pass to controller, without this security flaw.
  def location_params
    params.require(:location).permit(:name, :description, :film, :latitude, :longitude, :address)
  end

  def show
    @location = Location.find(params[:id])
  end
````



```erb
<%= simple_form_for @location do |f| %>
  <%= f.input :name, label: 'The name of your location' %>
  <%= f.input :description, placeholder: 'fill description of location here' %>
  <%= f.input :film, label: 'What film is it from' %>
  <%= f.input :latitude %>
  <%= f.input :longitude %>
  <%= f.input :address, hint: 'this will be auto populated from the map'%>
  <%= f.submit %>
<% end %>
```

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
