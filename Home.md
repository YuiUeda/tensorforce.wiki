memo:

TypeError                                 Traceback (most recent call last)
<ipython-input-18-98db34bacd49> in <module>
      1 runner.run(num_episodes=1000, save_best_agent="./agent", evaluation=True, 
----> 2            evaluation_callback=evaluation_callback)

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

