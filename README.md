这是一个使用 ESP32 和 ED060K1C 的学习项目，通过 esp-idf 构建

windows 中的串口为 COM 开头，LInux 中在 `/dev/` 中查看，以 `tty` 开头。

如果代码提示错误，就按 `Ctrl + Shift + P` 输入：

```bash
ESP-IDF: Add vscode configuration folder
```

重载项目

# 分区表

```csv
# Name,   Type, SubType, Offset,  Size,     Flags
nvs,      data, nvs,     0x9000,  0x6000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 1M,
font,     data, 0x40,    0x110000, 512K,
```

这是 ESP-IDF 的`分区表`（partition table）配置文件，用于定义 ESP32 flash 存储器的分区布局。让我详细解释每个部分：

## 分区表格式说明

```csv
# Name,     Type, SubType, Offset,   Size,   Flags
```

每一列的含义：

- `Name`: 分区名称（标识符）
- `Type`: 分区类型
- `SubType`: 分区子类型
- `Offset`: 分区在 flash 中的起始地址
- `Size`: 分区大小
- `Flags`: 特殊标志（可选）

## 你的分区配置解析

### 1. nvs 分区

```csv
nvs, data, nvs, 0x9000, 0x6000,
```

- `作用`: 存储非易失性数据（如 WiFi 密码、设备配置等）
- `类型`: data（数据分区）
- `子类型`: nvs（Non-Volatile Storage）
- `地址`: 0x9000（36KB 处开始）
- `大小`: 0x6000（24KB）

### 2. phy_init 分区

```csv
phy_init, data, phy, 0xf000, 0x1000,
```

- `作用`: 存储 PHY（物理层）初始化数据，用于 WiFi/蓝牙校准
- `类型`: data
- `子类型`: phy
- `地址`: 0xf000（60KB 处开始）
- `大小`: 0x1000（4KB）

### 3. factory 分区

```csv
factory, app, factory, 0x10000, 1M,
```

- `作用`: 存储主应用程序代码
- `类型`: app（应用程序分区）
- `子类型`: factory（出厂应用）
- `地址`: 0x10000（64KB 处开始）
- `大小`: 1M（1MB = 1,048,576 字节）

### 4. font 分区

```csv
font, data, 0x40, 0x110000, 10M,
```

- `作用`: 存储你的中文字库文件
- `类型`: data
- `子类型`: 0x40（自定义子类型，十六进制 64）
- `地址`: 0x110000（1MB + 64KB 处开始）
- `大小`: 10M（10MB = 10,485,760 字节）

## 内存布局图

```
Flash 地址       分区名称       大小        作用
0x0000    ┌─────────────────┐
          │   Bootloader    │  ~28KB     引导加载程序
0x8000    ├─────────────────┤
          │ Partition Table │   4KB     分区表
0x9000    ├─────────────────┤
          │      NVS        │  24KB     非易失性存储
0xf000    ├─────────────────┤
          │    phy_init     │   4KB     PHY初始化数据
0x10000   ├─────────────────┤
          │    factory      │   1MB     主应用程序
          │   (你的代码)     │
0x110000  ├─────────────────┤
          │      font       │  10MB     中文字库
          │   (字库文件)     │
0xB10000  └─────────────────┘
```

## 地址计算验证

- `factory 结束地址`: 0x10000 + 1MB = 0x10000 + 0x100000 = 0x110000
- `font 开始地址`: 0x110000 ✅（正好接续，没有重叠）
- `font 结束地址`: 0x110000 + 10MB = 0x110000 + 0xA00000 = 0xB10000

## 你的字库文件适配性

- `字库文件大小`: 8,771,328 字节 ≈ 8.36 MB
- `分配的分区大小`: 10MB
- `结果`: ✅ `完全适配`，还有约 1.64MB 的剩余空间

## Flash 容量要求

你的配置总共需要：

- 系统分区: ~100KB
- 应用程序: 1MB
- 字库: 10MB
- `总计`: ~11.1MB

`建议使用 16MB flash 的 ESP32 模块`，常见型号：

- ESP32-WROOM-32（4MB flash）- `不够用`
- ESP32-WROOM-32D（4MB/8MB/16MB）- `选择16MB版本`
- ESP32-WROVER（4MB/8MB/16MB）- `选择16MB版本`

## 使用这个分区表

1. 保存为文件: 将配置保存为 `partitions.csv`
2. 在项目中配置:
   ```cmake
   # CMakeLists.txt 中
   set(PARTITION_TABLE_CSV_PATH "${CMAKE_SOURCE_DIR}/partitions.csv")
   ```
3. 烧录分区表:
   ```bash
   idf.py partition-table-flash
   ```

这个分区配置非常适合你的 8.36MB 字库文件！
