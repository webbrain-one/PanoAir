

<h1 align="center">📷 PanoAir: A Panoramic Visual-Inertial SLAM with Cross-Time Real-World UAV Dataset</h1>



<p align="center">
  Yiyang Wu, Xiaohu Zhang, Yanjin Du, Tongsu Zhang, Chujun Li, Siyang Chen, Guoyi Zhang, Xiangpeng Xu
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL%20v3-blue.svg" alt="GNU GPL v3 License"></a>
  <a href="https://drive.google.com/drive/folders/1bpEvIG8duxgAJkuRhN4_eMlmg634q-1l?usp=sharing"><img src="https://img.shields.io/badge/Dataset-Google%20Drive-C9A227?logo=googledrive&logoColor=black" alt="Google Drive Dataset"></a>
</p>

## 🔭 Overview


**PanoAir** is a real-world panoramic visual-inertial SLAM framework and dataset in UAV flight scenario. By leveraging the panoramic camera combined with IMU, PanoAir dataset covers diverse flight conditions — including varying illumination, altitudes, trajectory lengths, and motion dynamics — to promote a real-world panoramic benchmarking of panoramic VI-SLAM systems.


<p align="center">
  <img src="assets/overview_pdf-1.png" alt="PanoAir dataset overview" width="800">
</p>

## ✨ Dataset Highlights

| Data Type | Description |
| --- | --- |
| **Panoramic images** | Panoramic ERP image sequences at 30 Hz. |
| **Dual-fisheye images** | ROS1 bag files containing dual-fisheye images at 30 Hz and IMU at 1000 Hz. (Extracted front-fisheye frames are also available in `frame_sequences/fisheyecam/`.) |
| **Pinhole images** | Undistorted pinhole image sequences at 30 Hz. |
| **IMU data** | Accelerometer and gyroscope measurements at 1000 Hz. |
| **RTK ground truth** | RTK ground-truth trajectories at 5 Hz. |

## ⬇️ Download

The complete PanoAir dataset and calibration results are available on Google Drive.

<p align="left">
  <a href="https://drive.google.com/drive/folders/1bpEvIG8duxgAJkuRhN4_eMlmg634q-1l?usp=sharing"><strong>📦 Click to download the PanoAir Dataset</strong></a>
</p>

<a id="roadmap"></a>

## 🗂️ Dataset Structure

The PanoAir dataset is organized as follows:

```text
PanoAir_Dataset/
├── Calibration_Results/
│   ├── imu_intrin_calib/
│   ├── cam_intrin_calib/
│   ├── cam_imu_extrin_calib/
│   └── virtual_pinhole/
│
├── seq1/
│   ├── frame_sequences/
│   │   ├── fisheyecam/
│   │   │   └── <timestamp>.png
│   │   ├── panocam/
│   │   │   └── <timestamp>.png
│   │   ├── pinhole/
│   │   │   └── <timestamp>.png
│   │   ├── rgb.txt
│   │   └── imu0.txt
│   ├── seq1_dual_fisheye.bag
│   └── Seq1_GT.txt
│
├── seq2/
│   └── ...
│
├── ...
│
└── seq17/
    ├── frame_sequences/
    │   ├── fisheyecam/
    │   │   └── <timestamp>.png
    │   ├── panocam/
    │   │   └── <timestamp>.png
    │   ├── pinhole/
    │   │   └── <timestamp>.png
    │   ├── rgb.txt
    │   └── imu0.txt
    ├── seq17_dual_fisheye.bag
    └── Seq17_GT.txt
```

Each sequence from `seq1` to `seq17` follows the same directory structure:

- `frame_sequences/fisheyecam/`: single front-fisheye image sequence.
- `frame_sequences/panocam/`: stitched equirectangular panoramic image sequence.
- `frame_sequences/pinhole/`: virtual pinhole image sequence undistorted from the front fisheye camera.
- `frame_sequences/rgb.txt`: image timestamps and corresponding image paths.
- `frame_sequences/imu0.txt`: IMU measurements.
- `seqX_dual_fisheye.bag`: ROS1 bag containing the dual-fisheye image stream and IMU measurements.
- `SeqX_GT.txt`: RTK ground-truth trajectory.
- `Calibration_Results/`: IMU intrinsic, camera intrinsic, camera–IMU extrinsic, and virtual pinhole calibration results.

## 🗓️ Update Log & Roadmap

- ✅ **Dataset is available now.** The complete PanoAir dataset and calibration results can be downloaded from Google Drive.
- 🔧 **Code release.** The source code will be open-sourced after the paper is accepted.
