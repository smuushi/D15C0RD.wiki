# Description

- D15C0RD is a clone of [Discord](https://discord.gg) in style and functionality.
- Using websockets, backend/frontend interactions, and database management, D15C0RD is able to replicate Discord's user chat experience, server experience. 
- See below for more details on how D15C0RD was created using Ruby-On-Rails and React!

# Features List

## 1. High Level Planning and Hosting (0.5 days)
- Getting file structure set up and planning responsibilities of each part of the app. 
- Deployment to Render for a live available link to the app. 

## 2. Welcome/Splash Page and User Auth (4 days)
- The root site address will direct the users to an about page for the app as well as a link for user creation. 
- Users will be able to sign in, sign up, log out, and access the demo user's account. 
- The site will render different components and allow access based on sign-in status.
- A signed-in user will be able to view their "subscribed" servers list as well as any unread message notifications. 
- Additionally, a signed-in user will have access to the user interface where they can manage their accounts. Full account management and functionality will be done later, but at this stage, there should be a visible indicator for when the user is signed-in and an interface for them to log out. 

## 3. Server Subscriptions (4 days)
- A signed-in user can join different servers which will actively update their side-bar. 
- Check available servers.
- Create their own servers. 
- They can also leave servers.

## 3.5 Server Invites (..)
- A server owner can generate invites to send to other users to join the owner's server. 
- Live updating the members list as people join/create new server subscriptions through websocket infrastructure. 
- A server owner may also delete generated invites so they no longer grant access to the server. 

## 3.75 Server Management
- In addition to creating servers, users can:
  - delete their created servers
  - upload a server icon through AWS infrastructure
  - update the server names

## 4. Channel Management (..)
- A server owner can create or delete different channels in the server. 
- A server owner can update or add a channel description.
- A server participant/subscriber can view the channels in a server. 

## 5. Server Messaging with websockets (4 days)
- The user can post messages onto a server.
- They can also delete the messages they sent. 
- They can update the messages they sent. 
- They can read other messages that were sent by other users. 

## 6. Direct messaging to other users with websockets (4 days)
- Users can select others users to message them directly. 
- Direct messages will result in notifications for the receiving users.
- CRUD functionality for server messages will apply for these messages as well. 

## 7. Account Management (4 days)
- Users can edit their account info. 
- On the account management page, they can update their username, password, and avatar. 
- Users can also set a custom status that other can view if they click on their profile. 

## 8. Production Readme (2 days)
- The formal document walking through the features and technology of the app. 

# Bonus Features

## 8. Active Status (3 days)
- Users will be updated to other users based on whether or not they are signed in. 
- Signed-out users will be greyed out. 
 
## 9. Message Reactions (3 days)
- Users will be able to put reactions onto different messages. 
- View others reactions. 
- Delete their reactions. 

