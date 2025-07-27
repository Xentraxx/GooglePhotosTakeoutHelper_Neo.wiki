# Album Handling Modes

Google Photos Takeout Helper offers five distinct album handling modes to organize your exported photos. Each mode provides different trade-offs between disk usage, compatibility, and organizational structure.

## Quick Mode Comparison

| Mode | Disk Usage | Compatibility | Album Access | Best For |
|------|------------|---------------|--------------|----------|
| **Shortcut** ⭐ | Minimal | Good | Links | Most users |
| **Duplicate Copy** | High | Excellent | Real Files | Maximum compatibility |
| **Reverse Shortcut** | Medium | Good | Mixed | Album-focused users |
| **JSON** | Minimal | Programming | Metadata | Developers |
| **Nothing** | Minimal | Universal | None | Simple organization |

## Mode Descriptions

### 🔗 Shortcut Mode (Recommended)

**How it works:** Creates symbolic links from album folders to files in `ALL_PHOTOS`. Original files are moved to chronologically organized `ALL_PHOTOS`, and symbolic links are created in album folders.

#### Output Structure
```
output/
├── ALL_PHOTOS/
│   ├── 2023/
│   │   ├── IMG_001.jpg (original file)
│   │   ├── IMG_002.mp4 (original file)
│   │   └── IMG_003.jpg (original file)
│   └── 2024/
│       └── IMG_004.jpg (original file)
├── ALBUMS/
│   ├── Vacation 2023/
│   │   ├── IMG_001.jpg → ../../ALL_PHOTOS/2023/IMG_001.jpg
│   │   └── IMG_002.mp4 → ../../ALL_PHOTOS/2023/IMG_002.mp4
│   ├── Family Photos/
│   │   ├── IMG_001.jpg → ../../ALL_PHOTOS/2023/IMG_001.jpg
│   │   └── IMG_003.jpg → ../../ALL_PHOTOS/2023/IMG_003.jpg
│   └── Birthday Party/
│       └── IMG_004.jpg → ../../ALL_PHOTOS/2024/IMG_004.jpg
└── ARCHIVE/ (if archive/trash photos exist)
    └── [archived photos in date structure with album links]
```

#### Advantages
- **Space Efficient**: Only one copy of each file exists
- **Fast Processing**: Moving files is faster than copying
- **Modern Compatibility**: Works well with cloud services and modern applications
- **Cross-Platform**: Supports Windows shortcuts and Unix symbolic links
- **Maintains Organization**: Easy access both by date and album
- **No Data Loss**: All files including archive/trash are preserved

#### Disadvantages
- **Symlink Dependency**: Some older applications may not follow symbolic links
- **Path Sensitivity**: Moving `ALL_PHOTOS` folder breaks album links
- **Limited Portability**: Symbolic links may not work across different file systems

#### Best For
- Most users who want efficient storage with good organization
- Modern photo management workflows
- Users with limited disk space
- Cloud storage synchronization

#### Technical Details
- **File Operations**: Move to `ALL_PHOTOS`, create symlinks in albums
- **Duplicate Handling**: Multiple albums containing the same photo link to single file
- **Archive/Trash**: Included in output with proper album associations
- **Cross-Device Compatibility**: Falls back to copy+delete on different filesystems

---

### 📁 Duplicate Copy Mode

**How it works:** Creates actual file copies in both `ALL_PHOTOS` and album folders. Each photo appears as a separate physical file in every location where it belongs.

#### Output Structure
```
output/
├── ALL_PHOTOS/
│   ├── 2023/
│   │   ├── IMG_001.jpg (original file)
│   │   ├── IMG_002.mp4 (original file)
│   │   └── IMG_003.jpg (original file)
│   └── 2024/
│       └── IMG_004.jpg (original file)
├── ALBUMS/
│   ├── Vacation 2023/
│   │   ├── IMG_001.jpg (physical copy)
│   │   └── IMG_002.mp4 (physical copy)
│   ├── Family Photos/
│   │   ├── IMG_001.jpg (another physical copy)
│   │   └── IMG_003.jpg (physical copy)
│   └── Birthday Party/
│       └── IMG_004.jpg (physical copy)
└── ARCHIVE/ (if archive/trash photos exist)
    └── [physical copies of archived photos in date structure and ARCHIVE folder]
```

#### Advantages
- **Universal Compatibility**: Works with all applications and systems
- **Complete Independence**: Album folders work independently of `ALL_PHOTOS`
- **Portable**: Easy to share individual album folders
- **Safe for Moving**: Can move/copy album folders between devices
- **No Broken Links**: No dependency on other folders or symbolic links
- **Legacy Support**: Works with older photo applications

#### Disadvantages
- **High Disk Usage**: Multiple copies of files that appear in multiple albums
- **Slower Processing**: File copying takes longer than linking
- **Synchronization Issues**: Changes to one copy don't affect others
- **Maintenance Overhead**: More files to manage and back up

#### Best For
- Users who need maximum compatibility across different systems
- Sharing album folders with others
- Working with legacy photo applications
- Users with plenty of available storage
- Archival purposes where each album should be self-contained

#### Technical Details
- **File Operations**: Move to `ALL_PHOTOS`, copy to each album folder
- **Duplicate Handling**: Same photo appears as separate files in each album
- **Archive/Trash**: Physical copies in both date structure and ARCHIVE folder
- **Disk Space**: Multiply by number of albums each photo appears in

---

### 🔄 Reverse Shortcut Mode

**How it works:** Files remain in their album folders as the primary location, with symbolic links created in `ALL_PHOTOS` for chronological access.

#### Output Structure
```
output/
├── ALL_PHOTOS/
│   ├── 2023/
│   │   ├── IMG_001.jpg → ../../ALBUMS/Vacation 2023/IMG_001.jpg
│   │   ├── IMG_002.mp4 → ../../ALBUMS/Vacation 2023/IMG_002.mp4
│   │   └── IMG_003.jpg → ../../ALBUMS/Family Photos/IMG_003.jpg
│   └── 2024/
│       └── IMG_004.jpg → ../../ALBUMS/Birthday Party/IMG_004.jpg
├── ALBUMS/
│   ├── Vacation 2023/
│   │   ├── IMG_001.jpg (original file)
│   │   └── IMG_002.mp4 (original file)
│   ├── Family Photos/
│   │   ├── IMG_001.jpg → ../Vacation 2023/IMG_001.jpg
│   │   └── IMG_003.jpg (original file)
│   └── Birthday Party/
│       └── IMG_004.jpg (original file)
└── ARCHIVE/ (if archive/trash photos exist)
```

#### Advantages
- **Album-Centric Organization**: Files live naturally in their album context
- **Preserves Album Structure**: Original album organization is maintained
- **Good for Album Browsing**: Ideal if you primarily browse by albums
- **Moderate Disk Usage**: Files appearing in multiple albums are linked

#### Disadvantages
- **Complex Dependency**: `ALL_PHOTOS` depends on album folder structure
- **Multiple Album Handling**: Photos in multiple albums may be duplicated across album folders
- **Path Sensitivity**: Moving album folders breaks `ALL_PHOTOS` links
- **Album Priority**: First album found becomes the "owner" of the file

#### Best For
- Users who primarily organize and browse photos by albums
- Workflows where album context is more important than chronology
- Users with well-organized album structures from Google Photos

#### Technical Details
- **File Operations**: Move to first album folder, create symlinks everywhere else
- **Duplicate Handling**: Same photo may exist as physical files in multiple albums
- **Archive/Trash**: Handled based on album associations
- **Album Priority**: First album alphabetically becomes primary location

---

### 📄 JSON Mode

**How it works:** Creates a single `ALL_PHOTOS` folder with all files organized by date, plus an `albums-info.json` file containing complete metadata about album associations.

#### Output Structure
```
output/
├── ALL_PHOTOS/
│   ├── 2023/
│   │   ├── IMG_001.jpg
│   │   ├── IMG_002.mp4
│   │   └── IMG_003.jpg
│   └── 2024/
│       └── IMG_004.jpg
├── albums-info.json
└── ARCHIVE/ (if archive/trash photos exist)
    └── [archived photos in date structure]
```

#### albums-info.json Structure
```json
{
  "albums": {
    "Vacation 2023": [
      "2023/IMG_001.jpg",
      "2023/IMG_002.mp4"
    ],
    "Family Photos": [
      "2023/IMG_001.jpg",
      "2023/IMG_003.jpg"
    ],
    "Birthday Party": [
      "2024/IMG_004.jpg"
    ]
  },
  "metadata": {
    "generated": "2024-01-15T10:30:00.000Z",
    "total_albums": 3,
    "total_files": 4,
    "strategy": "json"
  }
}
```

#### Advantages
- **Most Space Efficient**: Single copy of each file
- **Complete Metadata**: All album information preserved programmatically
- **Simple Structure**: Clean folder hierarchy without complex linking
- **Developer Friendly**: Easy to parse and process programmatically
- **Future Proof**: Can be imported into other photo management systems
- **Performance**: Fastest processing mode

#### Disadvantages
- **No Visual Albums**: No album folders for manual browsing
- **Requires Custom Software**: Need applications that can read JSON metadata
- **Not User Friendly**: Album information not immediately visible
- **Manual Processing**: Accessing album information requires file parsing

#### Best For
- Developers building custom photo management solutions
- Migration to photo management software that supports JSON metadata
- Users who don't need visual album organization
- Programmatic photo processing workflows
- Large collections where album folders would be unwieldy

#### Technical Details
- **File Operations**: Move all files to date-organized structure
- **Metadata Preservation**: Complete album associations stored in JSON
- **Archive/Trash**: Included with metadata flags indicating status
- **JSON Format**: Standard format readable by most programming languages

---

### ❌ Nothing Mode

**How it works:** Completely ignores album information and organizes all files purely by date in `ALL_PHOTOS`. No album folders or metadata are created.

#### Output Structure
```
output/
└── ALL_PHOTOS/
    ├── 2023/
    │   ├── IMG_001.jpg
    │   ├── IMG_002.mp4
    │   └── IMG_003.jpg
    └── 2024/
        └── IMG_004.jpg
```

#### ⚠️ **Important Warning: Data Loss Risk**
**Archive and trash photos are COMPLETELY SKIPPED and not included in the output.** This mode only processes photos from year-based folders in Google Takeout, ignoring album-only photos and archived content.

#### Advantages
- **Simplest Processing**: Fastest execution with minimal logic
- **Clean Result**: Single, well-organized chronological structure
- **Maximum Compatibility**: Works with any application or system
- **No Complex Dependencies**: No symbolic links or complex folder structures
- **Easy Migration**: Simple to import into other photo applications

#### Disadvantages
- **Complete Album Loss**: All album organization is permanently lost
- **Archive/Trash Loss**: Photos that exist only in albums or archive are skipped
- **No Recovery**: Album information cannot be restored later
- **Reduced Photo Count**: May result in fewer photos than other modes

#### Best For
- Users who don't care about album organization
- Simple chronological photo libraries
- Migration to systems that will re-organize photos
- Users who only want non-archived photos
- Minimal storage solutions

#### Technical Details
- **File Operations**: Move only year-folder files to date structure
- **Album Handling**: Completely ignored and skipped
- **Archive/Trash**: **SKIPPED** - not included in output
- **Data Loss**: Album-only photos are not processed

---

## Choosing the Right Mode

### Decision Tree

**Do you need album organization?**
- **No** → Use **Nothing Mode** (but beware of archive photo loss)
- **Yes** → Continue below

**Do you have limited disk space?**
- **Yes** → Use **Shortcut Mode** or **JSON Mode**
- **No** → Continue below

**Do you need maximum compatibility?**
- **Yes** → Use **Duplicate Copy Mode**
- **No** → Continue below

**Are you a developer or use custom photo software?**
- **Yes** → Consider **JSON Mode**
- **No** → Continue below

**Do you primarily browse by albums or dates?**
- **Albums** → Consider **Reverse Shortcut Mode**
- **Dates** → Use **Shortcut Mode**

### Storage Requirements

Based on a collection with 10,000 photos (100GB) where each photo appears in an average of 2 albums:

| Mode | Disk Usage | Relative Size |
|------|------------|---------------|
| **Shortcut** | ~100GB | 1x |
| **JSON** | ~100GB | 1x |
| **Nothing** | ~90GB | 0.9x (archive loss) |
| **Reverse Shortcut** | ~150GB | 1.5x |
| **Duplicate Copy** | ~200GB | 2x |

### Platform Compatibility

| Mode | Windows | macOS | Linux | Cloud Storage |
|------|---------|-------|-------|---------------|
| **Shortcut** | ✅ (Shortcuts) | ✅ (Symlinks) | ✅ (Symlinks) | ⚠️ (Limited) |
| **Duplicate Copy** | ✅ | ✅ | ✅ | ✅ |
| **Reverse Shortcut** | ✅ (Shortcuts) | ✅ (Symlinks) | ✅ (Symlinks) | ⚠️ (Limited) |
| **JSON** | ✅ | ✅ | ✅ | ✅ |
| **Nothing** | ✅ | ✅ | ✅ | ✅ |

## Advanced Considerations

### Date Division Interaction

Album handling modes work with all date division levels:

**Date Division Level 0** (All photos in single folder):
```
ALL_PHOTOS/IMG_001.jpg
```

**Date Division Level 1** (Yearly organization):
```
ALL_PHOTOS/2023/IMG_001.jpg
```

**Date Division Level 2** (Monthly organization):
```
ALL_PHOTOS/2023/01/IMG_001.jpg
```

**Date Division Level 3** (Daily organization):
```
ALL_PHOTOS/2023/01/15/IMG_001.jpg
```

### Duplicate Photo Handling

When the same photo appears in multiple albums:

- **Shortcut Mode**: Single file with multiple album shortcuts
- **Duplicate Copy Mode**: Separate physical copies in each album
- **Reverse Shortcut Mode**: May create physical copies or shortcuts depending on album priority
- **JSON Mode**: Single file with multiple album references in JSON
- **Nothing Mode**: Single file, album information lost

### Archive and Trash Photos

How each mode handles archived and trashed photos:

| Mode | Archive Handling | Trash Handling |
|------|------------------|----------------|
| **Shortcut** | Included with album links | Included with album links |
| **Duplicate Copy** | Physical copies everywhere | Physical copies everywhere |
| **Reverse Shortcut** | Handled based on album associations | Handled based on album associations |
| **JSON** | Included with metadata flags | Included with metadata flags |
| **Nothing** | ⚠️ **SKIPPED** | ⚠️ **SKIPPED** |

### Performance Characteristics

| Mode | Processing Speed | Memory Usage | I/O Operations |
|------|------------------|--------------|----------------|
| **Shortcut** | Fast | Low | Move + Link |
| **Duplicate Copy** | Slow | Medium | Move + Copy |
| **Reverse Shortcut** | Medium | Low | Move + Link |
| **JSON** | Fastest | Low | Move + JSON |
| **Nothing** | Fastest | Lowest | Move only |

## Troubleshooting Common Issues

### Symbolic Link Problems

**Windows Issues:**
- Enable Developer Mode or run as Administrator for symlink creation
- Use NTFS filesystem (FAT32 doesn't support symlinks)
- Antivirus software may interfere with symlink creation

**Solution:** Switch to Duplicate Copy mode for maximum compatibility

### Broken Links

**Cause:** Moving `ALL_PHOTOS` or album folders after processing

**Prevention:**
- Keep folder structure intact after processing
- Use Duplicate Copy mode if folders need to be moved frequently

### Missing Photos

**Cause:** Using Nothing mode skips archive/album-only photos

**Solution:** 
- Use any mode other than Nothing if you need all photos
- Check the processing log for skipped file counts

### Disk Space Issues

**Cause:** Duplicate Copy mode uses significant extra space

**Solutions:**
- Switch to Shortcut or JSON mode
- Process smaller batches
- Clean up duplicate album copies if not needed

## Command Line Usage

Specify album handling mode with the `--albums` parameter:

```bash
# Shortcut mode (default)
gpth --input "/path/to/takeout" --output "/path/to/organized" --albums shortcut

# Duplicate copy mode
gpth --input "/path/to/takeout" --output "/path/to/organized" --albums duplicate-copy

# Reverse shortcut mode
gpth --input "/path/to/takeout" --output "/path/to/organized" --albums reverse-shortcut

# JSON mode
gpth --input "/path/to/takeout" --output "/path/to/organized" --albums json

# Nothing mode
gpth --input "/path/to/takeout" --output "/path/to/organized" --albums nothing
```

## Next Steps

After choosing your album handling mode:

1. **[Installation and Setup](Installation-and-Setup)** - Ensure GPTH is properly configured
2. **[Quick Start Guide](Quick-Start-Guide)** - Process your first batch of photos
3. **[Configuration Options](Configuration-Options)** - Fine-tune processing behavior
4. **[Performance Tuning](Performance-Tuning)** - Optimize for your collection size

---

**Choose wisely!** The album handling mode significantly affects your final photo organization and cannot be easily changed after processing. Consider running a small test batch first to ensure the chosen mode meets your needs.
