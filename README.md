# Shared storage across four AWS zones, with a failover test

I put a Python terminal game on Amazon EFS, connected four EC2 instances in four Availability Zones to it, then stopped the original server to see if the game would still run. It did.

## Setup

Everything is in one region, `us-east-1`.

| Instance | Zone | How EFS was mounted |
|---|---|---|
| Original game server | us-east-1a | Typed the NFS mount command, then automatic with `/etc/fstab` |
| Second | us-east-1b | Added on the EC2 launch screen |
| Third | us-east-1c | Typed the NFS mount command |
| Fourth | us-east-1d | Added on the EC2 launch screen |

- **Storage:** one EFS file system, mounted at `/mnt/efs/fs1` on every instance
- **Security group:** the EFS security group allows NFS (port 2049) only from the instances' security group
- **Address:** an Elastic IP on the original server, so its public IP stays the same after a stop and start

## Steps

Replace `<EFS_ID>` with your own file system ID.

**1. Make the folder and mount EFS**

```bash
sudo mkdir -p /mnt/efs/fs1
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport <EFS_ID>.efs.us-east-1.amazonaws.com:/ /mnt/efs/fs1
```

**2. Check it**

```bash
df -h /mnt/efs/fs1
```

A size of `8.0E` means EFS is mounted.

**3. Copy the game in**

```bash
sudo cp -r ~/arcade /mnt/efs/fs1/
```

The folder then showed up on the instances in the other zones, with nothing copied to them.

**4. Mount it on every boot**

This line goes at the end of `/etc/fstab`:

```
<EFS_ID>.efs.us-east-1.amazonaws.com:/ /mnt/efs/fs1 nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev,nofail 0 0
```

`_netdev` waits for the network. `nofail` lets the server boot even if EFS can't be reached.

## Failover test

1. Stopped the original server in us-east-1a. SSH to it timed out.
2. Connected to the instance in us-east-1d.
3. Ran the game from `/mnt/efs/fs1/arcade`. It worked.
4. Started the original server again. It came back on the same Elastic IP, and EFS mounted by itself.

## Problems I ran into

| Problem | Cause | Fix |
|---|---|---|
| `mount point does not exist` | The folder had not been created | `sudo mkdir -p` first |
| `unknown filesystem type 'efs'` | The EFS mount helper was not installed | Used the standard NFS mount |
| EFS gone after a stop and start | A mount done by hand does not survive a restart | Added the line to `/etc/fstab` |

## Limits, and what I would do next

- Switching servers was manual: I connected to the other instance myself. For a web app, a load balancer could send users to a healthy server automatically.
- This covers losing one zone, not the whole region. EFS replication could keep a copy in a second region.
- The NFS mount does not encrypt traffic. The EFS mount helper with TLS would.

## Skills used

EC2, EFS, security groups, Elastic IP, Availability Zones, Linux, SSH
