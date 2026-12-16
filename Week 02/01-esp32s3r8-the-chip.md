# บทที่ 01 - ชิป ESP32-S3R8 บนบอร์ด ES3C28P

## วัตถุประสงค์การเรียนรู้

อธิบายความแตกต่างระหว่างบอร์ด (board) ชิป (chip) และโมดูล (module) ระบุทรัพยากรด้านการประมวลผลและหน่วยความจำที่เฟิร์มแวร์สามารถเข้าถึงได้ พร้อมทั้งเชื่อมโยงทรัพยากรเหล่านั้นเข้ากับความต้องการด้านการแสดงผล ระบบเสียง และเครือข่าย

## ข้อมูลบอร์ดและการเลือกตัวประมวลผล

ES3C28P ใช้ระบุตัวบอร์ดพัฒนา (development board) แบบครบชุด ส่วน ESP32-S3R8 ใช้ระบุตัวแพ็กเกจของชิปประมวลผล (processor package) เอกสารประกอบการเรียนต้นฉบับได้อธิบายถึงการใช้งานแบบชิปเปลือย (bare-chip) ที่มีการรวมหน่วยความจำแฟลช QSPI ภายนอกขนาด 16 MB และหน่วยความจำ octal PSRAM ขนาด 8 MB เข้าไว้ในแพ็กเกจของตัวประมวลผล ความแตกต่างนี้สำคัญมาก เพราะแผ่นซิลิคอนของหน่วยความจำ (memory die) ที่อยู่ในแพ็กเกจเดียวกัน ไม่จำเป็นต้องอยู่บนแผ่นซิลิคอนชิ้นเดียวกับตัว CPU เสมอไป

ส่วนโมดูล (module) เช่นอุปกรณ์ตระกูล ESP32-S3-WROOM จะมีการรวมวงจรสนับสนุนเพิ่มเติมและระบบคลื่นวิทยุ (RF) เข้าไว้ด้วย โมดูลที่มีสเปกแบบ N16R8 แม้จะมีความจุของ Flash และ PSRAM เท่ากับบอร์ดนี้ แต่ก็ไม่ได้หมายความว่าบอร์ดนี้จะสามารถนำไปใช้แทนที่กันในเชิงไฟฟ้าหรือเชิงกลไก (ขนาดขา/การจัดวาง) กับตัวโมดูลได้

| Resource                                           | Role in this course                                                        |
| -------------------------------------------------- | -------------------------------------------------------------------------- |
| Two 32-bit Xtensa LX7 CPU cores, up to 240 MHz     | Concurrent application and system processing                               |
| 512 KB internal SRAM                               | Internal code, task stacks, critical data, and suitable peripheral buffers |
| 384 KB ROM                                         | Factory boot and support routines                                          |
| 16 KB RTC SRAM                                     | State retention when the appropriate RTC power domain remains enabled      |
| 8 MB octal PSRAM, as documented for this board     | Large application buffers and selected heap allocations                    |
| 16 MB external flash, as documented for this board | Firmware, configuration, partitions, and assets                            |
| 2.4 GHz Wi-Fi and Bluetooth LE                     | Wireless connectivity; Bluetooth Classic is unavailable                    |
| Native USB interfaces                              | USB Serial/JTAG and USB OTG functions                                      |