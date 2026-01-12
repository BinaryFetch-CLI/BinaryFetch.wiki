# BinaryFetch - Complete Module Documentation

### Dummy Network Data (DX)
```
// toggle dummy ip  and direct load from config for better DX testing
bool dummy_compact_network = true;
bool dummy_detailed_network = true;
bool LOAD_DEFAULT_CONFIG = true;
```

BinaryFetch supports loading **dummy network data** for development and testing.

This is useful when:
- testing network output without exposing real IPs
- taking screenshots or demos
- working in CI or offline environments

You can toggle dummy or real network data via the config flags.


## 📋 **Core System Info Classes**

---

### **1. OSInfo** (`OSInfo.h`)
**Purpose**: Operating system detection and metadata

#### **Public Methods:**
```cpp
std::string GetOSName() -> "Windows 11 Pro"
std::string GetOSVersion() -> "23H2"
std::string GetOSArchitecture() -> "64-bit"
std::string get_os_kernel_info() -> "NT 10.0.22621"
std::string get_os_uptime() -> "5 days, 12:30:15"
std::string get_os_install_date() -> "2023-10-15"
std::string get_os_serial_number() -> "00331-10000-00001-AA123"
```

---

### **2. CPUInfo** (`CPUInfo.h`)
**Purpose**: CPU specifications and capabilities

#### **Public Methods:**
```cpp
std::string get_cpu_info() -> "13th Gen Intel(R) Core(TM) i9-13900K"
std::string get_cpu_utilization() -> "45" (percentage)
std::string get_cpu_speed() -> "5.80 GHz" (current speed)
std::string get_cpu_base_speed() -> "3.00 GHz"
std::string get_cpu_cores() -> "24"
std::string get_cpu_logical_processors() -> "32"
std::string get_cpu_sockets() -> "1"
std::string get_cpu_virtualization() -> "Enabled"
std::string get_cpu_l1_cache() -> "1920 KB"
std::string get_cpu_l2_cache() -> "32 MB"
std::string get_cpu_l3_cache() -> "36 MB"
```

---

### **3. MemoryInfo** (`MemoryInfo.h`)
**Purpose**: RAM module information and usage

#### **Public Methods:**
```cpp
// Summary
int getTotal() -> 64 (GB)
int getFree() -> 42 (GB)
int getUsedPercentage() -> 34 (percentage)

// Module details
std::vector<MemoryModule> getModules()
// Returns vector of:
struct MemoryModule {
    std::string capacity;    // "16GB"
    std::string type;        // "DDR5"
    std::string speed;       // "4800 MHz"
    std::string manufacturer;
    std::string partNumber;
};
```

---

### **4. GPUInfo** (`GPUInfo.h`)
**Purpose**: Basic GPU detection

#### **Public Methods:**
```cpp
std::vector<GPUData> get_all_gpu_info()
// Returns vector of:
struct GPUData {
    std::string gpu_name;           // "NVIDIA GeForce RTX 4090"
    std::string gpu_memory;         // "24564 MB"
    std::string gpu_usage;          // "23" (percentage)
    std::string gpu_vendor;         // "NVIDIA"
    std::string gpu_driver_version; // "546.33"
    std::string gpu_temperature;    // "65" (Celsius)
    std::string gpu_core_count;     // "16384"
};
```

---

### **5. DetailedGPUInfo** (`DetailedGPUInfo.h`)
**Purpose**: Advanced GPU metrics and monitoring

#### **Public Methods:**
```cpp
// Primary GPU details
GPUDetails primary_gpu_info()
struct GPUDetails {
    std::string name;            // "NVIDIA GeForce RTX 4090"
    int vram_gb;                 // 24
    float frequency_ghz;         // 2.52
    float usage_percent;         // 23.5
    float temperature_c;         // 65.0
    float power_usage_w;         // 320.5
    std::string driver_version;  // "546.33"
};

// Multi-GPU support
std::vector<GPUDetails> all_gpu_details()
bool has_multiple_gpus() -> true/false
```

---

### **6. StorageInfo** (`StorageInfo.h`)
**Purpose**: Disk drives, partitions, and performance

#### **Public Methods:**
```cpp
// Processing method (callback based)
void process_storage_info(std::function<void(const storage_data&)> callback)

// Data structure
struct storage_data {
    std::string drive_letter;           // "C:"
    std::string total_space;            // "476.94"
    std::string used_space;             // "234.56"
    std::string used_percentage;        // "49.2"
    std::string file_system;            // "NTFS"
    std::string serial_number;          // "ABCD-1234"
    std::string read_speed;             // "3500.50" (MB/s)
    std::string write_speed;            // "2800.75" (MB/s)
    std::string predicted_read_speed;   // "3200.00" (MB/s)
    std::string predicted_write_speed;  // "2600.00" (MB/s)
    std::string storage_type;           // "SSD" or "HDD"
    bool is_external;                   // true/false
};
```

---

### **7. NetworkInfo** (`NetworkInfo.h`)
**Purpose**: Network adapter information and connectivity

#### **Public Methods:**
```cpp
std::string get_network_name() -> "Ethernet 1"
std::string get_local_ip() -> "192.168.1.150"
std::string get_public_ip() -> "85.203.45.12"
std::string get_locale() -> "en-US"
std::string get_mac_address() -> "00:1A:2B:3C:4D:5E"
std::string get_network_upload_speed() -> "45.2 Mbps"
std::string get_network_download_speed() -> "342.8 Mbps"
```

---

### **8. UserInfo** (`UserInfo.h`)
**Purpose**: User account and computer identification

#### **Public Methods:**
```cpp
std::string get_username() -> "john.doe"
std::string get_computer_name() -> "DESKTOP-ABC123"
std::string get_domain_name() -> "CORPORATE"
bool is_domain_user() -> true/false
bool is_admin() -> true/false
```

---

### **9. PerformanceInfo** (`PerformanceInfo.h`)
**Purpose**: Real-time performance monitoring

#### **Public Methods:**
```cpp
std::string get_system_uptime() -> "5 days, 12:30:15"
int get_cpu_usage_percent() -> 45
int get_ram_usage_percent() -> 67
int get_disk_usage_percent() -> 49
int get_gpu_usage_percent() -> 23
float get_cpu_temperature() -> 65.5 (Celsius)
```

---

### **10. DisplayInfo** (`DisplayInfo.h`)
**Purpose**: Monitor and display configuration

#### **Public Methods:**
```cpp
std::vector<DisplayData> get_all_displays()
// Returns vector of:
struct DisplayData {
    std::string brand_name;     // "ASUS"
    std::string model;          // "ROG Swift PG279Q"
    std::string resolution;     // "2560x1440"
    std::string refresh_rate;   // "165"
    std::string serial_number;  // "ABC123456789"
    bool is_primary;            // true/false
    float diagonal_size;        // 27.0 (inches)
};
```

---

### **11. ExtraInfo** (`ExtraInfo.h`)
**Purpose**: Miscellaneous system data (audio, power, etc.)

#### **Public Methods:**
```cpp
// Audio devices
std::vector<AudioDevice> get_output_devices()
std::vector<AudioDevice> get_input_devices()
struct AudioDevice {
    std::string name;      // "Speakers (Realtek Audio)"
    std::string id;        // Device GUID
    bool isActive;         // true/false
    int channels;          // 2
    std::string format;    // "24-bit, 48000 Hz"
};

// Power status
PowerStatus get_power_status()
struct PowerStatus {
    bool hasBattery;       // true/false
    bool isCharging;       // true/false
    int batteryPercent;    // 85
    std::string timeRemaining; // "3:45"
};
```

---

### **12. SystemInfo** (`SystemInfo.h`)
**Purpose**: Motherboard and BIOS information

#### **Public Methods:**
```cpp
std::string get_bios_vendor() -> "American Megatrends Inc."
std::string get_bios_version() -> "F5"
std::string get_bios_date() -> "04/15/2023"
std::string get_motherboard_model() -> "ROG STRIX Z790-E GAMING"
std::string get_motherboard_manufacturer() -> "ASUS"
std::string get_system_manufacturer() -> "ASUS"
std::string get_system_model() -> "Desktop"
```

---

## 📱 **Compact Mode Classes**

---

### **13. CompactAudio** (`CompactAudio.h`)
**Purpose**: Audio device summary for compact mode

#### **Public Methods:**
```cpp
std::string active_audio_input() -> "Microphone (Realtek Audio)"
std::string active_audio_input_status() -> "Active"
std::string active_audio_output() -> "Speakers (Realtek Audio)"
std::string active_audio_output_status() -> "Active"
```

---

### **14. CompactOS** (`CompactOS.h`)
**Purpose**: Lightweight OS summary

#### **Public Methods:**
```cpp
std::string getOSName() -> "Win 11 Pro"
std::string getOSBuild() -> "23H2"
std::string getArchitecture() -> "64-bit"
std::string getUptime() -> "5d 12h"
```

---

### **15. CompactCPU** (`CompactCPU.h`)
**Purpose**: Lightweight CPU summary

#### **Public Methods:**
```cpp
std::string getCPUName() -> "i9-13900K"
std::string getCPUCores() -> "24"
std::string getCPUThreads() -> "32"
std::string getClockSpeed() -> "5.80" (GHz)
```

---

### **16. CompactMemory** (`CompactMemory.h`)
**Purpose**: Lightweight RAM summary

#### **Public Methods:**
```cpp
int get_total_memory() -> 64 (GB)
int get_free_memory() -> 42 (GB)
int get_used_memory_percent() -> 34 (percentage)
```

---

### **17. CompactScreen** (`CompactScreen.h`)
**Purpose**: Lightweight screen resolution summary

#### **Public Methods:**
```cpp
std::vector<ScreenData> getScreens()
// Returns vector of:
struct ScreenData {
    std::string name;          // "ASUS ROG"
    int native_width;          // 3840
    int native_height;         // 2160
    int current_width;         // 1920
    int current_height;        // 1080
    int refresh_rate;          // 60
    int scale_percent;         // 175
    int upscale;               // 2 (1x, 2x, 4x)
    bool is_primary;           // true/false
};
```

---

### **18. CompactSystem** (`CompactSystem.h`)
**Purpose**: Lightweight motherboard/system summary

#### **Public Methods:**
```cpp
std::string getMotherboard() -> "ASUS Z790"
std::string getBIOSVersion() -> "F5"
std::string getSystemModel() -> "Desktop"
```

---

### **19. CompactGPU** (`CompactGPU.h`)
**Purpose**: Lightweight GPU summary

#### **Public Methods:**
```cpp
std::string getGPUName() -> "RTX 4090"
int getGPUUsagePercent() -> 23
int getVRAMGB() -> 24
std::string getGPUFrequency() -> "2.52 GHz"
```

---

### **20. CompactPerformance** (`CompactPerformance.h`)
**Purpose**: Lightweight performance stats

#### **Public Methods:**
```cpp
int getCPUUsage() -> 45 (percentage)
int getGPUUsage() -> 23 (percentage)
int getRAMUsage() -> 67 (percentage)
int getDiskUsage() -> 49 (percentage)
```

---

### **21. CompactUser** (`CompactUser.h`)
**Purpose**: Lightweight user info

#### **Public Methods:**
```cpp
std::string getUsername() -> "john"
std::string getDomain() -> "CORP"
std::string isAdmin() -> "Admin" or "User"
```

---

### **22. CompactNetwork** (`CompactNetwork.h`)
**Purpose**: Lightweight network info

#### **Public Methods:**
```cpp
std::string get_network_name() -> "Ethernet"
std::string get_network_type() -> "Wired"
std::string get_network_ip() -> "192.168.1.150"
std::string get_connection_status() -> "Connected"
```

---

### **23. DiskInfo** (`compact_disk_info.h`)
**Purpose**: Lightweight storage/disk info (compact mode)

#### **Public Methods:**
```cpp
// Usage by drive
std::vector<std::pair<std::string, double>> getAllDiskUsage()
// Returns: [("C:", 49.2), ("D:", 12.5)]

// Capacity by drive
std::vector<std::pair<std::string, double>> getDiskCapacity()
// Returns: [("C:", 476.9), ("D:", 931.5)]
```

---

### **24. TimeInfo** (`TimeInfo.h`)
**Purpose**: Current time information

#### **Public Methods:**
```cpp
int getSecond() -> 45
int getMinute() -> 30
int getHour() -> 14
int getDay() -> 15
int getWeekNumber() -> 42
std::string getDayName() -> "Tuesday"
int getMonthNumber() -> 10
std::string getMonthName() -> "October"
int getYearNumber() -> 2024
std::string getLeapYear() -> "Yes" or "No"
```

---

## 🎨 **UI/Utility Classes**

---

### **25. AsciiArt** (`AsciiArt.h`)
**Purpose**: ASCII art loading and rendering

#### **Public Methods:**
```cpp
// File operations
bool loadFromFile() -> true/false (loads from user AppData)
bool loadFromFile(const std::string& path) -> true/false
bool saveToFile(const std::string& path) -> true/false

// Art access
std::vector<std::string> getLines() -> returns all ASCII lines
int getHeight() -> number of lines
int getWidth() -> max line width

// Utility
void clear() -> remove all art
bool isEmpty() -> true/false
```

---

### **26. LivePrinter** (`LivePrinter.h`)
**Purpose**: Progressive output streaming with ASCII art alignment

#### **Public Methods:**
```cpp
// Constructor
LivePrinter(const AsciiArt& art) -> initialize with ASCII art

// Output control
void push(const std::string& line) -> queue line for output
void finish() -> output remaining ASCII art lines
void clear() -> clear all queued output

// Status
int getQueuedCount() -> number of lines waiting
bool isFinished() -> true/false
```

---


## 🔗 **Method Categories**

### **Temperature Methods:**
```cpp
GPUInfo::gpu_temperature -> "65" (Celsius string)
DetailedGPUInfo::temperature_c -> 65.0 (float)
PerformanceInfo::get_cpu_temperature() -> 65.5 (float)
```

### **Usage Percentage Methods:**
```cpp
CPUInfo::get_cpu_utilization() -> "45" (string)
GPUInfo::gpu_usage -> "23" (string)
PerformanceInfo::get_cpu_usage_percent() -> 45 (int)
PerformanceInfo::get_ram_usage_percent() -> 67 (int)
PerformanceInfo::get_gpu_usage_percent() -> 23 (int)
CompactPerformance::getCPUUsage() -> 45 (int)
CompactPerformance::getGPUUsage() -> 23 (int)
CompactGPU::getGPUUsagePercent() -> 23 (int)
CompactMemory::get_used_memory_percent() -> 34 (int)
```

### **Memory/Capacity Methods:**
```cpp
MemoryInfo::getTotal() -> 64 (GB int)
MemoryInfo::getFree() -> 42 (GB int)
GPUInfo::gpu_memory -> "24564 MB" (string)
DetailedGPUInfo::vram_gb -> 24 (int)
CompactMemory::get_total_memory() -> 64 (GB int)
CompactMemory::get_free_memory() -> 42 (GB int)
CompactGPU::getVRAMGB() -> 24 (int)
DiskInfo::getDiskCapacity() -> vector of (drive, GB)
```

### **Speed/Frequency Methods:**
```cpp
CPUInfo::get_cpu_speed() -> "5.80 GHz" (string)
CPUInfo::get_cpu_base_speed() -> "3.00 GHz" (string)
DetailedGPUInfo::frequency_ghz -> 2.52 (float)
CompactCPU::getClockSpeed() -> "5.80" (string)
CompactGPU::getGPUFrequency() -> "2.52 GHz" (string)
StorageInfo::read_speed -> "3500.50" (MB/s string)
StorageInfo::write_speed -> "2800.75" (MB/s string)
NetworkInfo::get_network_upload_speed() -> "45.2 Mbps"
NetworkInfo::get_network_download_speed() -> "342.8 Mbps"
```

### **Identification Methods:**
```cpp
UserInfo::get_username() -> "john.doe"
UserInfo::get_computer_name() -> "DESKTOP-ABC123"
UserInfo::get_domain_name() -> "CORPORATE"
NetworkInfo::get_mac_address() -> "00:1A:2B:3C:4D:5E"
SystemInfo::get_bios_vendor() -> "American Megatrends Inc."
SystemInfo::get_motherboard_model() -> "ROG STRIX Z790-E"
StorageInfo::serial_number -> "ABCD-1234"
DisplayInfo::serial_number -> "ABC123456789"
```

---

## 📝 **Usage Examples**

### **Getting GPU Temperature:**
```cpp
// From GPUInfo (basic)
GPUInfo gpu;
auto gpus = gpu.get_all_gpu_info();
std::string temp = gpus[0].gpu_temperature;  // "65"

// From DetailedGPUInfo (advanced)
DetailedGPUInfo detailed_gpu;
auto primary = detailed_gpu.primary_gpu_info();
float temp_c = primary.temperature_c;  // 65.0

// From PerformanceInfo (current)
PerformanceInfo perf;
float cpu_temp = perf.get_cpu_temperature();  // 65.5
```

### **Getting RAM Usage:**
```cpp
// From MemoryInfo (detailed)
MemoryInfo ram;
int used_percent = ram.getUsedPercentage();  // 34

// From CompactMemory (compact)
CompactMemory c_mem;
int compact_percent = c_mem.get_used_memory_percent();  // 34

// From PerformanceInfo (performance)
PerformanceInfo perf;
int perf_percent = perf.get_ram_usage_percent();  // 67
```

### **Getting Storage Information:**
```cpp
// From StorageInfo (detailed)
StorageInfo storage;
storage.process_storage_info([](const storage_data& d) {
    std::cout << d.drive_letter << ": " 
              << d.used_percentage << "% used, "
              << d.read_speed << " MB/s read" << std::endl;
});

// From DiskInfo (compact)
DiskInfo disk;
auto usage = disk.getAllDiskUsage();
for (const auto& [drive, percent] : usage) {
    std::cout << drive << ": " << percent << "%" << std::endl;
}
```

---

## 🔧 **Development Notes**

### **Naming Conventions:**
- **getX()** methods return `std::string`
- **get_X()** methods return `int`, `float`, or other primitive types
- **getAllX()** methods return `std::vector<DataStruct>`
- **processX()** methods use callbacks for iteration

### **Error Handling:**
- Empty strings returned on failure
- Empty vectors when no data available
- -1 or 0 for numeric errors
- Continue-on-error design pattern

### **Performance:**
- Heavy queries cached internally
- Lazy initialization where possible
- Callback-based iteration for large datasets
- Thread-safe for concurrent access

---

This documentation covers all 26 classes and their 150+ methods in the BinaryFetch system. Each module follows consistent naming patterns and error handling strategies for predictable behavior across the entire application.