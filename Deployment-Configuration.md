> [Wiki](https://github.com/kerfoot/gncutils/wiki) ▸ **Deployment Configuration**

Aside from the source glider data files, [gncutils](https://github.com/kerfoot/gncutils) needs to know some information about the following:

+ Deployment metadata
+ Glider payload
+ NetCDF global attributes
+ Sensor to NetCDF variable name mappings

This information is contained in 4 json configuration files:

+ [deployment.json](https://github.com/kerfoot/gncutils/blob/master/resources/config-templates/deployment.json)
+ [instruments.json](https://github.com/kerfoot/gncutils/blob/master/resources/config-templates/instruments.json)
+ [global_attributes.json](https://github.com/kerfoot/gncutils/blob/master/resources/config-templates/global_attributes.json)
+ *-sensor_defs.json, for which there are 2 possible filenames: [trajectory-sensor_defs.json](https://github.com/kerfoot/gncutils/blob/master/resources/config-templates/trajectory-sensor_defs.json) and [profile-sensor_defs.json](https://github.com/kerfoot/gncutils/blob/master/resources/config-templates/profile-sensor_defs.json)