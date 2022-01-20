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
- Page size x8: 8936 bytes (8192 + 744 bytes)
- Block size: 256 pages (2048K + 186K bytes)
- Plane size: 2 planes x 2048 blocks per plane (*This seems wrong. May be 8192 blocks per plane for this chip)
- Device size: 256Gb: 16,384 blocks

16384 * 256 * 8936 = 299842404352 / 1024^3 = 279.25 Gibibits = 256 Gb?

### Addressing

    Address Bits	Size	
    Columns	14	16384	*Half of this is invalid
    Pages	8	256	
    Block	12	4096


### Types

    type page_t         is array (0 to 8628) of std_logic_vector(7 downto 0);
    type param_page_t   is array (0 to  255) of std_logic_vector(7 downto 0);
    type nand_id_t      is array (0 to    4) of std_logic_vector(7 downto 0);
    type nand_address_t is array (0 to    4) of std_logic_vector(7 downto 0);
    type states_t       is array (0 to  255) of master_state_t;

