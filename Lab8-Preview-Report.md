**Topics**

* Linux device driver

* GPIO and I2C

**Linux device driver**

裝置驅動程式（英語：device driver），簡稱驅動程式（driver），是一個允許高階（High level）電腦軟體（computer software）與硬體（hardware）互動的程式，這種程式建立了一個硬體與硬體，或硬體與軟體溝通的介面，經由主機板上的匯流排（bus）或其它溝通子系統（subsystem）與硬體形成連接的機制，這樣的機制使得硬體裝置（device）上的資料交換成為可能。

Linux 將 driver 分為三種型態，分別是字元、區塊和網路設備

* Related parts of our lab

這次lab中會使用scull driver,把一塊記憶區當成字元裝置來使用

**GPIO and I2C**

GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO），如當clk generator, chip select等。

I²C（Inter-Integrated Circuit）字面上的意思是積體電路之間，它其實是I²C Bus簡稱，所以中文應該叫積體電路匯流排，它是一種串列通訊匯流排，使用內送流量備援容錯機制從架構，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。

* Related parts of our lab

本次lab會學習Nitrogen6X板子的GPIO用法，並熟悉GPIO各個pin腳的腳位編號