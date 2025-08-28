# rwinsnow - Windows Snow Simulation Application

## Overview

**rwinsnow** is a Rust application that displays animated falling snow on Windows systems, inspired by the classic `xsnow` application for X11 Unix systems. The application creates a visually appealing snow simulation with Christmas trees, dynamic wind effects, and customizable parameters.

### Key Features

- **Dual Display Modes**: Background wallpaper or fullscreen screensaver
- **Dynamic Weather System**: Realistic wind storms with smooth transitions
- **Multiple Christmas Trees**: Randomly positioned and scaled decorative elements
- **Seven Snowflake Variations**: Different snowflake designs for visual variety
- **Performance Optimization**: Battery-aware rendering with power save mode
- **Command-Line Configuration**: All settings controllable via CLI arguments

## Project Structure

```
rwinsnow/
├── src/
│   ├── main.rs              # Application entry point and CLI handling
│   ├── lib.rs               # Library root
│   ├── window/              # Window management and display modes
│   │   ├── mod.rs
│   │   ├── wallpaper.rs     # Background wallpaper mode
│   │   └── screensaver.rs   # Fullscreen screensaver mode
│   ├── snow/                # Snow simulation engine
│   │   ├── mod.rs
│   │   ├── snowflake.rs     # Individual snowflake physics
│   │   ├── physics.rs       # Core physics calculations
│   │   └── wind.rs          # Wind system implementation
│   ├── graphics/            # Rendering and resource management
│   │   ├── mod.rs
│   │   ├── renderer.rs      # Graphics rendering pipeline
│   │   ├── resources.rs     # Asset loading and management
│   │   └── bitmap.rs        # Bitmap handling utilities
│   ├── config/              # Configuration management
│   │   ├── mod.rs
│   │   └── settings.rs      # Runtime settings and CLI parsing
│   └── utils/               # Utility functions
│       ├── mod.rs
│       └── math.rs          # Mathematical helpers
├── assets/                  # Image assets
│   ├── snow00.png          # Snowflake variations (snow00-snow06)
│   ├── snow01.png
│   ├── snow02.png
│   ├── snow03.png
│   ├── snow04.png
│   ├── snow05.png
│   ├── snow06.png
│   └── tannenbaum.png      # Christmas tree sprite
├── Cargo.toml              # Rust package configuration
├── Makefile                # Build and packaging automation
└── README.md               # Project documentation
```

## Display Modes

### 1. Background Wallpaper Mode
- Renders behind desktop icons and windows
- Integrates with Windows desktop wallpaper system
- Lower performance impact for daily use

### 2. Fullscreen Screensaver Mode
- Takes over entire screen display
- Always renders on top of other applications
- ESC key exits the application
- Higher visual impact for presentations or screensaver use

## Configuration Parameters

All settings are controlled via command-line arguments:

### Core Settings

#### `--mode <wallpaper|screensaver>`
- **Default**: `wallpaper`
- **Description**: Display mode selection

#### `--trees <0-36>`
- **Default**: `12`
- **Description**: Number of Christmas trees displayed
- Trees are randomly positioned with scaling between 0.8x and 1.3x
- Set to 0 for snow-only experience

#### `--snow-speed <1-40>`
- **Default**: `12`
- **Description**: Base falling speed of snowflakes
- Each snowflake gets randomized speed within calculated range
- Higher values create more dramatic snowfall

#### `--wind-intensity <1-60>`
- **Default**: `5`
- **Description**: Strength of wind storms
- Affects horizontal movement during storm phases
- Higher values create more dramatic sideways movement

#### `--wind-chance <0-100>`
- **Default**: `20`
- **Description**: Frequency of wind storms (percentage)
- Chance per frame that a storm will begin
- 0% disables wind effects, 100% creates constant storms

### Performance Settings

#### `--power-save <true|false>`
- **Default**: `false`
- **Description**: Enable battery optimization mode
- Reduces frame rate from 60 FPS to 20 FPS
- Halves maximum snowflake count
- Simplifies rendering pipeline

#### `--max-snowflakes <50-400>`
- **Default**: `200` (normal), `100` (power save)
- **Description**: Maximum number of active snowflakes

## Technical Implementation

### Snow Physics Engine

The snow simulation runs at 60 FPS (20 FPS in power save mode) with frame-based physics:

#### Speed Calculation Algorithm
```rust
fn calculate_snowflake_speed(user_setting: f32) -> f32 {
    let max_speed = user_setting + 3.0;
    let min_speed = (max_speed * 0.8).max(3.0);
    let random_value = rand::random::<f32>();
    let skewed = random_value.sqrt(); // Bias toward slower speeds
    min_speed + skewed * (max_speed - min_speed)
}
```

**Speed Examples:**
- Setting 12 (default): 11.6-15.0 pixels/frame
- Setting 1 (minimum): 3.0-4.0 pixels/frame
- Setting 40 (maximum): 34.4-43.0 pixels/frame

#### Size and Visual Variation
- **Size**: Random multiplier between 0.5x and 1.0x
- **Texture**: Randomly assigned from 7 snowflake images (snow00.png - snow06.png)

### Dynamic Wind System

#### Storm State Machine
1. **"none"**: No wind effects
2. **"phase_in"**: Gradually increasing intensity (1 second)
3. **"active"**: Full storm intensity (3 seconds)  
4. **"phase_out"**: Gradually decreasing intensity (1.5 seconds)

#### Storm Physics
- **Initiation**: Per-frame probability = `wind_chance * 0.01`
- **Direction**: Randomly left (-1) or right (+1)
- **Intensity**: `wind_level * 2.0 * phase_progress`
- **Effect**: Horizontal displacement applied to all snowflakes

### Spawning and Recycling

#### Snowflake Spawning
- **Normal Mode**: 10% chance per frame (~6 per second at 60 FPS)
- **Power Save**: 3% chance per frame (~1.8 per second at 20 FPS)

#### Boundary Handling
- **Vertical**: Snowflakes recycle from bottom to top of screen
- **Horizontal**: Wrap-around when pushed off-screen by wind

### Christmas Trees

- **Asset**: `assets/tannenbaum.png`
- **Positioning**: Random X,Y coordinates across full screen
- **Scaling**: Random scale between 0.8x and 1.3x for variety
- **Count**: User-configurable (0-36 trees)

## Build System

### Cargo.toml Dependencies
```toml
[dependencies]
winapi = { version = "0.3", features = ["everything"] }
rand = "0.8"
image = "0.24"
clap = { version = "4.0", features = ["derive"] }

[build-dependencies]
embed-resource = "2.4"
```

### Makefile Targets
```makefile
build:          # Debug build
release:        # Optimized release build
package:        # Create distribution package
run:            # Run in wallpaper mode
run-screensaver: # Run in screensaver mode
clean:          # Clean build artifacts
install:        # Install system-wide
```

## Performance Characteristics

### Normal Mode (60 FPS)
- Up to 200 active snowflakes
- Full wind storm effects
- All trees rendered with full scaling
- ~6 new snowflakes spawned per second

### Power Save Mode (20 FPS)
- Up to 100 active snowflakes
- Reduced spawn rate (1.8 per second)
- Simplified rendering pipeline
- No wind storm processing during low battery

## Windows Integration

### Required Windows APIs
- **User32**: Window creation and message handling
- **GDI32**: Graphics rendering and bitmap operations
- **Shell32**: Desktop wallpaper integration
- **Kernel32**: System information and timing

### Window Management
- **Wallpaper Mode**: Create window as desktop child
- **Screensaver Mode**: Fullscreen topmost window
- **Event Handling**: ESC key detection for exit
- **Resource Management**: Proper cleanup on exit

## Development Guidelines

### Code Style
- Follow standard Rust conventions
- Use `rustfmt` for consistent formatting
- Implement comprehensive error handling
- Document public APIs with rustdoc

### Performance Considerations
- Minimize allocations in render loop
- Use object pooling for snowflakes
- Implement efficient collision detection
- Profile regularly for bottlenecks

### Testing Strategy
- Unit tests for physics calculations
- Integration tests for Windows API calls
- Performance benchmarks for different settings
- Visual regression tests for rendering

## Future Enhancements

### Potential Features
- **GUI Configuration**: Settings dialog interface
- **Multi-Monitor**: Support for multiple displays

## Getting Started

1. **Clone Repository**: `git clone <repository-url>`
2. **Install Rust**: Follow instructions at rustup.rs
3. **Build Project**: `make build` or `cargo build`
4. **Run Application**: `make run` or `cargo run -- --mode wallpaper`
5. **Package Release**: `make package`

## Example Usage

```bash
# Basic wallpaper mode with default settings (this is the DEFAULT)
rwinsnow --mode wallpaper

# Screensaver with heavy snow and strong wind
rwinsnow --mode screensaver --snow-speed 30 --wind-intensity 40 --wind-chance 60

# Light snow with many trees for desktop background
rwinsnow --mode wallpaper --trees 24 --snow-speed 5 --wind-chance 5

# Power-save mode for laptop use
rwinsnow --mode wallpaper --power-save true --max-snowflakes 50
```

This specification provides a comprehensive foundation for implementing the rwinsnow application using modern Rust development practices and Windows API integration.