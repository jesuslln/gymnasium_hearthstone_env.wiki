# Arguments
In this page you will find all the possible arguments that can be used at the moment. And a brief example on how to use them.

## action_type
-	random
-	type

Here you can choose the type of action space you want to use. Further explanation in action & obserpation space [page](https://github.com/jesuslln/gymnasium_hearthstone_env/wiki/Observation-&-Action-space).
## reward_mode
-	simple
-	penalize
-	incentive
-	complex

The simple reward is (Wins +1, Ties 0, Losses -1). 
Then when using type method, at each step, Agent's action can be legal (They can be done) or ilegal (They can't) (penalize -0.1 when ilegal action, incentive +0.1 when legal action). Complex uses both penalize and incentive.
## opponent_model
-	random
-	path to dqn model (without .zip)

This argument is useful to train your model against one created before.
## decks
-	classic 
-	random

Whether you want to use random decks or pre establish classic decks. (Classic decks have some kind of strategy more appropiate for each).
## seed
-	Int

Choose a specific seed.
## Examples
This code will run 100,000 steps of the DQN algorithm using the “type” action space and classic decks. At the end we save the model.


`Steps = 100000`
`env = gym.make('Hearthstone-v1', action_type = "type", reward_mode = "simple", decks = "classic")`

`model = DQN("MultiInputPolicy", env, batch_size = 1, verbose=1)`
`model.learn(total_timesteps=steps,  log_interval=4)`


`env.display_stats()`

`model.save("dqn_type_100k")`
`env.close()`

 
Now we can train our model against the model we trained before. We can do this just by changing the environment and this time we also use a different reward argument. 


`env = gym.make('Hearthstone-v1', action_type = "type", reward_mode = "complex", decks = "classic", opponent_model = "dqn_type_100k")`


When training different models you should also save them with different names.
