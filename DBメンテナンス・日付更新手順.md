## 本ドキュメントの目的
本手順書は、Staging環境（tg_wisp_works_stg）におけるバックアップ取得、現状確認、および日付更新処理（upd_nextmonth）の手順をまとめたものです。

# 🛠️ 更新対象テーブル・項目
|テーブル|更新対象項目
|----|----|
|T_ANKN_TIH|JNKI_TISH_YM, HMN_YTI_YMD, FLDR_YM
|T_BLDNI_KSU_WORK|JNKI_TISH_YM
|T_TIH_BNTN_ANKN_TIH|JNKI_TISH_YM, HMN_YTI_YMD, FLDR_YM, BNTN_JH_UPD_YMD
|T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY|a|a
|T_TIH_BNTN_FLDR|a|a
|a|T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH|a|a
|a|a|a|a


---
# 🛠️ DBメンテナンス・日付更新手順

## 1. バックアップ取得 (Backup)

作業開始前に、対象テーブルのダンプを取得します。

> **Note:** `backup/tables.txt` に対象テーブルリストが存在することを確認してください。

```bash
# バックアップ実行
mysqldump --no-defaults \
  -u tg_wisp_works_stg \
  -p \
  -h twworks-mysql-stg-jpe.mysql.database.azure.com \
  tg_wisp_works_stg \
  --no-tablespaces \
  $(cat backup/tables.txt) \
  > backup/teiho_dump_$(date +%Y%m%d_%H%M%S).sql
```

## 2. MySQLログイン (Login)

DBサーバーへ接続します。
```bash
# MySQL接続
mysql -u tg_wisp_works_stg -p \
  -h twworks-mysql-stg-jpe.mysql.database.azure.com \
  --enable-local-infile
```

## 3. 現在の巡回年月確認 (Pre-Check)
更新前のデータ状態を確認します。以下のクエリを一括、または個別に実行してください。

```bash
/* 1. T_ANKN_TIH の確認 */
/* 更新対象: JNKI_TISH_YM, HMN_YTI_YMD, FLDR_YM */
select distinct
    JNKI_TISH_YM, HMN_YTI_YMD, FLDR_YM
from
    T_ANKN_TIH;

/* 2. T_BLDNI_KSU_WORK の確認 */
/* 更新対象: JNKI_TISH_YM */
select distinct
    JNKI_TISH_YM
from
    T_BLDNI_KSU_WORK;

/* 3. T_TIH_BNTN_ANKN_TIH の確認 */
/* 更新対象: JNKI_TISH_YM, FLDR_YM, HMN_YTI_YMD, BNTN_JH_UPD_YMD */
/* BNTN_JH_UPD_YMD は当日日付になっているはずです */
select distinct
    JNKI_TISH_YM, FLDR_YM, HMN_YTI_YMD, BNTN_JH_UPD_YMD
from
    T_TIH_BNTN_ANKN_TIH;

/* 4. T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY の確認 */
/* 更新対象: FLDR_YM, JNKI_KKKU_YMD */
select distinct
    FLDR_YM, JNKI_KKKU_YMD
from
    T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY;

/* 5. T_TIH_BNTN_FLDR の確認 */
/* 更新対象: FLDR_YM */
select distinct
    FLDR_YM
from
    T_TIH_BNTN_FLDR;

/* 6. T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH の確認 */
/* 更新対象: FLDR_YM */
select distinct
    FLDR_YM
from
    T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH;

/* 7. T_TIH_BNTN_FLDRNI_SGY_YTI の確認 */
/* 更新対象: FLDR_YM, JNKI_KKKU_YM */
select distinct
    FLDR_YM, JNKI_KKKU_YM
from
    T_TIH_BNTN_FLDRNI_SGY_YTI;

/* 8. T_TIH_BNTN_FLDR_BTS_JNKI_KKKU の確認 */
/* 更新対象: FLDR_YM, JNKI_KKKU_YMD */
select distinct
    FLDR_YM, JNKI_KKKU_YMD
from
    T_TIH_BNTN_FLDR_BTS_JNKI_KKKU;

/* 9. T_TIH_BNTN_FLDR_STF_RNKN の確認 */
/* 更新対象: FLDR_YM */
select distinct
    FLDR_YM
from
    T_TIH_BNTN_FLDR_STF_RNKN;

/* 10. T_TIH_BNTN_GTSJ の確認 */
/* 更新対象: USR_FLDR_YM, SYS_FLDR_YM, JNKI_TISH_YM, JNKI_KKKU_YMD */
select distinct
    USR_FLDR_YM, SYS_FLDR_YM, JNKI_TISH_YM, JNKI_KKKU_YMD
from
    T_TIH_BNTN_GTSJ;

/* 11. T_TIH_BNTN_HMN_YTI_JH の確認 */
/* 更新対象: FLDR_YM, HMN_YTI_YMD */
select distinct
    FLDR_YM, HMN_YTI_YMD
from
    T_TIH_BNTN_HMN_YTI_JH;

/* 12. T_TIH_BNTN_JNKI_KKKU_WORK の確認 */
/* 更新対象: JNKI_KKKU_YMD (全件更新) */
select distinct
    JNKI_KKKU_YMD
from
    T_TIH_BNTN_JNKI_KKKU_WORK;

/* 13. T_TIH_BNTN_KKTI_JH の確認 */
/* 更新対象: SYRI_TISH_YMD, HMN_YTI_YMD, FLDR_YM, BNTN_UPD_YMD */
select distinct
    SYRI_TISH_YMD, HMN_YTI_YMD, FLDR_YM, BNTN_UPD_YMD
from
    T_TIH_BNTN_KKTI_JH;

/* 14. T_TIH_BNTN_KNM_YTI の確認 */
/* 更新対象: KNM_YMD */
select distinct
    KNM_YMD
from
    T_TIH_BNTN_KNM_YTI;

/* 15. T_TIH_BNTN_MANPOWER_MODIFY の確認 */
/* 更新対象: FLDR_YM, JNKI_KKKU_YMD */
select distinct
    FLDR_YM, JNKI_KKKU_YMD
from
    T_TIH_BNTN_MANPOWER_MODIFY;

/* 16. T_TIH_BNTN_SGY_YTI の確認 */
/* 更新対象: HMN_YTI_YMD */
select distinct
    HMN_YTI_YMD
from
    T_TIH_BNTN_SGY_YTI;

/* 17. T_TIH_KJHK_RECEPTION_INFO の確認 */
/* 更新対象: UKTK_YMD, SGY_YMD, TSY_SHT_DATE */
select distinct
    UKTK_YMD, SGY_YMD, TSY_SHT_DATE
from
    T_TIH_KJHK_RECEPTION_INFO;
```

## 4. 日付変更処理 (Execution)
ストアードプロシージャを実行し、日付を更新します。 引数の年月（From, To）に誤りがないか十分注意してください。

変更前: 202511

変更後: 202601

```bash
CALL upd_nextmonth('202511', '202601');
```

## 5. 更新後確認 (Post-Check)
手順 「3. 現在の巡回年月確認」 のSQLを再度実行し、日付が意図通りに更新されていることを確認してください。

以上
