# CHANGELOG

## 4.26.12

* December 2026 Release

## 4.26.11

* November 2026 Release
* Added Batch Generation to generate one to three barcodes in a single request and return a ZIP, TAR, or TAR.GZ archive.
* Added JapanPost barcode generation and recognition support.

## 4.26.10

* October 2026 Release

## 4.26.9

* September 2026 Release

## 4.26.8

* August 2026 Release

## 4.26.7

* July 2026 Release
  * Add an offline coverage test suite and enforce an 80% line-coverage gate in CI
  * Remove unused internal HTTP byte-stream and charset helpers

## 4.26.6

* June 2026 Release
  * Regenerate SDK from the updated Cloud API v4.0 specification for the June release
  * Add generated barcode parameter models and docs for the new QR/PDF417/Code128 options
  * Update README examples and snippets to cover the new generation parameters

## 4.26.5

* May 2026 Release

## 4.26.4

* April 2026 Release

## 4.26.3

* March 2026 Release

## 4.26.2

* February 2026 Release

## 4.26.1

* January 2026 Release

## 4.25.12

* December 2025 Release

## 4.25.11

* November 2025 Release

## 4.25.10

* October 2025 Release

## 4.25.9

* September 2025 Release

## 4.25.8

* August 2025 Release

## 4.25.7

* July 2025 Release

## 4.25.6

* June 2025 Release

## 4.25.5

* May 2025 Release

## 4.25.4

* April 2025 Release

## 4.25.3

* March 2025 Release

## 4.25.2

* February 2025 Release

## 4.25.1

* [Aspose.BarCode.Cloud API](https://api.aspose.cloud/v4.0/barcode/swagger/spec) version changed to v4.0.

* Breaking changes of all methods and models.

* For Aspose.BarCode.Cloud v3.0 API use package 1.24.x version.

## 1.24.12

* December 2024 Release

* The last major and minor version for [Aspose.BarCode.Cloud v3.0 API](https://api.aspose.cloud/v3.0/barcode/swagger/spec)

## 1.24.11

* November 2024 Release

## 1.24.10

* October 2024 Release

## 1.24.9

* Update documentation

* Add checksumValidation to Scan

* Add tests for Code39 type without checksum

## 1.24.8

* August 2024 Release

## 1.24.7

* July 2024 Release

## 1.24.6

* June 2024 Release

## 1.24.5

* May 2024 Release

## 1.24.4

* Minimal version of Dart SDK updated from **2.12.0** to **2.17.0**
* Added new **scanBarcode** endpoint for quick scan
* Improved enum names

## 1.24.3

* March 2024 Release

## 1.24.2

* Improve code quality
* Use lints/recommended.yaml instead of lints/core.yaml

## 1.24.1

* "types" param for multiple barcode types to read added.
* mostCommonlyUsed decode type added.

## 0.23.12

* December 2023 release

## 0.23.11

* Added new `GS1MicroPdf417` type
* Added new properties for `Pdf417` generation:
  * `IsCode128Emulation`. Can be used only with `MicroPdf417` and encodes Code 128 emulation modes
  * `IsLinked`. Defines linked modes with `GS1MicroPdf417`, `MicroPdf417` and `Pdf417` barcodes
  * `IsCode128Emulation`. Can be used only with `MicroPdf417` and encodes Code 128 emulation modes

## 0.23.10

* October 2023 release

## 0.23.9

* Improve package structure by removing 'part' directive and 'part of'
* ApiClient parameters moved to Configuration

## 0.23.8

* Added AllowAdditionalRestorations flag to reader params
* Added DataMatrixVersion enum and DataMatrixVersion param into DataMatrixParams

## 0.23.7

* Improved code quality
* Added lints and additional checks
* Update http dependency version

## 0.23.6

* Add new code for HanXin

## 0.23.5

* Add Code128Params.Code128EncodeMode generator parameter

## 0.23.4

* Add useAntiAlias generate parameter
* Remove useless  rectangleRegion recognize parameter

## 0.23.3

* Added test with Timeout

## 0.23.2

* Fixed issues with code style
* Added linter

## 0.23.1

* January 2023 release
* dotCodeMask deleted
* DotCodeEncodeMode added
* DotCode params added
* MaxiCodeEncodeMode added
* HIBC decode types added

## 0.22.12

* December 2022 release
* dotCodeMask mark as DEPRECATED and will be calculated automatically

## 0.22.11

* November 2022 release

## 0.22.10

* October 2022 release

## 0.22.9

* September 2022 release

## 0.22.8

* August 2022 release

## 0.22.7

* Stable release

## 0.21.12

* Initial release
