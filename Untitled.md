# ==========================================================
# 多路复用器 (mux) 约束文件 (xc7a100tfgg484-1)
# ==========================================================

# 1. 使能信号 en (1位) ——改用按键 KEY1 (假设引脚为 P5，请核对)
set_property -dict {PACKAGE_PIN P5 IOSTANDARD LVCMOS33} [get_ports en]

# 2. 功能选择 mux_sel (1位) ——改用按键 KEY2 (假设引脚为 P4，请核对)
set_property -dict {PACKAGE_PIN P4 IOSTANDARD LVCMOS33} [get_ports mux_sel]

# 3. 输入数据 a[3:0] ——对应 SW3-SW0
set_property -dict {PACKAGE_PIN V4 IOSTANDARD LVCMOS33} [get_ports {input_a[3]}]  # SW3
set_property -dict {PACKAGE_PIN T4 IOSTANDARD LVCMOS33} [get_ports {input_a[2]}]  # SW2
set_property -dict {PACKAGE_PIN R4 IOSTANDARD LVCMOS33} [get_ports {input_a[1]}]  # SW1
set_property -dict {PACKAGE_PIN W4 IOSTANDARD LVCMOS33} [get_ports {input_a[0]}]  # SW0

# 4. 输入数据 b[3:0] ——对应 SW7-SW4 (完美避开之前的冲突)
set_property -dict {PACKAGE_PIN W6 IOSTANDARD LVCMOS33} [get_ports {input_b[3]}]  # SW7
set_property -dict {PACKAGE_PIN W5 IOSTANDARD LVCMOS33} [get_ports {input_b[2]}]  # SW6
set_property -dict {PACKAGE_PIN U6 IOSTANDARD LVCMOS33} [get_ports {input_b[1]}]  # SW5
set_property -dict {PACKAGE_PIN V5 IOSTANDARD LVCMOS33} [get_ports {input_b[0]}]  # SW4

# 5. 输出信号 output_c[3:0] ——对应 GLD3-GLD0 (绿灯)
set_property -dict {PACKAGE_PIN E21 IOSTANDARD LVCMOS33} [get_ports {output_c[3]}]  # GLD3
set_property -dict {PACKAGE_PIN D22 IOSTANDARD LVCMOS33} [get_ports {output_c[2]}]  # GLD2
set_property -dict {PACKAGE_PIN E22 IOSTANDARD LVCMOS33} [get_ports {output_c[1]}]  # GLD1
set_property -dict {PACKAGE_PIN A21 IOSTANDARD LVCMOS33} [get_ports {output_c[0]}]  # GLD0