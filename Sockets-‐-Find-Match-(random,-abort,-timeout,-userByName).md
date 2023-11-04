EndGame Responses:
1. "You won!" - the game is over FE should shutdown the match canvas
3. "You lost!" - the game is over FE should shutdown the match canvas
2. "Opponent Disconnected, you won by 3-0" - the game is over as well in the FE the user should see an alert that the other user has left the game and that the remaining user has won the match 3-0 and the match canvas should be closed


To Find a random match partner, the user can join the matchmaking like this:

![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/f7181d65-a9f0-4f09-83d8-7b7abb691810)


If another user does the same, they are a match.

To abort waiting for an opponent the client needs to send this:

![Bildschirmfoto 2023-10-05 um 16 02 34](https://github.com/Gotr-byte/Transcendence/assets/83226395/d90947d9-abe7-41ef-a857-a0d689e41494)

and the event to listen to is this one:

![Bildschirmfoto 2023-10-05 um 16 09 06](https://github.com/Gotr-byte/Transcendence/assets/83226395/ea7f2e91-7557-4471-9470-8e6387865ec0)

check if the random matching timed out (empty answer, if not yet):
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/768af865-fadc-4e13-8c65-a4a16cc8d691)



Find a certain member by name, to ask for a match: (JSON Object with {"name": name, "game": gameType}
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/4d374e8e-2719-49a6-962b-889eba498793)


and get the following answers:

user was empty in request
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/abe95e1d-ad85-4587-8883-a36868d837e3)

user does not exist in Database
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/ee3e97e0-4861-4f87-8b5f-e1842e000e0e)

user known, but offline or in an other game already
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/d570fd75-757b-4170-aebd-4224b103cbb6)

user is known, online and available
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/87271bc5-7a48-4ed8-80fd-607ffe21ccf0)

Now the user will get a request event "GameRequest". It will have a json payload
in which the requester id, name, receiver id, name and a timestamp is sent
![image](https://github.com/Gotr-byte/Transcendence/assets/77735052/5fde7ae9-4fc0-41be-8ce2-e87cdcbae1bf)




