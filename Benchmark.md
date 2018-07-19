## Bcrypt Performance Micro Benchmark Comparison

The timing values are for a single bcrypt hash in milliseconds. 

### PC/x86
#### Surface Pro 4

* Hardware: i5-6300u, 8GB Ram
* Software: Java 1.8.0_172 (Oracle Corporation), Windows 10 (10.0)
* Tool-Version: 0.4.0

| 3     rounds |  cost 6      |  cost 8      |  cost 9      |  cost 10     |  cost 11     |  cost 12     |  cost 14     |  cost 15     |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| FavreBcrypt  |  7.33     ms |  27.67    ms |  49.67    ms |  97.0     ms |  196.67   ms |  447.0    ms |  1603.0   ms |  3493.67  ms |
| BC           |  6.33     ms |  24.67    ms |  46.0     ms |  95.67    ms |  214.0    ms |  382.0    ms |  1617.67  ms |  3072.67  ms |
| JBcrypt      |  7.33     ms |  28.33    ms |  56.33    ms |  109.33   ms |  210.33   ms |  480.67   ms |  1876.67  ms |  3543.0   ms |

#### Desktop i7-7700K

* Hardware: i7-7700K, 24GB Ram
* Software: Java 1.8.0_172 (Oracle Corporation), Windows 10 (10.0)
* Tool-Version: 0.4.0 (250 rounds max)

|              |  cost 6      |  cost 8      |  cost 9      |  cost 10     |  cost 11     |  cost 12     |  cost 14     |  cost 15     |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| FavreBcrypt  |  3.39     ms |  13.57    ms |  27.19    ms |  55.08    ms |  110.14   ms |  217.71   ms |  865.1    ms |  1733.96  ms |
| BC           |  3.12     ms |  12.51    ms |  26.0     ms |  50.59    ms |  100.82   ms |  203.43   ms |  799.86   ms |  1601.0   ms |
| JBcrypt      |  3.42     ms |  13.8     ms |  27.78    ms |  56.31    ms |  110.65   ms |  221.6    ms |  881.0    ms |  1759.64  ms |

### Android

#### Pixel 2 SDK 27 Emulator

* Hardware: i7-7700K, 24GB Ram
* Software: Android Emulator (HAXM), SDK 27, Java 1.8.0_172 (Oracle Corporation), Windows 10 (10.0)
* Tool-Version: 0.4.0 (250 rounds max)

|              |  cost 6      |  cost 8      |  cost 9      |  cost 10     |  cost 11     |  cost 12     |  cost 14     |  cost 15     |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| JBcrypt      |  3.86     ms |  15.56    ms |  30.02    ms |  60.78    ms |  122.66   ms |  242.26   ms |  961.44   ms |  1830.48  ms |
| BC           |  4.64     ms |  17.95    ms |  36.48    ms |  72.56    ms |  146.56   ms |  286.69   ms |  1098.52  ms |  2149.92  ms |
| FavreBcrypt  |  6.56     ms |  15.16    ms |  30.41    ms |  58.9     ms |  120.32   ms |  234.25   ms |  941.22   ms |  1805.56  ms |