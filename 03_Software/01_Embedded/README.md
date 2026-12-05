# 01_Embedded

All Brísingamen embedded software, built as one custom Linux image with Yocto for the Raspberry Pi CM4.

We write the whole Linux ourselves: our own Yocto layer (`meta-bmr`) holds the machine and image configuration, kernel and device-tree changes, and our embedded programs as recipes: drivers for the stack boards (I2C expanders, PWM, ADCs, load cells), actuator and sensor control, watchdog handling, analysis sequences for the sample boxes.

Suggested layout:

```
01_Embedded/
  meta-bmr/          our layer: conf/, recipes-bsp/, recipes-kernel/, recipes-bmr/ (our programs), recipes-core/images/
  src/               source code of our programs (built by recipes in meta-bmr)
  docs/              build notes
```

Do not keep build output here (`build/`, `tmp/`, `downloads/`, `sstate-cache/`): it is many GB and is rebuilt.
