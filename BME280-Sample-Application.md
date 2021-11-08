## Running with `Docker` or `podman`

One powerful way to use Meadow for Linux is inside of a Container.  The BME280 sample application has examples of how to run with `docker/podman` or `docker-compose`.

Included in the sample folder are both a `Dockerfile` and a `docker-compose.yml` configuration that can be used as templates for building your own Containers.

You can use the Wilderness Labs pre-built example in one of two ways:

### `docker` or `podman`

- Wire up the BME280 (see the Wiring section)
- Install `docker` on your Raspberry Pi 4B
- Enable the I2C interface on the device using `raspi-config`
- Run the following on the device:
```
$ docker run --device /dev/i2c-1 wildernesslabs/bme280-sample .
```

### `docker-compose`

- Wire up the BME280 (see the Wiring section)
- Install `docker` and `docker-compose` on your Raspberry Pi 4B
- Enable the I2C interface on the device using `raspi-config`
- Download the sample [`docker-compose.yml`](https://github.com/WildernessLabs/Meadow.Linux/blob/main/src/samples/Bme280_Sample/docker-compose.yml) file
- Run the following on the device:

```
$ docker-compose up
```

## Wiring

![Wiring](https://github.com/WildernessLabs/Meadow.Linux/blob/main/src/samples/Bme280_Sample/wiring.png)
