
![Optimill BF20](other/optimill/bf20.jpg)

The Optimum BF20 is an entry level milling machine which can be converted for CNC tasks. This requires a retrofit kit and a CNC controller. The following describes how to set on of these up with a Driveboard Element. The Driveboard-specfic part is fairly straight forward and involves wiring and configuring the board.

Hardware
---------
* Optimum BF20L
* CNC conversion kit for BF20L
  * [BF20L Stepper mount set](https://www.damencnc.com/products/machines/cnc-retrofit-kits/dcnc-direct-drive-cnc-retrofitkit-for-the-bf20-l-nema-34/_404_w_240_332_GB_1?search=BF20L)
  * [BF20L ball screw set](https://www.damencnc.com/products/machines/cnc-retrofit-kits/dcnc-isel-complete-ballscrew-kit-for-bf20l/_404_w_240_2008_GB_1?search=BF20L)
* TeknoMotor C414/DVDBPLER25
* [TechnoMotor mounting plate](https://www.damencnc.com/products/milling-motors/teknomotor/mounting-plates/bf20-l-vario-teknomotor-mountingplate/_404_w_44_1264_GB_1)
* Delta VFD022E21A

### Links
- http://www.worldofcnc.com
- http://www.damencnc.com


### Delta VFD Configuration

The [Delta VFD](other/optimill/VFD-E.pdf) has to be configured for the [TeknoMotor](other/optimill/TeknoMotorHandbook.pdf). Based on the [this configuration guide](other/optimill/TeknoMotorConfigManual.pdf) the relevant settings are:

- Spindel top speed 01.00:300; 01.01:300 (18k RPMs)
- Spindel accel/decel 01.09:2.0; 01.10:2.0
- Spindel setting 02.00:1; 04.13:5.0
  - 0-5V -> 0-300Hz via analog signal on AVI
- Spindel setting 02.01:1 02.05:2 and 04.04:1
  - `aux_off`: fwd; `aux_on`: rev (M2)
  - `WP (HIGH, triggered)`:STOP; `WP (LOW, normal)`:RUN (M1)



Workflow
--------
- generate g-code
  - model in Fusion 360
  - generate g-code with this post-processor: [driveboard.cps](other/driveboard.cps)
- run on job
  - power up mill, open DriveboardApp (in mill mode)
  - open g-code in DriveboardApp
  - homing
  - setup work piece zero
  - retract
  - run tool by tool



Development Notes
-----------------

### Enable swap if running on BBB
- /load with bigger files fails without swap (6MB)
  - unquote in urllib uses up 512MB easily
- dd if=/dev/zero of=swapfile bs=1M count=52
- mkswap swapfile
- chown root:root swapfile
- chmod 0600 swapfile
- swapon swapfile
- enable permanently in /etc/fstab with:
  - swapfile swap swap defaults 0 0


### Open Issues
- next
  - split tools into passes, info (tool, feedrate, rpms, bbox)
  - retract should stop at machine origin
- eventually
  - jogs need a pause in between (or plenty of overlap)
  - gcode_reader: segmentize long lines so pause works well
  - model machine base
  - perfectly calibrate steps
  - spindle overwrite
  - feedrate overwrite
