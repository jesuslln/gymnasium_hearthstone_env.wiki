# Action Space
In Hearthstone there are many possible ways to interact with the game. At every given moment some of these actions are possible or not. For example, when you don’t have mana to play a card that action won’t be possible.
 In this env there are around 900 actions, but the full action space is not fully implemented yet. In this section we will talk about the implementations.
## 1 Action
This is basically a random agent. It takes the set possibles actions at every step and choose randomly between those actions.
This agent does not learn because there is only one unique interaction with the environment. There are other simple ways to develop a random agent without a DQN, but this will do the work for testing.

## 6 Actions
This agent takes all the possible actions and splits them in 6 different groups.  Those groups are the following:
-	Choice (i.e. Mulligan) – 0 
-	Play a card – 1 
-	Hero power – 2 
-	Minion attack – 3 
-	Hero attack – 4 
-	End turn – 5 

This agent chooses a set. Then the environment executes a random action from that set. 

## Around 900 actions
This action space is still in development. But with this action space there will be an action that will be mapped with every way to interact with the environment.

You can find an approximate way of how it will look like [here](https://github.com/jesuslln/gymnasium_hearthstone_env/blob/main/runs/action_space_description.txt).

# Observation Space
The observation space is also quite big. It is a python dictionary with around 360 keys. Each of these keys is a discrete action space. To make a sum up it contains the following:
-	Health, armour, and mana.
-	Number of minions in field, cards in hand and secrets.
-	Id of the visible cards.
-	Buffs and stats of the cards.
-	Whether the minions and the hero can attack.

Link to the Observation Space [here](https://github.com/jesuslln/gymnasium_hearthstone_env/blob/main/runs/obs_space_description.txt).
