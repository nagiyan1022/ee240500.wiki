**Lab7 Preview Report**

**Topics**

* Source code debugger

* System emulator

**Source code debugger**

Debugger指一種用於偵錯其它程式的電腦程式及工具。能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡有問題時，這技術將是非常有用的。但是將程式運行在除錯器之下，這將比直接在運作的平台以及處理器上執行還要來得慢。在LINUX上常使用的為GNU debugger

GNU偵錯器（GNU Debugger，縮寫：GDB），是GNU軟體系統中的標準偵錯器，此外GDB也是個具有移攜性的偵錯器，經過移攜需求的調修與重新編譯，如今許多的類UNIX作業系統上都可以使用GDB，而現有GDB所能支援除錯的程式語言有C、C++、Pascal以及FORTRAN。

* Related parts of our lab

本次實驗需要在板子上使用GDB與GDB server來進行除錯

**System emulator**

模擬器（Emulator），其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境。

本次LAB所使用的QEMU是一套由Fabrice Bellard所編寫的模擬處理器的自由軟體。它與Bochs，PearPC近似，但其具有某些後兩者所不具備的特性，如高速度及跨平台的特性。經由kqemu這個開源的加速器，QEMU能模擬至接近真實電腦的速度。QEMU有兩種主要運作模式：

User mode模擬模式，亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。而Wine及Dosemu是其主要目標。

System mode模擬模式，亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。

* Related parts of our lab

這次lab中，會使用QEMU並在QEMU裡執行GDB server。