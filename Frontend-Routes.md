# Frontend Routes

### 
- `/`
   - `<Splash />`
       - `<NavBar />`    
- `/login`
   - `<LoginForm />`
- `/signup`
   - `<SignUpForm />`
- `/home`
   - `<UserHomePage />`
      - `<ServerNavBar />`
      - `<ConvoNavBar />`
      - `<StatusBar />`
- `/server/:id`
   - `<ServerPage />`
       - `<LocationBar />`
       - `<MessageLog />`
       - `<MessageForm />`
       - `<SubscribersList />`
       - `<StatusBar />`
   - `<ServerNavBar />`

- `/convo/:id`
   - `<ConvoPage />`
       - `<LocationBar />`
       - `<MessageLog />`
       - `<MessageForm />`
       - `<OtherParticipantDisplay />`
       - `<StatusBar />`
   - `<ServerNavBar />`
