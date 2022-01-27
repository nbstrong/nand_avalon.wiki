### Chip

MT29F256G08CBCBB

* MT  - Micron Technology
* 29F - NAND Flash Memory
* 256G - 256 GB
* 08 - 8 bit width
* C - 2-bit per cell
* B - 1 Die, 1 Chip Enable, 1 R/B
* C - Voltage range VCC: 3.3V (2.7–3.6V), VCCQ: 1.8V (1.7–1.95V)
* B - Second generation feature set
* B - Sync/Async

### Organization
- Page size x8: 18592 bytes (16384 + 2208 bytes)
- Block size: 1024 pages (16384K + 2208K bytes)
- Plane size: 4 planes x 548 blocks per plane
- Device size: 256Gb: 2192 blocks

16384 * 256 * 8936 = 299842404352 / 1024^3 = 279.25 Gibibits = 256 Gb?

### Addressing

    Address Bits	Size	
    Columns	15	32768	0 - 18591, 18592-32767 invalid ----- 0 - 0x489F, 0x48A0 - 0x7FFF invalid
    Pages	10	1024	0 - 1023 ----- 0 - 0x3FF
    Block	12	4096    0 - 2191, 2192-4095 invalid ----- 0 - 0x88F, 0x890 - 0xFFF invalid


### Types

    type page_t         is array (0 to 8628) of std_logic_vector(7 downto 0);
    type param_page_t   is array (0 to  255) of std_logic_vector(7 downto 0);
    type nand_id_t      is array (0 to    4) of std_logic_vector(7 downto 0);
    type nand_address_t is array (0 to    4) of std_logic_vector(7 downto 0);
    type states_t       is array (0 to  255) of master_state_t;

