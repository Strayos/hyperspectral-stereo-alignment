# hyperspectral-stereo-alignment
Strayos computer vision code challenge

This task focuses on isolating and masking rock surfaces with hyperspectral imagery by leveraging complementary measurements from a 3D depth camera. Because the hyperspectral sensor records similar spectral signatures for rocks and surrounding sand when they consist of the same material, spectral information alone is insufficient for reliable segmentation. Therefore, a 3D camera is used to detect elevated (non-grounded) objects. i.e., rocks, which are then mapped to the hyperspectral image domain.

You'll need to
- learn basic use of zed sdk to extract camera parameter and 3d data
- understand and derive camera model formation for both stereo camera and hyperspectral camera
- implement algorithm to project depth data into hyperspectral pixel space


## Goals
There can be two stages of implementation
#### 1. Extract 3d information from the recording file and calibrate the camera
Using the 3D video provided [here](data/3d_video.svo2), you must:
- find document and reference [here](https://www.stereolabs.com/developers/release) for sdk installation and usage. 
- Use only the first frame from the .svo2 video to extract 3D depth data.
- Convert this map into a top-down, orthorectified representation, compensating for
the fact that the 3D camera is not perfectly perpendicular to the field of view
(FOV).
- You can make use of the aruco board in the frame to get camera extrinsics.
    - Length of one square is 2.64 cm
    - Distance between squares is 0.261cm
    - It is a (5*7) aruco board
- Produce a clean depth map that represents depth of each pixel in world coordinates.
- You can use the camera extrinsics to orthorectification of the depth map

(hint: you can use one of aruco boards corners as origin for real world coordinates and the belt depth at that point is 0 and build the real world coordinate system with respective to that point)

#### 2. Align the 3D Mask With the Hyperspectral Image
Once the orthorectified mask is generated:
- Overlay the depth map on the corresponding RGB image to visually validate that the map correctly identifies rocks.
- Project/map and interpolate the 3D-derived depth map into the coordinate system of the
hyperspectral image.


## Some background knowledge
#### Normal camera model formation:
A normal 2D RGB camera model can be described with intrinsics and extrinsics. Intrisics allows to project data in 3D space into 2d space with respect to camera sensor. Extrinsics describes the camera's pose in world coordinate. ZED sdk will give you intrisincs and you can use calibration method hinted above to obtain the extrinsics
#### Hyperspectral Camera:
Hyperspectral camera at end is also an imaging sensor, except it operates in one dimension. But the idea is the same. Below gives the information you need to form the camera model for hyperspectral camera. 
The hyperspectral camera is perpendicular to the belt with 1m distance between the optical center and the belt. 
The hyperspectral camera has a field of view of 40 degrees. You can see the [sensor model document](assets/Sensormodel_Baldur_S-384N_SN12025_band_113.txt) to understand how the angles are divided between eachp pixel. The sensor model is representing how 384 pixels are being captured in the FOV, not all the pixels share the same area in the real world, this document provides you a process followed by a hyperspectral camera to generate Image.
The second spatial dimension of hyperspectral image is built over time as the platform or scene moves. As a result, the depth map must be carefully resampled and interpolated to align with the push-broom acquisition geometry.The depth map is of size 384*N where N = 201 frames representing the area of interest mentioned in the test, centered on the rock region. A sample hyperspectral image(not exactly corresponding to the video) is provided to help you understand the spatial distortions associated with this sensor type.

## Requirements

This challenge is intended for internship applicants. Prior experience with hyperspectral imaging, stereo cameras, camera calibration, or the ZED SDK is **not required**. Part of the challenge is learning enough about an unfamiliar problem to produce and validate a practical solution.

You may use any programming language, library, documentation, search tool, or AI coding agent. The use of coding agents is encouraged. We are interested in how effectively you use the tools available to you—not in whether you complete every step from memory or without assistance.

You must remain responsible for the submitted solution. Be prepared to explain the approach, code, assumptions, and results; identify limitations or incomplete parts; and make a small change to the implementation if asked. A working, well-validated solution is preferred, but thoughtful progress with clearly documented blockers is also valuable.

## Deliverables

1. Work process report
    - Summarize how you broke down the unfamiliar problem and prioritized your time.
    - List the tools and references you used, including any coding agents.
    - Include representative prompts or instructions given to coding agents and explain how you reviewed, corrected, and validated their output. A full chat transcript is not required.
    - Describe important decisions, experiments, failures, blockers, and what you would do next with more time.
2. Aligned depth map
    - A final interpolated depth map of size 384 × 201, matching the dimensions of the hyperspectral image.
    - Include at least one visualization or quantitative check that helps validate the alignment.
3. Source code
    - 3D processing
    - Orthorectification
    - Registration with hyperspectral coordinates
    - Interpolation/resampling
    - Clear instructions for installing dependencies and running the solution
4. Methodology report
    - Clearly explain the methods used and the assumptions made.
    - Discuss alternative approaches considered.
    - Justify the chosen approach and describe its known limitations.
5. Candidate feedback
    Please include a short feedback section with your submission that addresses:
    - Approximately how much time you spent and where most of that time went.
    - Which parts felt straightforward, appropriately challenging, or excessively difficult.

Note that you are not expected to complete every step of the challenge. We are interested in your approach, reasoning, and ability to learn and adapt to an unfamiliar problem. Please submit any partial solution that demonstrates your progress and understanding of the problem.
