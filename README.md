# klipper-config

Klipper, Moonraker, KlipperScreen and crowsnest configuration for the printer on `fluiddpi`.
On the Pi, this repo is checked out at `~/klipper_config` (also reachable as `~/printer_data/config`).

## Secrets

`moonraker.conf` reads credentials from `moonraker.secrets`. That file is ignored by git and must be created by hand on the Pi.

| Key | Used by | Value |
| --- | --- | --- |
| `home_assistant.token` | `[power printer]`, `[power lights]` | Home Assistant long-lived access token |

1. In Home Assistant, open your user profile, go to the Security tab and create a long-lived access token. Its user must be able to control `switch.3d_printer` and `light.3d_printer_light`.
2. Create `~/klipper_config/moonraker.secrets` with this JSON:

   ```json
   {
     "home_assistant": {
       "token": "YOUR_TOKEN"
     }
   }
   ```

3. Restrict it, and link it to where Moonraker looks for it:

   ```sh
   chmod 600 ~/klipper_config/moonraker.secrets
   ln -s config/moonraker.secrets ~/printer_data/moonraker.secrets
   ```

   Skip the `ln` command if the link already exists.

4. Restart Moonraker.

## UAS is turned off

UAS (a faster USB storage mode) is turned off for the Pi's USB-SATA adapter, because some JMicron adapters handle it badly. This is set at the start of `/boot/cmdline.txt`, which must stay on one line:

```
usb-storage.quirks=152d:1561:u
```

That file is not in this repo, so add the setting again after reinstalling the Pi.
