# ========================================================
# Vivado Build Script for PYNQ HDMI Passthrough
# ========================================================

# Get directory of this script
set origin_dir [file dirname [info script]]

# Project settings
set proj_name "pynq_hdmi_passthrough"
set proj_dir  "$origin_dir/pynq_proj"

# Create project
create_project $proj_name $proj_dir -part xc7z020clg400-1 -force
set_property board_part tul.com:pynq-z2:part0:1.0 [current_project]

# --------------------------------------------------------
# Add IP repository
# --------------------------------------------------------
set ip_repo_path "$origin_dir/ip_repo/PYNQ-master"
set_property ip_repo_paths $ip_repo_path [current_project]
update_ip_catalog -rebuild

# --------------------------------------------------------
# Add Block Design
# --------------------------------------------------------
source "$origin_dir/src/bd/bd_design_1.tcl"

# --------------------------------------------------------
# Add Constraints
# --------------------------------------------------------
add_files -fileset constrs_1 "$origin_dir/src/constraints/pynq_z2.xdc"

# --------------------------------------------------------
# (Optional) Add HDL sources if you have custom Verilog/VHDL
# --------------------------------------------------------
# add_files -norecurse "$origin_dir/src/hdl/something.v"

# --------------------------------------------------------
# Create Wrapper
# --------------------------------------------------------
make_wrapper -files [get_files "$proj_dir/$proj_name.srcs/sources_1/bd/bd_design_1/bd_design_1.bd"] -top
add_files "$proj_dir/$proj_name.srcs/sources_1/bd/bd_design_1/hdl/bd_design_1_wrapper.v"

# --------------------------------------------------------
# Save project
# --------------------------------------------------------
save_project_as $proj_name $proj_dir
