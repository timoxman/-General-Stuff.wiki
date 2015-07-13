##Steps
Sinatra Base with Cucumber

To do/ fix - addition of layout file -where?

1. `mkdir <projectname>` - Create Project Directory
2.  `create_awesome_readme` Create awesome readme
  * whats the gem?
3. `Bundle init` - Create Gemfile
  * Contents of Gemfile - [example file](https://github.com/timoxman/-General-Stuff/blob/master/Gemfile) to copy
4. `Bundle Install` - Install Gems
5. Rspec - `rspec --init` - Initialise Rspec
6. Rspec - Update the `.rspec` file
  * Contents of .rpsec - [example file](https://github.com/timoxman/-General-Stuff/blob/master/.rspec) to copy
7. `git init` - initialise Git
8. Set up Cucumber, Rspec or both 
  * `$ cucumber-sinatra init --app <projectName> app/server.rb` 
  * `$ rspec-sinatra init --app  <projectName> lib/server.rb`
9. Create Database
  * Use cmd: `$ psql`
  * create database "<db name>_test & _development";
10. `touch app/data_mapper_setup.rb` Create datamapper helper file
  * [Example file](https://github.com/timoxman/-General-Stuff/blob/master/data_mapper_setup.rb) - to copy
11. `mkdir app/views`
  * This is where we will put our .erb files
12. `mkdir app/models`
  * this is where we will put our classes/models
  * `<link rel="stylesheet" href="css/styles.css">` - check style sheet in public will link from here?
13. `mkdir app/public/css`
  * this is where we can put the css
13. `touch Rakefile`
 * Contents of Rakefile - [Example file](https://github.com/timoxman/-General-Stuff/blob/master/Rakefile) to copy
14. Amend Server.rb file - add to the top:
  * [Copy Code](https://github.com/timoxman/-General-Stuff/blob/master/server.rb%20-%20edit)
15. `touch app/models/<modelname>.rb`  - Create Model/Class file(s)
  * [Example file] (https://github.com/timoxman/-General-Stuff/blob/master/ModelName.rb%20-%20example)
16. Spec - Create helper file for Rspec tests.
  * `mkdir spec/features`
  * `mkdir spec/features/helpers`
  * `touch spec/features/helpers/helper.rb`
  * [Example File](https://github.com/timoxman/-General-Stuff/blob/master/helper.rb%20-%20example)
17. Add to spec_helper.rb - to the top of file.
 * [Code to copy](https://github.com/timoxman/-General-Stuff/blob/master/spec_helper.rb%20-%20edit)
18. `touch spec/features/<modelName>_spec.rb` - Create a user test in Rspec
  * describe > context > it
19. `touch spec/features/<featureName>_spec.rb`  - Create a Rspec feature test 
  * [Example File](https://github.com/timoxman/-General-Stuff/blob/master/featureName_spec%20-%20example)
19. `touch features/<featureName>.feature` (alternative to Rspec is Cucumber) - create a Cucumber Feature test 
  * [Example file](https://github.com/timoxman/-General-Stuff/blob/master/cucumberFeature.feature%20-%20example)  
  * Feature > Scenario > Given - When - Then (- And)
20. `touch features/<featureName>_steps.rb` - in addition to web steps these are the capybara statements that your cucumber tests actually run.
  * [Example file](https://github.com/timoxman/-General-Stuff/blob/master/featureName.steps%20-%20example)
21. `$ cucumber` - to test with Cucumber
22. `$ spec` - to test with rspec
23. `$ rackup` - to play