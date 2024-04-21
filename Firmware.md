## Build firmware for ShineWifiX

```
# Prepare virtual Python environment and install platformio.
python3 -m venv venv
source venv/bin/activate
pip install -U pip setuptools wheel platformio

# Copy the default configuration. Optionally adjust the configuration.
cp SRC/ShineWiFi-ModBus/Config.h.example SRC/ShineWiFi-ModBus/Config.h

# Run build for ShineWifiX using platformio.
pio run -e ShineWifiX
```

The newly built firmware is in `.pio/build/ShineWifiX/firmware.bin`.

## First results

After flashing the downloaded firmware, connect to the access point which is opened by the stick.
Then open http://esp-b4321f/ with your web browser.

## Read registers

### Read holding registers
```
for reg in $(seq 0 345) $(seq 532 554) $(seq 600 612); do
  curl -d reg=$reg -d val= -d type=16b -d operation=R -d registerType=H http://esp-b4321f.lan/postCommunicationModbus_p && echo && sleep 1;
done
```

### Read input registers

#### 1st group
```
for reg in $(seq 0 124); do
  curl -d reg=$reg -d val= -d type=16b -d operation=R -d registerType=I http://esp-b4321f.lan/postCommunicationModbus_p && echo && sleep 1;
done
```

#### 2nd group
```
for reg in $(seq 125 249); do
  curl -d reg=$reg -d val= -d type=16b -d operation=R -d registerType=I http://esp-b4321f.lan/postCommunicationModbus_p && echo && sleep 1;
done
```
