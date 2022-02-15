# Users

## Sign up

- As a new user, I want to be able to sign up for Nebulae via a sign up form
  - When I am on the `/signup` page:
    - I would like to enter a first name, last name, username, email, and password in a clearly laid out form
    - I would like the website to log me in upon successful submission of the sign up form
      - So that I can access the website's features

## Log in

- As a returning user, I want to be able to log in via a log in form
  - When I am on the `/login` page:
    - I would like to enter my email and password in a clearly laid out form
    - I would like the website to log me in upon successful submission of the log in form
      - So that I can access the website's features

## Log out

- As an authorized user, I would like to log out via a `logout`button
  - When I am on any page:
    - I would like the website redirect me to the `/` page upon clicking the `logout` button
      - So that I can end my session and keep my information secure

# Solar Systems (Servers)

## Creating Solar Systems

- As an authorized user, I would like to create new Solar System via a clearly labelled button
  - When I am on any page:
    - I would like the website to redirect me to the `/create-solar-system` page upon clicking the create Solar System button
    - I would like to enter a name for my new Solar System in a clearly labelled form
    - I would like the website to redirect me to my new Solar System upon successful submission of the create Solar System form
      - So that I can invite and message other users via my Solar System

## Viewing Solar Systems

- As an authorized user, I would like to be able to view all of my Solar Systems from any page
  - When I am on any page:
    - I would like to be able to see a list of all the Solar Systems I have created or joined 
    - I would like the website to redirect me to the `/solar-systems/:id` page upon clicking on a Solar System I have created or joined
      - So that I can message other users that also have access to a particular Solar System

## Editing Solar Systems

- As an authorized user, I would like to be able to edit Solar Systems that I have created
  - When I am on the `/solar-systems/:id/edit` page:
    - I would like to edit all details of my Solar System via a clearly laid out form
    - I would like the website to update the edited details of my Solar System upon successful submission of the edit Solar System form
      - So that I can easily alter the details of my Solar System

## Deleting Solar Systems

- As an authorized user, I would like to be able to delete Solar Systems that I have created
  - When I am on the `/solar-systems/:id/edit` page:
    - I would like the website to render a confirmation upon clicking a `delete` button
    - I would like the website to delete my Solar System upon clicking `yes` on the confirmation
      - So that I can delete my Solar Systems only when I want to
