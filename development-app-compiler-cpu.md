# アプリケーション、コンパイラ、CPU の開発手法

- 目標：PC 上でのエミュレーションと実機開発を並行できるようにする。
- 提案手法：エミュレータを兼ねた C 言語風アセンブラを開発し、用いる。

## エミュレータを兼ねた C 言語風アセンブラ

典型的なアセンブラとは異なり、C 言語の関数呼び出し形式のニーモニックを採用することで、アセンブリ言語コードでありながらも C コンパイラによるビルドを可能とし、エミュレーションをしやすくする。

例えば、メモリの 0xCAFE と 0xCB00 から値を読み出し、掛けた結果を 0xCAFE に書き戻すプログラムを考える。

```
// 典型的なアセンブラ
LOAD A, 0xCAFE
LOAD B, 0xCB00
MUL A, B
STORE 0xCAFE, A
```

```
// 典型的なアセンブラ
LOAD(A, 0xCAFE);
LOAD(B, 0xCB00);
MUL(A, B);
STORE(0xCAFE, A);
```

### エミュレーション

`LOAD` や `MUL` などに対応する関数を定義し、上記のコードと一緒にリンクすることにより、そのままパソコン上で実行可能なプログラムを生成できる。例えば次のような関数定義を行うイメージ。

```
int mem[DATA_MEM_SIZE];
Reg regs[16];
Reg *A = regs + 0, *B = regs + 1;
void LOAD(Reg *reg, int addr) {
  reg->value = mem[addr];
}
void STORE(int addr, Reg *reg) {
  mem[addr] = reg->value;
}
void MUL(Reg *dst, Reg *src) {
  dst->value *= src->value;
}
```

`LOAD` や `STORE` の中で `addr` の値によって分岐させ、メモリの読み書きではなく周辺機器のレジスタアクセスのようなコードを書くことにより、純粋な CPU だけでなく周辺回路まで含めたエミュレーションが可能。