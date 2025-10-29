# aswanth-VLSI
Inferred memory devices in process in routine 'FIFO' in file
	 ../../src/fifo/fifo.v'.
==================================================================================
|    Register Name    |   Type    | Width | Bus | MB |  Set  | Reset | ST | Line |
==================================================================================
|     rd_ptr_reg      | Flip-flop |  32   |  Y  | N  | None  | Async | N  | 107  |
|     wr_ptr_reg      | Flip-flop |  32   |  Y  | N  | None  | Async | N  | 107  |
|    fcounter_reg     | Flip-flop |  32   |  Y  | N  | None  | Async | N  | 107  |
|    F_EmptyN_reg     | Flip-flop |   1   |  N  | N  | None  | Async | N  | 148  |
|    F_FirstN_reg     | Flip-flop |   1   |  N  | N  | Async | None  | N  | 172  |
|    F_SLastN_reg     | Flip-flop |   1   |  N  | N  | Async | None  | N  | 197  |
|     F_LastN_reg     | Flip-flop |   1   |  N  | N  | Async | None  | N  | 221  |
|     F_FullN_reg     | Flip-flop |   1   |  N  | N  | Async | None  | N  | 245  |
==================================================================================
Presto compilation completed successfully. (FIFO)
Module: FIFO, Ports: 74, Input: 37, Output: 37, Inout: 0
Module: FIFO, Registers: 101, Async set/reset: 101, Sync set/reset: 0
Information: Module FIFO report end. (ELAB-965)
Elaborated 1 design.
Current design is now 'FIFO'.
Information: Building the design 'FIFO_MEM_BLK'. (HDL-193)

Inferred memory devices in process in routine 'FIFO_MEM_BLK' in file
	 ../../src/fifo/fifo.v'.
==================================================================================
|    Register Name    |   Type    | Width | Bus | MB |  Set  | Reset | ST | Line |
==================================================================================
|      FIFO_reg       | Flip-flop |  128  |  Y  | N  | None  | None  | N  | 298  |
==================================================================================
Statistics for MUX_OPs
======================================================
| block name/line  | Inputs | Outputs | # sel inputs |
======================================================
| FIFO_MEM_BLK/297 |   4    |   32    |      2       |
======================================================
Presto compilation completed successfully. (FIFO_MEM_BLK)
Module: FIFO_MEM_BLK, Ports: 130, Input: 98, Output: 32, Inout: 0
Module: FIFO_MEM_BLK, Registers: 128, Async set/reset: 0, Sync set/reset: 0
Information: Module FIFO_MEM_BLK report end. (ELAB-965)
1
dc_shell> 
dc_shell> check_design  > reports/synth_check_design.rpt
dc_shell> check_design  > reports/synth_check_design.rpt
dc_shell> create_clock Clk -name ideal_clock1 -period 4
1
dc_shell> set_input_delay 1.0 [ remove_from_collection [all_inputs] Clk] -clock ideal_clock1
1
dc_shell> set_output_delay 1.0 [all_outputs ] -clock ideal_clock1
1
dc_shell> set_max_area 0 
1
dc_shell> set_max_leakage_power 0.0
Information: Command 'set_max_leakage_power' is obsolete and is being ignored. (INFO-102)
0
dc_shell> uniquify
1
dc_shell> compile -area_effort medium -map_effort high -power_effort high
Warning: Ignoring -power_effort option since there is no power constraint. (PWR-59)
CPU Load: 5%, Ram Free: 7 GB, Swap Free: 7 GB, Work Disk Free: 71 GB, Tmp Disk Free: 71 GB
Information: Checking out the license 'DesignWare'. (SEC-104)
Information: Evaluating DesignWare library utilization. (UISN-27)

============================================================================
| DesignWare Building Block Library  |         Version         | Available |
============================================================================
| Basic DW Building Blocks           | W-2024.09-DWBB_202409.5 |     *     |
| Licensed DW Building Blocks        | W-2024.09-DWBB_202409.5 |     *     |
============================================================================

====================================================================================================
| Flow Information                                                                                 |
----------------------------------------------------------------------------------------------------
| Flow         | Design Compiler                                                                   |
====================================================================================================
| Design Information                                      | Value                                  |
====================================================================================================
| Number of Scenarios                                     | 0                                      |
| Leaf Cell Count                                         | 505                                    |
| Number of User Hierarchies                              | 1                                      |
| Sequential Cell Count                                   | 229                                    |
| Macro Count                                             | 0                                      |
| Pad Count                                               | 0                                      |
| Number of Power Domains                                 | 0                                      |
| Number of Path Groups                                   | 2                                      |
| Number of VT Class                                      | 1                                      |
| Number of Clocks                                        | 1                                      |
| Number of Dont Touch Cells                              | 39                                     |
| Number of Dont Touch Nets                               | 0                                      |
| Number of Size Only Cells                               | 0                                      |
| Design with Target Library Subset (with clock_path)     | false  (false )                        |
| Design with UPF Data                                    | false                                  |
====================================================================================================

Information: There are 34 potential problems in your design. Please run 'check_design' for more information. (LINT-99)



  Beginning Pass 1 Mapping
  ------------------------
  Processing 'FIFO_MEM_BLK'
  Processing 'FIFO'

  Updating timing information
Information: Updating design information... (UID-85)

  Beginning Implementation Selection
  ----------------------------------
Module: DW01_dec_width32, Ports: 64, Input: 32, Output: 32, Inout: 0
Module: DW01_dec_width32, Registers: 0, Async set/reset: 0, Sync set/reset: 0
  Processing 'FIFO_DW01_dec_0'
Module: DW01_inc_width32, Ports: 64, Input: 32, Output: 32, Inout: 0
Module: DW01_inc_width32, Registers: 0, Async set/reset: 0, Sync set/reset: 0
  Processing 'FIFO_DW01_inc_0'
  Processing 'FIFO_DW01_inc_1'
  Processing 'FIFO_DW01_inc_2'

  Beginning Mapping Optimizations  (High effort)
  -------------------------------

                                  TOTAL                                      
   ELAPSED            WORST NEG   SETUP    DESIGN                            
    TIME      AREA      SLACK     COST    RULE COST         ENDPOINT         
  --------- --------- --------- --------- --------- -------------------------
    0:00:01    3939.0      0.00       0.0       0.0                          
    0:00:01    3939.0      0.00       0.0       0.0                          
    0:00:01    3939.0      0.00       0.0       0.0                          
    0:00:01    3939.0      0.00       0.0       0.0                          
    0:00:01    3939.0      0.00       0.0       0.0                          
    0:00:01    3155.5      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          



  Beginning Delay Optimization Phase
  ----------------------------------

                                  TOTAL                                      
   ELAPSED            WORST NEG   SETUP    DESIGN                            
    TIME      AREA      SLACK     COST    RULE COST         ENDPOINT         
  --------- --------- --------- --------- --------- -------------------------
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          


  Beginning Area-Recovery Phase  (max_area 0)
  -----------------------------

                                  TOTAL                                      
   ELAPSED            WORST NEG   SETUP    DESIGN                            
    TIME      AREA      SLACK     COST    RULE COST         ENDPOINT         
  --------- --------- --------- --------- --------- -------------------------
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3151.4      0.00       0.0       0.0                          
    0:00:01    3138.2      0.00       0.0       0.0                          
    0:00:01    3129.3      0.00       0.0       0.0                          
    0:00:01    3129.3      0.00       0.0       0.0                          
    0:00:01    3129.3      0.00       0.0       0.0                          
    0:00:01    3129.3      0.00       0.0       0.0                          
    0:00:01    3129.3      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3128.8      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
    0:00:01    3053.5      0.00       0.0       0.0                          
Loading db file '/home/aravinth5083/ASIC-Flow_labs_v1p4/library_32nm/SAED32_EDK/lib/stdcell_rvt/db_nldm/saed32rvt_ss0p95v125c.db'


Note: Symbol # after min delay cost means estimated hold TNS across all active scenarios 


  Optimization Complete
  ---------------------
CPU Load: 5%, Ram Free: 7 GB, Swap Free: 7 GB, Work Disk Free: 71 GB, Tmp Disk Free: 71 GB
Information: Total number of MV cells in the design.
----------------------------------------------------------------------------------------------------
 MV Cells                                           Total Number                                   
----------------------------------------------------------------------------------------------------
 Level Shifter:                                     0                                             
 Enable Level Shifter:                              0                                             
 Isolation Cell:                                    0                                             
 Retention Cell:                                    0                                             
 Retention Clamp Cell:                              0                                             
 Switch Cell:                                       0                                             
 Always-On Cell:                                    0                                             
 Repeater Cell:                                     0                                             

----------------------------------------------------------------------------------------------------
Unmapped MV Cells 
----------------------------------------------------------------------------------------------------
0 Isolation Cells are unmapped 
0 Retention Clamp Cells are unmapped 
----------------------------------------------------------------------------------------------------
1
dc_shell>  report_area > reports/synth_area.rpt
dc_shell> report_design > reports/synth_design.rpt
dc_shell> report_cell > reports/synth_cells.rpt
dc_shell>   report_resources > reports/synth_resources.rpt
dc_shell>   report_timing -max_paths 10 > reports/synth_timing.rpt
dc_shell>   report_power -analysis_effort medium > reports/synth_power.rpt
dc_shell>   write_sdc const/fifo.sdc
1
dc_shell>   write -f ddc -hierarchy -output output/fifo.ddc
Writing ddc file 'output/fifo.ddc'.
1
dc_shell>   write -hierarchy -format verilog -output  output/fifo_HDL.v
Writing verilog file '/home/aravinth5083/ASIC-Flow_labs_v1p4/scripts_and_source_codes/dc_synth/synth_fifo/output/fifo_HDL.v'.
Warning: Verilog 'assign' or 'tran' statements are written out. (VO-4)
1
