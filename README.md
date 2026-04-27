# ECDSA From Zero Rust Lab

一个用 Rust 从 0 到 1 拆解 ECDSA 原理的 Jupyter notebook lab。

Notebook: `ecdsa_from_zero_rust_lab.ipynb`

## 内容

- 有限域模运算
- 椭圆曲线点与无穷远点
- 点加法与点倍加
- 标量乘法 `kG`
- ECDSA 密钥、签名、验签
- nonce 复用导致私钥泄露的演示

## 运行

当前 notebook 使用 Python kernel 作为运行器，每个代码单元会调用本地 `rustc` 编译并运行 Rust 程序。

需要：

- Python/Jupyter
- Rust toolchain

打开 notebook 后，先运行 helper 单元，然后逐个运行后续实验单元。

## 注意

这里使用教学用小曲线 `y^2 = x^3 + 2x + 2 (mod 17)`。它只用于理解 ECDSA 流程，不能用于真实安全场景。
