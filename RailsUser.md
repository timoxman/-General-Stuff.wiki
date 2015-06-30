##Devise User Accounts
1. `gem 'devise'` - add to gem file
2. `bundle` - 
3. `$ bin/rails g devise:install` - run devise generator
4. `bin/rails g devise User`
5. `bin/rails g migration AddColumnsToUser provider uid name:string image:string username:string` - add extra required columns