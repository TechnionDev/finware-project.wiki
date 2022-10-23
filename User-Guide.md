- [Installation](#installation)
  * [Setup Raspberry Pi](#setup-raspberry-pi)
    + [Step 1 - Installing our image on your microSD card (microSD must be `32` GB or more)](#step-1---installing-our-image-on-your-microsd-card--microsd-must-be--32--gb-or-more-)
    + [Step 2 - Power on your Raspberry Pi](#step-2---power-on-your-raspberry-pi)
    + [Step 3 - Connect Raspberry Pi to WiFi](#step-3---connect-raspberry-pi-to-wifi)
    + [Step 4 - Personalize RPi](#step-4---personalize-rpi)
  * [Setup the E-Ink display](#setup-the-e-ink-display)
    + [Required Hardware](#required-hardware)
- [Quickstart](#quickstart)
  * [Configuration Portal](#configuration-portal)
    + [Step 1 - Add Credit Cards](#step-1---add-credit-cards)
    + [Step 2 - Personalize Configuration](#step-2---personalize-configuration)

# Installation
## Setup Raspberry Pi
Firstly we will setup the Raspberry Pi and the server with which the E-Ink display will communication with.
### Step 1 - Installing our image on your microSD card (microSD must be `32` GB or more)
1. Download [our image](https://TODO-ADD-LINK) to your computer
2. **Launch Raspberry Pi Imager** on your PC. You can [download Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) if you don’t have it already

<img src="https://user-images.githubusercontent.com/10295509/191362481-41db7a9a-08e1-4317-97af-06ec33cb034a.png" width="400" />

3. **Select Use custom** from the Choose OS menu

<img src="https://user-images.githubusercontent.com/10295509/191362902-4f0d1c94-cff2-4b77-ad20-2ff5bf817373.png" width="400" />

4. **Select our image** from your downloads folder
5. **Select the microSD card** you wish to burn the image to

<img src="https://user-images.githubusercontent.com/10295509/191363100-c83d277d-e912-48a9-abf5-6b8ee565d9af.png" width="400" />

6. **Click Write**

<img src="https://user-images.githubusercontent.com/10295509/191363488-13f854ac-b56f-4152-afa4-a50939c75f45.png" width="400" />

### Step 2 - Power on your Raspberry Pi
1. Insert the burnt microSD into your Raspberry Pi
2. Connect the Raspberry Pi to a power source


### Step 3 - Connect Raspberry Pi to WiFi
1. Connect to the "Finware" WiFi access point from your smart phone, using the password: **`finware!`**
2. Open your browser on your smartphone and navigate to https://raspberrypi.local/wifi
<img src="https://user-images.githubusercontent.com/10295509/191369338-4b30bade-0eed-48e6-ac03-567aa8baa341.png" width="200" />
3. Select your WiFi network from the list, enter your password and submit


### Step 4 - Personalize RPi
1. Connect to your Raspberry Pi with SSH (`icst@finware.local`, default password: `icst`)
2. Generate a new certificate with the command: /opt/finware-project/configuration-portal/scripts/gen_cert.sh
3. Replace default `icst` password with your own secure password
4. Replace the default password (`password`) of the Configuration Portal to one of your choice through the config page (https://finware.local/config)


That's it, everything in the Raspberry Pi is configured. You can make sure it is up and running by navigating to https://raspberrypi.local/


## Setup the E-Ink display
The final product: 
![image](https://user-images.githubusercontent.com/62950966/197339261-4b23ff8c-5136-4759-8565-c0df87719803.png)


### Required Hardware
To achieve the final product you will need to get the following pieces:
Part | Explanation | Link
--- | --- | ---
T5 V2.3.1 | This is the E-Ink display | [Aliexpress](https://www.aliexpress.com/item/32869729970.html)
3.7V 2000mAh LI-PO Battery | The battery of the project | [Aliexpress](https://www.aliexpress.com/item/1005003688825515.html?_randl_currency=ILS&_randl_shipto=IL&src=google&src=google&albch=shopping&acnt=494-037-6276&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=17224210230&albag=137138456112&trgt=297309937605&crea=he1005003688825515&netw=u&device=c&albpg=297309937605&albpd=he1005003688825515&gclid=Cj0KCQjw7KqZBhCBARIsAI-fTKK8FslaJt2Ze30DonW47nTS3cblN_L16EftH8b-KVDqpdMF76qHDPgaAqWpEALw_wcB&gclsrc=aw.ds&aff_fcid=c1b13592ca794248ad5409d50cee8d79-1663753268617-09783-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=c1b13592ca794248ad5409d50cee8d79-1663753268617-09783-UneMJZVf&terminal_id=3ab60355abcc4728808f4ea4ccb8aa5e&afSmartRedirect=y)
3D Printed Case | The case that will hold all of the parts and will stick to the fridge |  [3D model](https://github.com/TechnionDev/finware-project/blob/master/eink-display/Finware%20Case%20Mk4.stl)
2 X Buttons 4.3mm | These are the `Next` and `Hide` Buttons | [Aliexpress](https://www.aliexpress.com/item/1005004496519915.html?_randl_currency=ILS&_randl_shipto=IL&src=google&src=google&albch=shopping&acnt=494-037-6276&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=17227136080&albag=136584076036&trgt=299423776478&crea=he1005004496519915&netw=u&device=c&albpg=299423776478&albpd=he1005004496519915&gclid=Cj0KCQjw7KqZBhCBARIsAI-fTKIp4SBYX7xBqo7bbv7LwmsXHCv0yQezxqafTTg-DNtttfPs4oPFRMUaAlYZEALw_wcB&gclsrc=aw.ds&aff_fcid=1d8c97d516a24323b8ad66674ffcf088-1663753144762-00111-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=1d8c97d516a24323b8ad66674ffcf088-1663753144762-00111-UneMJZVf&terminal_id=3ab60355abcc4728808f4ea4ccb8aa5e&afSmartRedirect=y)
Jumper Cables | Used to solder the different parts together
Magents| Used on the back of the case to stick to the fridge

# Quickstart
## Configuration Portal
The configuration portal (accessed at https://raspberrypi.local/) is used to configure and manage pretty much everything relating to the product, including the credit cards to use, the refresh rate of the display and more. 

After these quickstart steps, you will have real data shown on the E-Ink display.

### Step 1 - Add Credit Cards
The next step will be to add the credentials of each credit card you want to monitor
1. Connect to the same WiFi as the one you have configured for the Raspberry Pi
2. Navigate to https://raspberrypi.local/ and select the "Credit Cards" menu item
<img src="https://user-images.githubusercontent.com/10295509/191369689-531e10db-7d55-4666-802d-ef80146c9f0d.png" width="200" />

3. Press the `Add Account` button
<img src="https://user-images.githubusercontent.com/10295509/191369824-025d2f4c-50c6-4e4b-b35d-914dccf413f5.png" width="200" />

4. Select your credit card company from the list, enter the relevant credentials presented to you and press `Create`
<img src="https://user-images.githubusercontent.com/10295509/191370071-1e91a66a-c002-41e5-b601-7d1e2ca7d6e2.png" width="200" />

### Step 2 - Personalize Configuration
1. Navigate to https://raspberrypi.local/ and select the "General Config" menu item
2. Change any setting you want to be different from the default
    Setting Name | Explanation 
    --- | ---
    display_refresh_frequency_minutes| How many minutes should the display sleep for before updating it's local data from the Raspberry Pi
    expense_budget | Your approximated monthly budget you want to try and stay below
    month_cycle_start_day | On what day of the month you want to start reading your spending data from
    scrape_frequency_hours | Query the credit card companies for new data each `scrape_frequency_hours`

