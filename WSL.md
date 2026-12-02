---
onenote-id: 48b5e88c-1597-4572-a657-f0d1b89c31fa:82
---
\# WSL Disk Space Recovery and VHD Compaction

\## 1. Locate the WSL VHD

\`\`\`powershell

Get-ChildItem 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss' |

Get-ItemProperty |

Select-Object DistributionName, BasePath

\`\`\`

The VHD is typically:

\`\`\`text

C:\Users\\<USER>\AppData\Local\wsl\\<GUID>\ext4.vhdx

\`\`\`

Ubuntu           C:\Users\A184094\AppData\Local\wsl\{47888fd5-9f20-4a91-91e3-54c3d6ad7789}

\---

\## 2. Find Where Space Is Used

\### Global overview

\`\`\`bash

du -sh /home/*

\`\`\`

\### Project overview

\`\`\`bash

du -xh ~/prj --max-depth=1 2>/dev/null | sort -h

\`\`\`

\### Drill into a large project

\`\`\`bash

du -xh ~/prj/officeqa --max-depth=2 2>/dev/null | sort -h | tail -50

\`\`\`

\### Find all virtual environments

\`\`\`bash

find ~/prj -type d -name .venv \

-exec du -sh {} \; 2>/dev/null | sort -h

\`\`\`

\### Find large files

\`\`\`bash

find ~/prj -type f -size +500M -exec ls -lh {} \;

\`\`\`

\### Find all data directories

\`\`\`bash

find ~/prj -type d -name data \

-exec du -sh {} \; 2>/dev/null | sort -h

\`\`\`

\---

\## 3. Biggest Offenders Found

\### Virtual environments

\`\`\`text

1.3G    ekg-atos/.venv

2.2G    financebench/.venv

2.2G    mmlongbench/.venv

2.3G    rfq_pricing/.venv

2.5G    officeqa/.venv

2.6G    genai-graph/.venv

3.2G    genai-tk/.venv

\--------------------------------

16.3G total

\`\`\`

\### OfficeQA

\`\`\`text

4.8G    officeqa/data

3.6G    officeqa/data/kv_store/cache_embeddings

976M    officeqa/data/kg

2.5G    officeqa/.venv

\`\`\`

The main culprit was:

\`\`\`text

officeqa/data/kv_store/cache_embeddings

\`\`\`

which occupied **3.6 GB** and was safely deleted because it can be regenerated.

\---

\## 4. Reclaim Space

\### Delete rebuildable embedding cache

\`\`\`bash

rm -rf ~/prj/officeqa/data/kv_store/cache_embeddings

\`\`\`

\### Remove unused virtual environments

Example:

\`\`\`bash

rm -rf ~/prj/financebench/.venv

rm -rf ~/prj/mmlongbench/.venv

rm -rf ~/prj/rfq_pricing/.venv

\`\`\`

Recreate later with:

\`\`\`bash

uv sync

\`\`\`

or

\`\`\`bash

uv pip install -r requirements.txt

\`\`\`

\### Clean UV cache

\`\`\`bash

rm -rf ~/.cache/uv/*

\`\`\`

\### Clean pip cache

\`\`\`bash

rm -rf ~/.cache/pip/*

\`\`\`

\### Clean apt cache

\`\`\`bash

sudo apt clean

\`\`\`

\---

\## 5. Reclaim Deleted Blocks Inside Linux

After deleting files:

\`\`\`bash

sudo fstrim -av

\`\`\`

This step is essential. Without it, WSL cannot efficiently shrink the VHD.

\---

\## 6. Verify WSL Status

Shutdown WSL:

\`\`\`powershell

wsl --shutdown

\`\`\`

Verify:

\`\`\`powershell

wsl -l -v

\`\`\`

Expected:

\`\`\`text

NAME      STATE    VERSION

Ubuntu    Stopped  2

\`\`\`

\---

\## 7. Compact the VHD

\### Modern WSL (recommended)

\`\`\`powershell

wsl --manage Ubuntu --compact

\`\`\`

Expected:

\`\`\`text

Compaction in progress, this may take a few minutes.

The operation completed successfully.

\`\`\`

\### Legacy method (DiskPart)

\`\`\`powershell

diskpart

\`\`\`

\`\`\`text

select vdisk file="C:\Users\\<USER>\AppData\Local\wsl\\<GUID>\ext4.vhdx"

attach vdisk readonly

compact vdisk

detach vdisk

\`\`\`

\---

\## 8. Export/Rebuild Strategy (If Compaction Is Not Enough)

Export:

\`\`\`powershell

wsl --export Ubuntu D:\ubuntu.tar

\`\`\`

Unregister:

\`\`\`powershell

wsl --unregister Ubuntu

\`\`\`

Re-import:

\`\`\`powershell

wsl --import Ubuntu C:\Users\\<USER>\AppData\Local\wsl\Ubuntu D:\ubuntu.tar --version 2

\`\`\`

This recreates a fresh, compact VHD.

\---

\## 9. Check Free Space on Windows

\`\`\`powershell

fsutil volume diskfree C:

\`\`\`

Example result after cleanup:

\`\`\`text

Free space: 789.5 GB

Used space: 157.7 GB

\`\`\`

\---

\## Handy Commands

\### Largest directories in projects

\`\`\`bash

du -xh ~/prj --max-depth=2 2>/dev/null | sort -h | tail -50

\`\`\`

\### All virtual environments

\`\`\`bash

find ~/prj -type d -name .venv \

-exec du -sh {} \; | sort -h

\`\`\`

\### Largest files

\`\`\`bash

find ~/prj -type f -size +500M -exec ls -lh {} \;

\`\`\`

\### Current filesystem usage

\`\`\`bash

df -h /

\`\`\`

\### Trim deleted blocks

\`\`\`bash

sudo fstrim -av

\`\`\`

\### Compact WSL

\`\`\`powershell

wsl --shutdown

wsl --manage Ubuntu --compact

====  Sandbox problem

docker ps -a

docker system df

sudo du -sh /var/lib/containerd

docker ps -a | grep Exited

sudo du -xhd1 /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots \ | sort -h |  tail -20

\# Powershell

Get-Item "C:\Users\A184094\AppData\Local\wsl\{47888fd5-9f20-4a91-91e3-54c3d6ad7789}\ext4.vhdx" |

Select @{N='SizeGB';E={\[math\\]::Round($_.Length/1GB,1)}}

-=====  Wireguard routing

\# Connect

sudo wg-quick up wg0

\# Verify

sudo wg

curl https://api.ipify.org ; echo

\# Disconnect

sudo wg-quick down wg0

\# Route only some IP: # in /etc/wireguard/wg0.conf :

AllowedIPs = 10.8.0.0/24,203.0.113.10/32