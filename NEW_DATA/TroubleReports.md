# Trouble reports (RF / SRF cavity and amplifier problems, 2018-2026)

Each paragraph is one trouble report. Action status values: Pending, Complete, Not Needed.

Trouble report 1 (17 Mar 2026; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Complete; corrective action effectiveness Not Needed; preventive action effectiveness Pending). Problem: Beam tripped due to amplifier of cavity CAV1 interlocking on 'Run permit not okay'. Upon further investigation, saw that the LLRF channels for that particular cavity are out of communication and ding invalid. The controller power supply for cavity CAV1 (LLRF controller CNTLR1) was found to be offline by RF expert. CNTLR1 was power cycled and its channels came back.

Trouble report 2 (12 Mar 2026; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV2 (controller CNTLR2) tripped off and would not ramp to its setpoint with S21 check not being satisfied.

Trouble report 3 (06 Feb 2026; department Radio Frequency; investigator John Doe; risk Low; solved No; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: HPECR tripped off on "No Arc Fault" and we received zero alarms for this. In our ops alarm tree there is a summary alarm for all the PVs in the "PLC interlocks" box but no alarms for any of the PVs in the "Fault/Interlocks" box. The RF was off for ~6 minutes before anybody noticed the beam disappeared.

Trouble report 4 (09 Dec 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV3 tripped off due to Excessive Cavity Field. The trip snapshot from LLRF controller CNTLR3 was saved as CNTLR3.csv for the RF group.

Trouble report 5 (02 Dec 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF cavities in the RTS cryomodules began tripping off from microphonics produced from a nearby construction site. Cavities could not be turned until the microphonic disturbances had stopped for some time. This occurred again 10:57 am.

Trouble report 6 (27 Nov 2025; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: cavity CAV4 amplifier tripped off due to water flow interlock (LLRF controller CNTLR4 snapshot saved as CNTLR4.csv), called in E. Jonah Test who had to cycle the water flow to the rack row in order to clear the interlock, UOF time was about 1 hour.

Trouble report 7 (18 Nov 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV5 tripped off on Spark Detector 1 multiple times. Spark detector inputs are read by LLRF controller CNTLR5.

Trouble report 8 (17 Nov 2025; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: While sending ~11.8kW to a cavity and amplifier for CAV6 tripped off. The LLRF interlocks showed latches for PLC, solid state amplifier, CCG, and bias tee. The bias tee in the cavity tripped off and CCG in the cryomodule latched but did not turn off.

Trouble report 9 (09 Nov 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: The "Start" button on the RF main page which is used to turn cavities on seems to work very slowly. From the time the button is pressed to when the cavity begins to ramp up is about 2-3 minutes. Typically, this action is instant. This makes turning cavities on very difficult since it is beneficial to have cavities in the same cryomodule ramp up at the same time. Also, Mike Genesis noticed that the control parameters of the cavities in the details pages of RF main are also slow to respond (taking several seconds to update compared to instantly historically).

Trouble report 10 (09 Nov 2025; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: cavity CAV7 has caused over 100 MPS faults over the last two days, including several full cavity amplifier trips and 100+ MPS trips due to phase instability, which constantly interrupts beam delivery. Total trips since 11/07: 119 Total UOF time since 11/07: 3 hours

Trouble report 11 (04 Nov 2025; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: The second amplifier unit for CAV8 tripped off. Interlocks were able to be cleared but each attempt to turn it back on failed because it continued to interlock on "PS no 208V" in Drawer 5 - Pallet 1.

Trouble report 12 (03 Nov 2025; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Tetrode amplifier spark rate steadily incsed since around 6 pm, resulting in the system being turned off pending investigation and repair by RF group.

Trouble report 13 (02 Nov 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: cavity CAV4 has had a high level of X-rays over the last couple of days and has required a couple attempts at reconditioning during the experiment.

Trouble report 14 (28 Oct 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV4 tripped off on Spark Detector 0. Would not turn on when reset so SRF group was called.

Trouble report 15 (20 Oct 2025; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: During SRF recommissioning after summer shutdown, CAV10 tripped on amplitude unlocked interlock (threshold: +/-10%). After this trip, Pfwd at the same amplitude setpoint Mike Hudson

Trouble report 16 (18 Oct 2025; department Radio Frequency; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV9 Amplifier tripped off. The final anode power supply unit #2 says arc fault.

Trouble report 17 (11 Oct 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV11 tripped on excessive forward power and struggled to recover after being restarted, the amplitude ramped to run value but the phase would not lock without Mike changing the cavity's tuner motor speed manually, which caused ~10 minutes of downtime.

Trouble report 18 (07 Oct 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 SSA tripped off. Recovery takes ~20-30 minutes.

Trouble report 19 (04 Oct 2025; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 SSA tripped on PS Drain Voltage Low

Trouble report 20 (29 Sep 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: The CAV8 failed to start up following a trip at 18:49 on September 22, 2025. Upon investigation in the , several coaxial insulators in the flexible coaxial line for the CAV8 were found to be burned or completely melted.

Trouble report 21 (28 Jul 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: System owners are not been required to adjust control room alarms related to work being done.

Trouble report 22 (19 Jul 2025; department Ion Sources and CAV9; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 took 1 hr 15 minutes to lock frequency after Mike Hudsoning amplitude setpoint from 57 kV to 36 kV.

Trouble report 23 (18 Jul 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV1 and CAV5, CAV9 and CAV11, tripped multiple times.

Trouble report 24 (06 Jul 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV12 tripped on Spark Detector 0.

Trouble report 25 (04 Jul 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV13 was unable to phase lock, which prevented beam from running.

Trouble report 26 (16 Jun 2025; department Ion Sources and CAV9; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Issues with the CAV9 caused a delay in beam development. Issues included vacuum spikes and slow Frequency error adjustments.

Trouble report 27 (22 May 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV14 had a NotOk ding on its S21 check, could not achieve even a diminished setpoint.

Trouble report 28 (14 May 2025; department Radio Frequency; investigator Noah Cage; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Cavity CAV15 tripped off along with its amplifier. It appears that the amplifier pallet 2 and 3 both tripped off on drain current. Clearing the latch allowed us to turn the cavity back on but the cavity amplitude would not ch the final setpoint. This amplifier eventually tripped on power imbalance while troubleshooting with the SRF group. While troubleshooting with the RF group we noticed that pallet 3 was not ramping up, pallet 2 was only half of the previous power, and pallet 1 was ~2x power.

Trouble report 29 (09 May 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: The last cavity CAV5 interlocked on Spark Detector 0. When it was restarted, it immediately tripped again. CNTLR5 snapshot of the first trip saved as CNTLR5.csv.

Trouble report 30 (08 May 2025; department Front End; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped off on a vacuum spike, after restarting the amplitude should have been 106.9kV. It only ramped to ~100kV and the reflected power was ~8x higher it had been before. Reflected Power and Frequency Error were also both high, but with time the amplitude recovered to the setpoint of 106.9kV, the Reflected Power and Frequency Error began to rise higher, but eventually fell back to being within x2 their initial value.

Trouble report 31 (07 May 2025; department Ion Sources and CAV9; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped MPS due to a field deviation. The CAV9 was set to 106.9kV, ~2W .

Trouble report 32 (10 Apr 2025; department Electrical Engineering; investigator Jane Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: 480v disconnect on AC unit thrown by unauthorized personnel.

Trouble report 33 (31 Mar 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV16 tripped. While bringing the cavity back up, other cavities in the cryomodule also tripped.

Trouble report 34 (26 Mar 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV16 tripped MPS on Excessive Forward Power. Tried to Clear NOK, but the Excessive Forward Power (Detector) Live Status is flickering between NOK and OK preventing us from clearing and sending beam.

Trouble report 35 (25 Mar 2025; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: 5 cavity tuner pressure run too high during the LLRF controller reboot work.

Trouble report 36 (20 Mar 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV18 tripped off, attempts to recover were thwarted by a S21 NOK status, followed by Cavity CAV17 having the same issue.

Trouble report 37 (17 Mar 2025; department Electrical Engineering; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: The CAV9 amplifier couldn't be turned on after the radiation monitor tripped. The power supply of the amplifier for CAV9 was replaced and CAV9 was then turned on.

Trouble report 38 (14 Mar 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF Cavity CAV11 tripped off due to excessive forward power. After resetting and attempting to turn it back on, the phase would not lock and the cavity would trip again.

Trouble report 39 (12 Mar 2025; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Complete; corrective action effectiveness Not Needed; preventive action effectiveness Complete). Problem: CAV9 tripped off during experiment. The restarting had no major surprises, but it took over 15 minutes for it to recover. It indicated good for about a minute and then had more trouble and the restart script took another few minutes to lock in. Roughly 20 minutes of beam time to experiment was lost which requires a trouble report.

Trouble report 40 (20 Feb 2025; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: A function generator on RF carpet in vault was not working as intended.

Trouble report 41 (13 Jan 2025; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Unable to turn on SRF cavity CAV19. Trips on cavity field low. Waiting ~5-10 minutes before trying to turn back on required.

Trouble report 42 (16 Dec 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Had issues with turning on cavity CAV20 during experiment. Jonah Test did some calibration changes to the cavity and brought it back.

Trouble report 43 (05 Dec 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: While sending 10kW to vault MPS started to trip off on stripping efficiency and loss monitors. While investigating it was noted that the BPM LLRF feedback tool had changed, the LLRF Correction status had changed to "Large".

Trouble report 44 (27 Nov 2024; department Front End; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 LLRF interlocked.High energy wall CCG and Coupler CCG registered a spike. Beam was recovered ~24 minutes after the initial trip.

Trouble report 45 (06 Nov 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: We observed the changes of BPM phases (up to 4 deg) during the 10 kW operation on Monday afternoon. Archiver data shows the forward and reverse power incsed gradually about 10%, which was correlated with the BPM phase changes. We kept the operation as is, since no significant changes happened on overall observed beam performance. However, we need to know the calibration change of the QWR (both amplitude and phase) to prepare for the coming beam operation.

Trouble report 46 (30 Oct 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV21 tripped off due to excessive cavity field. After SRF person on call investigated remotely, cavity was able to be reset and ramp to full field without issue.

Trouble report 47 (29 Oct 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Between 3:00pm and time of incident, a total of 15 cavity trips have occurred. CAV22 has latched a total of 9 times, with one instance being a Excessive Forward Powerand another instance of Excessive Reflected Power. CAV23 has latched 4 times, with one instance being an Amplitude Feedback Unlocked fault. CAV24 faulted once with a Spark Detector 0 fault, and CAV26 latched once.

Trouble report 48 (28 Oct 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV27 tripped on spark detector and the trips started incsing in frequency.

Trouble report 49 (27 Oct 2024; department Electrical Engineering; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV4 solid state amplifier fault occurred. Contacted High Power RF person on call, Jonah Test. Issue required drawer swap.

Trouble report 50 (11 Oct 2024; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped on drive amplifier interlock. Beam interrupted for ~25 min.

Trouble report 51 (09 Oct 2024; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: RF amplifiers 3 and 4 tripped on water temperature interlock. After the temperature recovered, the amplifiers would not turn on again but no interlock was visible. The problem was solved by resetting the DCU.

Trouble report 52 (05 Oct 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV28 tripped off on Amplitude Feedback unlocked. Tried turning on a couple times, but it would not pass the S21 check.

Trouble report 53 (04 Oct 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV29 has tripped 3 times in the last 2 hours. The control room called Bryan John to assist.

Trouble report 54 (02 Oct 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV30 will not turn on and interlocks on Cavity Field Low. This appears to be due to multipacting. Problem occurred while AP was developing cavity and BPM calibrations and resulted in UOF.

Trouble report 55 (08 Jul 2024; department Ion Sources and CAV9; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 was taking too long to lock into its phase. Both the Wall and Vane skid heaters were on for a while. Mike Hudson manually adjusted supply flow temperatures to attain to optimal frequency tuning.

Trouble report 56 (05 Jul 2024; department Electrical Engineering; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV32 tripped on bias monitoring voltage (essentially bias current). This bias current incsed with forward RF power, as shown in the attached snapshot. Stopped SRF run, called RF group for troubleshooting.

Trouble report 57 (24 Jun 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity latches in MPS from 3pm Friday (6-21-24) to 10am Monday (6-24-24). These instances are when the cavity latches and trips MPS but the cavity itself does not trip off. CAV3 / CNTLR3 (6 trips), CAV4 / CNTLR4 (7 trips), CAV5 / CNTLR5 (25 trips), CAV8 (1 trip), CAV2 / CNTLR2 (1 trip), CAV7 (1 trip) and CAV90 (1 trip).

Trouble report 58 (12 Apr 2024; department Front End; investigator Jonah Test; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV11 latched on solid state amplifier fault which resulted due to one of the flow meters suddenly ding less flow (~0.8 GPM) than usual (~2.69 GPM).

Trouble report 59 (30 Mar 2024; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV14 had an amplifier fault. The interlock was "Wrong power off sequence". After resetting the latch, the amplifier would still not turn on. The ON_RSTS LED periodically has a purple border (cavity 1 has the same behavior but is still on) which suggests it may be out of communication.

Trouble report 60 (29 Mar 2024; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF cavities CAV52 and CAV28 tripped off on PLC interlock. Temperatures steadily incsed over the last hour until they ched the trip point.

Trouble report 61 (14 Mar 2024; department Electrical Engineering; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 causing MPS trips every ~15 seconds. Cavity usually remains on. One occurrence of trip on amplifier fault.

Trouble report 62 (26 Feb 2024; department Electrical Engineering; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Cavity CAV1 tripped off (excessive forward power). We attempted to reset and turn back on but the cavity still tripped off 2 more times (cavity field low). We attempted to use the reduce/recover page developed by the SRF group and this also did not work (kept tripping off on S21 check using this method). Jim Noals claims that this is a field calibration issue. Snapshot from LLRF controller CNTLR1 saved as CNTLR1.csv: forward and reflected power both rose before the trip. Note: CNTLR1 bias tee voltage reads about +1.5 V, the other controllers read about -4.6 V.

Trouble report 63 (10 Feb 2024; department Electrical Engineering; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV86 tripped off on Excessive Forward Power. Reduce/Recover and turning off all of the cavities did not work. S John Doe investigated remotely and found the calibration had changed.

Trouble report 64 (07 Feb 2024; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: MPS fault due to CAV4 amplifier (CNTLR4) tripping off on "Power Load" for all the drawers.

Trouble report 65 (01 Feb 2024; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV94 tripped off on Cold-Cathode Gauge 1 Low/High

Trouble report 66 (30 Jan 2024; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: 12 cavities tripped off at the same time. All trips were due to reflected or forward power. Cavities came back on without issue. Issue occurred a second time with different set of cavities.

Trouble report 67 (19 Jan 2024; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV87 tripped off on Bias Tee Low/High.

Trouble report 68 (16 Jan 2024; department Radio Frequency; investigator Chad Smith; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: The LLRF controller for CAV86 lost communication with the IOC.

Trouble report 69 (11 Jan 2024; department SRF and Superconducting Magnet; investigator Jack Wells; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Several cavities keep tripping MPS off. CAV2 (CNTLR2) don't fully trip off but CAV4 (CNTLR4) trips on cavity field low. CNTLR4 tuner error readback shows values near 65,500. Mike Hudson is attempting to change the cavity heater settings to fix this.

Trouble report 70 (11 Jan 2024; department Radio Frequency; investigator Noah Cage; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV9 drive amplifier tripped off. Cannot reset and turn on (error message says high drain current). At the racks one of the HBH modules has a fault

Trouble report 71 (23 Dec 2023; department Ion Sources and CAV9; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 LLRF interlocked on excessive reflected power. CAV9 was set to 106.9kV, 0.0 degrees.

Trouble report 72 (19 Dec 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Having issues turning on cavity CAV63. Tripped on spark detector 0.

Trouble report 73 (03 Dec 2023; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF cavity CAV68 tripped off on spark detector 0.

Trouble report 74 (29 Nov 2023; department Electrical Engineering; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 Solid state amplifier interlocked. Flow rate of the CAV9 appears to be bad.

Trouble report 75 (07 Nov 2023; department Electrical Engineering; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV53 amplifier tripped. When it was reset and attempted toggled to power on, it tripped again. 3 times, it tripped on PS drain voltage low in drawer 4 of pallet 1,2, & 3. The 4th time it was reset, it interlocked only on Drain current in drawer 4 of pallet 2. After that it stayed on.

Trouble report 76 (04 Nov 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV13 cavity has been tripping with incsing frequency on spark detector 0. In the last 48 hours (11/04/2023) there have been 32 trips. Each trip lasts 1-2 minutes, accumulating to 32-64 minutes of UOF.

Trouble report 77 (29 Jul 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV36 tripped 2 times on excessive forward power. Contacted SRF on call: John Doe Ramping the cavity to a lower setpoint, waiting a minute, and incsing by a little to slowly walk it up to the original setpoint of 7.03 MV/m resolved the issue.

Trouble report 78 (29 Jul 2023; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV36 (last cavity in cryomodule) tripped on excessive forward power (instant). Reset and tried to ramp back on. Cavity ramped to set-point (7.03 MeV/u) then tripped on excessive forward power (instant) again. Contacted John Doe, who requested we turn off and then ramp back on. Cavity tripped on same interlock. Contacted Jonah Test for assistance. Jonah Test requested to set the cavity to a lower set-point and slowly ramp to intended set-point. Resulted in about 25 minutes UOF

Trouble report 79 (25 Jul 2023; department SRF and Superconducting Magnet; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV38 tripped off. Used Field Reduce/Recover to get the cavity back on.

Trouble report 80 (25 Jul 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV23 tripped off. Cavity field low d not ok.

Trouble report 81 (25 Jul 2023; department SRF and Superconducting Magnet; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity at CAV7 tripped. S21 check light d NOK.

Trouble report 82 (25 Jul 2023; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: All RF tripping off on PLL Unlocked. This happened again this morning at 05:16 and also happened last week 16-Jul-23 at 23:51

Trouble report 83 (20 Jul 2023; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped off with a latch on spark detector 0 disconnected, which coincided with BMIS tripping off, causing UOF.

Trouble report 84 (07 Jul 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV72 tripped off twice on amplifier fault. The amplifier tripped on run permit not okay and wrong power off sequence.

Trouble report 85 (26 Jun 2023; department SRF Systems Engineering and Testing; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV45 tripped on excessive reflected power. Reset and tried to turn back on, but cavity tripped on S21 NOK. Contacted Jonah Test and troubleshooted over the phone with manually turning on cavity, but cavity was still unable to be turned on. Jonah Test suspected a calibration issue and requested John Doe to be contacted to assist. John Doe was required to come to the lab to work on the issue.

Trouble report 86 (11 Jun 2023; department Radio Frequency; investigator Jane Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV6 tripped off on excessive reflect power 3 times in an ~hour

Trouble report 87 (05 Jun 2023; department Radio Frequency; investigator Chad Smith; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV82 and CAV88 keeps tripping off on excessive reflected power. Amplifier for CAV82 also keeps tripping off.

Trouble report 88 (31 May 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV1,CAV2, CAV3 cavities (controllers CNTLR1, CNTLR2, CNTLR3) have been frequently tripping MPS while not having the cavities trip off. It started occurring yesterday afternoon and seems to becoming more frequent. All Cavities are having this issue, however CAV25, CAV65, and CAV85 are also causing the trips. All these issues are occurring at the same time.

Trouble report 89 (26 May 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV82 will not turn on. Initially turns on at ~0.63 MV/m then trips off after a few seconds. S21 check is bad.

Trouble report 90 (26 May 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: MPS tripped off from CAV98. Cavity tripped back to amplifier and will not reset. Bryan John and John Doe are in control room investigating the cause.

Trouble report 91 (21 May 2023; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV72 amplifier tripped on 'run permit not ok' and 'wrong power off sequence.' Reset per E. Jonah Test instruction and amplifier turned back on.

Trouble report 92 (10 May 2023; department SRF Systems Engineering and Testing; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV38 has interlocked off for Excessive Reflected Power (Abs.) 16 times in the last week. Recovering from this issue requires 3-5 minutes before beam delivery can be restarted. Looking at the archiver, this problem occurs more often when the cavity setpoint is gter than 4.5 MV/m (currently set to 4.96MV/m).

Trouble report 93 (04 May 2023; department Radio Frequency; investigator Noah Cage; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV73 & CAV84 amplifiers tripped off while in beam operation, requiring replacement of the rack's device control unit.

Trouble report 94 (01 May 2023; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV101 has tripped MPS three times in the last hour by latching in MPS but not tripping NOK. The cavity stays on every time. This has happened in the past, but could not find a previous trouble report completed.

Trouble report 95 (29 Apr 2023; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV72 amplifier would not turn on. It seems as if it wont turn on because the run permit not ok bit keeps going bad.

Trouble report 96 (28 Apr 2023; department Radio Frequency; investigator Jane Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 amplifier tripped off and the anode was unable to be turned back on.

Trouble report 97 (25 Apr 2023; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Amplifier for CAV79 will not turn on. No clear interlocks preventing it from turning on.

Trouble report 98 (25 Apr 2023; department SRF Systems Engineering and Testing; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV7 will not turn on. S21 check LED is bad.

Trouble report 99 (14 Apr 2023; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV14 tripped off on amplifier fault. The amplifier error details showed a latch for 'Wrong power off sequence' and 'Run permit not OK'. It was reset and toggled ON, it tripped on 'PS no 208V' in the section Drawer 2 - Pallet 1.

Trouble report 100 (05 Apr 2023; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: The RF calibration of the CAV10 phase is off by 30 deg. To find this error we spent 3 hours. There could be additional errors in the downstm cavities.

Trouble report 101 (05 Apr 2023; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 continues to trip MPS without tripping itself off.

Trouble report 102 (24 Mar 2023; department Front End; investigator Jonah Test; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV102 tripped off on excessive reflect power(S11) ~4 times. Re-conditioned the cavity from 20kV to 75kV. It tripped off another 2 times on S11, then the 3rd time it turned on.

Trouble report 103 (12 Mar 2023; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV1 tripped off multiple times due to Amplitude feedback unlocked. Amplitude loop is in LLRF controller CNTLR1. SRF was called to investigate

Trouble report 104 (12 Mar 2023; department Radio Frequency; investigator Noah Cage; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV11 amplifier will not stay on and will need to be replaced, which is preventing beam delivery.

Trouble report 105 (10 Mar 2023; department Electrical Engineering; investigator Noah Cage; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Cavity CAV27 tripped. Amplifier for this cavity has an error that ds "PS no 208V".

Trouble report 106 (21 Feb 2023; department Front End; investigator Jonah Test; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV2 keeps tripping off immediately. Have to auto condition which takes ~10-15 minutes

Trouble report 107 (12 Feb 2023; department Electrical Engineering; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 tripped off. Main Amplifier went all the way back to "Tune Anode and Screen" was able to be reset but it will take time to recover temperature.

Trouble report 108 (03 Feb 2023; department Front End; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped and failed to re-start automatically. Restarted by operator without issue but it caused 15 minutes of UOF.

Trouble report 109 (03 Feb 2023; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV87 tripped back to amplifier following a vacuum spike

Trouble report 110 (02 Feb 2023; department Front End; investigator Jonah Test; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV101 tripped off due to vacuum spike. Vacuum spike to ~6 utorr and quickly recovered.

Trouble report 111 (27 Jan 2023; department SRF and Superconducting Magnet; investigator Jack Wells; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV4 tripped off, and took much longer than normal to be able to be turned back on.

Trouble report 112 (24 Jan 2023; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: SRF cavities producing unusual amounts of x-rays. As a note multiple cavities tripped off at around the same time as the amount of xrays being produced.

Trouble report 113 (14 Dec 2022; department SRF and Superconducting Magnet; investigator Jack Wells; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: MPS trip due to several cavities. Cavities do not actually trip off, but phase seems to fluctuate enough to trigger MPS. Contacted Jonah Test about this and he says that every cavity experienced a "heartbeat" issue that triggered this

Trouble report 114 (13 Dec 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV65 tripped off several times and needed to have its amplitude reduced in order to run, which caused ~5 hours of UOF.

Trouble report 115 (08 Dec 2022; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV87 tripped. A vacuum spike tripped the LLRF PLC, as well as the Bias Tee, preventing amplifier from turning on. After those were reset, amplifier could turn back on.

Trouble report 116 (05 Dec 2022; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF cavity CAV84 trips on startup after. Interlock due to excessive forward power (inst.), often occurs 3-4 times before stable operation.

Trouble report 117 (16 Nov 2022; department Radio Frequency; investigator Jane Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV1 resonance control is unstable.

Trouble report 118 (14 Nov 2022; department Radio Frequency; investigator Jane Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV34 interlocking regularly on excessive forward power (inst.).

Trouble report 119 (14 Nov 2022; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: The phase offsets of four cavities relative to the RF clock signal have changed: CAV50 (83 deg change) CAV10 (36 deg change) CAV46 (58 deg change) CAV56 (92 deg change) The field calibration change of these cavities was not investigated, but it is definitely less than 20%. This kind of change relative to the reference clock is difficult to catch, and so far could be detected only via beam acceleration.

Trouble report 120 (08 Nov 2022; department Radio Frequency; investigator Mike Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: During operation, the CAV9 amplifier tripped off. Upon closer inspection in the front end noticed the module #8 tripped off due to arc fault. Contacted D. Brock Brady and J. Noah Cage for assistance

Trouble report 121 (17 Oct 2022; department Radio Frequency; investigator Chad Smith; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV8 tuner was inserted beyond the inner limit switch and is stuck.

Trouble report 122 (18 Sep 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: Had issues turning on two cavities. They would not ch their setpoints (5.6) and seemed to be stuck around ~2.

Trouble report 123 (22 Aug 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: A cavity CAV82 tripped three times on excessive forward power (inst.) between 3:00 PM to 11:00 PM.

Trouble report 124 (30 Jul 2022; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV7 tripped off due to Spark Detector 0 as the first fault.

Trouble report 125 (25 Jul 2022; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF CAV11 tripped off. This occurred due the amplifier tripping off. The amplifier tripped off due to Water-flow.

Trouble report 126 (21 Jun 2022; department Electrical Engineering; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped on Excessive Reflected Power. The interlock could be cleared quickly and the CAV9 recovered with the Auto Startup script. Beam-time lost to experiment was over 10 minutes.

Trouble report 127 (16 Jun 2022; department Radio Frequency; investigator Chad Smith; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV5 cavity and amplifier tripped off due to PLC interlock (CNTLR5 interlock status latched). PLC and amplifier were reset, however the cavity stayed interlocked on Bias Tee Low/High, which caused most of the downtime.

Trouble report 128 (16 Jun 2022; department SRF and Superconducting Magnet; investigator Jack Wells; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV11 tripped off. Reset and turned it on, but it had trouble ramping to set point. After recovering, the field calibration seems to have changed.

Trouble report 129 (15 Jun 2022; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV66 amplifier fault (Wrong power off sequence).

Trouble report 130 (13 Jun 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV7 tripped off, in attempting to turn on the cavity, other cavities started having issues getting to field.

Trouble report 131 (12 Jun 2022; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Issue with CAV101 where the setpoint was not matching the electric field dback. Turns out it was an amplifier issue that occurred after the drawer was swapped last week

Trouble report 132 (04 Jun 2022; department SRF and Superconducting Magnet; investigator Jack Wells; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: SRF cavity CAV42 tripped off.

Trouble report 133 (03 Jun 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV10 tripped off. Called Jim Noals for support.

Trouble report 134 (02 Jun 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV4 tripped off causing MPS to trip the beam.

Trouble report 135 (31 May 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV7 tripped off and is having issues being restored.

Trouble report 136 (28 May 2022; department Radio Frequency; investigator Mike Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 tripped off, also turning off the Anode, which stopped beam operation.

Trouble report 137 (27 May 2022; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV101 tripped off twice today due to "Wrong Power off sequence" for the amplifier.

Trouble report 138 (27 May 2022; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV84 tripped off. Will not Re-Start.

Trouble report 139 (23 May 2022; department Radio Frequency; investigator Jane Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV101 interlocked off again on a solid-state amplifier fault

Trouble report 140 (18 May 2022; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: SRF cavity CAV69 tripped off. Segment manager reports this also tripped earlier in the week.

Trouble report 141 (15 May 2022; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV85 tripped off on Bias Tee Low/High. This status for the Bias Tee is 'Shorted'. Attempted power cycling the supply but that did not help.

Trouble report 142 (07 May 2022; department Radio Frequency; investigator Mike Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 amplifier tripped off. Upon inspection in the front end, noticed that module 6 was faulted. Contacted Mike Hudson and he contacted John Noah Cage and Dan Brock Brady.

Trouble report 143 (28 Apr 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Numerous SRF cavities tripped off multiple times. Occurred over course of ~1hr.

Trouble report 144 (26 Apr 2022; department Radio Frequency; investigator Noah Cage; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity CAV6 tripped due to amplifier fault.

Trouble report 145 (29 Mar 2022; department SRF and Superconducting Magnet; investigator Jim Noals; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: SRF cavity CAV91 trip. Unable to recover cavity.

Trouble report 146 (19 Mar 2022; department Accelerator Systems; investigator Jonah Test; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: 1st buncher will not turn back on. Attempted the auto-conditioning script but that also failed. Contacted John Doe to come in and take a look. Had to manually turn the buncher on

Trouble report 147 (09 Feb 2022; department Radio Frequency; investigator Mike Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 will not run at 49.5kV without a HV final anode interlock, DC off. Reduced amplitude to 43.6kV to keep it on and warm until RF group can address.

Trouble report 148 (07 Feb 2022; department Radio Frequency; investigator Mike Doe; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: While conditioning the CAV9, it tripped off on an amplifier module fault. Contacted Mike Hudson and John Noah Cage and they discovered that it was due to an arc fault. They will fix this issue Monday.

Trouble report 149 (03 Feb 2022; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Medium; solved Yes; preventive action Pending; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV61 cavity field calibration changed.

Trouble report 150 (13 Dec 2021; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Auto-start failed to turn on CAV13. Always trip on instant forward high interlock when switching amplitude loop from open to close loop.

Trouble report 151 (13 Dec 2021; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV101 tripped off multiple times during, causing UOF.

Trouble report 152 (13 Dec 2021; department SRF and Superconducting Magnet; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 cavities trip off regularly while running. First issue was 10:20 on 7 December, but this occurred most days of running.

Trouble report 153 (24 Nov 2021; department Radio Frequency; investigator Jane Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Ran into issue where the amplifiers for the CAV5 cryomodules could not turn on. According to Dan Brock Brady with the amplifier issues - The amplifier supplier said the error message indicates an issue with AC input voltage. This would be consistent with multiple rack systems failing simultaneously. Chuck Gaus is going out to check the 208V for each phase in the panel.

Trouble report 154 (19 Nov 2021; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV2 Tripped off while running, and was difficult to restore. There seems to be issues with the LLRF controller (CNTLR2). CNTLR2 snapshot saved as CNTLR2.csv.

Trouble report 155 (29 Oct 2021; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Third LEBT buncher tripped MPS twice within 5 minutes.

Trouble report 156 (25 Oct 2021; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV15 cavity would not turn on. When the Start command was given the status changed to Busy as expected, but the dback did not ramp up. Usually the system will attempt to start for ~10 seconds and then interlock if it does not ch its setpoint. In this case the dback never incsed but the status continued to be Busy past the timeout. We tried toggling the Off button from the RF page but the status still didn't change. We went into the LLRF details and toggled the Enable button which caused the supply to interlock on Cavity Field Low. Once the status changed to Intk, the supply could be reset and Started from the RF page. It ramped up with no further issues.

Trouble report 157 (13 Aug 2021; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: LLRF controller reports false spark detector interlock.

Trouble report 158 (11 Jul 2021; department Radio Frequency; investigator Jane Doe; risk Low; solved Yes; preventive action Complete; corrective action effectiveness Not Needed; preventive action effectiveness Complete). Problem: Jim Noals reported that CAV5 amplifiers were unable to be turned on.

Trouble report 159 (17 May 2021; department Electrical Engineering; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV32 RF amplifier failed (no 208VAC fault). Circuit bkers in power distribution unit (PDU) were tripped for drawers 1 and 4.

Trouble report 160 (09 Apr 2021; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: MPS fault due to CAV9 latch present in MPS CAV5. No interlock present on CAV9, no indication of anything wrong. Latch reset in MPS only.

Trouble report 161 (26 Mar 2021; department Radio Frequency; investigator Tommy Nash; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Pending; preventive action effectiveness Pending). Problem: CAV9 wont startup while trying to turn on using autostart. It trips on S11 fault immediately upon trying to start.

Trouble report 162 (16 Mar 2021; department RF Engineers; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 amplifier tripped. No latched fault LEDs on individual anode power supply modules. PS controller showed TEMP fault.

Trouble report 163 (15 Dec 2020; department Radio Frequency; investigator Tommy Nash; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Random LLRF MPS output trips on random cavities during beam operations. Tripped MPS which led to interlocks on the LLRFs.

Trouble report 164 (13 Oct 2020; department Radio Frequency; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: The LLRF controller CAV65 output phase jumps occasionally with phase loop open. This has caused frequent trips for cavity CAV1.

Trouble report 165 (09 Oct 2020; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: On 12/11/2019, the cavity channel of the LLRF controller for CAV67 ding lower than expected. Similar issue happened on 12/4/2019 on the reverse channel of the LLRF controller for CAV33.

Trouble report 166 (09 Oct 2020; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: The LLRF controller for CAV74 was found off during PPS test on 9/30/2020. The controller was used during the night shift SRF commissioning (ends at 11 pm) on 9/25/2020.

Trouble report 167 (26 Feb 2020; department Radio Frequency; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: MPS continues to trip due to CAV89. There were 4 trips in a span of 20 minutes.

Trouble report 168 (20 Jan 2020; department Radio Frequency; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 Amplifier: Anode power supply 303 module #2 tripping on "line fault".

Trouble report 169 (24 Oct 2019; department Radio Frequency; investigator Tommy Nash; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete; work control plan WCP-7798). Problem: The bias tee used for CAV746 has a faulty SHV connection. This was confirmed by trying to measure its 10M Ohm shunt resistance through a high voltage cable and finding a capacitive ding. The problem followed the bias tee when high voltage cables were swapped with a neighboring tee. The faulty bias tee was replaced with a new tee and taken out of the for evaluation and warranty repair.

Trouble report 170 (17 Oct 2019; department Radio Frequency; investigator Jane Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Quality issue with 3-1/8" RF flex lines. In summary, 42 of the 63 parts on pallet are bad. 11 of 42 failures have short/compressed outers (< 18? total length). 31 of 42 failures have long/stretched inners. 15 of 63 total parts (4 good, 11 bad) didn?t have serial numbers stamped on the flanges.

Trouble report 171 (02 Oct 2019; department SRF Systems Engineering and Testing; investigator Jim Noals; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Multiple cavity trips occurred all week (9/23/19-9/27/19) resulting in MPS trips which blocked the beam.

Trouble report 172 (26 Sep 2019; department RF Engineers; investigator John Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: SRF cavity auto-start sequence takes ~3 minutes, 12 seconds to turn on a single cavity. When doing phasing of all 15 cavities, this means the total time spent waiting for cavities to turn on is at least 45 minutes. The turn on time was previously much shorter.

Trouble report 173 (25 Sep 2019; department Radio Frequency; investigator Tommy Nash; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: HPRF amplifier for CAV5 turned off unexpectedly. No LLRF or PLC trips seen at time of event. Error check was performed; last error recorded by amplifier did not coincide with time of turn off. It seems that the amplifier turned itself off.

Trouble report 174 (23 Sep 2019; department Radio Frequency; investigator Jane Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Multiple cavities tripped simultaneously on high reflected power LLRF and/or amplifier interlocks.

Trouble report 175 (17 Jul 2019; department Radio Frequency; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 was tripped by amplifier Grid voltage low interlock at 5:24PM during RF power ramping up to ~50 kW in CW mode. The Grid voltage dropped to 21V from 320V, and the Grid current raised up to 1200mA from 320mA. See attached plots.

Trouble report 176 (03 May 2019; department SRF Systems Engineering and Testing; investigator Jack Wells; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: Cavities in cryomodules do not meet frequency specification after bunker test

Trouble report 177 (18 Apr 2019; department CAV9 and Bunchers; investigator Bryan Jordan; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV9 Fast Shut down failed because there was an IOC that was turned off. ops/IOC is where the PVs are stored. Turns out, some people do not have access to run the fast shut off.

Trouble report 178 (17 Feb 2019; department RF Engineers; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV31 cavity tripped off twice and auto start could not get it back on. The first time it tripped I was able to start it manually and then switch over to auto start. It stayed on for about 15 minutes before tripping again. This time I had to manually start it twice before it stayed on and switching to auto start afterwards tripped it back off again. I ended up having to leave it in manual mode to keep it on for 2+ hours.

Trouble report 179 (16 Feb 2019; department RF Engineers; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: CAV31 will not run lower than 1.0 MV/m in closed loop. Runs fine in open loop at 0.47 MV/m (did not try to run lower). This required a re-phasing of the last couple of running cavities in order to meet the energy requirements of the experiment. It is important that all Linac cavities be able to run at the lowest possible setpoint to give the widest range/adjustment of beam energy.

Trouble report 180 (12 Feb 2019; department RF Engineers; investigator Mike Doe; risk Medium; solved Yes; preventive action Complete; corrective action effectiveness Complete; preventive action effectiveness Complete). Problem: CAV9 tripped off at 5:33 AM. Auto-start script running was unable to get it restarted. CAV9 cavity cooled down to room temperature. Movable tuners/feedforward phase was not configured to allow it to start in this condition: kept tripping on excess S11 reflected power. Feedforward phase had to be adjusted to 50 degrees from 20 degrees to get the RF on. Normal users do not have access to this PV to change and therefore cannot complete a cold start.

Trouble report 181 (18 Dec 2018; department RF Engineers; investigator John Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: Cavity auto restart for CAV111 cavity failed to restore correct set point of 4.051 to the cavity amplitude.Instead it set the cavity amplitude to 4.1. Resulted in momentary loss of 30% of user's count rate.

Trouble report 182 (06 Jul 2018; department Electrical Engineering; investigator Mike Doe; risk Low; solved Yes; preventive action Not Needed; corrective action effectiveness Not Needed; preventive action effectiveness Not Needed). Problem: RF cavity in CAV35 or CAV5 has tripped off with an error of "Amplifier Power Supply Bad". Will not reset.
