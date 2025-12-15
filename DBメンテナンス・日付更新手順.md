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
select 'FAILED_SEND_EVENT', COUNT(*) from FAILED_SEND_EVENT
union all
select 'M_CIS_GASMT_SCCH_BASH', COUNT(*) from M_CIS_GASMT_SCCH_BASH
union all
select 'M_EIGYOBI', COUNT(*) from M_EIGYOBI
union all
select 'M_TIH_GO', COUNT(*) from M_TIH_GO
union all
select 'M_TIH_SGY_KNU_HRTS', COUNT(*) from M_TIH_SGY_KNU_HRTS
union all
select 'T_ANKN', COUNT(*) from T_ANKN
union all
select 'T_ANKN_TIH', COUNT(*) from T_ANKN_TIH
union all
select 'T_BLDNI_KSU_WORK', COUNT(*) from T_BLDNI_KSU_WORK
union all
select 'T_KJNDD_KNR', COUNT(*) from T_KJNDD_KNR
union all
select 'T_OUHU_RRK', COUNT(*) from T_OUHU_RRK
union all
select 'T_SGY_KASHBTS_HIT_SIGY', COUNT(*) from T_SGY_KASHBTS_HIT_SIGY
union all
select 'T_SGY_SHJ', COUNT(*) from T_SGY_SHJ
union all
select 'T_SHOY_KK_CHS_TISH', COUNT(*) from T_SHOY_KK_CHS_TISH
union all
select 'T_TIH_ACCEPTANCE_INDEX', COUNT(*) from T_TIH_ACCEPTANCE_INDEX
union all
select 'T_TIH_ANKN_DEL_JYHO', COUNT(*) from T_TIH_ANKN_DEL_JYHO
union all
select 'T_TIH_ANKN_JYHO', COUNT(*) from T_TIH_ANKN_JYHO
union all
select 'T_TIH_ANKN_JYHO_WORK', COUNT(*) from T_TIH_ANKN_JYHO_WORK
union all
select 'T_TIH_ANKN_UPD_JYHO', COUNT(*) from T_TIH_ANKN_UPD_JYHO
union all
select 'T_TIH_BATCH_EXECUTE_DATE', COUNT(*) from T_TIH_BATCH_EXECUTE_DATE
union all
select 'T_TIH_BATCH_MNG', COUNT(*) from T_TIH_BATCH_MNG
union all
select 'T_TIH_BNTN_ANKN_TIH', COUNT(*) from T_TIH_BNTN_ANKN_TIH
union all
select 'T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY', COUNT(*) from T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY
union all
select 'T_TIH_BNTN_FLDR', COUNT(*) from T_TIH_BNTN_FLDR
union all
select 'T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH', COUNT(*) from T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH
union all
select 'T_TIH_BNTN_FLDRNI_SGY_YTI', COUNT(*) from T_TIH_BNTN_FLDRNI_SGY_YTI
union all
select 'T_TIH_BNTN_FLDR_BTS_JNKI_KKKU', COUNT(*) from T_TIH_BNTN_FLDR_BTS_JNKI_KKKU
union all
select 'T_TIH_BNTN_FLDR_STF_RNKN', COUNT(*) from T_TIH_BNTN_FLDR_STF_RNKN
union all
select 'T_TIH_BNTN_GTSJ', COUNT(*) from T_TIH_BNTN_GTSJ
union all
select 'T_TIH_BNTN_HMN_YTI_JH', COUNT(*) from T_TIH_BNTN_HMN_YTI_JH
union all
select 'T_TIH_BNTN_JNKI_KKKU_WORK', COUNT(*) from T_TIH_BNTN_JNKI_KKKU_WORK
union all
select 'T_TIH_BNTN_KKTI_JH', COUNT(*) from T_TIH_BNTN_KKTI_JH
union all
select 'T_TIH_BNTN_KNM_YTI', COUNT(*) from T_TIH_BNTN_KNM_YTI
union all
select 'T_TIH_BNTN_MANPOWER_MODIFY', COUNT(*) from T_TIH_BNTN_MANPOWER_MODIFY
union all
select 'T_TIH_BNTN_SGY_YTI', COUNT(*) from T_TIH_BNTN_SGY_YTI
union all
select 'T_TIH_KJHK_RECEPTION_INFO', COUNT(*) from T_TIH_KJHK_RECEPTION_INFO
union all
select 'T_TIH_KK_JYHO', COUNT(*) from T_TIH_KK_JYHO
union all
select 'T_TIH_KK_JYHO_WORK', COUNT(*) from T_TIH_KK_JYHO_WORK
union all
select 'T_TIH_RIYO_OUEN', COUNT(*) from T_TIH_RIYO_OUEN
union all
select 'T_TIH_SGY_KKKA', COUNT(*) from T_TIH_SGY_KKKA
union all
select 'T_TIH_SHOY_KK_KNR_JH', COUNT(*) from T_TIH_SHOY_KK_KNR_JH
union all
select 'T_TNKN_KKKU', COUNT(*) from T_TNKN_KKKU;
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
