## Extra models - [`3DGEMS`](https://data.nvision2.eecs.yorku.ca/3DGEMS/)


## Error connecting to Gazebo model database

There may be some issues with Gazebo 9.0.0 on Ubuntu **18**. If you see this kind of output in the gazebo console:

```console
[Msg] Connected to gazebo master @ http://127.0.0.1:11345
[Msg] Publicized address: 192.168.1.101
[Msg] Publicized address: 192.168.1.101
[Wrn] [Event.cc:61] Warning: Deleting a connection right after creation. Make sure to save the ConnectionPtr from a Connect call
[Wrn] [ModelDatabase.cc:340] Getting models from[http://gazebosim.org/models/]. This may take a few seconds.
[Err] [ModelDatabase.cc:390] Unable to parse model.config for model[http://gazebosim.org/models/bin_4_dropping_task]
[Err] [ModelDatabase.cc:390] Unable to parse model.config for model[http://gazebosim.org/models/bin_4_dropping_task]
```

check [`gazebo#2934`](https://github.com/osrf/gazebo/issues/2934) issue page for a workaround.

In a nutshell:

1. Clone `gazebo_models` from `osrf`:

  ```sh
  cd ~/.gazebo
  git clone https://github.com/osrf/gazebo_models models_gazebo/
  ```

2. Modify Gazebo paths setup:

  ```bash
  sudo gedit /usr/share/gazebo-9/setup.sh
  ``` 

  Change `GAZEBO_MODEL_DATABASE_URI` env variable to:

  ```text
  export GAZEBO_MODEL_DATABASE_URI="" # http://gazebosim.org/models
  ```

  Extend model directories by changing:

  ```text
  export GAZEBO_MODEL_PATH=/usr/share/gazebo-9/models:~/.gazebo/models_gazebo/:${GAZEBO_MODEL_PATH}
  ```
