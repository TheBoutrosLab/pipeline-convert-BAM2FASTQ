# Changelog

All notable changes to pipeline-convert-BAM2FASTQ.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.2] - 2026-12-22

### Changed

- Update release action to use GitHub App

## [2.2.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [2.2.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [2.1.0] - 2026-11-09

### Added

- Fail when input BAM/CRAM has no paired-end reads

### Changed

- Exclude single-end reads from FASTQ output and report the excluded count

## [2.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [1.4.1] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [1.4.0] - 2026-10-08

### Changed

- Parameterize compression level of output FASTQ files with default setting of `9`

## [1.3.1] - 2026-10-01

### Fixed

- Fix passing of reference FASTA to allow validation of CRAM input
- Allocate resources to processes to allow for parallelization where possible

## [1.3.0] - 2026-08-28

### Changed

- Tar process logs on success

## [1.2.0] - 2026-07-08

### Added

- Add Singularity containerization profile

## [1.1.0] - 2026-05-29

## [1.0.0] - 2026-05-05

### Added

- Initial version of pipeline to convert BAM/CRAM to FASTQ

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/releases/tag/v1.0.0
[1.1.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.0.0...v1.1.0
[1.2.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.1.0...v1.2.0
[1.3.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.2.0...v1.3.0
[1.3.1]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.3.0...v1.3.1
[1.4.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.3.1...v1.4.0
[1.4.1]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.4.0...v1.4.1
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v1.4.1...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v2.0.0...v2.1.0
[2.2.0]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v2.1.0...v2.2.0
[2.2.1]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v2.2.0...v2.2.1
[2.2.2]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v2.2.1...v2.2.2
[unreleased]: https://github.com/TheBoutrosLab/pipeline-convert-BAM2FASTQ/compare/v2.2.2...HEAD
