<p align="center"><img src="assets/banner.svg" width="100%" alt="Self-Driving Car Revision: Questions to answer before an autonomy interview"></p>

> *A learning project from 2018, kept for reference and no longer maintained. The work continues in [Where am I?, a page about localisation you can play with](https://sharathsrini.github.io/lost/).*

The questions I used to revise vehicle localisation. Each one is short to ask and takes real understanding to answer, so they work well as a self-test.

```mermaid
mindmap
  root((Localisation))
    Particle filter
      Resampling
      Where sensor fusion fits
    GNSS
      GPS
      GPS + RTK
      GPS + IMU
    Lidar
      Sparse: landmarks
      Dense: ICP
      Dense: NDT
```

### Particle filter localisation

- How do we resample in a particle filter?
- Where does sensor fusion come into localisation?
- Is resampling probabilistic or deterministic?

### GNSS localisation

How a GPS works, and what RTK and an IMU add to it.

1. How do you translate a satellite timestamp so that sensor readings are time-stamped correctly?
2. How does triangulation give a position fix?
3. What accuracy can plain GPS reach, and why only single-digit metres?
4. What is RTK and how does it reach centimetres?
5. Where does RTK stop working?

### Lidar localisation

1. **Sparse:** build landmarks by clustering the point cloud, then match landmarks to the map.
2. **Dense:** match the whole scan to the map, with ICP or NDT.

### Where to see these in code

[Particle Filter](https://github.com/sharathsrini/Particle-Filter) · [Kalman Filter for Sensor Fusion](https://github.com/sharathsrini/Kalman-Filter-for-Sensor-Fusion) · [GPS to Local Coordinates](https://github.com/sharathsrini/GPS_to_Local_Coordinates)

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
