# LEO Space Domain Awareness Using GEO Electro-Optical Sensors

## Title and Author

**Project:** LEO Space Domain Awareness Using GEO Electro-Optical Sensors  
**Author:** Lance Ayers, Virginia Tech  
**Course:** AOE 5984: Computer-Aided Space Mission Analysis

## Project Summary

Electro-optical (EO) sensors on satellites in geostationary Earth orbit (GEO) could support space domain awareness (SDA) of objects in low Earth orbit (LEO). Observation opportunities depend on orbital geometry, illumination, and sensor limits. This project uses CesiumJS to demonstrate these constraints for three GEO observers and ten LEO targets. Each observer has an assumed square, nadir-pointing EO sensor. The application evaluates detection conditions and accumulates the time for which at least one observer detects each target. The analysis demonstrates preliminary LEO SDA capabilities under stated assumptions.

## Project Narrative

### Overview

The observers and targets are real satellite entities that follow Two-Line Element (TLE) sets. Three GEO observers are approximately 120 degrees apart in longitude. Their EO sensors are of a simple design, considering only FOV and an apparent magnitude limit. The interface displays satellite trails, sensor FOV cones, detection rays, and target results. Sensor settings are shared by the three observers, while target radius and reflectivity can be edited individually.

### Project Goal

The objective is to demonstrate LEO SDA capabilities using EO sensors on GEO satellites. The main results are detection coverage of the selected target catalog and accumulated detection time for each target.

### Development

The application extends an earlier observer-target Earth-occultation model. Propagation, entity creation, Sun position, and camera controls were adapted from the course CesiumJS assignments. The project adds a square sensor model, exclusion checks, target brightness, and combined detection-time accounting. Satellite.js provides SGP4 propagation, and CesiumJS provides visualization and frame transformations.

### Result

The final totals below cover **December 1, 2026, 00:00 UTC through December 8, 2026, 00:00 UTC**, using the default parameters. A target is counted once whenever at least one observer detects it.

The totals were calculated using the application functions and its 60-second sampled positions with degree-5 Lagrange interpolation. Detection was evaluated at the midpoint of each one-second interval. These are numerical model totals, rather than a recorded browser run.

| Target | Total time detected (h) |
| --- | ---: |
| ISS | 66.6 |
| LANDSAT 8 | 49.9 |
| NOAA 21 | 52.5 |
| HST | 40.7 |
| AQUA | 65.8 |
| SENTINEL-1A | 81.3 |
| NOAA 20 | 52.0 |
| SUOMI NPP | 50.8 |
| SENTINEL-2A | 50.2 |
| TIANGONG | 40.3 |

All ten targets have observation opportunities during the seven-day interval. SENTINEL-1A has the longest total at 81.3 hours, while TIANGONG has the shortest at 40.3 hours. 

## Architecture

### System Design

**Observers.** The selected GEO satellites provide approximately even longitude spacing. Positions below are evaluated at the December 1 start.

| Observer | NORAD ID | Approximate longitude |
| --- | ---: | ---: |
| GOES 19 | 60133 | 75.2° W |
| AZERSPACE 2 | 43632 | 45.1° E |
| ELEKTRO-L 4 | 55506 | 165.8° E |

**Sensors.** The same default parameters apply to each observer.
All parameters except for pointing direction and FOV shape can be changed in the application for all observers.

| Sensor parameter | Default value |
| --- | --- |
| Pointing direction | Nadir, toward Earth's center |
| Field-of-view shape | Square |
| Full horizontal and vertical FOV | 20 degrees each |
| Limiting apparent magnitude | 15 |
| Sun exclusion half-angle | 30 degrees |
| Earth exclusion half-angle | 10 degrees |

**Targets.** All selected targets are in LEO. An effective radius of **2.5 m** and reflectivity **0.2** was assumed for every target.
Effective radius and reflectivity can be changed in the application for each target individually.

| Target | NORAD ID | Effective radius (m) | Reflectivity |
| --- | ---: | ---: | ---: |
| ISS | 25544 | 2.5 | 0.2 |
| LANDSAT 8 | 39084 | 2.5 | 0.2 |
| NOAA 21 | 54234 | 2.5 | 0.2 |
| HST | 20580 | 2.5 | 0.2 |
| AQUA | 27424 | 2.5 | 0.2 |
| SENTINEL-1A | 39634 | 2.5 | 0.2 |
| NOAA 20 | 43013 | 2.5 | 0.2 |
| SUOMI NPP | 37849 | 2.5 | 0.2 |
| SENTINEL-2A | 40697 | 2.5 | 0.2 |
| TIANGONG | 48274 | 2.5 | 0.2 |



**Default simulation parameters.**

| Parameter | Default value |
| --- | --- |
| Start | December 1, 2026, 00:00 UTC |
| End | December 8, 2026, 00:00 UTC |
| Duration | 7 days |
| Playback speed | 300 times real time |
| Position sampling | Every 60 seconds |
| Interpolation | Degree-5 Lagrange |
| Satellite trails | Previous 10 minutes |
| Incident solar irradiance | 1366.1 W/m² |

### Target Model and Detection Conditions

A Lambertian sphere is assumed for each target. Reflected irradiance at the observer is

$$
E_{\mathrm{observer}}
=E_{\mathrm{sun,target}}\,a\left(\frac{R}{d}\right)^2\Phi(\alpha),
\qquad
\Phi(\alpha)=\frac{\sin\alpha+(\pi-\alpha)\cos\alpha}{\pi}.
$$

Here $a$ is the assumed reflectivity coefficient, $R$ is effective target radius, $d$ is observer-target distance, and $\alpha$ is the angle between the target-to-Sun and target-to-observer directions. Distances are in meters and the angle is in radians. Incident solar irradiance is 1366.1 W/m². If Earth blocks the target-to-Sun segment, reflected irradiance is zero.

Apparent magnitude is calculated using

$$
m=-26.74-2.5\log_{10}
\left(\frac{E_{\mathrm{observer}}}{E_{\mathrm{solar}}}\right),
\qquad E_{\mathrm{solar}}=1366.1\ \mathrm{W/m^2}.
$$

Zero reflected irradiance gives infinite magnitude. A target is detected by an observer only when:

- The target is in front of the sensor and within the sensor's FOV.
- Earth does not intersect the observer-to-target line segment (occultation).
- Earth does not block sunlight reaching the target (occultation).
- Apparent magnitude is finite and at or below the selected limit (sensor detectability).
- The Sun is outside the boresight overexposure exclusion cone.
- The sunlit-Earth hemisphere is outside the boresight overexposure exclusion cone.

Earth occultation uses the WGS84 ellipsoid.
### System Design Diagram

![System design diagram](images/system-design.png)

The application is contained in [final-part-1.html](final-part-1.html). The main functions are:

| Function | Purpose |
| --- | --- |
| createSatelliteEntity(), eciToCesium() | Sample and display propagated Earth-fixed positions |
| sunPositionFixed() | Transform the Sun position into Earth-fixed meters |
| getSensorFrame(), isTargetInFov() | Define nadir pointing and test square sensor coverage |
| isTargetOccluded(), targetMagnitude() | Check Earth blockage and estimate target brightness |
| updateScene(), updateDetectionTime() | Update detection graphics, status, and accumulated time |

## Supporting Documents

Create a Cesium ion access token in your [Cesium ion account](https://ion.cesium.com/tokens). In your local copy of `final-part-1.html`, replace `INSERT ACCESS TOKEN HERE` in `Cesium.Ion.defaultAccessToken` with your token. Restrict the token to the required assets and allowed application URLs. Keep your token out of commits and shared copies; restore the placeholder before publishing changes. If a token has been published, revoke it in Cesium ion and create a replacement.

Run the application from this folder:

    python -m http.server 8000

Open [localhost:8000/final-part-1.html](http://localhost:8000/final-part-1.html). Internet access is required for the libraries, imagery, and frame data. Use the observer dropdown or **Earth View** for navigation. Green rays indicate detections; undetected targets display N/A for magnitude. The target dropdown selects parameters to edit.

Sources: [CelesTrak TLEs](https://celestrak.org/NORAD/elements/)

## Next Steps

Further additions to this project should include:
- Data logging to a .txt or .csv file
- Additional search profiles (currently just nadir-pointing)
- Basic triangulation demonstration to localize target satellites