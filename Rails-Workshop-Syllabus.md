## Generate our first resource scaffold
`rails g`
talk about the options shown.

`rails g scaffold`
`rails g scaffold issue title:string body:text`

What just happened? 
We just generated a whole bunch of code. 
Look at the migration file. 
Run the migrations
`rails db:migrate`

1. Look at schema.rb
2. Look at `rails routes`
1. Go to [http://localhost:3000/issues](http://localhost:3000/issues)
2. Click “New Issue”
3. Fill out the form.
	Title: Add CSS styling
	Body: The app doesn't look very nice. Let's make it look pretty.
4. Click Back. 
5. Ok, let’s look at what got generated and what’s going on behind the scenes. 
    - start with the view files
    - Look at controller. 
    - Look at `routes.rb`

# Add Bootstrap CSS
Pretty things up a little

1. Install the bootstrap gem
2. Rename `application.css` to `application.scss`
3. `@import "bootstrap";`
4. Edit `app/views/layouts/application.html.erb`
	- Wrap the body output in a container div
	- Create a new partial for the navbar, and render it in the layout
	- Copy and paste the navbar code
5. Edit CSS to add some padding body padding Create a new css file to keep things modular and maintainable. 
6. Edit `app/views/issues/_form.html.erb`
	- Add classes for Bootstrap to make the form look nicer. 
7. Add a root route to `routes.rb`


## Story: User can resolve and reopen issues
Let’s add the ability to resolve an issue. 

We need to add a column to our Issues table, so let’s generate a migration. In your terminal, type: 

```bash
rails g migration AddResolvedAtToIssues resolved_at:datetime
```

open up the migration file and take a look

Run `rails db:migrate` and look at the output. 

### Add a “Close Issue” button

Open `show.html.erb` and add

```erb
<%= link_to "Resolve Issue", resolve_issue_path, method: :put, class: "btn btn-warning" %>
```

Reload the page. We get a NameError exception because `close_issue_path` doesn’t exist. Let’s add it. 

Open `routes.rb` and add: 

```ruby
    resources :issues do
      member do
        put 'resolve'
      end
    end
```

Let’s take a look at our routes again. Running `rails routes` we’ll see: 

```
       Prefix Verb   URI Pattern                   Controller#Action
resolve_issue PUT    /issues/:id/resolve(.:format) issues#resolve
       issues GET    /issues(.:format)             issues#index
       ...etc...
```

Now we need to add an action in the controller. 

```ruby
  # issues_controller.rb
  def resolve
    @issue = Issue.find(params[:id])
    @issue.update_attributes(resolved_at: Time.now)
    redirect_to action: :show
  end
  # ... rest of controller
```

Let’s also go ahead and add a form field to our form, so that we can change the resolved date if we want: 

```erb
  <div class="form-group">
    <%= form.label :resolved_at %>
    <%= form.date_select :resolved_at, include_blank: true %>
  </div>
```

Now we need to add `resolved_at` to our list of allowed attributes in the controller: 

```ruby
# issues_controller.rb
params.require(:issue).permit(:title, :body, :resolved_at)
```



## Why we might not want to do what we just did
What did we just do? 

We added a `resolve` action to `IssuesController`. While that’s not necessarily *bad*, it does break with Rails’ convention. 

It works ok for now, but there is a better way. 

Alternatives: 

- Create a new controller for resolving.
- Run the action through the existing `update` action. 





TODO: Finish: 
## Let’s use Javascript to resolve the issue without reloading the page. 

Open `app/views/issues/show.html.erb` and add `remote: true` to the “Resolve Issue” link. 

Also, let’s go in to our `IssuesController` and add a handler for AJAX (Asynchronous Javascript) requests. 

```ruby
  def resolve
    @issue = Issue.find(params[:id])
    respond_to do |format|
      if @issue.update_attributes(resolved: !@issue.resolved)
        format.html { redirect_to action: :show }
        format.js { render plain: @issue.resolved }
      end
    end
  end
```

For now let’s just render the plain output of `@issue.resolved`. Hit the button a couple of times, and we should see the results update in the network window. 

Let’s actually make the page update. 

Create a new file at `app/views/issues/resolve.js.erb` and insert the following javascript snippet: 

```js
console.log('<%= @issue.resolved %>');
```

Go back to the page and hit the Resolve button a few more times - you should see the `true/false` appear in the console each time you hit the button. 

Now let’s add some javascript to change the value of the button: 

```erb
document.getElementById('resolve_button').textContent = "<%= @issue.resolved ? 'Reopen Issue' : 'Resolve Issue' %>";
```

Let’s change that a bit so that the button changes color: 

```erb
<% if @issue.resolved %>
  el.textContent = 'Reopen Issue'
  el.classList.add('btn-danger')
  el.classList.remove('btn-warning')
<% else %>
  el.textContent = 'Resolve Issue'
  el.classList.add('btn-warning')
  el.classList.remove('btn-danger')
<% end %>
```

Now let’s update the resolved status on the show page. We need to add an ID to a span tag around the issue status, and then update the text with Javascript. 

```erb
document.getElementById('issue_resolved_status').textContent = "<%= @issue.resolved %>"
```

### Update the default state for the view
What happens if we view a resolved issue? 

The button still says “Resolve Issue”, even though it’s already resolved. 

Let’s add a conditional statement to our view to display the correct button: 

```erb
  <% if @issue.resolved? %>
    <%= link_to "Reopen Issue", resolve_issue_path, method: :put, remote: true, class: "btn btn-danger", id: 'resolve_button' %>
  <% else %>
    <%= link_to "Resolve Issue", resolve_issue_path, method: :put, remote: true, class: "btn btn-warning", id: 'resolve_button' %>
  <% end %>
```

Now when we view a resolved issue the button correctly says “Reopen Issue”. 

### Extract that conditional into a helper

Can you spot any issues with what we just did? 

DRY: Don’t Repeat Yourself

We just repeated ourselves, which violates the DRY principle. Let’s fix that. 

We’re going to extract that view code into a helper. 

Let’s get rid of that view code that we just wrote, and replace it with our our helper method. When I’m refactoring I like to start as high-level as possible. So first I’ll call the method here in our views the way we want to be able to use it, and then we’ll create that method in the helper file second. 

```erb
# app/views/issues/show.html.erb
<%= resolve_issue_button(@issue) %>
```

If we reload the page we should see an exception because we haven’t created that method yet. 

```rb
# app/helpers/issues_helper.rb
module IssuesHelper
  def resolve_issue_button(issue)
    if @issue.resolved?
      link_to "Reopen Issue", resolve_issue_path, method: :put, remote: true, class: "btn btn-danger", id: 'resolve_button'
    else
      link_to "Resolve Issue", resolve_issue_path, method: :put, remote: true, class: "btn btn-warning", id: 'resolve_button'
    end
  end
end
```

Slightly better, but we’re still repeating ourselves. 

```rb
  def resolve_issue_button(issue)
    link_to "#{issue.resolved? ? 'Reopen' : 'Resolve'} Issue", resolve_issue_path, method: :put, remote: true, class: "btn btn-danger", id: 'resolve_button'
  end
```

Getting there. We just used a ternary operator, which is a more compact way of writing an if/else conditional statement. 

We also just used string interpolation. That’s a way of concatenating together two or more strings and variables into a single string output. `"Hello #{variable}"` 

Only one problem: we lost our class, so the button is going to be the wrong color half the time. Let’s fix that by extracting that out into a private method. 

```rb
module IssuesHelper
  def resolve_issue_button(issue)
    link_to "#{issue.resolved? ? 'Reopen' : 'Resolve'} Issue", resolve_issue_path,
            method: :put, 
            remote: true, 
            class: resolve_issue_button_class(issue), 
            id: 'resolve_button'
  end

  private
  def resolve_issue_button_class(issue)
    if issue.resolved?
      'btn btn-danger'  # Red button
    else
      'btn btn-warning' # Orange button
    end
  end
end
```

Why a private method? Any method that we don’t call directly but that’s used by another method should be a private method. Private methods cannot be called outside of the scope. So writing `<%= resolve_issue_button_class(@issue) %>` would raise an exception. Generally we’ll write tests for public methods, but not private methods. 

## Speaking of tests…
Let’s write some tests for our helper. 

Why write tests? You can see that it works in the browser. 

Go out to our terminal and run `rails test`. You should see some output with green dots like this: 

```sh
boosterstage:~/workspace (master) $ rails test
Running via Spring preloader in process 7979
Run options: --seed 46845

# Running:

.......

Finished in 6.029401s, 1.1610 runs/s, 1.4927 assertions/s.
7 runs, 9 assertions, 0 failures, 0 errors, 0 skips
```

Well, that’s nice! Looks like our tests passed! But wait, we didn’t write any tests… These tests were generated for us when we ran our generator command earlier. 

Don’t count on these tests: they’re very general. But it’s a good starting point. Let’s look at them. 

> ...go through test line by line

### Let’s write a test for the IssuesHelper

First we’re going to do a simple check if the link is rendering the correct text. 

Open up `test/helpers/issues_helper_test.rb` and write the following test. 

```rb
# test/helpers/issues_helper_test.rb
require 'test_helper'

class IssuesHelperTest < ActionView::TestCase
  test "button for open issue should say 'Resolve'" do
    issue = issues(:one)
    assert_match /Resolve Issue/, resolve_issue_button(issue)
  end
end
```

The line `issues(:one)` is called a fixture. Take a look at `test/fixtures.issues.yml`. It’s an easy way to create consistent, repeatable data that always responds the same way to our tests. Each entry in the `.yml` file will be loaded into the database before every test, so you can always operate on the same data. 

The `test` method takes a string as an argument, and then the block contains our test. 

We assign our fixture to a variable, then create an assertion. The assertion raises an error if the string does not contain the word that we’re looking for. 

Interestingly, this test actually helped us find an error in our helper method. Can you spot it? 

```rb
require 'test_helper'

class IssuesHelperTest < ActionView::TestCase
  
  test "button should have the correct markup" do
    issue = issues(:one)
    assert_dom_equal %{<a class="btn btn-warning" 
                          id="resolve_button" 
                          data-remote="true" 
                          rel="nofollow" 
                          data-method="put" 
                          href="/issues/#{issue.id}/resolve">Resolve Issue</a>}, 
                        resolve_issue_button(issue)
  end

  test "button for open issue should say 'Resolve'" do
    issue = issues(:one)
    assert_match /Resolve Issue/, resolve_issue_button(issue)
  end

  test "button for resolved issue should say 'Reopen'" do
    issue = issues(:two)
    issue.update_attribute(:resolved, true)
    assert_match /Reopen Issue/, resolve_issue_button(issue)
  end

end
```


## Live Reloading

We’re going to take a break and do something that will make our lives a lot easier: live reloading. 

This will hot-reload the browser every time a file change is detected so that we don’t have to hit Refresh every time we do make a change.

Add these two gems to your Gemfile inside the development block: 

```
  gem 'guard-livereload', require: false
  gem 'rack-livereload'
```

Run `bundle update` from your terminal. 

Run `guard init livereload` from your terminal. This will generate a Guardfile and set up live reloading. Guard is a tool that does things in the background. We’ll talk about it more because it can also help us while we’re writing tests. 

Now your Procfile.dev should look like this: 

```
web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}
hot: guard -P livereload
```

Finally, add the following line to your `config/environments/development.rb`: 

```
config.middleware.insert_after(ActionDispatch::Static, Rack::LiveReload)
```


And we can now start Rails with `foreman start -f Procfile.dev

(you might need to do `gem install foreman`.)

Now, whenever we save a file our browser will automatically update. Makes things a lot easier.


## Styling break…

Let’s take a break and add some html layout and styling to the issue page.  

## Comments

I think it would be nice if people could comment on these issues. Let’s add that. 

- Generate a Comments model
- Set up an ActiveRecord association
- Create a CommentsController
- Display comments on an issue. 

Why generate the model and build the controller separately? Because we don’t want all the boilerplate code in this case. We don’t want to be able to show an index of all comments; instead we want to show comments only when you’re viewing an issue. We could use the rails generator, but there’s a lot of code that would have to be removed. 

Let’s go out to the terminal and generate our model: 

`rails g model comment body:text issue:references`

Open up that migration: notice that the timestamps were added for us. This will add a `created_at` and `updated_at` columns for us. 

Notice that we also got a test file. 

Open `app/models/comment.rb`

```rb
class Comment < ApplicationRecord
  belongs_to :issue
end
```

Now we’re looking at the relationship between Comment and Issue. This is going to add a column in the issues table called `comment_id`. 

We still need to set up the other side of the relationship: Issues can have many comments. Open up `app/models/issue.rb` and add: 

```rb
  has_many :comments
```

Let’s load up some seed data…

Create the comments controller: 

`rails g controller Comments`


## Creating the comment form

Let’s create our comments form and add it to the issue page, so that when we view an issue we can also comment on it. 

First, we need to create the form. 

Open up a new file under `app/views/comments/_form.html.erb` and let’s put in the following code: 

```erb
<%= form_for Comment.new do |f| %>
  <%= f.text_area :body, rows: '3', class: 'form-control' %>
  <button type="submit" class="btn btn-primary">Submit</button>
<% end %>
```

Let’s reload the page and look at the HTML that was generated. 

We need to initialize a new comment somewhere. There are a couple of ways: 

- Initialize a new comment object inside the IssuesController#show. I don’t usually like to do that because it violates the separation of concerns. Not a terrible thing, but it can lead to complexity. 
- Create a form object. That’s what I would normally do but it’s beyond the scope of this tutorial
- Use a helper. 

Let’s use a helper. Back in our issues_helper.rb let’s add a method: 

```rb
  def new_comment
    @comment = @issue.comments.new
  end
```

And let’s change our comment form like so: 

```erb
<div class="card my-4">
  <h5 class="card-header">Leave a Comment:</h5>
  <div class="card-body">
    <%= form_for new_comment do |f| %>
      <div class="form-group">
        <%= f.text_area :body, rows: '3', class: 'form-control' %>
      </div>
      <%= f.hidden_field :issue_id %>
      <button type="submit" class="btn btn-primary">Submit</button>
    <% end %>
  </div>
</div>
```


Inspect the submitted params…

```rb
  def create
    render plain: params[:comment].to_yaml
  end
```

```
--- !ruby/object:ActionController::Parameters
parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess
  body: Test
  issue_id: '1'
permitted: false
```


### Handle the submission…

```rb
class CommentsController < ApplicationController

  def create
    @comment = Comment.new(comment_params)
      if @comment.save
        redirect_to issue_path(@comment.issue), notice: "Your comment was posted"
      end
    end
  end
  
  private
  def comment_params
    params.require(:comment).permit(:body, :issue_id)
  end
end
```

It’s not great, because it doesn’t provide any feedback if the form doesn’t validate. But it does work. 

## Add a JSON response handler

This could be used for a frontend UI with React, Vue, etc. 

```rb
  # app/controllers/comments_controller.rb
  def create
    @comment = Comment.new(comment_params)
    respond_to do |format|
      if @comment.save
        format.html { redirect_to issue_path(@comment.issue), notice: "Your comment was posted" }
        format.json { render json: @comment, status: :created, location: @comment }
      else
        format.html 
        format.json { render json: @comment.errors, status: :unprocessable_entity }
      end
    end
  end
```

In our form: 

    <%= form_with model: new_comment, format: :json, local: false do |form| %>


Submit the form and inspect the output…



## Display the timestamp on the comment.

Let’s display the timestamp at the top of the comment so that we can see when the comment was posted. 

Let’s add: 

    <%= time_ago_in_words comment.created_at %> ago

… right after the commenter’s name. We could output the date, but this nice helper gives us a relative time ago that the comment was posted, which is nicer. 

[ActionView::Helpers::DateHelper](http://api.rubyonrails.org/classes/ActionView/Helpers/DateHelper.html)

## Display comments with most recent at the top.

As it is our comments are not in any particular order. Let’s fix that so that the most recent is at the top. 

    default_scope { order(created_at: :desc)}

This is going to tell ActiveRecord to generate SQL something like this: 

```sql
SELECT "comments".* 
FROM "comments" 
WHERE "comments"."issue_id" = ? 
ORDER BY "comments"."created_at" DESC 
```

## A better way to order comments by date.

While using `default_scope` is perfectly valid, it can result in unintended problems if we ever forget that there’s a default scope applied. I usually prefer to define a scope and then explicitly call that scope when needed: 

```rb
# app/models/comment.rb
scope :by_date, -> { order(created_at: :desc) }
```

Then we can apply the scope by chaining it onto our comments method when we need it: 

```erb    
# app/views/issues/show.html.erb
<%= render @issue.comments.by_date %>
```

This will result in the exact same SQL string, but it’s explicit and therefore much easier to debug. 

[ActiveRecord::Scoping::Named::ClassMethods](http://api.rubyonrails.org/classes/ActiveRecord/Scoping/Named/ClassMethods.html)


## Submit comments remotely

We’re not using a javascript framework, so instead we’re going to send javascript back to the browser. 

Change our `app/views/comments/_form.html.erb` so that the form declaration looks like this: 

    <%= form_with model: new_comment do |form| %>

Rails 5.1 and above submits remotely by default, so we can set `local: true` or just remove it altogether. We don’t need to specify the format either, because it will automatically return the javascript response if it’s available. 

Submit the form and look at the output. (Nothing will show on the screen; reload the browser.)

Let’s create the file to handle the response: 

```erb
// Render the comment partial to a string 
var commentHtml = '<%= escape_javascript(render @comment) %>';

// Append the comment string to the top of the list of comments
var commentList = document.getElementById('comments');
commentList.insertAdjacentHTML('beforebegin', commentHtml);

// Clear the form
document.getElementById('commentForm').reset();
```

Add the response handler to the `respond_to` block in our controller: 

```
respond_to do |format|
  if @comment.save
    format.js
    #... 
  end
```

And we need to add an ID to the form element.

`<%= form_with model: new_comment, local: false, id: 'commentForm' do |form| %>`

Submit the form and inspect the response. 

## Clean up the Issue Index

The default index page looks pretty shabby, [let’s clean it up](https://github.com/BoosterStage/issue-tracker/commit/c06547a81c9ad8993eb08797dce4bc12043900c6). 

## Display flash notices on the page. 

First, a little theory. 

### Cookies, Sessions, and Flash

#### Cookies
Cookies are small bits of data that are stored by the user’s browser. Web applications can instruct the browser to store a cookie when a user visits a certain page, and then they can read that cookie again at a later time. 

#### Sessions
Web applications use cookies to store **sessions**. A session is  simply a cookie that contains a unique ID. That session ID is used to identify the browser - that’s how websites know who you are when you come back. We’re going to be using sessions to store information about the currently logged in user in just a few minutes. 

[Read more about sessions in the Rails Guides]()

#### Flash
According to the [Rails Guides](http://guides.rubyonrails.org/action_controller_overview.html#the-flash): 

> The flash is a special part of the session which is cleared with each request. This means that values stored there will only be available in the next request, which is useful for passing error messages etc.

We’re going to be using the flash to display error messages when someone tries to login. Controllers can pass any temporary message (e.g. “issue was updated successfully”) through the flash object. 

Flash can be accessed in our views using the `flash` object.   The simplest way is to iterate over the flash like this: 

    <% flash.each do |name, msg| -%>
      <%= content_tag :div, msg, class: name %>
    <% end -%>

Rails uses the flash names `notice`, `error`, and `alert` by default. These are usually for success, error, and informational messages, respectively. 

Since we’re using Bootstrap CSS, these names don’t quite match up with the [Alerts](http://getbootstrap.com/docs/4.0/components/alerts/) that Bootstrap provides. 

It’s easy enough to do this using a helper. 

```rb
module ApplicationHelper
  def flash_notice(flash) 
    capture do
      flash.each do |type, message|
        concat content_tag :div, message, class: "alert alert-#{flash_class(type)}", role: "alert"
      end
    end
  end
  
  def flash_class(type)
    {'notice' => 'success',
     'error' => 'danger',
     'alert' => 'info'
    }[type]
  end
```

Then we can call our helper in `layouts/application.html.erb`: 

      <%= flash_notice(flash) %>






## Adding Devise for User Authentication

User authentication is really easy with Ruby on Rails. You can use the built-in [has_secure_password](http://api.rubyonrails.org/classes/ActiveModel/SecurePassword/ClassMethods.html#method-i-has_secure_password) method to authenticate your users. This is totally adequate for authentication, but you’d have to build a way for users to reset their password, etc. 

[Devise](https://github.com/plataformatec/devise) does all that for us, plus more. 

1. Add `gem 'devise'` to our Gemfile
2. Run `rails generate devise:setup`
3. Follow the instructions in the prompt.
4. Run `rails g devise User` and then run the migrations. 
5. Add `devise_for :users` to our routes file. 
6. Add `before_action :authenticate_user!` to our `application_controller.rb`

Let’s reload our server and see if we’re asked to login. 

Add a navigation item to our navbar so that we can see when we’re signed in: 

```erb
    <% if user_signed_in? %>
      <span class="navbar-text">
        Logged in as 
        <%= current_user.email %>
      </span>
    <% end %>
```

And let’s add a logout button to our footer: 

```erb
<footer class="container">
  <% if user_signed_in? %>
    <p>
      Logged in as 
      <%= current_user.email %>
      &bull;
      <%= link_to "Logout", destroy_user_session_path, method: :delete %>
    </p>
  <% end %>
</footer>
```




## Set up Devise views

Bootstrap CSS expects HTML markup that’s a little different from what Devise generated, let’s change our HTML a little. 

I used the HTML that’s found here: 
https://github.com/hisea/devise-bootstrap-views/tree/bootstrap4


## Associate comments with users

Now that we know who is logged in, we can display that on the comment. 

First we need to create the association between users and comments. 

Let’s create our database migration:

    rails g migration AddUserIdToComments user:references
    rails db:migrate

And then set up the association in the models: 

```rb
class Comment < ApplicationRecord
  belongs_to :user
  validates :user, presence: true
  #...
end

class User < ApplicationRecord
  has_many :comments
  #...
end
```

We need to edit our `comments_controller.rb` so that the user is associated with the comment at the time that it’s created. 

```rb
def create
  @comment = current_user.comments.new(comment_params)
  #...
end
```

Now we can print out the user for each comment: 
```erb
<% if comment.user %>
  <%= comment.user.email %>
<% else %>
  Anonymous
<% end %>
```

Try posting a comment and see if your user info shows up. 