# Lenovo M900 Tiny BIOS Update for Kaby Lake CPU Support

## Forest of Trees Analysis

This document provides a comprehensive, hierarchical breakdown of the BIOS update procedure for upgrading a Lenovo ThinkCentre M900 Tiny from a Skylake CPU (i3-6100T) to a Kaby Lake CPU (i5-7500T).

---

## 🌲 TREE 1: SYSTEM CONTEXT & PREREQUISITES

### 1.1 Hardware Identification
```
ThinkCentre M900 Tiny (10FL)
├── Chipset: Intel Q170 or B150
├── Socket: LGA 1151
├── Current CPU: Intel Core i3-6100T (Skylake - 6th Gen)
│   ├── TDP: 35W
│   ├── Cores: 2C/4T
│   └── Base Clock: 3.2 GHz
└── Target CPU: Intel Core i5-7500T (Kaby Lake - 7th Gen)
    ├── TDP: 35W
    ├── Cores: 4C/4T
    ├── Base Clock: 2.7 GHz
    └── Turbo: 3.3 GHz
```

### 1.2 Why This Matters
```
CPU Compatibility Matrix
├── Skylake (6th Gen) → Ships with ME 11.0-11.6
├── Kaby Lake (7th Gen) → Requires ME 11.7+
└── The Problem:
    ├── M900 Tiny originally shipped with Skylake CPUs
    ├── BIOS/ME may be too old for Kaby Lake
    └── Installing i5-7500T without update = NO POST
```

### 1.3 Current State Assessment
```
SAFE STATE: i3-6100T installed, system boots normally
├── This is your recovery baseline
├── DO NOT remove working CPU until BIOS is confirmed updated
└── All recovery attempts start from this known-good state
```

---

## 🌲 TREE 2: BIOS VERSION REQUIREMENTS

### 2.1 Required BIOS Version
```
Target BIOS: FWKTBFA (fwjtbfusa)
├── Release Date: July 5, 2022
├── Key Feature: Enables 7th Gen Intel CPU support
│   ├── i5-7500T ✓
│   └── i7-7700T ✓
└── Download Source: Lenovo Support
    └── https://support.lenovo.com/us/en/downloads/ds105487
```

### 2.2 Available Update Formats
```
Download Options from Lenovo
├── EXE (Windows): 8.75 MB
│   └── Run directly in Windows (easiest if system boots)
├── ISO (CD Image): 23.76 MB
│   └── Burn to CD/DVD or create bootable USB
├── USB Package: 6.23 MB (ZIP)
│   └── Extract to FAT32 USB drive for recovery flash
└── BIOS Settings Tool: 781.48 KB
    └── Windows utility for BIOS configuration
```

### 2.3 Intel ME Version Requirements
```
Intel Management Engine (ME) Firmware
├── Minimum for Kaby Lake: ME 11.7.x.xxxx
├── Current Lenovo-provided: ME 11.8.92.4249
├── ME 11.6.x.xxxx → WILL NOT BOOT Kaby Lake
└── Checking ME Version:
    ├── Enter BIOS (F1 at boot)
    ├── Navigate to: System Information
    └── Look for: Intel ME Firmware Version
```

---

## 🌲 TREE 3: SERVICE JUMPER (CRITICAL COMPONENT)

### 3.1 Jumper Location
```
M900 Tiny Motherboard
├── Jumper Label: "CLR CMOS" or "CLEAR_CMOS"
├── Location: Near CMOS battery (CR2032)
├── Configuration: 3-pin header
│   ├── Standard Position: Pins 1-2 (normal operation)
│   └── Maintenance Position: Pins 2-3 (recovery/flash mode)
└── Reference: Hardware Maintenance Manual
    └── https://download.lenovo.com/pccbbs/thinkcentre_pdf/m700_m900_m900x_tiny_hmm.pdf
```

### 3.2 Why Service Jumper Matters
```
Service Jumper Functions
├── Maintenance Mode (Pins 2-3 shorted):
│   ├── Forces BIOS into recovery mode
│   ├── Searches USB ports for recovery media
│   ├── Allows flashing from USB without working BIOS
│   └── Bypasses normal boot sequence
├── Standard Mode (Pins 1-2):
│   └── Normal system operation
└── CRITICAL: Jumper must be on 2-3 BEFORE power applied
```

### 3.3 Shorting Methods
```
Acceptable Shorting Methods
├── Jumper Cap (preferred)
│   └── Standard 2.54mm jumper from any old motherboard
├── Flat-head Screwdriver
│   └── Hold metal blade across both pins
├── Tweezers (metal)
│   └── Bridge pins 2 and 3
└── WARNING: Keep steady contact during boot sequence
```

---

## 🌲 TREE 4: STEP-BY-STEP PROCEDURE

### 4.1 Phase 1: Preparation
```
PREPARATION CHECKLIST
├── ☐ Verify i3-6100T is installed (DO NOT SWAP YET)
├── ☐ Confirm system boots normally to OS
├── ☐ Note current BIOS version (F1 → System Information)
├── ☐ Note current Intel ME version
├── ☐ Download FWKTBFA BIOS update (USB Package)
├── ☐ Prepare USB drive:
│   ├── Format: FAT32
│   ├── Size: 1GB+ recommended
│   └── Extract ZIP contents to root of USB
└── ☐ Have jumper cap or shorting tool ready
```

### 4.2 Phase 2: Power Down Protocol
```
PROPER SHUTDOWN SEQUENCE
├── Step 1: Shut down from Operating System
│   └── Windows: Start → Power → Shut down
├── Step 2: Wait for all LEDs to turn off
├── Step 3: Unplug power brick from wall
├── Step 4: Unplug power from M900 Tiny
├── Step 5: Press power button once
│   └── This discharges residual capacitor charge
└── Step 6: Wait 30 seconds
```

### 4.3 Phase 3: Service Jumper Configuration
```
JUMPER SETUP (MANDATORY BEFORE FLASH)
├── Step 1: Open M900 Tiny case
│   ├── Remove any screws securing cover
│   └── Slide cover off (typically toward rear)
├── Step 2: Locate CLR CMOS jumper
│   └── Near CMOS battery, typically labeled
├── Step 3: Move jumper from pins 1-2 to pins 2-3
│   └── OR: Short pins 2-3 with screwdriver/tweezers
├── Step 4: KEEP JUMPER/SHORT IN PLACE
│   └── Do not release until Step 6 is complete
└── CRITICAL: Jumper must be set BEFORE reconnecting power
```

### 4.4 Phase 4: Flash Execution
```
BIOS FLASH PROCEDURE
├── Step 1: Insert prepared USB drive
│   └── Use a USB 2.0 port if available (more reliable)
├── Step 2: Reconnect power brick
├── Step 3: Power on system
│   └── System enters recovery mode automatically
├── Step 4: Wait for flash process
│   ├── Screen may be blank initially
│   ├── Flash progress may display
│   ├── DO NOT interrupt under any circumstances
│   └── Process takes 2-5 minutes
├── Step 5: System auto-powers off when complete
└── Step 6: Wait 30 seconds after shutdown
```

### 4.5 Phase 5: Post-Flash Recovery
```
RESTORATION STEPS
├── Step 1: Unplug power again
├── Step 2: MOVE JUMPER BACK to pins 1-2
│   └── This is CRITICAL - standard position
├── Step 3: Close case (optional for testing)
├── Step 4: Reconnect power
├── Step 5: Power on
└── Step 6: Enter BIOS (F1 at logo screen)
```

### 4.6 Phase 6: Verification
```
VERIFY SUCCESS (CRITICAL CHECKPOINT)
├── Enter BIOS → System Information
├── Check BIOS Version:
│   ├── ✅ Should show: FWKTBFA
│   └── ❌ If old version: Flash did not apply
├── Check Intel ME Version:
│   ├── ✅ SUCCESS: 11.7.x.xxxx or 11.8.x.xxxx
│   └── ❌ FAILURE: 11.6.x.xxxx (DO NOT INSTALL i5)
└── If ME shows 11.6 → STOP AND REASSESS
```

### 4.7 Phase 7: CPU Swap (Only After Verification)
```
CPU INSTALLATION (ONLY IF ME = 11.7+)
├── Step 1: Power off completely
├── Step 2: Unplug power
├── Step 3: Open case
├── Step 4: Remove CPU cooler
│   ├── Disconnect fan header
│   └── Release mounting mechanism
├── Step 5: Release CPU socket lever
├── Step 6: Remove i3-6100T carefully
│   └── Lift straight up, do not drag
├── Step 7: Install i5-7500T
│   ├── Align triangle marker with socket
│   ├── Lower gently into socket
│   └── Close retention lever
├── Step 8: Apply thermal paste (if needed)
├── Step 9: Reinstall cooler
├── Step 10: Reconnect fan header
├── Step 11: Close case
├── Step 12: Reconnect power
└── Step 13: Power on → Should POST immediately
```

---

## 🌲 TREE 5: TROUBLESHOOTING DECISION TREE

### 5.1 Flash Did Not Apply
```
SYMPTOM: BIOS version unchanged after flash
├── Possible Causes:
│   ├── Jumper not properly shorted
│   ├── USB not FAT32 formatted
│   ├── Incorrect files on USB
│   └── USB port issue
├── Solutions:
│   ├── Re-verify jumper position (pins 2-3)
│   ├── Reformat USB as FAT32 (not exFAT/NTFS)
│   ├── Re-extract BIOS files to USB root
│   ├── Try different USB port
│   └── Try different USB drive
└── Retry flash procedure from Phase 3
```

### 5.2 ME Version Still Shows 11.6
```
SYMPTOM: Intel ME 11.6.x.xxxx after BIOS update
├── Analysis:
│   ├── BIOS updated but ME firmware did not
│   ├── This is a more complex situation
│   └── DO NOT install i5-7500T
├── Options:
│   ├── Option A: Separate ME firmware update
│   │   ├── Download ME 11.8 from Lenovo
│   │   └── Run in Windows with i3 installed
│   ├── Option B: Consult Lenovo Support
│   └── Option C: Advanced recovery (last resort)
│       ├── CH341A programmer
│       └── FPT (Intel Flash Programming Tool)
└── STOP POINT: Contact for reassessment
```

### 5.3 No POST After Flash
```
SYMPTOM: System won't boot after flash attempt
├── First Steps:
│   ├── Verify jumper is back on pins 1-2
│   ├── Clear CMOS by shorting pins 2-3 for 10 seconds
│   ├── Remove CMOS battery for 5 minutes
│   └── Retry boot
├── If Still No POST:
│   ├── Flash may have corrupted
│   ├── Boot Block Recovery may be needed
│   └── This is where CH341A becomes necessary
└── Advanced Recovery Required (beyond this guide)
```

### 5.4 System Boots with i5 but Issues Present
```
SYMPTOM: i5-7500T boots but problems occur
├── Check Points:
│   ├── Verify thermal paste application
│   ├── Check CPU cooler mounting pressure
│   ├── Verify all power connections
│   └── Check BIOS power settings (35W TDP)
├── Common Issues:
│   ├── Thermal throttling → Reseat cooler
│   ├── Instability → Reset BIOS to defaults
│   └── Missing features → Update remaining drivers
└── If Issues Persist: Return i3 to verify baseline
```

---

## 🌲 TREE 6: WHAT NOT TO DO

### 6.1 Dangerous Actions (AVOID)
```
❌ DO NOT:
├── Install i5-7500T before BIOS update
│   └── Result: No POST, system won't boot
├── Use FPT/CH341A as first step
│   └── These are recovery tools, not update tools
├── Flash with i5 installed
│   └── Flash from known-working state only
├── Interrupt flash process
│   └── Results in corrupted BIOS, brick risk
├── Force power off during flash
│   └── Same as above - brick risk
├── Use NTFS/exFAT formatted USB
│   └── Recovery mode requires FAT32
├── Extract ME files separately
│   └── Use Lenovo's complete update package
└── Continue if ME shows 11.6 after flash
    └── STOP and reassess before CPU swap
```

### 6.2 Why These Methods Are Wrong (Now)
```
RECOVERY TOOLS vs UPDATE TOOLS
├── CH341A (Hardware Programmer):
│   ├── Purpose: Recover from bricked BIOS
│   ├── Risk: Can brick working system if misused
│   └── When to use: ONLY if system won't boot at all
├── FPT (Flash Programming Tool):
│   ├── Purpose: Low-level firmware manipulation
│   ├── Risk: Can corrupt ME region
│   └── When to use: ONLY for advanced ME modifications
└── Your Situation:
    ├── System boots fine with i3
    ├── BIOS is not corrupted
    ├── Standard update path available
    └── CONCLUSION: Use Lenovo's official update
```

---

## 🌲 TREE 7: REFERENCE INFORMATION

### 7.1 Key URLs
```
Official Lenovo Resources
├── BIOS Update Download:
│   └── https://support.lenovo.com/us/en/downloads/ds105487
├── Hardware Maintenance Manual:
│   └── https://download.lenovo.com/pccbbs/thinkcentre_pdf/m700_m900_m900x_tiny_hmm.pdf
├── General M900 Support:
│   └── https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m900/downloads
└── Intel ME Firmware Updates:
    └── Search Lenovo support for "Intel Management Engine 11.8"
```

### 7.2 CPU Specifications Comparison
```
┌─────────────────┬────────────────┬────────────────┐
│ Specification   │ i3-6100T       │ i5-7500T       │
├─────────────────┼────────────────┼────────────────┤
│ Generation      │ 6th (Skylake)  │ 7th (Kaby Lake)│
│ Cores/Threads   │ 2C/4T          │ 4C/4T          │
│ Base Clock      │ 3.2 GHz        │ 2.7 GHz        │
│ Turbo Clock     │ N/A            │ 3.3 GHz        │
│ TDP             │ 35W            │ 35W            │
│ Socket          │ LGA 1151       │ LGA 1151       │
│ Min ME Version  │ 11.0           │ 11.7           │
└─────────────────┴────────────────┴────────────────┘
```

### 7.3 Expected Outcomes
```
SUCCESS CRITERIA
├── BIOS Version: FWKTBFA
├── Intel ME Version: 11.7.x.xxxx or higher
├── System POSTs with i5-7500T
├── All cores detected (4C/4T)
└── Stable operation under load
```

---

## 🌲 TREE 8: POST-UPDATE VERIFICATION QUESTION

### The Critical Question After Step 7:

> **After completing the BIOS flash and verification, what exact Intel ME version does your BIOS show?**

```
YOUR ANSWER FORMAT:
├── Navigate to: BIOS → System Information → Intel ME Version
├── Report exact version: XX.X.XX.XXXX
│   ├── Example SUCCESS: 11.8.92.4249
│   └── Example FAILURE: 11.6.xx.xxxx
└── This number determines:
    ├── ✅ 11.7+ → Proceed with CPU swap
    └── ❌ 11.6.x → STOP, do not swap, report back
```

---

## Summary: The Safe Path

```
SAFE UPDATE SEQUENCE
     │
     ▼
┌─────────────────────────────────┐
│  1. KEEP i3-6100T INSTALLED     │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  2. PROPER POWER DOWN           │
│     - OS shutdown               │
│     - Unplug power              │
│     - Discharge (press power)   │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  3. SET SERVICE JUMPER          │
│     - Pins 2-3 (maintenance)    │
│     - KEEP SHORTED              │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  4. PREPARE USB                 │
│     - FAT32 format              │
│     - Extract Lenovo BIOS pkg   │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  5. FLASH (jumper still short)  │
│     - Insert USB                │
│     - Power on                  │
│     - Wait for completion       │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  6. RESTORE JUMPER              │
│     - Back to pins 1-2          │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  7. VERIFY ME VERSION           │
│     - Must be 11.7+ to proceed  │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│  8. SWAP CPU (if ME = 11.7+)    │
│     - i3 → i5-7500T             │
│     - Should POST immediately   │
└─────────────────────────────────┘
```

---

## Document Metadata

- **Created**: 2024
- **Purpose**: BIOS update guide for Lenovo M900 Tiny Kaby Lake upgrade
- **Primary Source**: Lenovo Support, Intel ARK, Community Forums
- **Technique**: Forest of Trees hierarchical analysis
