# 本ドキュメントの目的
検証環境における計画分担画面の動作確認を行うため、DB上のデータ日付を現在年月（または任意の年月）へ更新する手順を記載する

## 前提
- 検証環境DBへの接続権限を有していること
- 作業は検証環境のバッチサーバ、または接続可能なMySQLクライアント（A5:SQL等）で実施する

## 1. バッチサーバーにログイン
接続情報はWikiを参照

- [検証環境バッチサーバ](https://github.com/ServerFreeDev/teiho-admin/wiki#%E6%A4%9C%E8%A8%BC%E7%92%B0%E5%A2%83%E3%83%90%E3%83%83%E3%83%81%E3%82%B5%E3%83%BC%E3%83%90)

## 2. バックアップ取得
更新処理の実行前に、対象テーブルのダンプを取得する。 
※検証終了後の切り戻しに必要となるため必ず実施すること。
```bash
# バックアップ実行
mysqldump --no-defaults \
  -utg_wisp_works_stg -p \
  -htwworks-mysql-stg-jpe.mysql.database.azure.com \
  tg_wisp_works_stg \
  --no-tablespaces \
  T_ANKN_TIH \
  T_BLDNI_KSU_WORK \
  T_TIH_BNTN_ANKN_TIH \
  T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY \
  T_TIH_BNTN_FLDR \
  T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH \
  T_TIH_BNTN_FLDRNI_SGY_YTI \
  T_TIH_BNTN_FLDR_BTS_JNKI_KKKU \
  T_TIH_BNTN_FLDR_STF_RNKN \
  T_TIH_BNTN_GTSJ \
  T_TIH_BNTN_HMN_YTI_JH \
  T_TIH_BNTN_JNKI_KKKU_WORK \
  T_TIH_BNTN_KKTI_JH \
  T_TIH_BNTN_KNM_YTI \
  T_TIH_BNTN_MANPOWER_MODIFY \
  T_TIH_BNTN_SGY_YTI \
  T_TIH_KJHK_RECEPTION_INFO \
  > backup/teiho_dump_$(date +%Y%m%d_%H%M%S).sql
````

## 3. 現在の巡回年月確認
MySQLクライアント（A5:SQL等）またはターミナルからログインし、以# 下SQLで
更新前のデータ状態を確認する

DB接続方法はwiki参照
- [TG‐Azure側の工程管理のDBに接続する方法](https://github.com/ServerFreeDev/teiho-admin/wiki/TG%E2%80%90Azure%E5%81%B4%E3%81%AE%E5%B7%A5%E7%A8%8B%E7%AE%A1%E7%90%86%E3%81%AEDB%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

```SQL
/* 1. T_ANKN_TIH の確認 */
select distinct JNKI_TISH_YM, HMN_YTI_YMD, FLDR_YM from T_ANKN_TIH;

/* 2. T_BLDNI_KSU_WORK の確認 */
select distinct JNKI_TISH_YM from T_BLDNI_KSU_WORK;

/* 3. T_TIH_BNTN_ANKN_TIH の確認 */
select distinct JNKI_TISH_YM, FLDR_YM, HMN_YTI_YMD, BNTN_JH_UPD_YMD from T_TIH_BNTN_ANKN_TIH;

/* 4. T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY の確認 */
select distinct FLDR_YM, JNKI_KKKU_YMD from T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY;

/* 5. T_TIH_BNTN_FLDR の確認 */
select distinct FLDR_YM from T_TIH_BNTN_FLDR;

/* 6. T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH の確認 */
select distinct FLDR_YM from T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH;

/* 7. T_TIH_BNTN_FLDRNI_SGY_YTI の確認 */
select distinct FLDR_YM, JNKI_KKKU_YM from T_TIH_BNTN_FLDRNI_SGY_YTI;

/* 8. T_TIH_BNTN_FLDR_BTS_JNKI_KKKU の確認 */
select distinct FLDR_YM, JNKI_KKKU_YMD from T_TIH_BNTN_FLDR_BTS_JNKI_KKKU;

/* 9. T_TIH_BNTN_FLDR_STF_RNKN の確認 */
select distinct FLDR_YM from T_TIH_BNTN_FLDR_STF_RNKN;

/* 10. T_TIH_BNTN_GTSJ の確認 */
select distinct USR_FLDR_YM, SYS_FLDR_YM, JNKI_TISH_YM, JNKI_KKKU_YMD from T_TIH_BNTN_GTSJ;

/* 11. T_TIH_BNTN_HMN_YTI_JH の確認 */
select distinct FLDR_YM, HMN_YTI_YMD from T_TIH_BNTN_HMN_YTI_JH;

/* 12. T_TIH_BNTN_JNKI_KKKU_WORK の確認 */
select distinct JNKI_KKKU_YMD from T_TIH_BNTN_JNKI_KKKU_WORK;

/* 13. T_TIH_BNTN_KKTI_JH の確認 */
select distinct SYRI_TISH_YMD, HMN_YTI_YMD, FLDR_YM, BNTN_UPD_YMD from T_TIH_BNTN_KKTI_JH;

/* 14. T_TIH_BNTN_KNM_YTI の確認 */
select distinct KNM_YMD from T_TIH_BNTN_KNM_YTI;

/* 15. T_TIH_BNTN_MANPOWER_MODIFY の確認 */
select distinct FLDR_YM, JNKI_KKKU_YMD from T_TIH_BNTN_MANPOWER_MODIFY;

/* 16. T_TIH_BNTN_SGY_YTI の確認 */
select distinct HMN_YTI_YMD from T_TIH_BNTN_SGY_YTI;

/* 17. T_TIH_KJHK_RECEPTION_INFO の確認 */
select distinct UKTK_YMD, SGY_YMD, TSY_SHT_DATE from T_TIH_KJHK_RECEPTION_INFO;
```

## 4. 年月更新処理
MySQLクライアント（A5:SQL等）またはターミナルからログインし、ストアドプロシジャーをCALLしてテーブルデータの年月を更新する。

```SQL
-- 現在年月を基準に更新したい場合（2026/01で実行すると2026/01と02に更新される）
CALL rollover_monthly('now');


-- 任意の年月に更新したい場合（202602指定で実行すると2026/02と03に更新される）
CALL rollover_monthly(202602);

```

<details><summary>参考：rollover_monthlyソース</summary>

```sql
delimiter //

drop procedure if exists rollover_monthly;

create procedure rollover_monthly(
    in v_target varchar(6) -- 更新後に設定したい年月 (例: 202601の場合202601と202602のデータが作成される)
)
begin

    -- ■変数の宣言
    declare v_next        varchar(6); -- 設定する翌月 (例: 202602)
    declare v_fldrym      varchar(6); -- DBの当月巡回年月 (置換元：当月)
    declare v_fldrym_next varchar(6); -- DBの翌月巡回年月 (置換元：翌月)

    -- ■エラーハンドラの定義
    declare exit handler for sqlexception
    begin
        rollback;
    end;

    -- ==========================================================
    -- 1. 引数(v_target)の指定がない場合のデフォルト設定
    -- ==========================================================
    if v_target is null or v_target = 'now' then
        set v_target = date_format(current_date, '%Y%m');
    end if;

    -- ==========================================================
    -- 2. v_targetを基準に、書き換え後の翌月(v_next)を計算
    -- ==========================================================
    -- '202601' -> '202602'
    set v_next = date_format(
        date_add(str_to_date(concat(v_target, '01'), '%Y%m%d'), interval 1 month),'%Y%m'
    );
    -- ==========================================================
    -- 3. テーブルから置換元となる現在の年月を取得
    -- ==========================================================
    select min(FLDR_YM) into v_fldrym from T_TIH_BNTN_FLDR;

    -- ==========================================================
    -- 4. 取得したDB内年月を元に、DB内の翌月を計算
    -- ==========================================================
    set v_fldrym_next = date_format(
        date_add(str_to_date(concat(v_fldrym, '01'), '%Y%m%d'), interval 1 month),'%Y%m'
    );
start transaction;
	
	-- ==========================================================
	-- STEP 1: 翌月データの置換  
	-- 対象:DB内の翌月(v_fldrym_next) → 目標の翌月(v_next)
	-- ==========================================================
	
	-- ■案件定保
	update T_ANKN_TIH 
	set
	    JNKI_TISH_YM  = replace(JNKI_TISH_YM, v_fldrym_next, v_next)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym_next, v_next)
	    , FLDR_YM     = replace(FLDR_YM, v_fldrym_next, v_next)
	where JNKI_TISH_YM = v_fldrym_next;
	
	-- ■建物内戸数WORK
	update T_BLDNI_KSU_WORK 
	set
	    JNKI_TISH_YM = replace(JNKI_TISH_YM, v_fldrym_next, v_next)
	where JNKI_TISH_YM = v_fldrym_next;
	
	-- ■定保分担_案件定保
	update T_TIH_BNTN_ANKN_TIH 
	set
	    JNKI_TISH_YM      = replace(JNKI_TISH_YM, v_fldrym_next, v_next)
	    , FLDR_YM         = replace(FLDR_YM, v_fldrym_next, v_next)
	    , HMN_YTI_YMD     = replace(HMN_YTI_YMD, v_fldrym_next, v_next)
	    , BNTN_JH_UPD_YMD = replace(BNTN_JH_UPD_YMD, v_fldrym_next, v_next)
	where JNKI_TISH_YM = v_fldrym_next;
	
	-- ■定保分担_巡回計画修正情報
	update T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym_next, v_next)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_フォルダ
	update T_TIH_BNTN_FLDR 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_フォルダ内号別集計情報
	update T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_フォルダ内作業予定
	update T_TIH_BNTN_FLDRNI_SGY_YTI 
	set
	    FLDR_YM        = replace(FLDR_YM, v_fldrym_next, v_next)
	    , JNKI_KKKU_YM = replace(JNKI_KKKU_YM, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_フォルダ別巡回計画
	update T_TIH_BNTN_FLDR_BTS_JNKI_KKKU 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym_next, v_next)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_フォルダスタッフ連関
	update T_TIH_BNTN_FLDR_STF_RNKN 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_月次計画
	update T_TIH_BNTN_GTSJ 
	set
	    USR_FLDR_YM     = replace(USR_FLDR_YM, v_fldrym_next, v_next)
	    , SYS_FLDR_YM   = replace(SYS_FLDR_YM, v_fldrym_next, v_next)
	    , JNKI_TISH_YM  = replace(JNKI_TISH_YM, v_fldrym_next, v_next)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym_next, v_next)
	where SYS_FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_訪問予定_修正情報
	update T_TIH_BNTN_HMN_YTI_JH 
	set
	    FLDR_YM       = replace(FLDR_YM, v_fldrym_next, v_next)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_巡回計画WORK
	update T_TIH_BNTN_JNKI_KKKU_WORK 
	set
	    JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym_next, v_next); 
	
	-- ■定保分担_確定情報
	update T_TIH_BNTN_KKTI_JH 
	set
	    SYRI_TISH_YMD = replace(SYRI_TISH_YMD, v_fldrym_next, v_next)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym_next, v_next)
	    , FLDR_YM     = replace(FLDR_YM, v_fldrym_next, v_next)
	    , BNTN_UPD_YMD = replace(BNTN_UPD_YMD, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_勤務予定
	delete from T_TIH_BNTN_KNM_YTI where left(KNM_YMD, 6) = v_next;
	update T_TIH_BNTN_KNM_YTI 
	set
	    KNM_YMD = replace (KNM_YMD, v_fldrym_next, v_next) 
	where
	    left (KNM_YMD, 6) = v_fldrym_next;
	
	
	-- ■定保分担_マンパワー修正
	update T_TIH_BNTN_MANPOWER_MODIFY 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym_next, v_next)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym_next, v_next)
	where FLDR_YM = v_fldrym_next;
	
	-- ■定保分担_作業予定
	update T_TIH_BNTN_SGY_YTI 
	set
	    HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym_next, v_next); 
	
	-- ■定保期日変更受付情報
	update T_TIH_KJHK_RECEPTION_INFO 
	set
	    UKTK_YMD       = replace(UKTK_YMD, v_fldrym_next, v_next)
	    , SGY_YMD      = replace(SGY_YMD, v_fldrym_next, v_next)
	    , TSY_SHT_DATE = replace(TSY_SHT_DATE, v_fldrym_next, v_next);
	
	
	-- ==========================================================================================
	-- STEP 2: 現在のデータを指定された年月へ変更
	-- p_bef_month = v_fldrym (DB内の当月: 例 202512)
	-- p_aft_month = v_target (目標の当月: 例 202601)
	-- ==========================================================================================
	
	-- ■案件定保
	update T_ANKN_TIH 
	set
	    JNKI_TISH_YM  = replace(JNKI_TISH_YM, v_fldrym, v_target)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym, v_target)
	    , FLDR_YM     = replace(FLDR_YM, v_fldrym, v_target)
	where JNKI_TISH_YM = v_fldrym;
	
	-- ■建物内戸数WORK
	update T_BLDNI_KSU_WORK 
	set
	    JNKI_TISH_YM = replace(JNKI_TISH_YM, v_fldrym, v_target)
	where JNKI_TISH_YM = v_fldrym;
	
	-- ■定保分担_案件定保
	update T_TIH_BNTN_ANKN_TIH 
	set
	    JNKI_TISH_YM      = replace(JNKI_TISH_YM, v_fldrym, v_target)
	    , FLDR_YM         = replace(FLDR_YM, v_fldrym, v_target)
	    , HMN_YTI_YMD     = replace(HMN_YTI_YMD, v_fldrym, v_target)
	    , BNTN_JH_UPD_YMD = replace(BNTN_JH_UPD_YMD, v_fldrym, v_target)
	where JNKI_TISH_YM = v_fldrym;
	
	-- ■定保分担_巡回計画修正情報
	update T_TIH_BNTN_BTS_JNKI_KKKU_MODIFY 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym, v_target)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_フォルダ
	update T_TIH_BNTN_FLDR 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_フォルダ内号別集計情報
	update T_TIH_BNTN_FLDRNI_GOBTS_SHKEI_JH 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_フォルダ内作業予定
	update T_TIH_BNTN_FLDRNI_SGY_YTI 
	set
	    FLDR_YM        = replace(FLDR_YM, v_fldrym, v_target)
	    , JNKI_KKKU_YM = replace(JNKI_KKKU_YM, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_フォルダ別巡回計画
	update T_TIH_BNTN_FLDR_BTS_JNKI_KKKU 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym, v_target)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_フォルダスタッフ連関
	update T_TIH_BNTN_FLDR_STF_RNKN 
	set
	    FLDR_YM = replace(FLDR_YM, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_月次計画
	update T_TIH_BNTN_GTSJ 
	set
	    USR_FLDR_YM     = replace(USR_FLDR_YM, v_fldrym, v_target)
	    , SYS_FLDR_YM   = replace(SYS_FLDR_YM, v_fldrym, v_target)
	    , JNKI_TISH_YM  = replace(JNKI_TISH_YM, v_fldrym, v_target)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym, v_target)
	where SYS_FLDR_YM = v_fldrym;
	
	-- ■定保分担_訪問予定_修正情報
	update T_TIH_BNTN_HMN_YTI_JH 
	set
	    FLDR_YM       = replace(FLDR_YM, v_fldrym, v_target)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_巡回計画WORK
	update T_TIH_BNTN_JNKI_KKKU_WORK 
	set
	    JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym, v_target); 
	
	-- ■定保分担_確定情報
	update T_TIH_BNTN_KKTI_JH 
	set
	    SYRI_TISH_YMD = replace(SYRI_TISH_YMD, v_fldrym, v_target)
	    , HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym, v_target)
	    , FLDR_YM     = replace(FLDR_YM, v_fldrym, v_target)
	    , BNTN_UPD_YMD = replace(BNTN_UPD_YMD, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_勤務予定
	update T_TIH_BNTN_KNM_YTI 
	set 
	    KNM_YMD = replace(KNM_YMD, v_fldrym, v_target)
	where left(KNM_YMD, 6) = v_fldrym;
	
	-- ■定保分担_マンパワー修正
	update T_TIH_BNTN_MANPOWER_MODIFY 
	set
	    FLDR_YM         = replace(FLDR_YM, v_fldrym, v_target)
	    , JNKI_KKKU_YMD = replace(JNKI_KKKU_YMD, v_fldrym, v_target)
	where FLDR_YM = v_fldrym;
	
	-- ■定保分担_作業予定
	update T_TIH_BNTN_SGY_YTI 
	set
	    HMN_YTI_YMD = replace(HMN_YTI_YMD, v_fldrym, v_target); 
	
	-- ■定保期日変更受付情報
	update T_TIH_KJHK_RECEPTION_INFO 
	set
	    UKTK_YMD       = replace(UKTK_YMD, v_fldrym, v_target)
	    , SGY_YMD      = replace(SGY_YMD, v_fldrym, v_target)
	    , TSY_SHT_DATE = replace(TSY_SHT_DATE, v_fldrym, v_target);
	commit;
end //
delimiter ;
```
</details>

## 5. 更新確認
3.のクエリを使用して、更新後のテーブル状態を確認する。


## 補足：バックアップからの復元
更新指定ミス等のやりなおしが必要な場合は、2.で取得したファイル名を指定しバックアップより復元する

```bash
mysql --no-defaults \
  -h twworks-mysql-stg-jpe.mysql.database.azure.com \
  -u tg_wisp_works_stg -p \
  tg_wisp_works_stg \
  < backup/teiho_dump_xxxxxxxx.sql
```
