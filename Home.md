# Welcome to the pvbrain2 wiki !
![IMG_3917-2](https://github.com/SeByDocKy/pvbrain2/assets/82636574/550d954e-dd91-4fb5-95bf-fa37be141d11)
<br/>



### The PCB tour :
- [Seen on the different areas of the map](../wiki/Seen-on-the-different-areas-of-the-map).
> Also, find all BOM <sup>_(Aliexpress and Amzon links)_</sup> and some extra information in this <sub>[![Google Docs](https://img.shields.io/badge/Google_Docs-_-black?logo=google&style=social)](https://docs.google.com/spreadsheets/d/e/2PACX-1vQqTCFvosqLe3oL8kCYauC0Lip-PFoYXdSaXtiM5O0mfbqNR286LAmPG_ngkzn3vveCUbP-QugC6HAZ/pubhtml#)</sub> <sup>_(in French)_</sup>.

*********************************************************************************************************

### What to do first ?
When receiving the card, if you have chosen to receive the pre-soldered card, **do not plug any module**.<br/>
Started by installing the fuses, then adjusting the steps downs *if necessary* starting with 5V, then 3V3
Once the voltages have been correctly adjusted and/or controlled, the different modules and the ESP can be plugged.<br/>

*********************************************************************************************************

### How to Use:
* [BME280](https://github.com/SeByDocKy/pvbrain2/wiki/BME280)
* [Dallas](https://github.com/SeByDocKy/pvbrain2/wiki/DALLAS)
* [DC Input](https://github.com/SeByDocKy/pvbrain2/wiki/DC-Input)
* [DC Output](https://github.com/SeByDocKy/pvbrain2/wiki/DC-Output)
* [Onboard LED](https://github.com/SeByDocKy/pvbrain2/wiki/Bicolor-LED-or-two-LED-Socket)
* [SX1509 GPIO Extender](https://github.com/SeByDocKy/pvbrain2/wiki/SX1509-GPIO-Extender)
* RJ45 ports
* [WK2168](https://github.com/SeByDocKy/pvbrain2/wiki/WK2168)
* MCP2515
* UART JST-XH outputs
* [TTL ISOLATOR](https://github.com/SeByDocKy/pvbrain2/wiki/TTL-ISOLATOR)

*********************************************************************************************************

### How to install the (ESPhome) Software:
- __First of all be sure you have installed on your machine the ESP32 S3 driver from [Sillicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads).__

__Classic procedure :__

> <details>
><summary>Click here for show the Classic procedure. :arrow_heading_down:</summary>
> 
> :back:
> - :one: :heavy_minus_sign: Retrieve the [PVbrain 2.0](https://github.com/SeByDocKy/pvbrain2/archive/refs/heads/main.zip) zip (by right clicking) and save it into a new created folder, eg. /pvbrain2
> - :two: :heavy_minus_sign: Uncompress the zip file into your local folder (/pvbrain2) or into your/config/esphome folder of HASSIO (use samba share to transfer the uncompressed files).
> - :three: :heavy_minus_sign: Open your esphome's secrets.yaml file and check if wifi_ssid, wifi_password and ap_password variables are correctly corresponding with your local WiFi informations. 
> - :four: :heavy_minus_sign: Edit the PVbrain2.yaml and comment/uncomment each package according to your own solar setup. 
> - :five: :heavy_minus_sign: Compile and upload the code on your ESP32 S3 device.
> </details>

__Dummy procedure (for newbabies) :__

> <details>
><summary>Click here for show the Dummy procedure. :arrow_heading_down:</summary>
>
> :back:
> - :one: :heavy_minus_sign: Create/sign in a [Github](https://github.com/) accompt. You can create it faster with OAuth2 via your google account for example. 
> - :two: :heavy_minus_sign: Open the following [Gitpod](https://gitpod.io/#https://github.com/SeByDocKy/pvbrain2/tree/main) link. 
>   - The first time you will need also to sign in into gitpod framework for example with your previously created Github account.
> - :three: :heavy_minus_sign: When logged into Gitpod, you will see during the ESPhome installation, some log lines printed in the terminal. 
>   - Wait a couples of minutes to let finish the processus. 
>   - When done, press the "Open Browser" located at the botton right of the Gitpod page. 
>   - It should open a new webpage with the ESPhome Dashboard.
> - :four: :heavy_minus_sign: On the ESPhome Dashboard, click first on "secret" button located at the top right corner. 
>   - Replace "xxxxxxxx", "yyyyyyyy" and "zzzzzzzz" with your own WiFi SSID/password and AP informations (AP password will allow to access to your PVbrain2 if your WiFi/LAN is down). 
>   - Be aware, WiFi password must be a minimum of 8 caractars. 
>     - If not, you will need to change your WiFi password correspondly. 
>   - Click on "save" and quit the secret page by clicking on the top left cross.
> - :five: :heavy_minus_sign: Click on "Edit" for the PVbrain2 model. 
>   - Comment and/or uncomment each package according to your own solar setup and save the file. (Tip: you can comment/uncomment several lines simultaneously by selecting the lines and press on CTRL + /)
> - :six: :heavy_minus_sign: Plug your ESP32-S3 with a USB data cable first then the on top right corner, choose "Install" then on "Plug into this computer" to compile the firmware. It can be a long processus !!!. 
>   - Wait a couple of minutes (it first compile the code at background during 3-4min) then it starts the flashing part. 
>     - You should see a progression bar running when flashing.
> - :seven: :heavy_minus_sign: You finished the flashing procedure. 
>   - If you entered correctly your WiFi informations in the secrets.yaml file, you should see a notification in Home Assistant asking you to accept a new ESPhome device. 
>   - Accept it... __You finished!!!!__
> </details>

> <details>
><summary>Click here for show the French YouTube video of the Dummy procedure. :arrow_heading_down:</summary>
>
> :back:
>
> [![youtube_Dummy_procedure](https://github.com/SeByDocKy/pvbrain2/assets/82636574/12d9a2b0-adf0-412d-a7bb-ccc5b8956d41)](https://www.youtube.com/watch?v=R9PXNV0ayU4)
> <br/>_Video in French._
> </details>

*********************************************************************************************************

### See also:
| **Release PVbrain 2 Youtube Live event:** | **Presentation of the Project, the PCB and Addons cards by Dackara:** |
| :-----------------------: | :-----------------------: |
| [![youtube_live](https://github.com/SeByDocKy/pvbrain2/assets/82636574/b1cb5f1d-b5ad-48e0-927c-dcc7093ea610)](https://www.youtube.com/watch?v=e8uBhS54MFE) | [![youtube_dackara](https://github.com/user-attachments/assets/36b95eb4-e71f-4392-b056-08350e7bf3b9)](https://youtu.be/0FxQcrgmYuU) |
> _Video in French._  <br/>
<br/>

<br/>

![IMG_3918-2](https://github.com/SeByDocKy/pvbrain2/assets/82636574/63e93eab-dc39-4424-922a-758a7f207fe7)