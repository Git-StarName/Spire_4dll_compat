# Spire_4dll_compat
Spire 组件修改版｜去除评估限制

请将全部 DLL 作为一套配套使用，不要单独取出某一个文件。Spire 各组件相互依赖，单独使用或替换时，可能因缺少配套程序集而提示找不到指定类型或成员。

此外，Spire 的内部类型与方法名称均处于混淆状态。即使版本号相同，不同来源或不同发行包的内部命名与布局也可能不同，混用时仍会因找不到对应方法而报错。请勿与其他来源的同名 DLL 混搭。

## 文件说明

| 文件 | 版本 |
|---|---|
| `Spire.Common.dll` | 1.2.792.14040
| `Spire.Doc.dll` | 6.8.16.4040
| `Spire.License.dll` | 1.3.6.40
| `Spire.Pdf.dll` | 4.8.15.2040
| `Spire.XLS.dll` | 8.8.5.6040

## SHA-256

```text
ac52de8949c18d85e57b77efd78a9b15ab4295925ba1aeb5bf5401c45ba5a3b5  Spire.Common.dll
5899e8f6e73f751eb35df49de95ced573f4a1f7a98ce787adf04d58e39cf37c0  Spire.Doc.dll
0bbb151522a09eb7b799e35351e8ccbe8f1e6dc4a0aa828381a61cb6a8ce4527  Spire.License.dll
fb2e3c23e8bf39d01b122ee41c8eeabe03ff00cb267bac0a94840f61cd3993fc  Spire.Pdf.dll
b01d010e08e1ef892d362a367cada5a0ef96e91444eeff05ff31db8f11d43c20  Spire.XLS.dll
```
