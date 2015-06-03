##Steps
Sinatra Base with Cucumber

1. `mkdir <projectname>` - Create Project Directory
2.  `create_awesome_readme` Create awesome readme
  * whats the gem?
2. `Bundle init` - Create Gemfile
  * Contents of Gemfile - copy file
3. `Bundle Install` - Install Gems
4. `Rspec --init` - Initialise Rspec
5. `git init` - initialise Git
6. `cucumber-sinatra init --app \<projectname\> app/server.rb` -set up cucumber
7. Create Database
  * how?
  * psql
  * create database "<db name>_test & _development";
8. `touch app/data_mapper_setup.rb` Create datamapper helper file
  * Copy example
9. `mkdir app/views`
  * This is where we will put our .erb files
10. `mkdir app/models`
  * this is where we will put our classes/models
11. `touch Rakefile`
 * Contents Rakefile - copy example
12. Amend Server.rb file - add to the top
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

13. touch app/models/<modelname>.rb  - Create Model/Class file(s)
class Crowd
  include DataMapper::Resource
  property :id,     Serial # Serial means that it will be auto-incremented for every record
  has n, :person, through: Resource
end

14.Create helper file for tests.

mkdir spec/features
mkdir spec/features/helpers
touch spec/features/helpers/helper.rb



19. `rackup` to test