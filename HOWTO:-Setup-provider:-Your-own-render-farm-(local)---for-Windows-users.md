This page is for the Windows users, who wants to easily setup the Local render farm using
BlendNet. It is quite verbose and should be useful for the one who never touched console
commands, so read it carefully and follow the steps precisely to make sure it will work.

In case you stuck somewhere - please contact us to get the help:
* Gitter chat: https://gitter.im/state-of-the-art/BlendNet
* Email: blendnet@state-of-the-art.io
* Facebook page: https://www.facebook.com/stateoftheartio

## Overview

Ok, let's imagine you have a simple setup:
* **Client Computer** - you regular notebook with installed Windows for example
* **Worker Computer** - some big workstation or just another available Windows machine

Those machines are in the same network (router WiFi) and you know their IP addresses (if you
don't know - check "[how to find computer IP address in Windows](https://support.microsoft.com/en-us/help/4026518/windows-10-find-your-ip-address)").

So you will find something like (the numbers could be different for your setup):
* **Client Computer:** 192.168.0.7
* **Worker Computer:** 192.168.0.8

## BlendNet structure

Ok, when you get your environment - you need to understand the structure of the BlendNet to
easily find why it's working this way.

![Small execution process diagram](doc/small-execution-diagram-0-3.svg)

On the high level BlendNet contains 3 components:
* BlendNet Addon - UI to interact with the user, send workloads to the Manager and receive
the data from the Manager.
* BlendNet Manager - controls the Agents and making sure the workloads are processed well.
* BlendNet Agent - workhorse which receives the workloads and performing rendering itself.

All those components are stored in the addon distributive, so if you download BlendNet - it
already have everything you need to run your own render farm.

In this example will use the **Client Computer** both as BlendNet Addon & BlendNet Manager
and the **Worker Computer** as the BlendNet Agent one. But overall you can run those
components on a different machines.

## Setup process

Ok, let's go into the setup process itself: we will prepare a common folder to run Manager
or Agent to just copy/paste it on the target computer and run a simple script to setup it.

### 1. Download the required components

First of all - let's download the distributives we need to run the Manager or Agent:
* [Blender](https://www.blender.org/download/) - choose the version (better to use the same
version as you planning to use on the Client) and make sure you downloading the "Portable
(.zip)" distributive.

   ![Download blender](doc/win/01_download_blender.jpg)
* [BlendNet](https://blendermarket.com/products/blendnet) - just download the ".zip"
distributive and you will be good.

   ![Download blendnet](doc/win/02_download_blendnet.jpg)

In addition you will need to setup the TLS certificates to ensure your data will be safe, so
download openssl distributive to generate those certificates:

* [OpenSSL](https://bintray.com/vszakats/generic/download_file?file_path=openssl-1.1.1g-win64-mingw.zip) -
this software will generate the proper certificates for us.

   ![Download openssl](doc/win/03_download_openssl.jpg)

### 2. Prepare the folder

Now let's prepare the folder structure of our setup.

1. Create the basic folder - it will contain everything we need to run the Manager or Agent,
in my case I just use "Documents" folder since it's empty.
2. Create the "workspace" directory in the base folder - it will be used as current working
directory for Manager or Agent, because those components stores some work data (like cache)
in the dir where they was started.

   ![Create workspace folder](doc/win/04_create_workspace.jpg)
3. Create the "dist" directory - it will contain the unpacked distributives.

   ![Create dist folder](doc/win/05_create_dist.jpg)
4. Unpack the distributives we downloaded to the "dist" directory:
   * Blender - unpack & rename:

      ![Unpack blender](doc/win/06_unpack_blender.jpg)
   * BlendNet - unpack:

      ![Unpack blendnet](doc/win/07_unpack_blendnet.jpg)
   * OpenSSL - unpack & rename:

      ![Unpack openssl](doc/win/08_unpack_openssl.jpg)

### 3. Generate the certificate

TLS channel encryption is the fastest way to properly secure the data transfer, and it's not
hard to establish it - so BlendNet has no other way but to use this protection, because the
modern world demand it as a minimum - not encrypted communications are dead already.

To generate the required key & certificate just execute the next steps:

1. Open the Power Shell in the base directory - it allow to run the non-gui commands, which
requires some params.

   ![Open powershell](doc/win/09_open_powershell.jpg)
2. Copy and paste the command to the PowerShell input and press "Enter" keyboard key - and
you will see how OpenSSL command executes and creates the certs in the "workspace" directory:
   ```powershell
   .\dist\openssl\openssl.exe req -x509 -nodes -newkey rsa:4096 -keyout .\workspace\server.key -out .\workspace\server.crt -days 3650 -subj "/C=US/ST=N/L=N/O=N/OU=N/CN=blendet-service" -config .\dist\openssl\openssl.cnf
   ```

   ![Generate certificates](doc/win/10_generate_certs.jpg)
3. Copy the "server.crt" to "ca.crt" by copy-paste the command to PowerShell and press
"Enter" - we will use the same cert as the certification authority (CA) to validate the
services on Addon & Manager side.
   ```powershell
   cp .\workspace\server.crt .\workspace\ca.crt
   ```

   ![Copy CA](doc/win/11_copy_ca.jpg)

And if it's your first time of using the console - my congratulations! That's the way any
automation works till today, GUI is almost just a wrapper that makes your day-to-day life
harder :)

That was a simple setup, the certificates infrastructure could be much more complex and
secure, but if you new to this things you just need to know - that these key and certificate
we just created **should be kept in secret**. Just make sure they are not going somewhere
else, but to your controlled machines, otherwise the data you sending could be intercepted.

### 4. Prepare the run scripts

Ok, now to simplify our life we will create 2 simple scripts to easy run the Manager or
Agent services.

1. Create "manager-run.cmd" script - it will allow you to run Manager by double click on
the script file:

   ![Create manager-run.bat](doc/win/12_create_manager-run.jpg)
2. Create "agent-run.cmd" script - it will allow you to run Agent by double click on the
script file:

   ![Create agent-run.bat](doc/win/13_create_agent-run.jpg)
3. Remove the not needed text file - our bat scripts are ready and we no longer need it:

   ![Remove text file](doc/win/14_remove_text_file.jpg)

### 4. Pack the results

To make a golden archive - let's pack it and that will be easy to just transfer and unpack
to have the ready-to-run Manager or Agent. We will use it later to start-up the **Agent
Computer**.

![Remove text file](doc/win/15_pack_archive.jpg)

### 5. Run the Manager

BlendNet Manager is a service, so it needs to be started - since we will use the same **Client
Computer** machine for both Client and Manager - so you can just double-click on the "manager-run"
script and you will see that CMD was started. If you running it the first time - Windows firewall
will ask you to allow blender to listen on  and the Manager is initializaing:

![Run Manager service](doc/win/16_run_manager.jpg)

You can test it by opening your favorite browser (it's Firefox, right? ;) and enter the IP address
of your machine where the Manager is running (I'm testing from the same machine, so using
localhost "127.0.0.1"). You will see that the browser will scream about "potential security risk",
but we should not worry about that - because in this case browser just don't recognize our
certificate we just generated and it's fine. So find "continue" button and you will see the Manager
response:

![Test Manager service](doc/win/17_test_manager.jpg)

The service will ask for Login and Password - and they are "None" and "None" by default for both
Manager and Agent - not really secure, but if you're gping to the production setup - the services
could be configured via json files in the workspace directory, read about that here:
* [manager.json](../HOWTO:-Setup-provider:-Your-own-render-farm-(local)#advanced-1)
* [agent.json](../HOWTO:-Setup-provider:-Your-own-render-farm-(local)#advanced)

If you see quite the same response from the service - you're good.

**WARNING**: You need to take seriously any security risk - this case it's false-positive, but the
other ones could be really bad and you should avoid such sites.

### 6. Run the Agent

To run the Agent on **Worker Computer** you need to transfer the golden archive we prepared before
from the **Client Computer** via flash drive or over the network. Anyway copy the archive and
unpack it to some folder:

![Unpack Agent dist](doc/win/18_unpack_agent.jpg)

Next you need just to double-click on the "agent-run" script and the Agent will run quite the same
as Manager (but instead of 8443 it uses 9443 port by default):

![Run Agent service](doc/win/19_run_agent.jpg)

You can test the Agent the same way as Manager - just use **Worker Computer** IP and 9443 port.

### 5. Setup Addon and add Agent to the Manager

Now we need to tell the Manager about the started Agent to register and use it. But prior to that
BlendNet Addon should be setup properly. I'm expecting you already setup Blender to run BlendNet
Addon, if not - check the [documentation here](../HOWTO%3A-First-steps).

1. First of all you need to go to Blender `Preferences` and choose `Add-ons` tab. After that find
`blendnet` in the list of addons, open it and choose the Local provider:

   [[doc/win/20_properties-1.jpg|alt=Preferences - BlendNet Addon Local Provider]]
2. Set the Manager configuration as described above:
   * `Address` - IP or DN of the Manager, in our case it's "192.168.0.7"

      ![IP of the computer](doc/win/21_properties-2-ip.jpg)
   * `CA certificate` - we using simple self-signed certificate, so choose it

      ![CA configure](doc/win/22_properties-3-ca.jpg)
   * `Port` - will be used to establish the connection, default "8443" is fine in our case
   * `User` and `Password` - in our case it's Manager default "None" and "None" - if
      it's go fine, you will see that it will connect to the manager in a couple of
      seconds:

      ![Manager User and Password](doc/win/23_properties-4-userpass.jpg)
3. Set the Agent configurations - it will be used by default in the popup later:
   * `Port` - we used Agent defaults, so "9443" will be fine for us
   * `User` and `Password` - defaults for Agent is "None" and "None", so use them.

      ![Agent User and Password](doc/win/24_properties-5-userpass.jpg)
4. Close the preferences.
5. Now it's just an empty Manager, but we need the connected Agent, so scroll down and find
`Agents (0)` panel with `+` button:

   [[doc/win/25_agent_create_button.jpg|alt=Scene - BlendNet Addon Manager Agents UI]]
6. Right now there is no agents, so click to `+` button and put the required params into the popup:

   [[doc/win/26_agent_create_popup.jpg|alt=Scene - BlendNet Addon Agent popup]]
7. Click `Ok` button and shortly you will see that the agent was added to the list.
The same way you can add another Agent to the Manager.

   [[doc/win/27_agent_added.jpg|alt=Scene - BlendNet Addon Agent added]]

## Done

Now, if everything was setup correctly - you can open your project and click `Run Image Task` to
get the results of your hard work (please [check the general practices on the **First steps** page](HOWTO%3A-First-steps#general-step-by-step)
to get how to do that).

