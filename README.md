# Template for Guition ESP32S3-484S040C

## Install esphome

You will probably need to create a virtual environment to avoid polluting
your OS with python libraries that might not match already-installed dependencies:

```
python3 -m venv .venv
.venv/bin/python3 -m pip install esphome
```

## Create your basic dashboard

I tinkered with this LVGL web-app designing platform to create my own platform:
https://www.espboards.dev/tools/esphome-lvgl-designer/

To use my template, simply create a `secrets.yaml` file (see `secrets.yaml.template` file).
Then rename `guition_esp32_s3_484s040c.yaml.template` into `guition_esp32_s3_484s040c.yaml`.

Then invoke the following command:
```
.venv/bin/python3 -m esphome run guition_esp32_s3_484s040c.yaml
```

## Basic troubleshooting

### Random resets

I had random resets with this board, and by using the `esphome logs` function I found
that I left the `api` component in my YAML file.

Other reasons could be memory pressure, or resetting due to WiFi disconnection.

I enabled the logger into UART0 so you can view the logs and see what is the problem.

### Failure when re-programming

I use the USB connection to do that. Make sure you have proper permissions on the device node.
There are other options to re-program the MCU, but I haven't checked them yet.
