# Processing Pipeline Architecture

This document provides a comprehensive overview of the Google Photos Takeout Helper (GPTH) processing pipeline architecture, which transforms raw Google Photos Takeout data into an organized photo library through a series of sequential processing steps.

## Overview

The GPTH processing pipeline is built around the **ProcessingPipeline** class, which orchestrates 8 sequential processing steps in a fixed order. This architecture ensures reliable, predictable processing while maintaining flexibility through configuration-driven execution.

### Key Principles

- **Sequential Processing**: Steps execute in a predefined order to ensure proper data flow
- **Configuration-Driven**: Each step checks configuration flags to determine execution
- **Type-Safe Configuration**: Uses strongly-typed configuration objects instead of loose maps
- **Comprehensive Error Handling**: Each step can fail independently with proper error reporting
- **Progress Tracking**: Real-time progress reporting and timing information for each step

## Architecture Components

### 1. Core Pipeline Classes

#### ProcessingPipeline
The main orchestrator that manages the execution of all processing steps.

```dart
class ProcessingPipeline {
  Future<ProcessingResult> execute({
    required ProcessingConfig config,
    required Directory inputDirectory,
    required Directory outputDirectory,
  });
}
```

#### ProcessingStep (Abstract Base Class)
All processing steps inherit from this abstract class, ensuring consistent interface and behavior.

```dart
abstract class ProcessingStep {
  Future<StepResult> execute(ProcessingContext context);
  bool shouldSkip(ProcessingContext context);
  Future<void> validate(ProcessingContext context);
}
```

#### ProcessingContext
Shared context object that flows between steps, containing configuration, media collection, and step results.

```dart
class ProcessingContext {
  final ProcessingConfig config;
  final MediaEntityCollection mediaCollection;
  final Directory inputDirectory;
  final Directory outputDirectory;
  final Map<String, dynamic> stepResults;
}
```

### 2. Configuration System

#### ProcessingConfig
Type-safe configuration object that replaces the original `Map<String, dynamic>` approach:

```dart
class ProcessingConfig {
  final String inputPath;
  final String outputPath;
  final AlbumBehavior albumBehavior;
  final DateDivisionLevel dateDivision;
  final bool writeExif;
  final ExtensionFixingMode extensionFixing;
  // ... additional configuration options
}
```

Key configuration modes:
- **ExtensionFixingMode**: `none`, `standard`, `conservative`, `solo`
- **AlbumBehavior**: How to handle album relationships
- **DateDivisionLevel**: Date-based folder organization
- **PerformanceConfig**: Memory and processing constraints

## Processing Steps

The pipeline executes 8 steps in fixed order:

### Step 1: Fix Extensions (`FixExtensionsStep`)
**Purpose**: Correct mismatched file extensions that commonly occur in Google Photos Takeout.

**Process**:
1. Scans all photo/video files recursively
2. Reads first 128 bytes to determine actual MIME type
3. Compares with extension-suggested MIME type
4. Renames files with correct extensions when mismatch detected
5. Renames associated .json metadata files to maintain pairing

**Configuration**: 
- Can be skipped entirely (`ExtensionFixingMode.none`)
- Conservative mode skips JPEG files for safety
- Solo mode exits pipeline after this step

### Step 2: Discover Media (`DiscoverMediaStep`)
**Purpose**: Find and classify all media files in the Google Photos Takeout structure.

**Process**:
1. **Year Folder Processing**: Scans "Photos from YYYY" directories
2. **Album Folder Processing**: Identifies album directories
3. **File Classification**: Categorizes media vs extras (metadata, thumbnails)
4. **Duplicate Detection**: Initial identification of potential duplicates
5. **Media Entity Creation**: Creates MediaEntity objects for each discovered file

**Output**: Populated `MediaEntityCollection` with all discovered media

### Step 3: Remove Duplicates (`RemoveDuplicatesStep`)
**Purpose**: Eliminate duplicate files using content-based hashing.

**Process**:
1. **Hash Calculation**: Generates content hashes for all media files
2. **Duplicate Detection**: Groups files by identical content hashes
3. **Quality Assessment**: Determines best version to keep among duplicates
4. **Metadata Preservation**: Ensures JSON metadata is preserved with kept files
5. **Removal Strategy**: Marks duplicates for exclusion from further processing

### Step 4: Extract Dates (`ExtractDatesStep`)
**Purpose**: Determine accurate timestamps from multiple sources.

**Date Source Priority**:
1. **JSON Metadata**: Google Photos timestamp data
2. **EXIF Data**: Camera-embedded timestamps
3. **Filename Patterns**: Date patterns in filenames
4. **File System**: Creation/modification times (fallback)

**Process**:
1. Applies configured date extractors in priority order
2. Validates extracted dates for reasonableness
3. Records extraction method statistics
4. Handles timezone and format variations

### Step 5: Write EXIF (`WriteExifStep`)
**Purpose**: Embed metadata into files for better compatibility.

**Process**:
1. **ExifTool Integration**: Uses ExifTool for non-JPEG formats
2. **DateTime Writing**: Embeds extracted timestamps
3. **GPS Coordinates**: Writes location data from JSON metadata
4. **Format Support**: Handles JPEG, TIFF, RAW, and video formats
5. **Safety Checks**: Validates EXIF writing success

**Requirements**: ExifTool must be installed for non-JPEG format support

### Step 6: Find Albums (`FindAlbumsStep`)
**Purpose**: Detect and merge album relationships between files.

**Process**:
1. **Album Detection**: Identifies album folders and relationships
2. **Cross-Reference**: Links files that appear in multiple albums
3. **Metadata Merging**: Combines album information from different sources
4. **Relationship Mapping**: Creates album hierarchy and dependencies

### Step 7: Move Files (`MoveFilesStep`)
**Purpose**: Organize files to output structure using configured album behavior.

**Process**:
1. **Directory Structure Creation**: Creates output folder hierarchy
2. **File Organization**: Moves files according to album behavior configuration
3. **Pixel File Transformation**: Converts .MP/.MV files to .mp4 if configured
4. **Collision Handling**: Resolves filename conflicts
5. **Verification**: Ensures successful file operations

**Album Behaviors**:
- **Shortcut**: Creates shortcuts/symlinks to album files
- **Copy**: Creates copies in album directories
- **Move**: Moves files to primary album location

### Step 8: Update Creation Time (`UpdateCreationTimeStep`)
**Purpose**: Sync file creation timestamps (Windows only).

**Process**:
1. **Platform Check**: Only executes on Windows
2. **Timestamp Synchronization**: Sets file creation time to match extracted date
3. **Bulk Operations**: Efficiently processes multiple files
4. **Error Handling**: Gracefully handles permission issues

## Error Handling and Flow Control

### Step Execution Flow

```dart
for (final step in steps) {
  // 1. Check if step should be skipped
  if (step.shouldSkip(context)) {
    // Record skipped step and continue
    continue;
  }
  
  // 2. Execute the step
  final result = await step.execute(context);
  
  // 3. Check for critical failures
  if (!result.isSuccess && _isCriticalStep(step)) {
    // Stop pipeline execution
    break;
  }
  
  // 4. Handle solo mode exit
  if (step is FixExtensionsStep && !config.shouldContinueAfterExtensionFix) {
    break;
  }
}
```

### Critical vs Non-Critical Steps

**Critical Steps** (pipeline stops on failure):
- `DiscoverMediaStep`: Must find media files to process
- `MoveFilesStep`: Must successfully organize output

**Non-Critical Steps** (continue with warnings):
- `FixExtensionsStep`: Extension fixing is optional
- `WriteExifStep`: EXIF writing can fail gracefully
- `ExtractDatesStep`: Can fall back to file system dates
- `RemoveDuplicatesStep`: Duplicates can remain if detection fails

### Error Recovery

Each step implements comprehensive error handling:
- **Validation**: Pre-execution validation of requirements
- **Graceful Degradation**: Continue processing with reduced functionality
- **Detailed Logging**: Comprehensive error messages for troubleshooting
- **State Preservation**: Maintain valid state even after failures

## Performance and Scalability

### Memory Management
- **Lazy Loading**: Files processed incrementally to manage memory
- **Configurable Limits**: File size limits for low-memory systems
- **Garbage Collection**: Explicit cleanup of large objects

### Concurrency
- **Controlled Parallelism**: Limited concurrent operations to prevent resource exhaustion
- **Progress Tracking**: Thread-safe progress reporting
- **Resource Pooling**: Efficient reuse of expensive operations

### Configuration Options
```dart
class PerformanceConfig {
  final int maxConcurrentOperations;
  final int maxFileSizeBytes;
  final bool enableMemoryOptimizations;
}
```

## Extension and Customization

### Adding New Processing Steps

1. **Inherit from ProcessingStep**:
```dart
class CustomStep extends ProcessingStep {
  const CustomStep() : super('Custom Processing');
  
  @override
  Future<StepResult> execute(ProcessingContext context) async {
    // Implementation
  }
  
  @override
  bool shouldSkip(ProcessingContext context) {
    // Skip conditions
  }
}
```

2. **Add to Pipeline**:
```dart
final steps = [
  // ... existing steps
  const CustomStep(),
];
```

### Configuration Extensions

Extend `ProcessingConfig` with new options:
```dart
class ProcessingConfig {
  // ... existing fields
  final CustomMode customMode;
  final bool enableCustomFeature;
}
```

## Testing Architecture

### Unit Testing
Each step can be tested independently:
```dart
test('should execute custom step successfully', () async {
  final context = ProcessingContext(/* test data */);
  final step = CustomStep();
  final result = await step.execute(context);
  expect(result.isSuccess, isTrue);
});
```

### Integration Testing
Full pipeline testing with various configurations:
```dart
test('should execute pipeline with custom configuration', () async {
  final config = ProcessingConfig(/* test config */);
  final result = await pipeline.execute(config: config, ...);
  expect(result.isSuccess, isTrue);
});
```

### End-to-End Testing
Complete workflow testing with realistic datasets in `test/e2e/`.

## Monitoring and Observability

### Progress Tracking
- **Step-by-Step Progress**: Real-time updates for each processing step
- **Timing Information**: Performance metrics for each step
- **Statistics Collection**: Comprehensive processing statistics

### Result Reporting
```dart
class ProcessingResult {
  final Duration totalProcessingTime;
  final Map<String, Duration> stepTimings;
  final List<StepResult> stepResults;
  final int mediaProcessed;
  final Map<DateTimeExtractionMethod, int> extractionMethodStats;
  // ... additional metrics
}
```

### Logging and Diagnostics
- **Structured Logging**: Consistent log format across all steps
- **Verbose Mode**: Detailed debugging information
- **Error Aggregation**: Centralized error collection and reporting

## Future Enhancements

### Planned Improvements
1. **Plugin Architecture**: Dynamic step loading and execution
2. **Parallel Processing**: Independent step parallelization where possible
3. **Resume Capability**: Checkpoint and resume interrupted processing
4. **Streaming Processing**: Handle extremely large datasets without memory issues
5. **Cloud Integration**: Direct processing from cloud storage sources

### Configuration Evolution
- **Profile System**: Pre-configured processing profiles for common use cases
- **Conditional Steps**: Dynamic step execution based on content analysis
- **Adaptive Processing**: Automatic configuration based on dataset characteristics

This architecture provides a robust, maintainable, and extensible foundation for processing Google Photos Takeout data while maintaining clear separation of concerns and comprehensive error handling throughout the pipeline.
