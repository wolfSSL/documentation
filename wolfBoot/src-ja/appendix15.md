# ShangMi (SM2/SM3/SM4) サポート

wolfBootは、中国国家標準暗号(ShangMi)のアルゴリズムでファームウェアイメージの認証と暗号化を行えます。

| アルゴリズム | 規格         | wolfBootでの用途                                   | ビルドオプション                |
|--------------|--------------|----------------------------------------------------|---------------------------------|
| SM2          | GB/T 32918.2 | イメージ署名(ターゲット側は検証のみ)               | `SIGN=SM2`                      |
| SM3          | GB/T 32905   | イメージ、ヘッダー、公開鍵のダイジェスト           | `HASH=SM3`                      |
| SM4          | GB/T 32907   | アップデートイメージの暗号化(CTRモード)           | `ENCRYPT=1 ENCRYPT_WITH_SM4=1`  |

3つのオプションは互いに独立しています。SM2は任意のイメージハッシュ(`HASH=SHA256`、`SHA384`、`SHA3`、`SM3`)と、SM3は任意の署名アルゴリズムと、SM4は任意の署名・ハッシュの組み合わせと併用できます。

## 前提条件: wolfSM

SMアルゴリズムの実装は[wolfSM](https://github.com/wolfSSL/wolfsm)を使用します。wolfSMはサブモジュール`lib/wolfsm`として含まれており、`git submodule update --init`で他のサブモジュールと一緒に取得されます。wolfSMのみを取得する場合は次のようにします。

```
git submodule update --init lib/wolfsm
```

wolfSSL本体のツリーには、プレースホルダーの`sm2.h`/`sm3.h`/`sm4.h`ヘッダーしか含まれていません。ビルド時に`build-wolfsm/`(git管理外)へシンボリックリンクを生成し、`<wolfssl/wolfcrypt/smX.h>`を`lib/wolfsm`のヘッダーに対応付けます。このため`lib/wolfssl`へファイルをコピーする必要はありません。別の場所にあるwolfSMを使用する場合は`WOLFBOOT_LIB_WOLFSM=<パス>`を指定します。

`tools/keytools`の鍵ツールは、`lib/wolfsm`が取得済みであれば`--sm2`、`--sm3`、`--sm4`を自動的に有効にします。サブモジュールが空の場合は、SMのコードを含まずにビルドされます。

注意: wolfSMのライセンスはwolfSSL/wolfBootとは別です。商用ライセンスについてはwolfSSLにお問い合わせください。

## コンフィギュレーション

```
SIGN=SM2
HASH=SM3
```

- SM2はSM2P256V1曲線を使用します。公開鍵は64バイト、署名は64バイトです。
- SM2ではハイブリッド署名はサポートしていません。`SIGN=SM2`と`SIGN_SECONDARY`の組み合わせ、および`SIGN_SECONDARY=SM2`はコンフィギュレーション時にエラーになります。
- 演算ライブラリ: `SPMATH=1`の場合、`arch.mk`が選択するSPオブジェクトに合わせて、ターゲットに対応するwolfSMのSP実装(`sp_sm2_c32`、`sp_sm2_c64`、`sp_sm2_cortexm`、`sp_sm2_armthumb`、`sp_sm2_arm32`、`sp_sm2_arm64`、`sp_sm2_x86_64`など)がリンクされます。`SPMATH=1`でない場合は汎用のECCコード(`USE_FAST_MATH`)を使用します。なお、`ARCH`を設定するコンフィギュレーション(サンプルはすべて該当)には、`tools/config.mk`のデフォルト`SPMATH?=1`が適用されません。
- `WOLFBOOT_SMALL_STACK=1`は`SPMATH=1`の場合のみサポートします。SM2検証用のバッファーは`src/xmalloc.c`の静的プールから割り当てられ、プールのサイズはターゲットのSP実装に合わせて決まります。汎用演算ではECCの点をヒープに確保するため、`SIGN=SM2`で`SPMATH=1`なしに`WOLFBOOT_SMALL_STACK=1`を指定すると、コンフィギュレーション時にエラーになります。
- `HASH=SM3`でメジャードブート(`MEASURED_BOOT=1`)を使用すると、PCRは`TPM_ALG_SM3_256`で拡張されます。TPMがSM3をサポートしている必要があります。

SM2検証1回あたりのスタックと静的プールの使用量(wolfSMのSPコード、`-Os`):

| SP実装                                | スタック(デフォルト) | スタック(`WOLFBOOT_SMALL_STACK`) | 静的プール |
|---------------------------------------|---------------------:|---------------------------------:|-----------:|
| Cortex-M asm (`sp_sm2_cortexm`)       | 6932 B               | 884 B                            | 4944 B     |
| Thumb asm (`sp_sm2_armthumb`, M0)     | 6968 B               | 904 B                            | 4944 B     |
| C, 32ビット (`sp_sm2_c32`)            | 4428 B               | 804 B                            | 2408 B     |
| AArch64 asm (`sp_sm2_arm64`)          | -                    | -                                | 8424 B     |

シミュレーター用のコンフィギュレーション例:

- `config/examples/sim-shangmi.config`: SM2 + SM3
- `config/examples/sim-shangmi-encrypt-update.config`: SM2 + SM3 + SM4。アップデートパーティションは(暗号化された)外部フラッシュ上に配置します。
- `config/examples/sim-encrypt-sm4-update.config`: デフォルトのED25519署名とSM4暗号化

## イメージフォーマット

- `HDR_SM3` (0x0017): `HASH=SM3`の場合、ヘッダー(このTLVの直前まで)とファームウェアの32バイトのSM3ダイジェスト
- `HDR_PUBKEY`: 生の公開鍵のダイジェスト。イメージハッシュで計算します。
- 鍵ストア: SM2公開鍵を生の`X || Y`(64バイト)で格納します。鍵タイプは`AUTH_KEY_SM2` (0x0F)、イメージタイプは`HDR_IMG_TYPE_AUTH_SM2` (0x0F00)です。
- `HDR_SIGNATURE`: 生の`r || s`(64バイト)

署名対象のメッセージMは、ヘッダーに格納されたイメージダイジェスト(SM3/SHA-256では32バイト)です。GB/T 32918.2の規定どおり、実際に署名される値はe = SM3(Z_A || M)で、Z_Aは署名者IDと公開鍵から計算されます。署名者IDはGB/T 32918.2のデフォルト値`1234567812345678`(wolfSMの`CERT_SIG_ID`)です。したがって、規格に準拠したSM2実装であれば、ダイジェストから署名を生成できます(後述の「外部の鍵による署名」を参照)。

## 鍵ツール

```
./tools/keytools/keygen --sm2 -g wolfboot_signing_private_key.der
./tools/keytools/sign --sm2 --sm3 test-app/image.bin wolfboot_signing_private_key.der 1
```

ECCと同様に、`keygen`が出力する秘密鍵ファイルはデフォルトで生の`X || Y || d`形式、`--der`を指定するとDER形式(RFC 5915 `ECPrivateKey`、SM2曲線)になります。`sign`はどちらの形式も受け付けます。`--exportpubkey`を指定すると公開鍵(`<name>_pub.der`、`--der`指定時はSubjectPublicKeyInfo)も出力します。

### 外部の鍵による署名

他のアルゴリズムと同様に、イメージをsignツールの外部で署名できます([wolfBoot鍵ツール](appendix11.md)を参照)。外部の署名者は、ダイジェストMにSM2署名方式を適用する、すなわちデフォルトの署名者IDでe = SM3(Z_A || M)を計算する必要があります。OpenSSL 3での例を示します。

```
# 1. ヘッダーとダイジェストのみを生成(KEYは公開鍵)
./tools/keytools/sign --sm2 --sm3 --sha-only test-app/image.bin \
    wolfboot_signing_private_key_pub.der 1
# 2. ダイジェストMに署名
openssl pkeyutl -sign -keyform der -inkey sm2_priv_pkcs8.der -rawin \
    -in test-app/image_v1_digest.bin -digest sm3 \
    -pkeyopt distid:1234567812345678 -out image_v1.sig.der
# 3. DER形式の署名を生のr || s(それぞれ先頭をゼロで埋めて32バイト)に変換して
#    image_v1.sigとし、署名済みイメージを生成
./tools/keytools/sign --sm2 --sm3 --manual-sign test-app/image.bin \
    wolfboot_signing_private_key_pub.der 1 image_v1.sig
```

OpenSSL 3.0は、`keygen --der`が出力するRFC 5915形式のSM2鍵を読み込めません。事前にPKCS#8(アルゴリズムid-ecPublicKey / SM2曲線の`PrivateKeyInfo`)形式に変換してください。

## 現在の制限事項

- `keygen --sm2 -i <公開鍵>`(既存のSM2公開鍵の鍵ストアへのインポート)はまだサポートしていません。鍵が認識されず、空のスロットが書き込まれます。署名用の鍵ペアは`keygen --sm2`で生成する必要があります。
- 同じ理由で、`keygen`が出力するバイナリ鍵ストア`keystore.der`のSM2スロットは空になります。生成される`src/keystore.c`は正しく出力されます。
- `HASH=SM3`では差分アップデート(`DELTA_UPDATES=1`)をサポートしていません。
- 暗号化を使用したディスクアップデート(`update_disk.c`)はSM4をサポートしていません。

## SM4による暗号化アップデート

SM4はAES-CTRとまったく同じようにカウンターモードで使用します([wolfBootの機能](chapter06.md)の「暗号化された外部パーティション」を参照)。アップデートイメージはsignツールで暗号化され、wolfBootが暗号化された外部パーティションからアップデートを読み出す際に復号します。

- 鍵は16バイト、IV(ノンス)は16バイトです。パーティションのn番目の16バイトブロックに対するカウンターブロックは、IVを128ビットのビッグエンディアン数として読んだ値にnを加えたものです。
- 鍵とIVは、AESと同様に`wolfBoot_set_encrypt_key(key, nonce)`で保存するか、`CUSTOM_ENCRYPT_KEY`によりプラットフォーム側で提供します。
- `ENCRYPT_WITH_AES128/256`の代わりに`ENCRYPT_WITH_SM4=1`を選択します。いずれも指定しない場合、`ENCRYPT=1`はChaCha20を使用します。

```
# SHAREDKEY.BIN: 16バイトの鍵に続けて16バイトのIV
./tools/keytools/sign --sm2 --sm3 --encrypt SHAREDKEY.BIN --sm4 \
    test-app/image.bin wolfboot_signing_private_key.der 2
```

出力される`*_signed_and_encrypted.bin`は、署名済みイメージ(16バイト境界まで0xFFでパディング)に単純にSM4-CTRを適用したものです。このため、他の実装でも生成や確認ができます。OpenSSL 3での例:

```
openssl enc -d -sm4-ctr -K <鍵の16進数> -iv <IVの16進数> -nopad \
    -in image_v2_signed_and_encrypted.bin -out image_v2_signed.dec
```

## シミュレーターでのテスト

```
git submodule update --init lib/wolfsm
cp config/examples/sim-shangmi.config .config
make test-sim-internal-flash-with-update
make test-sim-update-flash

cp config/examples/sim-shangmi-encrypt-update.config .config
make clean
make test-sim-external-flash-with-enc-sm4-update
tools/scripts/sim-sunnyday-update.sh
```

これらは`.github/workflows/test-sim-shangmi.yml`で実行される手順と同じです。
