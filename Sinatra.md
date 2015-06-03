##Steps
Sinatra Base with Cucumber

1. `mkdir <projectname>` - Create Project Directory
2.  `create_awesome_readme` Create awesome readme
  * whats the gem?
3. `Bundle init` - Create Gemfile
  * Contents of Gemfile - [example file](https://github.com/timoxman/-General-Stuff/blob/master/Gemfile) to copy
4. `Bundle Install` - Install Gems
5. `Rspec --init` - Initialise Rspec
6. Update the `.rspec` file
  * Contents of .rpsec - [example file](https://github.com/timoxman/-General-Stuff/blob/master/.rspec) to copy
7. `git init` - initialise Git
8. `cucumber-sinatra init --app \<projectname\> app/server.rb` -set up cucumber
9. Create Database
  * Use cmd: `$ psql`
  * create database "<db name>_test & _development";
10. `touch app/data_mapper_setup.rb` Create datamapper helper file
  * [Example file](https://github.com/timoxman/-General-Stuff/blob/master/data_mapper_setup.rb) - to copy
11. `mkdir app/views`
  * This is where we will put our .erb files
12. `mkdir app/models`
  * this is where we will put our classes/models
13. `touch Rakefile`
 * Contents of Rakefile - [example file](https://github.com/timoxman/-General-Stuff/blob/master/Rakefile) to copy
14. Amend Server.rb file - add to the top:

require "sinatra"
require 'data_mapper'
require 'rack-flash'
require 'byebug'

require_relative 'data_mapper_setup'

  enable :sessions
  use Rack::Flash

  #This will allow us to use a new method in our server file, 'delete'
  use Rack::MethodOverride

  #tells you where your views are..
  set :views, Proc.new { File.join(root, "", "views") }

15. `touch app/models/<modelname>.rb`  - Create Model/Class file(s)

class \<ClassName\>
  include DataMapper::Resource
  property :id,     Serial # Serial means that it will be auto-incremented for every record
  has n, :person, through: Resource
end

16. Create helper file for Rspec tests.
  `mkdir spec/features`
  `mkdir spec/features/helpers`
  `touch spec/features/helpers/helper.rb`

module SessionHelpers

  def sign_in(email, password)
    # Capybara statements!!!
    # visit '/sessions/new'
    # fill_in 'password', with: password
    # click_button 'Sign in'
  end

end

17. Add to spec_helper.rb - to the top of file.

# Remember environment variables from week 1?
ENV['RACK_ENV'] = 'test' # because we need to know what database to work with

# this needs to be after ENV["RACK_ENV"] = 'test'
# because the server needs to know
# what environment it's running it: test or development.
# The environment determines what database to use.

#getting the server file.. this is in the route directory
require './app/server'

#clear up and empty the database after each test.
require 'database_cleaner'

require 'capybara/rspec'

#tells capybara what the master class is called.
Capybara.app = /<ControllerClass/>  (found in Server.rb)
#Capybara.app = Sinatra::Application

17. `touch spec/features/\<modelName\>_spec.rb` - Create a user test in Rspec
  * describe > context > it
18. `touch spec/features/\<featureName\>_spec.rb`  - Create a Rspec feature test 

require_relative 'helpers/session'

include SessionHelpers

feature > scenario
- visit
- call helper
- do something
- expect
 
19. `touch features/\<featureName\>.feature` (alternative to Rspec is Cucumber) - create a Cucumber Feature test 
  * Feature > Scenario > Given - When - Then (- And)
20. `touch features/\<featureName\>_steps.rb` - in addition to web steps this is what your Cucumber actually runs

When(/^I enter "([^"]*)" in "([^"]*)"$/) do |player1name, field|
  fill_in(field, with: player1name)
end

21. `$ cucumber` - to test
22. `$rackup` - to play