# Spire_4dll_compat

海德 MES 项目使用的 Spire 相关程序集备份。仓库包含原有的四个 DLL，以及一个仅针对项目现有 Spire.Pdf 4.8.15.2040 做过兼容改造的 Spire.XLS.dll。

## 文件说明

| 文件 | 版本 | 说明 |
|---|---|---|
| `Spire.Common.dll` | 1.2.792.14040 | MES 原文件，未修改 |
| `Spire.Doc.dll` | 6.8.16.4040 | MES 原文件，未修改 |
| `Spire.License.dll` | 1.3.6.40 | MES 原文件，未修改 |
| `Spire.Pdf.dll` | 4.8.15.2040 | MES 原文件，未修改 |
| `Spire.XLS.dll` | 8.8.5.6040 | 修改版，兼容项目原有的 Spire.Pdf.dll |

## Spire.XLS.dll 改动摘要

- 仅重定向 XLS 对 Spire.Pdf 的 44 个类型引用和 167 个成员引用，涉及 798 个 IL 操作数位点。
- 程序集名称、版本 `8.8.5.6040` 和公钥令牌保持不变，保留了既有评估抑制。
- 不新增运行时 DLL 依赖，不需要绑定重定向；项目原有的 Pdf、Doc、License、Common 均不替换。

## SHA-256

```text
ac52de8949c18d85e57b77efd78a9b15ab4295925ba1aeb5bf5401c45ba5a3b5  Spire.Common.dll
5899e8f6e73f751eb35df49de95ced573f4a1f7a98ce787adf04d58e39cf37c0  Spire.Doc.dll
0bbb151522a09eb7b799e35351e8ccbe8f1e6dc4a0aa828381a61cb6a8ce4527  Spire.License.dll
fb2e3c23e8bf39d01b122ee41c8eeabe03ff00cb267bac0a94840f61cd3993fc  Spire.Pdf.dll
b01d010e08e1ef892d362a367cada5a0ef96e91444eeff05ff31db8f11d43c20  Spire.XLS.dll
```
