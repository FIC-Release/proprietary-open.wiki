default aosp integration path mydroid/device/ti/
- default aosp:
  cd mydroid/device/ti
  - git clone git://git.omapzoom.org/device/ti/proprietary-open.git
  - git checkout 29bd91158e93bcde70c194be4dacc4af2c01c04c

imx6 integration path mydroid/hardware/ti/
- imx6 aosp:
  cd mydroid/hardware/ti
  - git clone https://github.com/FIC-Release/proprietary-open.git
  - git checkout -b wl1811 fic/wl1811