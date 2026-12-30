# GCC build of NXP's hci_black_box (bare metal), file list taken from its example.xml
cmake_minimum_required(VERSION 3.13)
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
project(hci_black_box C ASM)
set(B ${CMAKE_SOURCE_DIR}/boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm)
add_executable(hci_black_box.elf
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm/board.c
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm/clock_config.c
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm/gpio_pins.c
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm/pin_mux.c
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/hci_black_box.c
  devices/MKW41Z4/drivers/fsl_adc16.c
  devices/MKW41Z4/drivers/fsl_clock.c
  devices/MKW41Z4/drivers/fsl_common.c
  devices/MKW41Z4/drivers/fsl_dspi.c
  devices/MKW41Z4/drivers/fsl_flash.c
  devices/MKW41Z4/drivers/fsl_gpio.c
  devices/MKW41Z4/drivers/fsl_i2c.c
  devices/MKW41Z4/drivers/fsl_llwu.c
  devices/MKW41Z4/drivers/fsl_lptmr.c
  devices/MKW41Z4/drivers/fsl_lpuart.c
  devices/MKW41Z4/drivers/fsl_ltc.c
  devices/MKW41Z4/drivers/fsl_pmc.c
  devices/MKW41Z4/drivers/fsl_rtc.c
  devices/MKW41Z4/drivers/fsl_smc.c
  devices/MKW41Z4/drivers/fsl_tpm.c
  devices/MKW41Z4/drivers/fsl_trng.c
  devices/MKW41Z4/gcc/startup_MKW41Z4.S
  devices/MKW41Z4/utilities/fsl_debug_console.c
  devices/MKW41Z4/system_MKW41Z4.c
  middleware/wireless/bluetooth_1.2.9/application/common/ApplMain.c
  middleware/wireless/bluetooth_1.2.9/application/common/ble_conn_manager.c
  middleware/wireless/bluetooth_1.2.9/application/common/ble_controller_task.c
  middleware/wireless/bluetooth_1.2.9/application/common/ble_host_tasks.c
  middleware/wireless/bluetooth_1.2.9/application/common/ble_init.c
  middleware/wireless/bluetooth_1.2.9/hci_transport/source/hcit_serial_interface.c
  middleware/wireless/bluetooth_1.2.9/host/config/ble_globals.c
  middleware/wireless/framework_5.3.8/DCDC/Source/DCDC.c
  middleware/wireless/framework_5.3.8/Flash/Internal/Flash_Adapter.c
  middleware/wireless/framework_5.3.8/FunctionLib/FunctionLib.c
  middleware/wireless/framework_5.3.8/GPIO/GPIO_Adapter.c
  middleware/wireless/framework_5.3.8/Keyboard/Source/Keyboard.c
  middleware/wireless/framework_5.3.8/LED/Source/LED.c
  middleware/wireless/framework_5.3.8/Lists/GenericList.c
  middleware/wireless/framework_5.3.8/MWSCoexistence/Source/MWS.c
  middleware/wireless/framework_5.3.8/MemManager/Source/MemManager.c
  middleware/wireless/framework_5.3.8/Messaging/Source/Messaging.c
  middleware/wireless/framework_5.3.8/ModuleInfo/ModuleInfo.c
  middleware/wireless/framework_5.3.8/OSAbstraction/Source/fsl_os_abstraction_bm.c
  middleware/wireless/framework_5.3.8/Panic/Source/Panic.c
  middleware/wireless/framework_5.3.8/RNG/Source/RNG.c
  middleware/wireless/framework_5.3.8/Reset/Reset.c
  middleware/wireless/framework_5.3.8/SecLib/SecLib.c
  middleware/wireless/framework_5.3.8/SerialManager/Source/SerialManager.c
  middleware/wireless/framework_5.3.8/SerialManager/Source/UART_Adapter.c
  middleware/wireless/framework_5.3.8/TimersManager/Source/TMR_Adapter.c
  middleware/wireless/framework_5.3.8/TimersManager/Source/TimersManager.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_ant_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_ble_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_common_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p3_h_0p5_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p5_h_0p32_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p5_h_0p5_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p5_h_0p7_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p5_h_1p0_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_gfsk_bt_0p7_h_0p5_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_mode_datarate_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_msk_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/cfgs_kw4x_3x_2x/fsl_xcvr_zgbe_config.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/dbg_ram_capture.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/fsl_xcvr.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/fsl_xcvr_trim.c
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4/ifr_radio.c)
target_include_directories(hci_black_box.elf PRIVATE
  CMSIS/Include
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box/bm
  boards/frdmkw41z/wireless_examples/bluetooth/hci_black_box
  devices/MKW41Z4/drivers
  devices/MKW41Z4/utilities
  devices/MKW41Z4
  middleware/wireless/bluetooth_1.2.9/application/common
  middleware/wireless/bluetooth_1.2.9/controller/interface
  middleware/wireless/bluetooth_1.2.9/hci_transport/interface
  middleware/wireless/bluetooth_1.2.9/host/config
  middleware/wireless/bluetooth_1.2.9/host/interface
  middleware/wireless/framework_5.3.8/Common
  middleware/wireless/framework_5.3.8/DCDC/Interface
  middleware/wireless/framework_5.3.8/Flash/Internal
  middleware/wireless/framework_5.3.8/FunctionLib
  middleware/wireless/framework_5.3.8/GPIO
  middleware/wireless/framework_5.3.8/Keyboard/Interface
  middleware/wireless/framework_5.3.8/LED/Interface
  middleware/wireless/framework_5.3.8/Lists
  middleware/wireless/framework_5.3.8/MWSCoexistence/Interface
  middleware/wireless/framework_5.3.8/MemManager/Interface
  middleware/wireless/framework_5.3.8/Messaging/Interface
  middleware/wireless/framework_5.3.8/ModuleInfo
  middleware/wireless/framework_5.3.8/OSAbstraction/Interface
  middleware/wireless/framework_5.3.8/Panic/Interface
  middleware/wireless/framework_5.3.8/RNG/Interface
  middleware/wireless/framework_5.3.8/SecLib
  middleware/wireless/framework_5.3.8/SerialManager/Interface
  middleware/wireless/framework_5.3.8/SerialManager/Source
  middleware/wireless/framework_5.3.8/TimersManager/Interface
  middleware/wireless/framework_5.3.8/TimersManager/Source
  middleware/wireless/framework_5.3.8/XCVR/MKW41Z4)
target_compile_definitions(hci_black_box.elf PRIVATE CPU_MKW41Z512VHT4 FRDM_KW41Z FREEDOM __STARTUP_CLEAR_BSS)
target_compile_options(hci_black_box.elf PRIVATE -mcpu=cortex-m0plus -mthumb -Os -g -fno-common -ffunction-sections -fdata-sections -ffreestanding -fno-builtin
  $<$<COMPILE_LANGUAGE:C>:-std=gnu99> $<$<COMPILE_LANGUAGE:C>:-imacros> $<$<COMPILE_LANGUAGE:C>:${B}/app_preinclude.h>)
target_link_options(hci_black_box.elf PRIVATE -mcpu=cortex-m0plus -mthumb -T${B}/MKW41Z512xxx4_connectivity.ld -Wl,--gc-sections -Wl,-Map=hci_black_box.map --specs=nano.specs --specs=nosys.specs)
target_link_libraries(hci_black_box.elf PRIVATE -Wl,--start-group ${CMAKE_SOURCE_DIR}/middleware/wireless/bluetooth_1.2.9/controller/lib/lib_ble_kw41z_controller.a ${CMAKE_SOURCE_DIR}/middleware/wireless/framework_5.3.8/SecLib/lib_crypto_m0.a m c gcc nosys -Wl,--end-group)
