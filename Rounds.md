##Normal Usage
Bonyo is based on Rounds/Waves of enemies. During normal play, players will use the Round Control object to start Waves. They may only begin once all players are in the defined play area. This is to hide the enemy spawns and make sure no one is forgotten while they are looting. Once a round starts it will continue until all enemies are dead or all players are dead. Should a player die they will be docked points. Should all players die the round will end with a failure and the round will be set back by 2.

###Functions
    BONYO_fnc_startRound
    This function when called on the server will start the round as long as there is not an active round already
___
    BONYO_fnc_endRound
    This function when called on the server will end the round as long as there is an active round.
    It takes a boolean for a parameter which determines if the round was a success or not.