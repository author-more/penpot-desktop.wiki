## Self-Hosting
Penpot Desktop supports accessing custom instances of Penpot, you can run Penpot on your own server or computer and connect to it using Penpot Desktop.

To self-host Penpot, follow the [official self-hosting instructions](https://penpot.app/self-host). Once your own Penpot instance is up and running, connect to it using Penpot Desktop by entering the server URL in the application's settings.

### Connecting Penpot Desktop to a custom Penpot instance
1. Set up a new Penpot instance following the [official self-hosting instructions](https://penpot.app/self-host).
1. Note the server URL of your Penpot instance e.g. `http://localhost:9001/` (the default port in the official self-host Docker configuration).
1. Open Penpot Desktop and go to `Settings` (the gear icon in the top left corner).
1. Enter the server URL in the `Instance` field and click `Save`.
1. Penpot Desktop will close the old tabs and connect to the newly configured Penpot instance.
<div align="center"><img width="1095" alt="Penpot Desktop with Settings open and Instance set to http://localhost:9001/" src="https://github.com/user-attachments/assets/41346111-21f7-49e9-998d-a6ecb66c151a"></div>
