# Carla_audi_etron
This repository contains the Autoware vehicle and sensor descriptions, along with launch files, for the CARLA Audi e-tron. It is compatible with Autoware 1.7.1.

### Contact & Support
For questions, bug reports, or feature requests, please use the [GitHub Issues](link-to-your-repo/issues) page.

**Project Maintainer:**
* **Name:** Gemb Kaljavesi
* **Email:** [gemb.kaljavesi@tum.de](mailto:gemb.kaljavesi@tum.de)

![Etron Preview](etron.png)

## How to build
```
colcon build --symlink-install --packages-select carla_audi_etron_vehicle_launch carla_audi_etron_vehicle_description carla_audi_etron_sensor_kit_launch carla_audi_etron_sensor_kit_description carla_audi_etron_common_sensor_launch --cmake-args -DCMAKE_BUILD_TYPE=Release
```
