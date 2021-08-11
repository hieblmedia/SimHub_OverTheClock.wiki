### ★ Is SimHub required?
Yes. It's an SimHub Plugin to provide basic data. Many already use SimHub for some kind of hardware.\
The target is to use less programs as possible. [Get started](https://github.com/hieblmedia/SimHub_OverTheClock/wiki).

### ★ Cars disapear in iRacing. How can i fix it?
> You have to set `maxCars to 63` or more and set your internet connection to the highest value in your iRacing Account page ([see Screenshot](https://user-images.githubusercontent.com/183510/126860142-355d85df-56f8-4a65-a34c-e7ccb353572a.png)).\
> You can read more about this topic in the [iRacing Support page](https://support.iracing.com/support/solutions/articles/31000149355-connection-type-max-cars).

### ★ There are some Hot-Keys?
> * Show/Hide the Window Overlay: `AltGr+H` or `Strg+Alt+H`
> * Toggle Edit Mode: `AltGr+O` or `Strg+Alt+O`
> * Show/Hide Settings: `AltGr+S` or `Strg+Alt+S`
> * Reload the Window Overlay: `AltGr+R` or `Strg+Alt+R`
> * And you can force the Setup Cover by define an key in SimHub Controls - see [Widget: Setup Cover](./Widget:-Setup-Hider-Cover)

### ★ Does it work in Fullscreen Mode?
> Yes and no. Some Games/Sims have an In-Game Browser to inject the overlay directly.\
> Known are:
> * **RaceRoom:** Add “-webdev -webHudUrl=http://the-overlay-url” to the game launch arguments

### ★ Does the overlay support VR?
> **Unfortunately not native currently.**
> But you can use the [OVR Toolkit](https://store.steampowered.com/app/1068820/OVR_Toolkit/) avaialble on Steam. Maybe it supports your VR Headset.  
> **In RaceRoom** you can use the webHud feature: Add “-webdev -webHudUrl=http://the-overlay-url” to the game launch arguments.  
> _If anybody(you) has the knowlegde to provide good native VR support you can contact me._

### ★ It it possible to include other external DashBoards, Widgets, Chat, WebPages?
> Yes. It just must be accessible by an URL. See [Custom Url (iframe)](./Widget:-Custom-URL-(iframe))

### ★ Can i use the overlays with an Tablet/Smartphone?
> Yes. You just have to replace localhost to your computers IP adress.\
> For example:\
> http://`localhost`:8888/OverTheClock/overlay/…. must be changed in in http://`192.168.2.654`:8888/OverTheClock/overlay/…\
> \
> _If it does not work, maybe you have to check your Firewall Settings and open the port 8888 to get it work._

### ★ How to get an Advanced License
Go into the the SimHub Plugin settings and click on "Get License".\
You can also Renew/Re-Validate your active license here.
  
![](https://user-images.githubusercontent.com/183510/126873328-5ac38bc9-ef58-4346-a512-bcbad4b6a14d.png)
  
After click you will be redirected to the License Page and will be synchronised with the Plugin.  
If you open SimHub now you should see your license.  
![](https://user-images.githubusercontent.com/183510/126873485-aff7706e-48e4-4ce5-be8a-2050e9280a12.png)
