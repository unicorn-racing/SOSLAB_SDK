# SOSLAB GL-5 for ROS 2 — UNICORN Racing fork of SOSLAB_SDK

Branch **`unicorn`**: the official [SOSLAB SDK](https://github.com/SOSLAB-github/SOSLAB_SDK) **v1.1.0** (`9a1f4c4`,
in `soslab_sdk/`, with freshleesh's frame-diagnostics counters: `soslab_diag.h`, small hooks in `Netlink.cpp`,
`Sensor.cpp`, `GL5.cpp`) plus **`soslab_gl5_driver`**, a ROS 2 driver for the **SOSLAB GL-5 2D lidar** written
by @freshleesh for UNICORN Racing (history kept). Clone it into a colcon workspace's `src/` and build; CI builds it on
ROS 2 Jazzy and Humble. BSD-3-Clause (SOSLAB Co., Ltd.; the driver under the same license).

### With an agent

```text
Clone https://github.com/unicorn-racing/SOSLAB_SDK (branch unicorn) into a ROS 2 (Jazzy or Humble) workspace, read
README.md, build it following "By hand", give this computer 10.110.1.3/24 on the GL-5's network interface (ask me which
one), run gl5_node and show me the /scan rate. Ask before using sudo.
```

### By hand

```bash
cd ws/src && git clone https://github.com/unicorn-racing/SOSLAB_SDK.git soslab
cd .. && rosdep install -y --from-paths src --ignore-src && colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
ros2 run soslab_gl5_driver gl5_node --ros-args -p sensor_ip:=10.110.1.2 -p pc_ip:=10.110.1.3
```

## soslab_gl5_driver

- GL-5 frames → `sensor_msgs/LaserScan` on `scan` (best effort, `SensorDataQoS`), 270° (−135° … +135°, x forward),
  `range_min` 0.05 m, `range_max` 25 m; the SDK's own `soslab_api` is compiled from `../soslab_sdk`.
- **Stamps:** `header.stamp` = receive time + `time_offset` = time of the first beam (LaserScan convention; negative
  = measured before it arrived). `scan_time` is measured from the frame intervals, `time_increment` follows from it
  (12.5 µs at 40 Hz, 270°, 1500 beams), so the scan can be de-skewed with the IMU.
- **Diagnostics:** one CSV line per frame in `diag_dir` (`~/gl5diag`, `""` = off) and a warning on every gap between
  frames longer than `gap_warn_s` (0.06 s) with the SDK's counters over the gap.
- Parameters: `sensor_ip` / `sensor_port` (10.110.1.2:2000), `pc_ip` / `pc_port` (10.110.1.3:3000), `frame_id`
  (`gl5_laser`), `topic`, `fov_deg`, `range_min`, `range_max`, `reverse` (mirrored scan), `query_info` (log serial,
  firmware and Ethernet settings at start), `time_offset`, `diag_dir`, `gap_warn_s`.

Layout: the SDK moved into `soslab_sdk/` with `COLCON_IGNORE` (the driver builds the part it needs). The SDK's own
README is `soslab_sdk/README.md`.
