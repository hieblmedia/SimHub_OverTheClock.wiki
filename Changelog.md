General:
==============================
First of all.
Many changes under the hood are happened to get prepared for future updates. This includes many code cleanup and simplification.
I had to prefer these things. That's why there has been no update for a long time.
So this update is more technical.
The focus can be more on all the details now and get into of all the feedback I have from you all.

~~~~~~~~~~~~~
- Diff-Mode: New transmission mode to reduce network traffic. You can disable this mode in the plugin settings, if you have issues on data updates. (see: https://prnt.sc/1u257j4)
  Advantages from this:
  - Uses a bit more CPU because of the data comparison. But if you open the overlay a second/third time for streaming in OBS and so on. There is nearly o extra usage and less CPU Usage as before.
  - Up to 90% less network traffic
  - And as a result, fewer optical updates and a bit less GPU usage.
  - If you have some issues you can disable the Diff-Mode it in the plugin settings and give feedback what happened to improve this mode.
  - High Performance Mode is enabled by default in line to the new DiffMode.
~~~~~~~~~~~~~
- Added LapTracking for each opponent to provide sector times and so on in future
   - In case of the LapTracking feature a more accurate gap/delta calculation is enabled and active on first valid laps for each car class.
     Best reference laps for each car class will be stored for next time.
     If your CPU Usage is to high, try to disable this (see: https://prnt.sc/1u3p2xy)

- Added Occurrence/Event system to track things like off-tracks, slow cars etc. For inspection for future tools.
~~~~~~~~~~~~~
- ffmpeg.dll error message: Some fixes to try to fix the ffmpeg.dll thing which sometimes was appearing. Hope this is fixed now.
- Improved hiding frozen cars on track if group is changed or to smooth network lags
- Fixed some logical things in the relative/delta gap calculations to improve the accuracy and performance.
- Encrypted License Key now stored in settings file instead in Windows Registry to avoid removing the license from Clean-Up tools
- Some AutoStart improvements. Added some delay on start and some other checks. (hope it helps, sometimes autostart was not executed)
- Added LapTime recording for each opponent to provide more accurate relative/delta gap calculations per each session (also for spectators only).
- In case of LapTime recording also sector times recorded for each opponent now to provide some compare features later.
- SimHum minimum required Version check included.
~~~~~~~~~~~~~
- New Website (not live yet) with Shop and all the shitty law things is in work :D
- Built an API server (https://data.simhub.overtheclock.com/) - so you don't have to enter your iRacing login data for example anymore for various extra data. Maybe more useful stuff is possible with this service later.
~~~~~~~~~~~~~

InputMeter:
==============================
- Changed default speed of history chart
- Added options to adjust the
   - Chart History Speed
   - Input Value Style (default top),
   - Input Value Text Size
   - Show RPM value (default off).
- Vertical Style shows the value with 2 decimals. The other styles showing values with 2 digits only to keep in place.
  <1% shows decimals only to check pedals flickering to adjust your deadzone, 100% shows an arrow up.

Leaderboard/Relative:
==============================
- Some Delta/Gap fixes
- Reduced the update rate for gap/delta calculations. So it looks more calm :D
- Changed Gap column label in relative settings to prevent misunderstandings.

TrackMap/Relative
==============================
- Freezing opponents should be removed correctly now (also on group change in practice servers)


=============================
AFTER UPDATE, PLEASE CHECK: !!
=============================
 - Check your license in the plugin settings. If it's wrong click the re-validate/get license button to sync
 - IRacing login is replaced with iRacing CustomerID. Just start iRacing once as driver to auto-fill or put your iRacing CustomerID manually here (see: https://prnt.sc/1u28m10)
=============================