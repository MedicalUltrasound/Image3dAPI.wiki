Image3DAPI is an interface for loading medical 3D ultrasound data. It is designed to provide a single interface that can be used to load data in different proprietary formats. Currently the following loaders are available:
* GE Cardiovascular Ultrasound

The interface is licensed under a [BSD-style license](https://github.com/MedicalUltrasound/Image3dAPI/blob/master/LICENSE.txt). Please read the license carefully before downloading and using this library.

The loaders may be licensed under different licenses. Please see each loader for license details.

Image3DAPI provides a mechanism for loading DICOM files containing gray-scale 3D data in private tags. The API provides access to Voxel/Cartesian (scan-converted) gray-scale 3D data (time-sequences) and traces (ECG) - no color data in the first version. The ambition is for multiple vendors to provide libraries to the community and to each-other (under a separate reciprocatory license), that makes it possible to load scan-converted (Cartesian) gray-scale 3D data into memory.

The API defines interface for 3D “Loader” plugin modules. There is no or little vendor-specific glue-code to integrate loaders from multiple vendors. The API is COM-based:
* Compiler independent ABI (binary API).
* Support transfer of image data ownership across API (to avoid copying).
* Supports multiple programming languages.
* Built-in support for out-of-process loaders (sandboxing).


