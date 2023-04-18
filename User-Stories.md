## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first_name, last_name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me easy access as a normal user.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the log-in page.

## Tasks

### Creating Tasks

* As a logged in user, I want to be able to easily add a new Task to a default (all tasks) list or another list I've created.
  * When I'm on my dashboard page:
    * I can write and submit a new Task.

### Viewing Tasks

* As a logged in user, I want to be able to view Tasks by list.
  * When I'm on my dashboard `/list/:id` page:
    * I can view the Tasks sorted by date created, and either completed or uncompleted.

* As a logged in user, I want to be able to view a specific Task, its description and its associated prioritization and due date.

### Updating Tasks

* As a logged in user, I want to be able to edit my Tasks by clicking the Task.
  * When I'm on the `/list/list:id/task:id` page:
    * I can see details about the Task and update it's name, description, list association, priority, and due date.

### Deleting Tasks

* As a logged in user, I want to be able to delete my Tasks by clicking the Task.
  * When I'm on the `/list/list:id/task:id` page:
    * I can click a "Delete" button and be prompted to permanently delete the Task I have selected or cancel to abort deleting the Task.

## Lists

### Creating Lists

* As a logged in user, I want to be able to easily add a new List within my dashboard.
  * When I'm on my dashboard page:
    * I can click an "add" button that shows a form to name the list and add it as a list on my dashboard.

### Viewing Lists

* As a logged in user, I want to be able to view all of my Lists on the side of my dashboard.
  * When I'm on my dashboard `/list/:id` page:
    * I can see all of my lists and click them to view that lists Tasks.

### Updating Lists

* As a logged in user, I want to be able to edit a List by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the List edit button:
    * I can change the name of the list.

### Deleting Lists

* As a logged in user, I want to be able to delete a List by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the List edit button:
    * I can click a "Delete" button and be prompted to permanently delete the List I have selected or cancel to abort deleting the List.
    * I am informed that upon deleting the List, all associated Tasks will be moved to my Inbox.




## Favorites

### Creating Favorites

* As a logged in user, I want to be able to easily add a new Favorite within my dashboard.
  * When I'm on my dashboard page:
    * I can click an "add" button that shows a form to create a Favorite and add it as a Favorite on my dashboard.

### Viewing Favorites

* As a logged in user, I want to be able to view all of my Favorites on the side of my dashboard.
  * When I'm on my dashboard `/list/:id` page:
    * I can see all of my Favorites and click them to go to that website.

### Updating Favorites

* As a logged in user, I want to be able to edit a Favorite by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the Favorite edit button:
    * I can change the name or URL of the Favorite.

### Deleting Favorites

* As a logged in user, I want to be able to delete a Favorite by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the Favorite edit button:
    * I can click a "Delete" button and be prompted to permanently delete the Favorite I have selected or cancel to abort deleting the Favorite.


## Contacts

### Creating Contacts

* As a logged in user, I want to be able to easily add a new Contact within my dashboard.
  * When I'm on my dashboard page:
    * I can click an "add" button that shows a form to create a Contact and add it as a Contact on my dashboard.

### Viewing Contacts

* As a logged in user, I want to be able to view all of my Contacts on the side of my dashboard.
  * When I'm on my dashboard `/list/:id` page:
    * I can see all of my Contacts and click them to view information about that contact.

### Updating Contacts

* As a logged in user, I want to be able to edit a Contact by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the Contact edit button:
    * I can change the name, address, phone and URL of the Contact.

### Deleting Contacts

* As a logged in user, I want to be able to delete a Contact by clicking a button next to its name on the side of my dashboard.
  * When I see the popup form after clicking the Contact edit button:
    * I can click a "Delete" button and be prompted to permanently delete the Contact I have selected or cancel to abort deleting the Favorite.

