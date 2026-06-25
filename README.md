A little service script to fix CachyOS installed ROG Xbox Ally X's "Button won't work when I boot" issues.
This shell script explicitly specify your controller through D-Bus when the hardware launched.

# How to use (preferably, prepare mouse and keyboard for better copypaste experience.)

1. Download the "ally-controller-fix.service"
2. Open the Terminal at directory where that service file is located, type the command:
```bash
sudo mv ally-controller-fix.service /etc/systemd/system/ally-controller-fix.service
```
3. Type another command to activate the service:
```bash
sudo systemctl enable ally-controller-fix.service
```

Thanks to XB-mx(https://github.com/ShadowBlip/InputPlumber/issues/615#issuecomment-4801169234) for providing a script to fix my issue.

# Note

The command itself is not that what I come up with, nor this could fix or break in future update, just to mind that this is haphazard measure, not definitive fix.
