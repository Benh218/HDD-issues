# HDD Issues — Troubleshooting Log

**Date:** 2026-06-15
**Machine:** Laptop with non-detected HDD

## Symptoms
- BIOS does not detect the hard drive
- Drive may or may not be spinning
- Error message: `Cannot read "P_20260615_104413.jpg" (this model does not support image input)` — this is an unrelated AI error, not the HDD issue

## Diagnosis Checklist

| Step | Done? | Notes |
|------|-------|-------|
| Reseat SATA/NVMe connector | | |
| Try different SATA port | | |
| Listen for clicking/spin-up | | |
| Test drive in another machine via USB adapter | | |
| Check BIOS SATA mode (AHCI vs IDE) | | Try swapping |
| Boot Strelec USB and check disk detection | | |
| Use DMDE for data recovery | | Included in Strelec |
| Clone with HDD Raw Copy Tool before any repair | | |

## Recovering Data

1. Boot **Strelec WinPE** from a separate USB
2. Open **Disk Management** (`diskmgmt.msc`) — check if the drive appears
3. Use `diskpart` -> `list disk` as a second check
4. If visible, use **DMDE** (on Strelec) — it can often read data the OS can't
5. **Clone the drive first** with HDD Raw Copy Tool — never run chkdsk or fix tools on a dying drive before cloning

## Notes

- If BIOS doesn't detect it AND it doesn't spin/click, the drive is likely dead
- If it clicks: heads are failed — only a professional recovery lab can help (very expensive)
- If it spins but isn't detected, the controller board may be fried — search for matching donor board on eBay

## Commands (for Linux recovery, if applicable)

```bash
# Check if kernel sees it
dmesg | grep -i sda
dmesg | grep -i nvme

# List block devices
lsblk
fdisk -l

# Smart info (if detected)
smartctl -a /dev/sda
```
