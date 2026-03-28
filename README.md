# Brother 喷墨打印机（DCP-T 系列）macOS CUPS 驱动存档

[English](README.en.md)

本README由LLM辅助生成，可能存在部分措辞不当，但内容、步骤已经严谨的人工审核

## 背景

Brother 已正式停止了部分 DCP-T 系列喷墨打印机的 macOS CUPS 驱动支持。在较新版本的 macOS 上，这些型号无法再通过 **系统设置 → 打印机与扫描仪** 添加，Brother 官网现在仅推荐使用 **Brother iPrint&Scan** 作为替代方案，而Brother iPrint&Scan打印起来太麻烦。

此外，原始驱动程序下载链接已从 Brother 官方支持网站移除。在部分地区（尤其是中国大陆），之前存在的下载链接被持续拦截或无法访问。

本仓库提供了从正常工作的 macOS 系统中提取的原始 Brother CUPS 驱动文件存档，以便用户在较新版本的 macOS 上恢复原生 CUPS 打印支持。

## 支持的打印机型号

根据本存档中包含的 PPD 文件：

| 型号 | PPD 文件 |
|---|---|
| Brother DCP-T220 | `Brother DCP-T220 CUPS.gz` |
| Brother DCP-T225 | `Brother DCP-T225 CUPS.gz` |
| Brother DCP-T420W | `Brother DCP-T420W CUPS.gz` |
| Brother DCP-T425W | `Brother DCP-T425W CUPS.gz` |
| Brother DCP-T428W | `Brother DCP-T428W CUPS.gz` |

> **注意：** 其他的 Brother 喷墨打印机型号可能也适用，但本存档仅包含上述型号的 PPD 文件。

## 系统要求

- **macOS**：已在 macOS 26 (Tahoe) （Macbook Pro M5 Rro）上测试通过。理论上适用于 macOS 13 (Ventura) 及更高版本（但这些系统均未进行测试）。
- **架构**：驱动二进制文件为 **x86_64**（Intel 架构）。在 Apple Silicon Mac（M1/M2/M3/M4/M5）上需要安装 **Rosetta 2**。
  - 安装 Rosetta 2（如尚未安装）：
    ```bash
    softwareupdate --install-rosetta --agree-to-license
    ```
- **连接方式**：USB 或 Wi-Fi（网络）连接至打印机。

## 驱动版本信息

| 组件 | 版本 | 版权 |
|---|---|---|
| PPD 文件 | 4.0.11 | © 2021 Brother Industries, Ltd. |
| rastertobrother220 过滤器 | 4.1.2 | © 2021 Brother Industries, LTD. |

## 安装步骤

### 1. 下载并安装驱动文件

从本仓库的 [Releases](../../releases) 页面下载 `Brother DCP-T macOS CUPS.zip`，解压后将文件复制到 `/Library/Printers/` 目录下：

```bash
# 解压
unzip "Brother DCP-T macOS CUPS.zip"

# 复制到系统打印机目录（需要管理员权限）
cd "Brother DCP-T macOS CUPS"
sudo cp -R Brother PPDs Icons /Library/Printers/
```

### 2. 添加打印机

打开 **系统设置 → 打印机与扫描仪**，点击 **+** 添加打印机，选择您的 Brother DCP-T 系列打印机，在 **使用** 下拉菜单中选择对应的 CUPS 驱动，点击 **添加** 即可。


## 免责声明

> **⚠️ 重要 — 请仔细阅读**
>
> 1. **知识产权**：本仓库中的驱动文件是 **Brother Industries, Ltd.**（兄弟工业株式会社）的知识产权。本仓库仅作为社区存档供个人、非商业用途使用。如果 Brother Industries, Ltd. 认为本分发行为侵犯了其权利，请[提交 Issue](../../issues)，本仓库将立即予以删除。
>
> 2. **无担保**：这些驱动文件按 **"原样"** 提供，不提供任何明示或暗示的担保。本仓库的维护者不对兼容性、正确性、安全性或对任何特定用途的适用性作出任何保证。
>
> 3. **风险自担**：安装第三方驱动文件可能会影响系统稳定性或安全性。您对使用这些文件产生的任何后果承担全部责任，包括但不限于硬件损坏、数据丢失或安全漏洞。
>
> 4. **无关联关系**：本仓库与 **Brother Industries, Ltd.** 没有任何关联、认可或赞助关系。
>
> 5. **无技术支持**：本仓库的维护者无法为这些驱动提供技术支持。如需官方支持，请联系 [Brother 官方支持](https://support.brother.com/)。
>
> 6. **文件来源**：这些驱动文件是从通过官方 Brother 驱动安装包合法安装的 macOS 系统中提取的。未对驱动二进制文件进行任何逆向工程、反编译或修改。

## 许可证

驱动文件的版权归 Brother Industries, Ltd. 所有。本仓库仅作为存档。仓库中的配置文件（README 等）以 [MIT 许可证](LICENSE) 发布。

## 贡献

如果您拥有其他 Brother 型号的驱动文件，或已在其他 macOS 版本上测试过这些驱动，欢迎：

1. [提交 Issue](../../issues) 报告兼容性情况。
2. 提交 Pull Request 以添加额外的 PPD 文件或更新文档。
