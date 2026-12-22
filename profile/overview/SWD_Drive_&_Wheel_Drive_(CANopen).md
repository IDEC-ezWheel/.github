# SWD® Drive & Wheel Drive (CANopen)

[<- BACK](https://github.com/IDEC-ezWheel/.github/blob/main/profile/README.md#community-resources)

The SWD® Safety Wheel Drive provides a simple, versatile, and safety compliant technological brick for system integrators and AGV/AMR manufacturers. 

In addition to electric traction functions, SWD® motorizations natively embed safety, especially safe motion control and safety encoder.

| ![SWD-Core](https://www.ez-wheel.com/storage/image-product/visuels-swd-core-2-0-0.png) | ![SWD-125](https://www.ez-wheel.com/storage/image-product/ezswd125im-31102023-photo-hd-det.png) | ![SWD-150](https://www.ez-wheel.com/storage/image-product/roue-electrique-swd-150-2-0-0-0.png) |
| - | - | - |
| [SWD® Core](https://www.ez-wheel.com/en/safety-gear-motor) | [SWD® 125](https://ez-wheel.com/en/safety-wheel-drive-swd-125) | [SWD® 150](https://www.ez-wheel.com/en/swd-150-safety-wheel-drive) | 
| Safety gear motor | Medium duty Safety Wheel Drive | Heavy duty Safety Wheel Drive |

## Resources

### Using a PLC

| Name | Description |
| - | - |
| CANopen control (Quick Start SDO) | coming soon |
| Pseudo code | coming soon |
| CANopen CODESYS | coming soon |

### Using the IPC

| Name | Description |
| - | - |
| [swd-services](https://github.com/IDEC-ezWheel/swd-services) | This repository contains an APIs for managing SWD® Drive |
| CANopen control (Quick Start - bash) | coming soon |


### Method B: Using an IPC with swd-services

The SWD® Drive can be controlled using an IPC (Industrial PC) with the `swd-services` Debian package.

**1. Install swd-services**

Install the Debian package by following the installation guide:

[Installation Guide – swd-services](https://github.com/IDEC-ezWheel/swd-services/blob/main/docs/md/installation.md)

**2. Start using swd-services**

Follow the usage guide to configure and use the SWD® Drive:

[Usage Guide – swd-services](https://github.com/IDEC-ezWheel/swd-services/blob/main/docs/md/usage.md)

**3. Execute CANopen commands using a Bash script**

Once the CAN interface is configured, you can create a Bash script to execute the same steps as explained in Method A.

Example:

```bash
#!/usr/bin/env bash

# 4. Disable SRDO1 (RX)

printf "Set SRDO1 field direction to 0\n"
cansend can0 610#2F01130100000000

printf "Update SRDO1 safety signature to: 0xBABD\n"
cansend can0 610#2BFF1301BDBA0000

printf "Set SRDO configuration to valid (Value = 0xA5)\n"
cansend can0 610#2FFE1300A5000000

# 5. Save configuration

printf "Store Parameters\n"
cansend can0 610#2310100173617665
sleep 1

# 6. Start NMT state machine

printf "Broadcast NMT start to all nodes\n"
cansend can0 000#0100
sleep 1

# 7. Start PDS state machine

printf "Reset Fault\n"
cansend can0 610#2B40600080000000
sleep 1

printf "Go to 'Ready to switch on'\n"
cansend can0 610#2B40600006000000
sleep 1

printf "Go to 'Switched on'\n"
cansend can0 610#2B40600007000000
sleep 1

printf "Go to 'Operation enabled'\n"
cansend can0 610#2B4060000F000000
sleep 1

# 8. Send velocity commands

printf "Speed +298 RPM\n"
cansend can0 610#2B4260002A010000
sleep 5

printf "Speed -298 RPM\n"
cansend can0 610#2B426000D6FEFFFF
sleep 5

printf "Speed -1400 RPM\n"
cansend can0 610#2B42600088FAFFFF
sleep 5

printf "Quick Stop\n"
cansend can0 610#2B40600002000000
sleep 3

printf "Speed +1400 RPM\n"
cansend can0 610#2B42600078050000

printf "Go to 'Operation enabled'\n"
cansend can0 610#2B4060000F000000
sleep 5

printf "Speed 0 RPM\n"
cansend can0 610#2B42600000000000
sleep 5

printf "Halt\n"
cansend can0 610#2B40600040000000
sleep 5

# Example for sending SRDO1

# while true
# do
#     cansend can0 11F#FF
#     cansend can0 120#00
# done
```

**4. Using remote.py (Optional)**

You can create a symbolic link of the remote script in your home directory (`~`):

```bash
ln -s /opt/ezw/usr/sbin/remote.py ~
```

Start the remote interface in a new terminal:

```bash
~/remote.py smc_drive
```

Keyboard commands are listed at the end of the remote interface.

**Note:**
- `remote.py` can also be used to execute steps 6, 7, and 8.
- For further information, refer to the [IDEC-ezWheel GitHub repositories](https://github.com/IDEC-ezWheel/).
<!--
## Examples

* *no examples for now*
-->
