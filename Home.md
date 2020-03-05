```python
import tensorforce as tsf
env = tsf.environments.Environment.create(environment="gym", level="CartPole-v0")
agent = tsf.agents.Agent.create(agent="dqn", memory=10000, environment=env)
runner = tsf.execution.Runner(agent=agent, environment=env)
runner.run(num_episodes=10, evaluation=True, save_best_agent=".")

INFO:tensorflow:Graph was finalized.
INFO:tensorflow:Running local_init_op.
INFO:tensorflow:Done running local_init_op.
Episodes:  10%|█         | 1/10 [00:00, reward=10.00, ts/ep=10, sec/ep=0.43, ms/ts=43.3, agent=99.3%]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-2-a4510e068563> in <module>
      3 agent = tsf.agents.Agent.create(agent="dqn", memory=10000, environment=env)
      4 runner = tsf.execution.Runner(agent=agent, environment=env)
----> 5 runner.run(num_episodes=10, evaluation=True, save_best_agent=".")

/opt/conda_qs/lib/python3.6/site-packages/tensorforce/execution/runner.py in run(self, num_episodes, num_timesteps, num_updates, batch_agent_calls, sync_timesteps, sync_episodes, num_sleep_secs, callback, callback_episode_frequency, callback_timestep_frequency, use_tqdm, mean_horizon, evaluation, save_best_agent, evaluation_callback)
    489                         else:
    490                             # Terminal
--> 491                             self.handle_terminal_evaluation()
    492 
    493                 else:

/opt/conda_qs/lib/python3.6/site-packages/tensorforce/execution/runner.py in handle_terminal_evaluation(self)
    686                 self.best_evaluation_score = evaluation_score
    687                 self.agent.save(
--> 688                     directory=self.save_best_agent, filename='best-model', append_timestep=False
    689                 )
    690         else:

TypeError: save() got an unexpected keyword argument 'append_timestep'
```