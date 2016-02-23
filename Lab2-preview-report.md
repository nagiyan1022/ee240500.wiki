**Lab2 preview report**

**Topics**

Booting an embedded Linux system

* Introduction

Booting是一個電腦系統的初始化，Bootloader則為操作系統啟動的程式。kermit是一種檔案傳輸協定，TFTP為一種FTP通訊協議，用來傳輸大檔案

* Related parts of our lab

本次實驗是在電腦裡加載 Nitrogen6X (Freescale imx.6 SoC) 的系統，首先安裝kermit，接著安裝U-boot(一種標準的bootloader)到Nitrogen6X的快閃記憶體上。完成後設立一個TFTP server在Ubuntu上，接下來分為兩種方式：

一是在SD卡中安裝kernel與rootfs file，安裝完畢將SD卡插入板子確認系統是否正確。

二(optional)是從TFTP server下載kernel與rootfs file安裝。

* Questions about the topic or our lab