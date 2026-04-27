# Signature From Zero Rust Labs

一组用 Rust 从 0 到 1 拆解数字签名算法原理的 Jupyter notebook labs。

Notebooks:

- `ecdsa_from_zero_rust_lab.ipynb`
- `eddsa_from_zero_rust_lab.ipynb`
- `ecdh_from_zero_rust_lab.ipynb`

## 内容

ECDSA lab:

- 有限域模运算
- 椭圆曲线点与无穷远点
- 点加法与点倍加
- 标量乘法 `kG`
- ECDSA 密钥、签名、验签
- nonce 复用导致私钥泄露的演示

EdDSA lab:

- Twisted Edwards 曲线
- Edwards 点加法与取负
- 标量乘法与基点阶
- seed 到 secret scalar、prefix、公钥的派生
- EdDSA 签名 `(R, S)` 与验签 `S*B == R + k*A`
- 错误复用 nonce 导致 secret scalar 泄露的演示

ECDH lab:

- 椭圆曲线点群与标量乘法
- Alice/Bob 密钥对生成
- 共享点 `aB == bA`
- 从共享点经 KDF 派生对称密钥
- 公钥验证的重要性
- 中间人攻击演示
- Ephemeral ECDH 与前向保密

## 运行

当前 notebook 使用 Rust Jupyter kernel：`evcxr_jupyter`。代码单元本身就是 Rust。

需要：

- Python/Jupyter
- Rust toolchain
- Rust Jupyter kernel

安装 Rust kernel：

```bash
cargo install evcxr_jupyter
evcxr_jupyter --install
```

打开 notebook 后选择 `Rust` kernel，然后逐个运行实验单元。

## 注意

这里使用教学用小曲线。它们只用于理解算法流程，不能用于真实安全场景。
