# Amazon EBS: Persistent Storage, Snapshots, and Recovery

**Phase:** 2 (Cloud Bootcamp) | **Tools:** EC2, EBS (gp3), lsblk, parted, mkfs.ext4, blkid, mount, /etc/fstab | **OS:** Amazon Linux 2023

This project covers three bootcamp labs: attaching and partitioning a volume, formatting and persisting a volume, and backing up and restoring data with snapshots.

## Business Scenario
An application is running out of space, or its data needs to live separately from the operating system so it survives if the server is replaced. This project adds a new EBS volume to a running EC2 instance, prepares it for use, secures it, and makes it mount automatically after every reboot. It then backs the volume up with a snapshot and proves the data can be recovered into a brand new volume.

## Architecture

```mermaid
flowchart LR
    V["EBS volume<br/>1 GiB gp3<br/>us-east-1a"] -->|attach as /dev/sdf| I["EC2 instance<br/>Amazon Linux 2023<br/>us-east-1a"]
    I --> D["Linux sees /dev/nvme1n1"]
    D --> P["Partition<br/>/dev/nvme1n1p1"]
    P --> F["ext4 filesystem<br/>label data_vol"]
    F --> M["Mounted at /mnt/data<br/>owner ec2-user, 750"]
    M --> T["/etc/fstab entry by UUID<br/>mounts on every boot"]
```

## What I Built
- Created a 1 GiB gp3 EBS volume in the same Availability Zone as my instance (us-east-1a) and attached it as `/dev/sdf`
- Identified the new disk inside Linux with `lsblk` (it appears as `/dev/nvme1n1` on Nitro instances)
- Created a GPT partition table and one partition using the whole disk
- Formatted the partition with ext4 and labeled it `data_vol`
- Mounted it at `/mnt/data` and gave ownership to `ec2-user` with `750` permissions
- Added an `/etc/fstab` entry by UUID with `nofail` so it mounts automatically and never blocks boot

## Key Commands

```bash
# Find the new 1G disk
lsblk

# Partition
DEV=/dev/nvme1n1
sudo parted -s $DEV mklabel gpt
sudo parted -s $DEV mkpart primary 0% 100%

# Format (NVMe partitions end in p1, not 1)
PART=/dev/nvme1n1p1
sudo mkfs.ext4 -L data_vol $PART
sudo blkid $PART

# Mount and secure
sudo mkdir -p /mnt/data
sudo mount $PART /mnt/data
sudo chown ec2-user:ec2-user /mnt/data
sudo chmod 750 /mnt/data

# Make it persistent (back up fstab first)
sudo cp /etc/fstab /etc/fstab.bak
echo "UUID=<partition-uuid> /mnt/data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab

# Test fstab safely before any reboot
sudo umount /mnt/data
sudo mount -a
df -h /mnt/data
```

| Choice | Why |
|---|---|
| Same Availability Zone | An EBS volume can only attach to an instance in its own AZ |
| GPT partition | Standard partition table that tools expect, even with one partition |
| Mount by UUID, not `/dev/nvme1n1p1` | Device names can change between boots, the UUID never does |
| `nofail` | If the volume is ever missing, the server still boots |
| `chmod 750` | Owner can read and write, group can read, everyone else has no access (least privilege) |
| `mount -a` before reboot | Tests the fstab entry without risking a failed boot |

## Verification

| Test | How | Result |
|---|---|---|
| Volume attached | `lsblk` after attaching | New `nvme1n1` disk at 1G |
| Partition created | `lsblk` after `parted` | `nvme1n1p1` under `nvme1n1` |
| Filesystem created | `sudo blkid /dev/nvme1n1p1` | `TYPE="ext4"`, `LABEL="data_vol"`, UUID shown |
| fstab entry is valid | `cat /etc/fstab`, then `umount` and `mount -a` | No errors, single correct entry |
| Volume mounted | `df -h /mnt/data` | `/dev/nvme1n1p1` 988M mounted on `/mnt/data` |

## Lab 2: Formatting the Whole Device (No Partition)

The second lab skipped the partition step and created the filesystem directly on the device. Both approaches work. A partition table is the more common convention, while formatting the whole device is simpler and easier to resize later.

```bash
lsblk -f                                  # find the new 1G disk with no FSTYPE
sudo mkfs -t ext4 /dev/nvme1n1            # filesystem on the whole device
sudo mkdir -p /mnt/data
sudo mount /dev/nvme1n1 /mnt/data

sudo cp /etc/fstab /etc/fstab.bak
echo "UUID=<volume-uuid> /mnt/data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo umount /mnt/data && sudo mount -a && df -h /mnt/data
```

| Test | Result |
|---|---|
| `cat /etc/fstab` | One correct entry for the volume |
| `umount`, then `mount -a` | No errors |
| `df -h /mnt/data` | `/dev/nvme1n1` 974M mounted on `/mnt/data` |

## Lab 3: Snapshots and Volume Recovery

A snapshot is a point-in-time backup of an EBS volume, stored by AWS separately from the volume. A new volume created from a snapshot starts with exactly the data the original had at that moment.

```mermaid
flowchart LR
    A["Original volume<br/>/mnt/data<br/>snapshot-test.txt"] -->|Create snapshot| S["lab3-snapshot<br/>Completed"]
    S -->|Create volume from snapshot| B["Restored volume<br/>same AZ"]
    B -->|attach as /dev/sdg| I["EC2 instance"]
    I --> R["Mounted at /mnt/restore<br/>no mkfs"]
```

**1. Write test data and flush it to disk**
```bash
echo "Snapshot test created $(date)" | sudo tee /mnt/data/snapshot-test.txt
sync
```

**2. Snapshot (console):** Volumes > select the volume > Actions > Create snapshot, then wait for the status to reach **Completed**.

**3. Restore (console):** Snapshots > select the snapshot > Actions > Create volume from snapshot, in the instance's Availability Zone. Attach it to the instance as `/dev/sdg`.

**4. Mount without formatting and verify**
```bash
lsblk                                     # restored volume appears as nvme2n1
sudo mkdir -p /mnt/restore
sudo mount /dev/nvme2n1 /mnt/restore      # no mkfs: that would erase the restored data
cat /mnt/restore/snapshot-test.txt
```

| Test | Result |
|---|---|
| Snapshot status | Completed |
| `lsblk` | Restored volume visible as `nvme2n1` (1G) |
| `cat /mnt/restore/snapshot-test.txt` | `Snapshot test created Tue Dec 1 07:11:12 UTC 2026`, identical to the original |

**Key points**
- `sync` before the snapshot makes sure the file is fully written to the volume, not still sitting in memory.
- Never run `mkfs` on a restored volume. The filesystem and data are already there.
- The restored volume is an exact copy, so it has the **same UUID** as the original. I mounted it by device name and did not add it to `/etc/fstab`, which avoids two entries matching the same UUID.
- "Create volume from snapshot" stays greyed out until the snapshot finishes, and the new volume must be in the same AZ as the instance it attaches to.

## Challenges and How I Solved Them

| Problem | Cause | Fix |
|---|---|---|
| My instance did not appear in the Attach volume list | The volume and instance were in different Availability Zones | Created the volume in the instance's AZ |
| The lab's `PART=${DEV}1` pointed to a device that does not exist | On NVMe disks the partition is `nvme1n1p1`, so `${DEV}1` becomes `nvme1n11` | Set `PART=/dev/nvme1n1p1` directly |
| `mount -a` failed with "bad option" | A typo while adding the fstab entry saved an invalid mount option | Restored `/etc/fstab.bak`, re-added the entry, and re-tested before rebooting |
| "Create volume from snapshot" was greyed out | The snapshot was still Pending | Waited for the status to reach Completed |

The fstab typo is why the backup and the `mount -a` test matter: the mistake was caught and fixed safely instead of showing up on the next reboot.

## What I Learned
- EBS volumes are independent from instances, so data survives if an instance is replaced
- The AWS device name (`/dev/sdf`) and the Linux device name (`/dev/nvme1n1`) can differ, so always confirm with `lsblk` before formatting
- The order to make raw storage usable: attach, partition, format, mount, persist
- Linux attaches disks to folders (mount points) instead of drive letters
- `/etc/fstab` controls what mounts at boot, and one bad line can cause problems, so back it up and test it
- Snapshots are point-in-time backups, and restoring one creates a new volume rather than overwriting the original
- A restored volume is an exact copy, including its UUID, so mount it without formatting and keep it out of fstab unless it replaces the original

## Business Value
Separating application data from the operating system disk is standard practice: the OS can be rebuilt without touching data, and storage can grow independently. Snapshots are the foundation of backup and disaster recovery on AWS: if data is deleted or corrupted, a volume can be restored to a known good point in minutes. As a project manager, this explains why storage changes need AZ planning, a change window, and a tested rollback step like the fstab backup.

## Next Iteration
- Automate daily snapshots with Amazon Data Lifecycle Manager and a retention policy
- Copy a snapshot to another region for disaster recovery
- Grow the volume online and extend the filesystem with `growpart` and `resize2fs`
- Format a second volume with XFS and compare
- Automate the whole setup with a user data script or Terraform
