Penpot Desktop supports accessing custom instances of Penpot, you can run Penpot on your own server or computer and connect to it using Penpot Desktop.

## Manual Setup

To self-host Penpot, follow the [official self-hosting instructions](https://penpot.app/self-host). Once your own Penpot instance is up and running, connect to it using Penpot Desktop by entering the server URL in the application's settings.

### Connecting Penpot Desktop to a custom Penpot instance
1. Set up a new Penpot instance following the [official self-hosting instructions](https://penpot.app/self-host).
1. Note the server URL of your Penpot instance e.g. `http://localhost:9001/` (the default port in the official self-host Docker configuration).
1. Open Penpot Desktop and go to "Settings" (the gear icon in the top left corner).
1. Click "Add instance." A new default instance will appear in the list of instances above, labelled `Official`, along with the address of the official Penpot SaaS instance.
1. Click on the label `Official` and change the name of the instance (e.g., `Local`).
1. Click on the address `https://design.penpot.app` and change it to the address of your instance from the previous step.
1. Close the "Settings".
1. Open the context menu of the "Add tab" button (by right-clicking).
1. Click the optioned labelled like the newly added instance. A new tab with the local instance will open.

<div align="center"><img width="1512" alt="Penpot Desktop with settings open and one of the instances set to Local and http://localhost:9001/" src="https://github.com/user-attachments/assets/30d76381-fde9-487b-b3d1-0a7cf676b689"></div>

## Instance Creator

⚠️ This feature is **experimental**. For production-critical work, please use [the manual setup guide](https://github.com/author-more/penpot-desktop/wiki/Self%E2%80%90hosting/#manual-setup).

🛡️ The instance creator does not support sandboxing. For more information on the technical limitations and considerations, please refer to the related issue, [#143](https://github.com/author-more/penpot-desktop/issues/143).

The instance creator provides an automated setup for local Penpot installation, based on the official Docker method for self-hosting Penpot. After you submit a short form, with an instance label and your preferences regarding analytics, Penpot Desktop will set up a local instance of Penpot on your machine. Once the instance is up and running, you will see it available in the app, communicated through an in-app notification and reflected in the user interface.

### Creating a local Penpot instance with the instance creator

1. Open Penpot Desktop. 
1. Go to "Settings" by clicking the gear icon in the top left corner.
1. Open the instance creator by clicking the "Create local instance" button (with the magic wand icon).
1. Fill the installation form

    **Label**  
    A name assigned to the instance, used in Penpot Desktop as an easy-to-consume identifier. You can change this label later in the settings.

    **Enable instance telemetry**  
    Controls the instance's telemetry. 

    Described in the official configuration file:  
    > [“Telemetry. When enabled, a periodical process will send anonymous data about this instance. Telemetry data will enable us to learn how the application is used, based on real scenarios. If you want to help us, please leave it enabled. You can audit what data we send with the code available on Github."](https://github.com/penpot/penpot/blob/c2b13a6d5d89c05a5c0807f8f458923716a899d8/docker/images/docker-compose.yaml#L171-L174)

    **Advanced options**

    **Enable elevated access**  
    When enabled, Docker commands will run as super user, with elevated privileges. The system will prompt you to allow these actions.

1. Click "Create" and submit the form.

   The process may take anywhere from a few seconds to a few minutes, depending on the availability of Docker images, your internet connection (for downloading images), and your computer's performance.

<div align="center"><img width="1512" alt="Penpot Desktop with the instance creator dialog open. Instance creator features a form with label input, enable instance telemetry checkbox, and closed advanced options panel. The creator has two button, create and close." src="https://github.com/user-attachments/assets/2294e079-5276-4da3-8e34-3c1136ff984b" /></div>
