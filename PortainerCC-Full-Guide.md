# Prerequisites

Make sure you installed Docker and your machine is SGX ready (with FLC).

In this tutorial i will use two confidential VMs (Standard DC2s v2 (2 vcpus, 8 GiB memory)) hosted at Microsoft Azure. [How to set up VM](https://learn.microsoft.com/en-us/azure/confidential-computing/quick-create-portal)

# Step by Step
## Start a Provisional Certification Caching Service (PCCS)
You will need on the PCCS running on all machines you are interacting with (Portainer.cc Host VM and Portainer.cc Agent VM).

First you need to register yourself at [Intel](https://api.portal.trustedservices.intel.com/provisioning-certification) and subscribe to retrieve your personal API Key.

After that you can start the PCCS as Docker Containers:

```
docker run -e APIKEY=<your-API-key> -p 8081:8081 --name pccs -d ghcr.io/edgelesssys/pccs
```

## Set up your Portainer.cc Server instance
Connect to your Server VM and start the Portainer.cc Server instance.

```
docker run -d -p 8000:8000 -p 9000:9000 -p 9443:9443 \
-v /var/run/docker.sock:/var/run/docker.sock:z \
-v /var/run/docker.sock:/var/run/alternative.sock:z \
-v /tmp:/tmp \
-v pccdata:/data \
--name portainerCC \
marcely0/pcc
```

Open https://<yourserver>:9443, trust the self signed certificate and set up a password / log in.

The first thing we need to do is so generate a signing key under PortainerCC->SGX Signing Keys.
Choose a name for your key. (We don't need to select/create any teams since we are the only user for now.)

After that we hit PortainerCC->Coordinator and create a new Coordinator Image with our generated signing key. This will take some time (approx. 5 minutes)


