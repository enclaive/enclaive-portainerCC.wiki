# Prerequisites

Make sure you installed Docker and your machine is SGX ready.

This guide will start from a running Gramine Application.

I will use the SGX-ready MariaDB provided by [enclaive](https://github.com/enclaive/enclaive-docker-mariadb-sgx) as a starting point.

# Step 1: Edit the gramine manifest

At first we need to update the Gramine manifest to make use of the [MarbleRun Coordinator](https://docs.edgeless.systems/marblerun/).

We need to change the loader entrypoint to the premain executable which is provided by MarbleRun.

```
libos.entrypoint = "/premain/premain-libos"
```

Then we will use the argv0_override to point to our "old" entrypoint.

```
loader.argv0_override = "/app/launcher"
```

We will remove the other argv parameter since it will be passed by the coordinator later and add some more needed parameter, which used to pass env vars.

```
loader.env.EDG_MARBLE_TYPE = { passthrough = true }
loader.env.EDG_MARBLE_COORDINATOR_ADDR = { passthrough = true }
loader.env.EDG_MARBLE_UUID_FILE = { passthrough = true }
loader.env.EDG_MARBLE_DNS_NAMES = { passthrough = true }
```

After that we need to add the premain to our fs.mounts.
I will move the var/lib/mysql:data mapping also and place my later used key name (and remove insecure encryption keys form the manifest).

```
fs.mounts = [
    ...
    #premain libos
    { path = "/premain",          uri = "file:/premain" },

    #volumes
    { path = "/var/lib/mysql",    uri = "file:/data", type = "encrypted", key_name = "redis_data" },
]
```

It is also important to use dcap attestation and provide a svn and prodid.

```
sgx.remote_attestation = "dcap"
sgx.isvprodid = 13
sgx.isvsvn    = 1
```

In the trusted files section we need to declare the premain.

```
sgx.trusted_files = [
    ...
    "file:/premain/premain-libos",
]
```

We also need to allow some files to resolve networking and uuid. (allowed files can be a security issue)

```
sgx.allowed_files = [
  "file:/etc/ethers",
  "file:/etc/hosts",
  "file:/etc/localtime",
  "file:/etc/resolv.conf",
  "file:/etc/host.conf",

  # MARBLERUN: allow the marble's uuid file
  "file:uuid"
]
```

Our Gramine manifest is ready. You can check out mine [here](https://github.com/enclaive/enclaive-docker-mariadb-sgx/blob/portainercc-ready/mariadb.manifest.template).

