The following shows the installation of a Gramine MariaDB instance with remote attestation and secret provisioning from the installation of Portainer to the deployment of the container. The environment in which MariaDB is installed is an Azure Confidential VM. This flow was tested in Firefox. In Chrome, some requests may abort.

## Step 1: Azure-VM
First, an Azure Confidential VM must be created. To do this, click on Create Resource -> Virtual Machine under Services in the Azure home screen. The default settings can be left as they are, but a Confidential VM must be selected under Size. To do this, click on "See all sizes" and add a filter via "Add Filter", selecting Type -> Confidential. Now only virtual machines from the DC series should show up. From these you then select a suitable one (at least 8GB memory).

![image7](https://user-images.githubusercontent.com/43098560/206503598-2b9af84a-2cb3-4bdb-baae-5325c3fdf7af.png)

Now the VM can be created. Once this has been done, the next step is to open the port for the Portainer agent. To do this, click on "Networking" in the overview window of the VM on the left side. Here new firewall rules can be created. After clicking on "Add inbound port rule", a new port can now be released. Under "Destination Port Ranges" 9001 must be specified and under "Protocol" TCP.

![image9](https://user-images.githubusercontent.com/43098560/206504004-d50a9e02-3b85-4928-8486-35fdde7cf758.png)

## Step 2: Docker and SGX
If the port is enabled, you connect to the VM via SSH. To prepare the VM for PortainerCC and remote attestation, [Docker](https://docs.docker.com/desktop/install/linux-install/) and [Intel-SGX including DCAP](https://download.01.org/intel-sgx/latest/dcap-latest/linux/docs/Intel_SGX_SW_Installation_Guide_for_Linux.pdf) must be installed. 

Furthermore, a Provisional Certification Caching Service (PCCS) is needed so that the coordinator can retrieve PCK certificates for remote attestation. The PCCS requires an [API key for Intel's Provisioning Certificate Service (PCS) API](https://api.portal.trustedservices.intel.com/provisioning-certification). The PCCS can be [started as a Docker container](https://docs.edgeless.systems/ego/reference/attest#set-up-the-pccs) by specifying the PCS API key.

Both Docker, Intel-SGX including DCAP and PCCS must also be installed in the local environment.

