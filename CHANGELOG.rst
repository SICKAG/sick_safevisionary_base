^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package sick_safevisionary_base
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1.0.2 (2026-12-11)
------------------
* Added parser checks to reject datagrams shorter than the header/trailer.
* Added support for parsing blobs headers over multiple frames.
* Fixed bug where a timeout after fragment 0 gets reported as invalid blob.
* Included buffer size validation and safer buffer insertion/resizing.
* Added validation of blob length, segment table sizes and segment offsets before access.
* Validate segment lengths before reading the CRC in the depth map, Device
  Status, ROI, Local I/Os, Field Information, Logic Signals, and IMU parsers.
* Reject Blobs whose segment count disagrees with the XML metadata before
  decoding binary segments.
* Reject depth map payloads whose byte count disagrees with the XML metadata.
  Thanks to ciamsm1 for reporting the segment validation issues.
* Raise the minimum CMake version to 3.10 and align the installed CMake package
  version with the package manifest (1.0.2).
* Install license texts for the package and its bundled code, and reference
  them in the format 3 package manifest.
* Update package metadata (maintainer and author information).
* Added a firmware compatibility disclaimer to the README.
* Contributors: Christian Eichmann, Thomas Trapp


1.0.1 (2023-10-17)
------------------
* Update top-level readme with build instructions (`#2 <https://github.com/SICKAG/sick_safevisionary_base/issues/2>`_)
  * Update top-level readme with build instructions
  * Mention the *send when* option in the safety designer
  * Extended tutorial on initial safety designer setup
  * Fix duplicate `.png` extension
  * Added structure and fixed minor errors
  ---------
  Co-authored-by: Marvin Große Besselmann <grosse@fzi.de>
* Deactivate the CI pipelines for `testing`
* Add CI pipelines for ROS2 `Iron` and `Rolling`
* Add build and license badges to top-level readme
* Add CI pipeline for `Noetic` and `Humble`
* Fixed License file and added maintainer in package xml
* Updated license
* Changed ci to master branch
* Added ci script
* clang formate/tidy
* Adjusted CMakeList file to support client library function
* Moved header into seperate include folder
* fixed package name
* Removed old copied files
* Initial commit
* Contributors: Jochen Lienhart, Marvin Große Besselmann, Stefan Scherzinger
