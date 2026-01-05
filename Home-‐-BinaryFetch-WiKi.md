# Preview collections of Binaryfetch
![alt](https://github.com/InterCentury/BinaryFetch/blob/main/Previews/Screenshot%202026-01-03%20013625.png?raw=true)
![alt](https://github.com/InterCentury/BinaryFetch/raw/main/123456.png)
![alt](https://github.com/InterCentury/BinaryFetch/blob/main/Previews/Screenshot%202026-01-04%20050547.png?raw=true)
![alt](https://github.com/InterCentury/BinaryFetch/blob/main/Previews/Screenshot%202026-01-04%20050231.png?raw=true)
![alt](https://github.com/InterCentury/BinaryFetch/blob/main/Visual%20Instructions/21312.png?raw=true)

# BinaryFetch Wiki - Complete Technical Documentation

## Overview

BinaryFetch is a **Windows-only system information utility** written in C++ that provides comprehensive hardware and software insights with a unique ASCII art sidebar display. It combines detailed system diagnostics with aesthetic presentation through a highly customizable JSON configuration system.

## Architecture Philosophy

### Self-Healing Engine Design

BinaryFetch implements a **multi-layered self-healing architecture** that ensures robustness and user-friendliness:

#### 1. **Automatic Configuration Management**
```cpp
// Self-creating user config in AppData
configDir = "C:\\Users\\Default\\AppData\\Local\\BinaryFetch";
userConfigPath = configDir + "\\BinaryFetch_Config.json";

// Directory auto-creation
DWORD attribs = GetFileAttributesA(configDir.c_str());
bool dirExists = (attribs != INVALID_FILE_ATTRIBUTES && (attribs & FILE_ATTRIBUTE_DIRECTORY));
if (!dirExists) {
    _mkdir(configDir.c_str());  // Auto-create directory
}

// Config file auto-copy from default
if (!userConfigExists) {
    std::ifstream defaultConfig("Default_BinaryFetch_Config.json", std::ios::binary);
    if (defaultConfig.is_open()) {
        std::ofstream userConfig(userConfigPath, std::ios::binary);
        if (userConfig.is_open()) {
            userConfig << defaultConfig.rdbuf();  // Auto-copy default config
        }
    }
}
```

#### 2. **ASCII Art Self-Healing System**
- **Location**: `C:\Users\Default\AppData\Local\BinaryFetch\BinaryArt.txt`
- **Self-Repair Process**:
  1. Checks if user's ASCII art file exists
  2. If missing, searches for `Default_Ascii_Art.txt` in multiple locations
  3. Copies default art to user location
  4. Creates directory structure if non-existent
  5. Falls back gracefully if all attempts fail

#### 3. **Module Resilience**
- Each information module operates independently
- Module failures don't crash the entire application
- Empty/partial data returns graceful placeholders
- Color system falls back to defaults if config invalid

#### 4. **JSON Configuration Validation**
```json
{
  "detailed_storage": {
    "enabled": true,
    "sections": {
      "storage_summary": true,
      "disk_performance": true,
      "disk_performance_predicted": true
    },
    "storage_summary": {
      "header": {
        "show_header": true,
        "line_color": "red",
        "title_color": "blue"
      }
    }
  }
}
```

#### 1. **Cofig switcher for better developer exprience**
```cpp
/*
By default, BinaryFetch loads its configuration from the BinaryFetch system folder.
For developers, repeatedly navigating to this location during testing can quickly become a nightmare.

To solve this, I added an option that lets developers choose where the config is loaded from.
Now, you can switch between a direct method (loading the config locally) and the standard method (loading from the system folder).

For development and continuous testing, the direct method is far more convenient and efficient.
*/
// ================= CONFIG LOAD SWITCH =================
// true  = load Default_BinaryFetch_Config.json
// false = load user config from AppData
    bool LOAD_DEFAULT_CONFIG = true;
// ======================================================


    // 2. Load Config (user OR default based on flag)
    json config;
    bool config_loaded = false;

    std::string configPath = LOAD_DEFAULT_CONFIG
        ? "Default_BinaryFetch_Config.json"
        : userConfigPath;

    std::ifstream config_file(configPath);
    if (config_file.is_open()) {
        try {
            config = json::parse(config_file);
            config_loaded = true;
        }
        catch (const std::exception&) {
            // silently fail, fallback behavior handled elsewhere
        }
        config_file.close();
    }
```

---
## Core Components

### Main Orchestrator (`main.cpp`)

**Purpose**: Central controller that coordinates all modules, manages output streaming, and handles JSON configuration.

**Key Responsibilities**:
- Initializes all system information modules
- Parses and applies JSON configuration
- Controls execution flow and module sequencing
- Formats output with LivePrinter
- Manages ASCII art display

**Critical Design Principle**:
```cpp
/*
main() is intended to act as an orchestrator/controller, not a logic container.
Avoid adding heavy logic, calculations, or system queries directly here.
All feature logic should live inside their respective modules/classes.
*/
```

### ASCII Art System (`AsciiArt.h`/`AsciiArt.cpp`)

**Classes**:
- **`AsciiArt`**: Handles loading, processing, and managing ASCII art display
- **`LivePrinter`**: Streams system info alongside ASCII art with proper alignment

**Key Functions**:
```cpp
// AsciiArt class
bool loadFromFile();                    // Auto-load from user's AppData
bool loadFromFile(const std::string& customPath);
bool isEnabled() const;
void setEnabled(bool enable);
int getMaxWidth() const;                // Max visible art width
int getHeight() const;                  // Number of art lines
const std::string& getLine(int index) const;
int getLineWidth(int index) const;
int getSpacing() const;

// LivePrinter class
void push(const std::string& infoLine); // Print line with art padding
void pushBlank();                       // Print blank line
void finish();                          // Print remaining art lines
```

**Color Code System**:
ASCII art supports inline color codes (`$n` where n=1-15):
- `$1`-`$7`: Standard colors (red, green, yellow, blue, magenta, cyan, white)
- `$8`-`$14`: Bright variants
- `$15`: Reset to default

**Example ASCII Art with Colors**:
```
$1⠀⡿⡿⡿⡿⡿⡿⡿⡿      // Red line
$2⠀⡿⡿⡿⡿⡿⡿⡿⡿      // Green line
$3⠀⡿⡿⡿⡿$4⡿⡿⡿      // Yellow, then blue
```

### JSON Configuration System

**File Locations**:
- **Default Config**: `Default_BinaryFetch_Config.json` (in executable directory)
- **User Config**: `C:\Users\Default\AppData\Local\BinaryFetch\BinaryFetch_Config.json`

**Configuration Structure**:
```json
{
  "module_name": {
    "enabled": true/false,
    "colors": {
      "element_name": "color_name"
    },
    "sections": {
      "subsection": true/false
    },
    "show_element": true/false
  }
}
```

**Color Mapping**:
```cpp
std::map<std::string, std::string> colors = {
    {"red", "\033[31m"}, {"green", "\033[32m"}, {"yellow", "\033[33m"},
    {"blue", "\033[34m"}, {"magenta", "\033[35m"}, {"cyan", "\033[36m"},
    {"white", "\033[37m"}, {"bright_red", "\033[91m"}, {"bright_green", "\033[92m"},
    {"bright_yellow", "\033[93m"}, {"bright_blue", "\033[94m"},
    {"bright_magenta", "\033[95m"}, {"bright_cyan", "\033[96m"},
    {"bright_white", "\033[97m"}, {"reset", "\033[0m"}
};
```

## System Information Modules

### Compact Modules (Quick Overview)

**0. `TimeInfo.h`** 
```cpp
TimeInfo time;

getSecond();
getMinute();
getHour();
getDay();
getWeekNumber();
getDayName();
getMonthNumber();
getMonthName();
getYearNumber();
getLeapYear();
```

**1. `CompactOS`** - Lightweight OS summary
```cpp
std::string getOSName();
std::string getOSBuild();
std::string getArchitecture();
std::string getUptime();
```

**2. `CompactCPU`** - CPU essentials
```cpp
std::string getCPUName();
int getCPUCores();
int getCPUThreads();
float getClockSpeed();
```

**3. `CompactMemory`** - RAM summary
```cpp
float get_total_memory();
float get_free_memory();
float get_used_memory_percent();
```

**4. `CompactGPU`** - GPU essentials
```cpp
std::string getGPUName();
float getGPUUsagePercent();
float getVRAMGB();
float getGPUFrequency();
```

**5. `CompactDisplay`** - Monitor info
```cpp
struct Screen {
    std::string brand_name;
    std::string resolution;
    int refresh_rate;
};
std::vector<Screen> get_screens();
```

**6. `CompactAudio`** - Audio devices
```cpp
std::string active_audio_input();
std::string active_audio_input_status();
std::string active_audio_output();
std::string active_audio_output_status();
```

**7. `CompactPerformance`** - Performance metrics
```cpp
float getCPUUsage();
float getGPUUsage();
float getRAMUsage();
float getDiskUsage();
```

**8. `CompactUser`** - User information
```cpp
std::string getUsername();
std::string getDomain();
bool isAdmin();
```

**9. `CompactNetwork`** - Network summary
```cpp
std::string get_network_name();
std::string get_network_type();
std::string get_network_ip();
```

**10. `DiskInfo`** - Storage usage
```cpp
std::vector<std::pair<std::string, float>> getAllDiskUsage();
std::vector<std::pair<std::string, float>> getDiskCapacity();
```

**11. `TimeInfo`** - Current time data
```cpp
int getSecond();
int getMinute();
int getHour();
int getDay();
int getWeekNumber();
std::string getDayName();
int getMonthNumber();
std::string getMonthName();
int getYearNumber();
std::string getLeapYear();
```

### Detailed Modules (Comprehensive Information)

**1. `OSInfo`** - Full OS details
```cpp
std::string GetOSName();
std::string GetOSVersion();
std::string GetOSArchitecture();
std::string get_os_kernel_info();
std::string get_os_uptime();
std::string get_os_install_date();
std::string get_os_serial_number();
```

**2. `CPUInfo`** - Complete CPU information
```cpp
std::string get_cpu_info();
float get_cpu_utilization();
float get_cpu_speed();
float get_cpu_base_speed();
int get_cpu_cores();
int get_cpu_logical_processors();
int get_cpu_sockets();
bool get_cpu_virtualization();
std::string get_cpu_l1_cache();
std::string get_cpu_l2_cache();
std::string get_cpu_l3_cache();
```

**3. `MemoryInfo`** - Detailed RAM analysis
```cpp
float getTotal();
float getFree();
float getUsedPercentage();
struct Module {
    std::string capacity;
    std::string type;
    std::string speed;
};
std::vector<Module> getModules();
```

**4. `GPUInfo`** - GPU information
```cpp
struct GPU {
    std::string gpu_name;
    std::string gpu_memory;
    float gpu_usage;
    std::string gpu_vendor;
    std::string gpu_driver_version;
    float gpu_temperature;
    int gpu_core_count;
};
std::vector<GPU> get_all_gpu_info();
```

**5. `DetailedGPUInfo`** - Advanced GPU stats
```cpp
struct PrimaryGPU {
    std::string name;
    float vram_gb;
    float frequency_ghz;
};
PrimaryGPU primary_gpu_info();
```

**6. `StorageInfo`** - Comprehensive storage analysis
```cpp
struct storage_data {
    std::string storage_type;
    std::string drive_letter;
    std::string used_space;
    std::string total_space;
    float used_percentage;
    std::string file_system;
    bool is_external;
    std::string read_speed;
    std::string write_speed;
    std::string predicted_read_speed;
    std::string predicted_write_speed;
    std::string serial_number;
};
std::vector<storage_data> get_all_storage_info();
```

**7. `NetworkInfo`** - Network adapter details
```cpp
std::string get_network_name();
std::string get_network_type();
std::string get_network_ip();
std::string get_locale();
std::string get_mac_address();
std::string get_network_upload_speed();
std::string get_network_download_speed();
```

**8. `UserInfo`** - User account details
```cpp
std::string get_username();
std::string get_computer_name();
std::string get_domain_name();
std::string get_user_groups();
```

**9. `PerformanceInfo`** - System performance
```cpp
float get_cpu_usage_percent();
float get_ram_usage_percent();
float get_disk_usage_percent();
float get_gpu_usage_percent();
std::string get_system_uptime();
```

**10. `DisplayInfo`** - Monitor details
```cpp
struct Monitor {
    std::string brand_name;
    std::string resolution;
    int refresh_rate;
};
std::vector<Monitor> get_all_displays();
```

**11. `SystemInfo`** - BIOS and motherboard
```cpp
std::string get_bios_vendor();
std::string get_bios_version();
std::string get_bios_date();
std::string get_motherboard_model();
std::string get_motherboard_manufacturer();
```

**12. `ExtraInfo`** - Additional system data
```cpp
struct AudioDevice {
    std::string name;
    bool isActive;
};
struct PowerStatus {
    bool hasBattery;
    int batteryPercent;
    bool isCharging;
};
std::vector<AudioDevice> get_output_devices();
std::vector<AudioDevice> get_input_devices();
PowerStatus get_power_status();
```

## Execution Flow (A-Z Process)

### Phase 1: Initialization
1. **ASCII Art Loading**
   - Check `C:\Users\Default\AppData\Local\BinaryFetch\BinaryArt.txt`
   - If missing, search for `Default_Ascii_Art.txt`
   - Copy default art to user location
   - Load and process color codes (`$1`-`$15`)

2. **Configuration Setup**
   - Check user config in AppData
   - Create directory if non-existent
   - Copy default config if user config missing
   - Parse JSON configuration

3. **Module Instantiation**
   - Create all compact and detailed module objects
   - Initialize LivePrinter with ASCII art reference

### Phase 2: Information Gathering
1. **Compact Mode Execution**
   - Time information (current time, date, week, leap year)
   - OS summary (name, build, arch, uptime)
   - CPU essentials (name, cores, threads, clock)
   - Display information (monitors, resolution, refresh)
   - Memory summary (total, free, percentage)
   - Audio devices (input/output, status)
   - GPU summary (name, usage, VRAM, frequency)
   - Performance metrics (CPU/GPU/RAM/Disk usage)
   - User information (username, domain, admin status)
   - Network summary (name, type, IP)
   - Disk usage (capacity, usage percentage)

2. **Detailed Mode Execution** (JSON-controlled)
   - Memory details (modules, speeds, capacities)
   - Storage analysis (drives, partitions, performance)
   - Network information (adapters, speeds, MAC)
   - OS details (kernel, install date, serial)
   - CPU specifications (caches, virtualization, sockets)
   - GPU information (vendors, drivers, temperatures)
   - Display details (brands, resolutions, refresh rates)
   - BIOS/motherboard information
   - User account details
   - Performance statistics
   - Audio/power status

### Phase 3: Output Generation
1. **Live Streaming with ASCII Art**
   - Each line printed with ASCII art padding
   - Colors applied based on JSON configuration
   - Dynamic spacing for alignment
   - Graceful handling of missing art lines

2. **JSON-Driven Formatting**
   - Each module's display controlled by JSON
   - Color customization per element
   - Section/sub-section toggles
   - Label visibility control

### Phase 4: Cleanup
1. **Remaining ASCII Art**
   - Print any unused ASCII art lines
   - Proper spacing and alignment

2. **Resource Management**
   - Automatic destruction of module objects
   - Clean exit with proper return code

## Windows-Specific Implementation

### Why Windows-Only?
1. **WMI (Windows Management Instrumentation)**
   - Primary data source for system information
   - Windows-specific COM interfaces
   - Direct hardware access through Win32 APIs

2. **Registry Access**
   - System configuration via Windows Registry
   - Hardware IDs and driver information
   - User and system settings

3. **Power Management**
   - Battery status through `GetSystemPowerStatus`
   - Power schemes and configurations

4. **Audio Subsystem**
   - Windows Core Audio APIs (`MMDeviceAPI.h`)
   - Device enumeration through `IMMDeviceEnumerator`

5. **Network Stack**
   - Windows Networking APIs (`iphlpapi.h`)
   - Adapter information via `GetAdaptersInfo`

### Key Windows APIs Used
```cpp
#include <windows.h>
#include <shlobj.h>      // Shell utilities (SHGetFolderPath)
#include <direct.h>      // Directory operations (_mkdir)
#include <iphlpapi.h>    // Network information
#include <powrprof.h>    // Power status
#include <MMDeviceAPI.h> // Audio devices
#include <endpointvolume.h>
```

## Configuration Examples

### Minimal Config (Show Only Essentials)
```json
{
  "header": { "enabled": true },
  "compact_time": { "enabled": true },
  "compact_os": { "enabled": true },
  "compact_cpu": { "enabled": true },
  "compact_memory": { "enabled": true },
  "detailed_memory": { "enabled": false },
  "detailed_storage": { "enabled": false }
}
```

### Full Customization Example
```json
{
  "compact_cpu": {
    "enabled": true,
    "show_name": true,
    "show_cores": true,
    "show_threads": true,
    "show_clock": true,
    "[CPU]": "bright_red",
    "->": "blue",
    "name_color": "green",
    "core_color": "yellow",
    "thread_color": "cyan",
    "clock_color": "magenta"
  },
  "detailed_memory": {
    "enabled": true,
    "sections": {
      "header": true,
      "total": true,
      "free": true,
      "used_percentage": true,
      "modules": true
    },
    "colors": {
      ">>~": "blue",
      "header_title": "red",
      "-------------------------*": "blue",
      "~": "green",
      "brackets": "blue",
      "label": "green",
      "total_value": "yellow",
      "free_value": "cyan",
      "used_value": "red",
      "module_label": "magenta",
      " : ": "blue",
      "capacity": "green",
      "type": "cyan",
      "speed": "yellow"
    }
  }
}
```

## Error Handling and Resilience

### Graceful Degradation
1. **Missing ASCII Art**
   - Program continues without art
   - Warning message to console
   - Empty left padding maintained

2. **Invalid JSON Configuration**
   - Fallback to default colors
   - Modules default to enabled
   - Continue execution with warnings

3. **Module Failures**
   - Individual module errors don't crash program
   - Placeholder values or skipped sections
   - Error messages in debug mode

4. **Permission Issues**
   - Continue with available information
   - Skip privileged operations
   - User-friendly error messages

### Self-Repair Mechanisms
1. **First-Run Auto-Setup**
   - Creates all required directories
   - Copies default configuration files
   - Sets up user art file

2. **Corruption Recovery**
   - Detects invalid/missing files
   - Replaces with defaults
   - Preserves user modifications when possible

3. **Version Compatibility**
   - Backward-compatible config parsing
   - Missing fields use defaults
   - Extra fields ignored safely

## Performance Considerations

### Efficient Information Gathering
1. **Parallel Query Design**
   - Each module queries independently
   - No blocking between unrelated data sources
   - Optimized WMI query batching

2. **Caching Strategy**
   - Static information cached (CPU model, RAM size)
   - Dynamic metrics updated per run
   - Balance between accuracy and speed

3. **Memory Management**
   - RAII pattern for resource handling
   - Smart pointers for COM interfaces
   - Proper cleanup of WMI connections

### Output Optimization
1. **Stream-Based Printing**
   - Line-by-line output with LivePrinter
   - No large string concatenation
   - Minimal memory footprint during display

2. **Color Code Efficiency**
   - ANSI codes only when colors enabled
   - Reset codes only when necessary
   - Efficient color mapping

## Development Guidelines

### Adding New Modules
1. **Create Header/Implementation Files**
   ```cpp
   // NewModule.h
   #pragma once
   #include <string>
   
   class NewModule {
   public:
       std::string get_data();
       // Add more methods as needed
   };
   ```

2. **Implement Windows-Specific Logic**
   ```cpp
   // NewModule.cpp
   #include "NewModule.h"
   #include <windows.h>
   
   std::string NewModule::get_data() {
       // Use Windows APIs or WMI
       return "Data from new module";
   }
   ```

3. **Integrate into Main.cpp**
   - Add `#include "NewModule.h"`
   - Instantiate object in main()
   - Add JSON configuration section
   - Add display logic in appropriate section

### JSON Configuration Extension
1. **Define New Config Section**
   ```json
   "new_module": {
     "enabled": true,
     "colors": {
       "label": "green",
       "value": "yellow"
     },
     "show_feature": true
   }
   ```

2. **Add Configuration Handlers**
   ```cpp
   if (isEnabled("new_module")) {
       std::ostringstream ss;
       ss << getColor("new_module", "label", "green") 
          << "Label: " << r
          << getColor("new_module", "value", "yellow")
          << new_module.get_data() << r;
       lp.push(ss.str());
   }
   ```

## SEO Optimization Notes

### Keywords for Discovery
- Windows system information tool
- C++ system diagnostics
- ASCII art system monitor
- JSON-configurable system info
- Windows hardware detection
- Real-time system metrics
- Customizable system fetch
- Windows-only system utility

### Technical SEO Elements
1. **Structured Documentation** - Clear hierarchy with H2/H3 tags
2. **Code Examples** - Syntax-highlighted C++ snippets
3. **Configuration Samples** - Ready-to-use JSON examples
4. **API Documentation** - Complete function references
5. **Troubleshooting Guide** - Common issues and solutions

### Target Audience
- Windows system administrators
- C++ developers
- Open-source contributors
- System monitoring enthusiasts
- Custom tool developers

## Future Expansion Potential

### Planned Features
1. **Export Formats**
   - JSON output for scripting
   - HTML report generation
   - CSV for spreadsheet analysis

2. **Advanced Monitoring**
   - Real-time graphs (CPU, RAM, GPU)
   - Historical data logging
   - Alert system for thresholds

3. **Plugin System**
   - Loadable modules (DLL)
   - Third-party extensions
   - Custom data sources

4. **Remote Monitoring**
   - Network scanning
   - Multiple system aggregation
   - Web dashboard interface

### Cross-Platform Considerations
While currently Windows-only, the modular design allows for:
- Platform abstraction layers
- Conditional compilation
- OS-specific implementations
- Common interface design

## Conclusion

BinaryFetch represents a sophisticated approach to system information utilities, combining:
- **Robust self-healing architecture**
- **Highly customizable JSON configuration**
- **Aesthetic ASCII art integration**
- **Comprehensive Windows system coverage**
- **Modular, maintainable C++ design**

The project demonstrates professional-grade software engineering principles while maintaining accessibility for end-users through its self-configuring nature and extensive customization options.