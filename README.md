# Steam_BALDRSKY_JAP_mod
Steam版BALDRSKYの日本語化mod

# Mod名（例：BaldrSky Custom Mod）

Steam版『BALDR SKY』用の日本語化Modです。

## 動作確認環境
* Steam版 BALDR SKY
* OS：Windows 10 / 11

## 導入方法
1. [Releases](../../releases) から最新の `JP_FNT1.0.zip` をダウンロードします。
2. zipファイルを解凍し、中のファイル（`dinput.dll`、`JP_FNT.dat`）を `BaldrSky.exe` と同じフォルダ（Steamの「ローカルファイルを閲覧」で開く場所）にコピーします。
3. ゲームを起動して動作を確認してください。

## アンインストール方法
コピーしたファイルを削除してください。

## 有志18禁パッチとの併用について
`BaldrSky.exe` と同じフォルダに（`Update4.pac`）のみをコピーしてください

## Steam実績について
Steam実績については、日本語化MODを導入していると取得することができません。
実績を取得する場合は日本語化MODをアンインストールしてください。
(正確にはdinput.dllのリネーム、もしくは削除などで読み込めなくすること)

## ビルド方法（開発者向け）
* 使用環境：Visual Studio 2026　18.12.2 など
* 手順：`src/` 内のソリューションを開き、Release（x86 / 32bit など）でビルドします。

## 注意事項・免責
* 本Modは非公式のファンメイド作品です。使用は自己責任でお願いします。
* セーブデータのバックアップを取ってから導入することを推奨します。
