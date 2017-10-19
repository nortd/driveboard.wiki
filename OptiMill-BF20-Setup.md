
![Optimill BF20](other/optimill/bf20.jpg)

The OptiMill is a CNC-converted manual milling machine with the following hardware:

* Optimum BF20L
* CNC conversion kit for BF20L
  * [BF20L Stepper mount set](https://www.damencnc.com/products/machines/cnc-retrofit-kits/dcnc-direct-drive-cnc-retrofitkit-for-the-bf20-l-nema-34/_404_w_240_332_GB_1?search=BF20L)
  * [BF20L ball screw set](https://www.damencnc.com/products/machines/cnc-retrofit-kits/dcnc-isel-complete-ballscrew-kit-for-bf20l/_404_w_240_2008_GB_1?search=BF20L)
* TechnoMotor C414/DVDBPLER25
* [TechnoMotor mounting plate](https://www.damencnc.com/products/milling-motors/teknomotor/mounting-plates/bf20-l-vario-teknomotor-mountingplate/_404_w_44_1264_GB_1)
* Delta VFD022E21A



Milling Hardware Configuration
==============================

supplier
---------
- http://www.worldofcnc.com
- http://www.damencnc.com


Delta VFD Configuration
-----------------------
- Spindel top speed 01.00:300; 01.01:300 (18k RPMs)
- Spindel accel/decel 01.09:2.0; 01.10:2.0
- Spindel setting 02.00:1; 04.13:5.0
  - 0-5V -> 0-300Hz via analog signal on AVI
- Spindel setting 02.01:1 02.05:2 and 04.04:1
  - `aux_off`: fwd; `aux_on`: rev (M2)
  - `WP (HIGH, triggered)`:STOP; `WP (LOW, normal)`:RUN (M1)


ISSUES
------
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


TYPICAL SESSION
---------------
- power up
- homing
- setup work piece
- set work zero
- retract
- load job
- run tool by tool


SWAP
----
- /load with bigger files fails without swap (6MB)
  - unquote in urllib uses up 512MB easily
- dd if=/dev/zero of=swapfile bs=1M count=52
- mkswap swapfile
- chown root:root swapfile
- chmod 0600 swapfile
- swapon swapfile
- enable permanently in /etc/fstab with:
  - swapfile swap swap defaults 0 0


Fusion 360 Post Processor
-------------------------

[driveboard.cps](other/driveboard.cps)
