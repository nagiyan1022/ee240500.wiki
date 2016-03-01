**Lab3 Preview Report**

**Topics**

•Cross-compiler toolchain

•CMake

**Cross-compiler tool chain**

•Introduction

Cross compiler是指一個在某個系統平台下可以產生另一個系統平台的執行檔的編譯器,像是在Microsoft系統中編譯Linux系統的程式,使程式的撰寫變得較簡單

•Related parts of our lab

本次實驗需要利用ARM的cross compiler,安裝ARM GCC,測試是否可執行,複製lab1的helloworld.c再cross compile成helloworld_arm到板子上,測試是否能執行

•Questions about the topic or our lab


**CMake**

Cmake(cross platform make)是開放原始碼的跨平台的自動化建置系統,目的是提供不同平台之間共同的編譯環境。CMake並不直接建構出最終的軟體，而是依照平台、編譯器產生標準的建構檔，然後再依一般的建置方式使用。和標準的 GNU 開發工具相比，CMake 的角色比 Make 更高階，比較接近 Autotools，而且支援多種不同的平台與編譯器。

•Related parts of our lab

這個Lab需要用到Cmake來設定OpenCV的cross compile。再安裝完OpenCV的檔案之後,輸入Cmake的相關指令並測試指定的example看是否能成功執行

•Questions about the topic or our lab

Cmake若在單平台上編譯是否有其優勢





