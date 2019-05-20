Launchbuddy provides you with an IAcc[] object. Each account of this array has its own so called client, which in the most cases is not started. Launching such a client will cause it to go through several states defined by Launchbuddy, which can be managed via the OnClientStatusChanged event raised by each client.

![](https://i.imgur.com/4oQWvJ5.png)