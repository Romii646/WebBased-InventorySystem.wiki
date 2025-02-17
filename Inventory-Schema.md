
# Lucid Chart Overview
#### Below is an explanation of our lucid chart we create to serve as an overview of the project. 
Here is the Chart:

### PCSetup Table
The `PCSetup` table serves as the central hub, linking all the components of a PC build together. This table contains foreign keys to the component tables, creating a relationship between the setup and the individual parts (such as GPU, CPU, RAM, etc.).

- **Foreign Keys**:
    - `gpu_id`: Links to the `gpu` table.
    - `ram_id`: Links to the `ram` table.
    - `psu_id`: Links to the `psu` table.
    - `monitor_id`: Links to the `monitor` table.
    - `accesory_id`: Links to the `accessories` table.
    - `keyboard_id`: Links to the `keyboard` table.
    - `mouse_id`: Links to the `mouse` table.
    - `cpu_id`: Links to the `cpu` table.
    - `case_id`: Links to the `pccase` table.
    - `storage_id`: Links to the `storage` table.
- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (represents the cost of the component)
    - `name`: Varchar (the name of the component, e.g., "3080ti EVGA XC3")

- **Location**: e.g., Table 1-3 (This is just an example and not an actual location)

----------

### Motherboard Table
The `motherboard` table contains information about motherboards used in the PC setups. Each motherboard can be linked to a `PCSetup` record through the `motherboard_id`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the motherboard)
    - `name`: Varchar (name of the motherboard, e.g., "Asus ROG Strix")
- **Specific Attributes**:
    - `size`: Enum (ATX, MATX, EATX)

- **Location**: e.g., Table 2-9 (This is just an example and not an actual location)

----------

### GPU Table
The `gpu` table contains information about the graphics cards in the system. Each graphics card can be assigned to a `PCSetup` record via the `gpu_id`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the graphics card)
    - `name`: Varchar (name of the GPU, e.g., "NVIDIA RTX 3080")

- **Location**: e.g., Table 3-1 (This is just an example and not an actual location)

----------

### RAM Table
The `ram` table stores details about the RAM sticks available in the system. The `ram_id` links to the `PCSetup` table for each PC setup.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the RAM stick)
    - `name`: Varchar (name of the RAM stick, e.g., "Corsair Vengeance LPX")
- **Specific Attributes**:
    - `type`: Enum (DDR3, DDR4, DDR5)
    - `speed`: Int (RAM speed in MHz, e.g., 3200)

- **Location**: e.g., Table 2-5 (This is just an example and not an actual location)

----------

### Power Supply Table
The `psu` table tracks power supplies used in PC builds. Each power supply can be linked to a `PCSetup` record via the `psu_id`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the power supply)
    - `name`: Varchar (name of the PSU, e.g., "EVGA 750W")
- **Specific Attributes**:
    - `wattage`: Int (wattage rating of the power supply)
    - `modular`: Boolean (whether the PSU is modular)

- **Location**: e.g., Table 4-2 (This is just an example and not an actual location)

----------

### Monitor Table
The `monitor` table stores details about the monitors that are part of the PC setups. The `monitor_id` links each monitor to a specific `PCSetup`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the monitor)
    - `name`: Varchar (name of the monitor, e.g., "LG UltraWide 34-inch")
- **Specific Attributes**:
    - `size`: Varchar (size of the monitor, e.g., "32 inches")

- **Location**: e.g., Table 5-8 (This is just an example and not an actual location)

----------

### Accessories Table
The `accessories` table contains information about additional accessories linked to the PC builds. This can include items like keyboards, mice, webcams, etc.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the accessory)
    - `name`: Varchar (name of the accessory, e.g., "Logitech Webcam")
- **Specific Attributes**:
    - `type`: Varchar (type of accessory, e.g., "WiFi Antenna," "Webcam")

- **Location**: e.g., Table 3-7 (This is just an example and not an actual location)

----------

### Keyboard Table
The `keyboard` table tracks keyboards used in PC setups. Each keyboard is linked to a `PCSetup` record via the `keyboard_id`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the keyboard)
    - `name`: Varchar (name of the keyboard, e.g., "Logitech G Pro")

- **Location**: e.g., Table 5-2 (This is just an example and not an actual location)

----------

### Mouse Table
The `mouse` table stores details about mice used in the system. The `mouse_id` links each mouse to a `PCSetup`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the mouse)
    - `name`: Varchar (name of the mouse, e.g., "Razer DeathAdder")

- **Location**: e.g., Table 6-1 (This is just an example and not an actual location)

----------

### PC Case Table
The `pccase` table tracks the cases used for each PC setup. The `case_id` connects each case to a `PCSetup`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the case)
    - `name`: Varchar (name of the case, e.g., "NZXT H510")

- **Location**: e.g., Table 4-8 (This is just an example and not an actual location)

----------

### Storage Table
The `storage` table tracks storage devices used in the PC builds. This includes SSDs, NVMe drives, HDDs, and USB drives.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the storage device)
    - `name`: Varchar (name of the storage device, e.g., "Samsung 970 EVO")
- **Specific Attributes**:
    - `type`: Enum (SSD, NVME, HDD, USB)

- **Location**: e.g., Table 6-4 (This is just an example and not an actual location)

----------

### CPU Table
The `cpu` table contains information about the processors used in the system. Each CPU is linked to a `PCSetup` via the `cpu_id`.

- **Global Attributes**:
    - `status`: Enum (IN_USE, STORAGE, DISPOSED)
    - `condition`: Enum (GOOD, BROKEN)
    - `cost`: Decimal (cost of the CPU)
    - `name`: Varchar (name of the CPU, e.g., "Intel i7-10700K")
- **Specific Attributes**:
    - `platform`: Varchar (platform type for the CPU, e.g., "AM4" for AMD, "LGA1151" for Intel)

- **Location**: e.g., Table 3-5 (This is just an example and not an actual location)
