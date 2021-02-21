##  Prerequisites 

1. Install Dafang Hacks using the [official instructions](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/blob/master/hacks/install_cfw.md).
2. Install Homebridge using the [official instructions](https://github.com/homebridge/homebridge/wiki).
3. Install homebridge-camera-ffmpeg using `sudo npm install -g homebridge-camera-ffmpeg --unsafe-perm`.
4. Install homebridge-dafang-mqtt-republish using `sudo npm install -g homebridge-dafang-mqtt-republish`.
5. Install Mosquitto on your device running Homebridge using `sudo apt install mosquitto mosquitto-clients`.
6. Enable and start Mosquitto with `sudo systemctl enable mosquitto` and `sudo systemctl start mosquitto`.

## Camera MQTT Configuration

1. Connect to your camera via SSH.
2. Make a copy of the example MQTT config: `cp /system/sdcard/config/mqtt.conf.dist /system/sdcard/config/mqtt.conf`
3. Edit the /system/sdcard/config/mqtt.conf file following the snippet below.

```
# Options for mosquitto_sub & mosquitto_pub
#USER=mqtt-user
#PASS=mqtt-password
HOST=10.0.1.190
PORT=1883

# Define a location
LOCATION="dafang"

# Define device name
DEVICE_NAME="catcam"
```

4. By default Mosquitto does not require authentication, so you can comment out USER and PASS.
5. Replace the IP after HOST with the IP address of your Homebridge device (Dafang Hacks does not include mDNS, so *.local style addresses will not work).
6. The LOCATION and DEVICE_NAME fields can be anything you want as long as it is unique per camera, but I recommend making them something descriptive (the defaults work fine for a single camera).
7. Navigate to your camera in a web browser.
8. Under the 'Camera Controls' menu, toggle on both 'Motion Detection' and 'Motion - MQTT Message'.

## Camera Video/Audio Configuration (Optional)
>This is how I've configured my camera, there are multiple 'right' ways to do this, but I've included this info for completeness.

1. Navigate to your camera in a web browser.
2. Under the 'Configuration' menu, select the 'Video' option.
3. Blank out the 'Video username' and 'Video password' values.
4. Set 'Video Size' to `1280x720`, 'bitrate' to `300` kbps, and 'Video format' to `VBR`.
5. Set 'FrameRate' to `10` per `1` second.
6. Click 'Set'.
7. Under the 'Configuration' menu, select the 'Audio' option.
8. Set 'audio format' to `PCMU`.
9. Set both 'in sample rate' and 'out sample rate' to `16000`.
10. Set 'Filter' to `No filter` and disable both 'High pass filter' and 'AEC filter'.
11. Make sure 'Volume' is at a reasonable level. Mine is about 80% across the bar.
12. Click 'Set'.
13. Under the 'System' menu, select the 'Reboot' option.

## homebridge-camera-ffmpeg Configuration

1. Connect to Homebridge and add the section below to the `platforms: []` section of your config.json, either by using a web browser or connecting to the device via SSH.

```
        {
            "platform": "Camera-ffmpeg",
            "mqtt": "127.0.0.1",
            "portmqtt": 1883,
            "cameras": [
                {
                    "name": "Cat Food Camera",
                    "motion": true,
                    "motionTimeout": 0,
                    "videoConfig": {
                        "source": "-fflags +discardcorrupt -i rtsp://10.0.1.89:8554/unicast",
                        "stillImageSource": "-i https://root:ismart12@10.0.1.89/cgi-bin/currentpic.cgi",
                        "maxStreams": 2,
                        "vcodec": "copy",
                        "packetSize": 564,
                        "audio": true
                    },
                    "mqtt": {
                        "motionTopic": "dafang/catcam/motion",
                        "motionMessage": "ON",
                        "motionResetTopic": "dafang/catcam/motion",
                        "motionResetMessage": "OFF"
                    }
                }
            ]
        }
```

2. I recommend leaving most of these settings as they are, but 'mqtt', 'topic', 'motion', and 'motionTimeout' are the important fields to getting this working.
3. If you want to use cooldown to prevent the sensor from toggling rapidly, set 'cooldown' to the number of seconds you want (I recommend 30) and do not include the 'motionResetTopic' or 'motionResetMessage' settings.
4. The videoConfig section can be handled differently, especially if you didn't follow my camera video/audio section. However, make sure you update the password and IP addresses with that of your camera.
5. The 'name' value can be anything you want to identify the camera, this is what it will appear as in HomeKit.

## homebridge-dafang-mqtt-republish Configuration

1. Connect to Homebridge and add the section below to the `platforms: []` section of your config.json, either by using a web browser or connecting to the device via SSH.

```
        {
            "platform": "dafangMqtt",
            "server": "127.0.0.1",
            "port": 1883,
            "cameras": [
                {
                    "name": "Cat Food Camera",
                    "dafang_topic": "dafang/catcam",
                }
            ]
        }
```

2. Make sure that the 'name' value matches the one used in the homebridge-camera-ffmpeg section exactly.
3. 'dafang_topic' is the 'LOCATION'/'DEVICE_NAME' you configured in the camera MQTT configuration section. If you left defaults for those values, this would be 'myhome/dafang'.
4. Enable whatever accessories you want to expose to HomeKit. Note that this plugin is no longer required if you only care about the motion sensor.

## Enabling Notifications on iOS Devices (Optional)

1. On your device, open the Home app.
2. Navigate to 'Home Settings', then 'Cameras & Doorbells', then your camera's name.
3. Toggle on 'Activity Notifications'.