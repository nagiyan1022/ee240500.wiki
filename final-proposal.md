太陽能板設置地點偵測
****Objective****

在一個區域內讓車子行走,偵測光強度最高的地方作為設置太陽能板的地點

****List of software or hardware components****

**software**
* OpenCV

* Propeller C

**hardware**

* Webcam

* Boe-Bot Robot

* Nitrogen6x

* sensor

* 蜂鳴器

* 光敏電阻

****Schematic or flow diagram of your system****

把車子放到一個空間裡,第一階段先讓他在其中隨機走動,並記錄各處光敏電阻感測值,外面會放一個手電筒作為假設光源

第二階段在運行中比較當時感測值與第一階段最大值的數據,若大於或等於該值就讓蜂鳴器響起,作為該處光強度最高的地方設置太陽能板

為了以防走到空間邊界,須利用超音波sensor來偵測距離讓車子轉彎,而車子每直線前進幾秒也會自行轉彎,盡量走過該空間大部分的地方