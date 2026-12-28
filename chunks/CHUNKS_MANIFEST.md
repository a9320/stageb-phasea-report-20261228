# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，37940 字节，SHA-256 `a6bdf8569b821af659bf47c637b1ff9ea79bab0883fbe0011ea94bb753c995d5`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 50588 个字符的 base64 串；`base64.b64decode(...)` 后应为 37940 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ce4d26ec07e88bc3263c21b3ff0eda12dea898bb0ab50a3ebfed1ead9672d4ab` | 6000 | `cad54534f84cd8af1598c40fc5fd1f3b1dd9e9cf533a06b63181e3b3fa62e519` |
| `part02.txt` | 8000 | `e1b6e7ae99db0e9363555e6a6a883f30698a3a2597f99070a0c5bcf927a99b8b` | 6000 | `17f2a98ae88b0593e9420dbea2a2711f92eb7fe6c798af540a8391bd8e2a4b18` |
| `part03.txt` | 8000 | `2961577b9158da4159ab845b84a9b77171b0ca36528f690b5826e1db795c67c2` | 6000 | `679c0b3ad6af0ee477bfb4a072929ef59e9cad76fc1b956fdbbbc71e9a60d7fa` |
| `part04.txt` | 8000 | `2b4a19470a82c334abe0d545a7c2c436e4b78076baedcfb346b71cc7fc7a0fc7` | 6000 | `870a6c8f5336cd1c190887c1073baa1c0baaf5803185321e58d5029b73e96a8a` |
| `part05.txt` | 8000 | `e8dc162351df4cdbc372acda213d32498b4c46e757d9d68eb09f53a7a5fc83db` | 6000 | `a2ca136d8cdd90b832b4b08ca51ef49207f2407923a538f9f2f91771c24bd8d1` |
| `part06.txt` | 8000 | `cd5658832cd51ef778ff50ceda73189c51c4c7c3e1143206a24e011d6516f69c` | 6000 | `49ea1588d7be688871bef1f10d0e6117e39bfd3652aa28f93e8f9556553b1783` |
| `part07.txt` | 2588 | `6e6a98d6972debf4cc5f0ca6026d996e99b00f77aa118e7ab6c4f7d1ff74d2f5` | 1940 | `3c93602019bf1319096d654fd7af8658f0d86bbbdf8bc1b8971f7477a6d959d3` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ce4d26ec07e88bc3263c21b3ff0eda12dea898bb0ab50a3ebfed1ead9672d4ab", "decoded_bytes": 6000, "decoded_sha256": "cad54534f84cd8af1598c40fc5fd1f3b1dd9e9cf533a06b63181e3b3fa62e519"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "e1b6e7ae99db0e9363555e6a6a883f30698a3a2597f99070a0c5bcf927a99b8b", "decoded_bytes": 6000, "decoded_sha256": "17f2a98ae88b0593e9420dbea2a2711f92eb7fe6c798af540a8391bd8e2a4b18"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "2961577b9158da4159ab845b84a9b77171b0ca36528f690b5826e1db795c67c2", "decoded_bytes": 6000, "decoded_sha256": "679c0b3ad6af0ee477bfb4a072929ef59e9cad76fc1b956fdbbbc71e9a60d7fa"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "2b4a19470a82c334abe0d545a7c2c436e4b78076baedcfb346b71cc7fc7a0fc7", "decoded_bytes": 6000, "decoded_sha256": "870a6c8f5336cd1c190887c1073baa1c0baaf5803185321e58d5029b73e96a8a"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "e8dc162351df4cdbc372acda213d32498b4c46e757d9d68eb09f53a7a5fc83db", "decoded_bytes": 6000, "decoded_sha256": "a2ca136d8cdd90b832b4b08ca51ef49207f2407923a538f9f2f91771c24bd8d1"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "cd5658832cd51ef778ff50ceda73189c51c4c7c3e1143206a24e011d6516f69c", "decoded_bytes": 6000, "decoded_sha256": "49ea1588d7be688871bef1f10d0e6117e39bfd3652aa28f93e8f9556553b1783"}, {"part": "part07.txt", "chars": 2588, "text_sha256": "6e6a98d6972debf4cc5f0ca6026d996e99b00f77aa118e7ab6c4f7d1ff74d2f5", "decoded_bytes": 1940, "decoded_sha256": "3c93602019bf1319096d654fd7af8658f0d86bbbdf8bc1b8971f7477a6d959d3"}]
```

