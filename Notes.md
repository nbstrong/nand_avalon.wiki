### Chip

MT29F256G08CBCBB

* MT  - Micron Technology
* 29F - NAND Flash Memory
* 256G - 256 GB
* 08 - 8 bit width
* C - 2-bit per cell
* B - 1 Die, 1 Chip Enable, 1 R/B
* C - Voltage range (* uncertain)
* B - Second generation feature set
* B - Sync/Async

### Types

    type page_t         is array (0 to 8628) of std_logic_vector(7 downto 0);
    type param_page_t   is array (0 to  255) of std_logic_vector(7 downto 0);
    type nand_id_t      is array (0 to    4) of std_logic_vector(7 downto 0);
    type nand_address_t is array (0 to    4) of std_logic_vector(7 downto 0);
    type states_t       is array (0 to  255) of master_state_t;

