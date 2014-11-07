This is part 1 of a 2-part tutorial series.

In part one of this tutorial, we will introduce you to these three tools

1. DataTable (Jquery Library)
1. jquery-datatables-rails (Ruby Gem)
1. ajax-datatables-rails (Ruby Gem)

And We will also teach you how to create a Rails app and integrate it with jquery-datatables-rails and ajax-datatables-rails.


**What is DataTable?**

[DataTable](http://www.datatables.net/) is a plug-in for the jQuery Javascript library. It is a highly flexible tool, based upon the foundations of progressive enhancement, and will add advanced interaction controls to any HTML table.

**What is jquery-datatables-rails?**

[jquery-datatables-rails](https://github.com/rweng/jquery-datatables-rails) is a ruby gem and this packages the jQuery DataTables plugin for easy use with the Rails 3.1+ asset pipleine. It provides all the basic DataTables files, and a few of the extras.

**What is ajax-datatables-rails?**

[ajax-datatables-rails](https://github.com/antillas21/ajax-datatables-rails) is a ruby gem,it helps to enable ajax functionality for datatable, and this gem  makes our life lot easier , without this gem the way to enable ajax on your datatable is very cumbersome , for that i am thanking ajax-datatables-rails.


**Create a new Rails application**

This section will help you create a new Rails application. If you already have an application that you want to integrate with jquery-datatables-rails and ajax-datatables-rails, please skip to the next section.

> First you will need to make sure that you install the Rails gem.

```
gem install rails
```

> Now let’s create our sample Rails app called simple_app.

```
rails new simple_app
```

> and generate a User model:

```
rails generate scaffold User name:string phone:string address:string
```

> Migrate the changes to your database:

```
rake db:migrate
```

> We need some data to show for our simple app, so let’s seed the database with some sample user data. Put the following lines in your db/seeds.rb file.

```
#db/seeds.rb
User.create!(name: 'User1', phone: '111111111', address: "xyz xyz xyz")
User.create!(name: 'User2', phone: '121212121', address: "zyx zyx zyx")
User.create!(name: 'User3', phone: '131313131', address: "zyx zyx zyx")
User.create!(name: 'User4', phone: '141414141', address: "zyx zyx zyx")
User.create!(name: 'User5', phone: '151515151', address: "zyx zyx zyx")
User.create!(name: 'User6', phone: '161616161', address: "zyx zyx zyx")
```

> then run the following in your terminal/command prompt:

```
rake db:seed
```

> Now let’s set up a simple route:

```
# config/routes.rb
Rails.application.routes.draw do
  resources :users
  root 'users#index'

  ...
```

> Now run the server:
```
rails s
```