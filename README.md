# From one server to four zones: a Python game on Amazon EFS

With help from AI, I built a Python terminal game on the root drive of one EC2 instance. I manually mounted Amazon EFS on that instance and copied the game into it, then used EFS to create redundancy across four Availability Zones. Then I field tested it: I stopped the original server and played the game from another zone.

**The result: losing one zone now takes out 25% of my servers instead of 100%, and the game stays playable, demonstrating the ability to mitigate a single point of failure.**

## What I did

1. **Started on one server.** The game lived on the root drive (EBS) of one instance in us-east-1a. If that server went down, the game went down with it.
2. **Manually mounted EFS on the original instance.** I collaborated with AI on the mount command, then added it to `/etc/fstab` so it mounts on every boot.
3. **Copied the game into EFS.** That put it on shared storage instead of only one server's drive.
4. **Added redundancy in four zones.** Instances in us-east-1a, 1b, 1c and 1d all mount the same EFS, so any of them can run the game.
5. **Field tested it.** I stopped the server in 1a and ran the game from 1d.
6. **Limited the damage.** With one server, a failure in us-east-1a meant 100% of my servers were down. With four, it's 1 out of 4, or 25%.

| | Before | After |
|---|---|---|
| Where the game lives | One instance's root drive | Shared EFS file system |
| Servers that can run it | 1 | 4 |
| Availability Zones | 1 | 4 |
| Servers lost if us-east-1a goes down | 100% | 25% |
| Can the game still be played? | No | Yes, from the other three zones |

## Setup

Everything is in one region, `us-east-1`.

| Instance | Zone | How EFS was mounted |
|---|---|---|
| Original game server | us-east-1a | Mounted manually over NFS, then automatic with `/etc/fstab` |
| Second | us-east-1b | Added on the EC2 launch screen |
| Third | us-east-1c | Mounted manually over NFS |
| Fourth | us-east-1d | Added on the EC2 launch screen |

- **Storage:** one EFS file system, mounted at `/mnt/efs/fs1` on every instance
- **Security group:** the EFS security group allows NFS (port 2049) only from the instances' security group
- **Address (optional):** an Elastic IP on the original server, so its public IP stays the same after a stop and start. The failover works without it.

## Steps

Replace `<EFS_ID>` with your own file system ID.

**1. Make the folder and mount EFS on the original server**

```bash
sudo mkdir -p /mnt/efs/fs1
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport <EFS_ID>.efs.us-east-1.amazonaws.com:/ /mnt/efs/fs1
```

**2. Check it**

```bash
df -h /mnt/efs/fs1
```

A size of `8.0E` means EFS is mounted.

**3. Copy the game from the root drive to EFS**

```bash
sudo cp -r ~/arcade /mnt/efs/fs1/
```

Every instance that mounts this EFS sees the same `arcade` folder, so the game only had to be copied in from one server.

**4. Mount it on every boot**

This line goes at the end of `/etc/fstab`:

```
<EFS_ID>.efs.us-east-1.amazonaws.com:/ /mnt/efs/fs1 nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev,nofail 0 0
```

`_netdev` waits for the network. `nofail` lets the server boot even if EFS can't be reached.

## Field test

1. Stopped the original server in us-east-1a. SSH to it timed out.
2. Connected to the instance in us-east-1d.
3. Ran the game from `/mnt/efs/fs1/arcade`. It worked.
4. Started the original server again. It came back on the same Elastic IP, and EFS mounted by itself.

I ran the test again to take these screenshots. IDs and IP addresses are blacked out.

**The original server (Main Instance, us-east-1a) is stopped. The other three are running.**

![EC2 instance list: Main Instance in us-east-1a is stopped, and arcade1b, arcade1c and arcade1d are running](1a-stopped.png)

**The original server can't be reached, but the game files are still there from another zone.** On the right, SSH to the original server times out. On the left, arcade1d has EFS mounted and shows the whole `arcade` folder.

![Right: SSH to the original server times out. Left: arcade1d lists the game files on EFS](1a-down-1d-working.png)

**The game running on arcade1d, in us-east-1d.**

<img src="game-running-1d.png" alt="Star Trail, a snake-style terminal game, running on arcade1d with a score of 10">

## Problems I ran into

| Problem | Cause | Fix |
|---|---|---|
| `mount point does not exist` | The folder had not been created | `sudo mkdir -p` first |
| `unknown filesystem type 'efs'` | The EFS mount helper was not installed | Used the standard NFS mount |
| EFS gone after a stop and start | A mount done by hand does not survive a restart | Added the line to `/etc/fstab` |

## Skills used

EC2, EFS, security groups, Elastic IP, Availability Zones, Linux, SSH
