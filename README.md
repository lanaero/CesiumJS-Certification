# LEO Space Domain Awareness Using GEO Electro-Optical Sensors

## Title and Author

**Project:** LEO Space Domain Awareness Using GEO Electro-Optical Sensors  
**Author:** Lance Ayers, Virginia Tech  
**Course:** AOE 5984: Computer-Aided Space Mission Analysis

## Project Summary

Electro-optical (EO) sensors on satellites in geostationary Earth orbit (GEO) could support space domain awareness (SDA) of objects in low Earth orbit (LEO). Observation opportunities depend on orbital geometry, illumination, and sensor limits. This project uses CesiumJS to demonstrate these constraints for three GEO observers and ten LEO targets. Each observer has an assumed square EO sensor with nadir, prograde equatorial limb, and retrograde equatorial limb pointing modes. The application evaluates detection conditions and accumulates the time for which at least one observer detects each target. The analysis demonstrates preliminary LEO SDA capabilities under stated assumptions.

## Project Narrative

### Overview

The observers and targets are real satellite entities that follow Two-Line Element (TLE) sets. Three GEO observers are approximately 120 degrees apart in longitude. Their EO sensors are of a simple design, considering only FOV and an apparent magnitude limit. The interface displays satellite trails, sensor FOV cones, detection rays, and target results. Sensor settings are shared by the three observers, while target radius and reflectivity can be edited individually.

### Project Goal

The objective is to demonstrate LEO SDA capabilities using EO sensors on GEO satellites. The main results are detection coverage of the selected target catalog and accumulated detection time for each target.

### Development

The application extends an earlier observer-target Earth-occultation model. Part 2 adds equatorial limb pointing, text logging, and reset/restart controls. Propagation, entity creation, Sun position, and camera controls were adapted from the course CesiumJS assignments. The project adds a square sensor model, exclusion checks, target brightness, and combined detection-time accounting. Satellite.js provides SGP4 propagation, and CesiumJS provides visualization and frame transformations.

### Result

The Part 1 baseline totals below cover **December 1, 2026, 00:00 UTC through December 8, 2026, 00:00 UTC**, using the default nadir-pointing parameters. These totals have not been recalculated for Part 2 or either limb-pointing mode. A target is counted once whenever at least one observer detects it.

The totals were calculated using the application functions and its 60-second sampled positions with degree-5 Lagrange interpolation. Detection was evaluated at the midpoint of each one-second interval. These are numerical model totals, rather than a recorded browser run; the playback counter can differ slightly because it uses the preceding rendered update's detection state.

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
Pointing mode and sensor parameters can be changed in the application for all observers. The FOV shape remains square.

| Sensor parameter | Default value |
| --- | --- |
| Pointing direction | Nadir (default), prograde equatorial limb, or retrograde equatorial limb |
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

Here $a$ is the assumed reflectivity coefficient, $R$ is effective target radius, $d$ is observer-target distance, and $\alpha$ is the angle between the target-to-Sun and target-to-observer directions. Distances are in meters and the angle is in radians. Incident solar irradiance is 1366.1 W/m² from Lecture 11, page 14. If Earth blocks the target-to-Sun segment, reflected irradiance is zero.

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

### Sensor Pointing

All observers use the same pointing mode. Nadir points toward Earth's center. Prograde and retrograde point toward the eastern and western limbs at latitude 0 degrees. The pointing direction is updated from each observer's position and is used for the FOV graphic and detection checks. Sensor slew limits are not modeled.

For equatorial radius `a` and observer position `(x, y, z)`, let `rho = sqrt(x*x + y*y)`. The tangent longitudes are `atan2(y, x) +/- acos(a/rho)`. The aim point is `(a*cos(longitude), a*sin(longitude), 0)`. The boresight points from the observer to this point. The sunlit-Earth exclusion check still uses a cone toward Earth's center.

### System Design Diagram

![System design diagram](images/system-design.png)

The application is contained in [final-part-2.html](final-part-2.html). The diagram is also available as an [editable vector image](images/system-design.svg). The main functions are:

| Function | Purpose |
| --- | --- |
| createSatelliteEntity(), eciToCesium() | Sample and display propagated Earth-fixed positions |
| sunPositionFixed() | Transform the Sun position into Earth-fixed meters |
| getSensorFrame(), isTargetInFov() | Define the selected pointing direction and test square sensor coverage |
| isTargetOccluded(), targetMagnitude() | Check Earth blockage and estimate target brightness |
| updateScene(), updateDetectionTime() | Update detection graphics, status, and accumulated time |
| downloadTextLog() | Download the total time detected for each target as a text file |
| resetAnalysis() | Clear results and restart the simulation with the selected settings |

## Supporting Documents

Create a Cesium ion access token in your [Cesium ion account](https://ion.cesium.com/tokens). In your local copy of `final-part-2.html`, replace `INSERT ACCESS TOKEN HERE` in `Cesium.Ion.defaultAccessToken` with your token.

Run the application from this folder:

    python -m http.server 8000

Open [localhost:8000/final-part-2.html](http://localhost:8000/final-part-2.html). Internet access is required for the libraries, imagery, and frame data. Use the observer dropdown or **Earth View** for navigation. Green rays indicate detections; undetected targets display N/A for magnitude. The target dropdown selects parameters to edit. A hosted demonstration has not yet been added.

Select a pointing mode in the Observers panel. Changing the mode resets the detection times and restarts the simulation. After changing other parameters, use **Reset and Restart** to run the analysis again with the current settings.

Use **Download Text Log** to save each target's total detection time in hours to `cesium-detection-log.txt`. Save the results before resetting or rewinding. Detection times use the same playback counter as Part 1.

![Application in nadir-pointing mode](images/demo.png)

Application in nadir-pointing mode, showing GEO observers, sensor FOVs, LEO targets, and accumulated detection times.

Sources: [CelesTrak TLEs](https://celestrak.org/NORAD/elements/)

## Next Steps

Further additions to this project should include:
- Compare detection results for the three pointing modes
- Add sensor slew limits and additional search profiles
- Basic triangulation demonstration to localize target satellites

## Part 2 Addendum

### Feedback Status

As of December 15, 2026, I have not received feedback on Part 1 or from the Cesium team. Three improvements were made for Part 2.

### Improvements and Motivation

1. **Pointing modes.** Added prograde and retrograde pointing toward Earth's limb at the equator. These modes allow detection times to be compared with the original nadir-pointing mode.
2. **Text file output.** Added a button to download the total detection time for each target. This allows results to be saved and compared.
3. **Reset button.** Added a button to clear detection times and restart the simulation with the current settings. This makes it easier to run the analysis again after changing parameters.

### Certification Submission

The updated project has not yet been submitted for certification. Proof of submission and a hosted demonstration have not yet been added.
