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
    - I would like to enter a name for my new Solar System in a clearly laid out form
    - I would like the website to redirect me to my new Solar System upon successful submission of the create Solar System form
      - So that I can invite other users to join my Solar System

## Viewing Solar Systems

- As an authorized user, I would like to be able to view all of my Solar Systems from any page
  - When I am on any page:
    - I would like to be able to see a list of all the Solar Systems I have created or joined 
    - I would like the website to redirect me to the `/solar-systems/:id` page upon clicking on a Solar System I have created or joined
      - So that I can access the details of all Solar Systems I have created or joined

## Updating Solar Systems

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

# Planets (Channels)

## Creating Planets

- As an authorized user, I would like to be able to create Planets within Solar Systems that I have created
  - When I am on the `/solar-systems/:id` page:
    - I would like to enter a name and description for my new Planet in a clearly laid out form
    - I would like the website to redirect me to my new Planet upon successful submission of the create Planet form
      - So that I can message other users that have joined the Solar System

## Viewing Planets

- As an authorized user, I would like to be able to view all of the Planets within a Solar System I have created or joined
  - When I am on any page within a Solar System:
    - I would like to be able to see a list of all the Planets a particular Solar System contains
    - I would like the website to redirect me to the `/planets/:id` page upon clicking on a Planet within a Solar System I have created or joined
      - So that I can message other users within Solar Systems I have created or joined

## Updating Planets

- As an unauthorized user, I would like to be able to edit Planets that I have created
  - When I am on the `/planets/:id/edit` page:
    - I would like to edit all details of my Planet via a clearly laid out form
    - I would like the website to update the edited details of my Planet upon successful submission of the edit Planet form
      - So that I can easily alter the details of Planets I have created

## Deleting Planets

- As an unauthorized user, I would like to be able to delete Planets that I have created
  - When I am on the `/planets/:id/edit` page:
    - I would like the website to render a confirmation upon clicking a `delete` button
    - I would like the website to delete my Planet upon clicking `yes` on the confirmation
      - So that I can delete my Planets only when I want to

# Live Chat

## Posting Messages

- As an authorized user, I would like to be able to post messages within Planets that I have created or joined
  - When I am on the `/planets/:id` page:
    - I would like to be able to enter a message in a clearly laid out text area
    - I would like my message to be posted in real-time upon successful submission of my message
      - So that I can chat with other users within the same Planet

## Viewing Messages

- As an authorized user, I would like to be able to view messages other users and I have posted
  - When I am on the `/planets/:id` page:
    - I would like to be able to see messages other users and I have posted and are posting in real-time
      - So that I can chat with other users within the same Planet

## Updating Messages

- As an authorized user, I would like to be able to edit messages that I have posted
  - When I am on the `/planets/:id` page:
    - I would like to edit the content of messages I have posted upon clicking an intuitive `edit` button
    - I would like the website to update the content of my message in real-time upon successful submission of the edit message form
      - So that I can easily alter the content of messages I have posted

## Deleting Messages

- As an authorized user, I would like to be able to delete messages that I have posted
  - When I am on the `/planets/:id` page:
    - I would like to delete messages that I have posted upon clicking an intuitive `delete` button
    - I would like the website to delete my message in real-time upon clicking a `delete` button
      - So that I can delete messages I have posted

# Direct Messaging

## Posting Direct Messages

- As an authorized user, I would like to be able to send direct messages to another user that I share a Solar System with
  - When I am on the `/direct-channels/:id` page:
    - I would like to be able to enter a direct message in a clearly laid out text area
    - I would like my direct message to be posted in real-time upon successful submission of my direct message
      - So that I can chat with a specific user in real-time

## Viewing Messages

- As an authorized user, I would like to be able to view direct messages another user and I have sent to one another
  - When I am on the `/direct-channels/:id` page:
    - I would like to be able to see direct messages another user and I have posted and are posting in real-time
      - So that I can chat with a specific user in real-time

## Updating Messages

- As an authorized user, I would like to be able to edit direct messages that I have posted
  - When I am on the `/direct-channels/:id` page:
    - I would like to edit the content of direct messages I have posted upon clicking an intuitive `edit` button
    - I would like the website to update the content of my direct message in real-time upon successful submission of the edit direct message form
      - So that I can easily alter the content of direct messages I have posted

## Deleting Messages

- As an authorized user, I would like to be able to delete direct messages that I have posted
  - When I am on the `/direct-channels/:id` page:
    - I would like to delete direct messages that I have posted upon clicking an intuitive `delete` button
    - I would like the website to delete my direct message in real-time upon clicking a `delete` button
      - So that I can delete direct messages I have posted