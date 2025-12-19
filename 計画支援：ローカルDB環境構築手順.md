# 本ドキュメントの目的
計画支援画面（定保計画・分担管理）をローカル環境で動作させるためのDBセットアップ手順を記載する。

🖼画面イメージ<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f1acb0d2-deeb-4621-aab2-3ab6a0243ced" />

## 前提
以下のリポジトリをローカルにクローン済みであること。
* **リポジトリ**: [teiho-admin (GitHub)](https://github.com/ServerFreeDev/teiho-admin/)
* **必要ツール**: Docker / Docker Compose

## 1. dumpデータ取得
共有ドライブから最新のダンプデータを取得し、プロジェクトの指定ディレクトリに展開する。

1. [Google Drive](https://drive.google.com/file/d/15v6W0f7ocsuRUbMi9kBv1y6j7_aYc3If/view?usp=drive_link) より `teiho_dumpdata.zip` をダウンロード。
2. 解凍した `.sql` ファイルを、リポジトリ直下の `db` ディレクトリに配置する。

**ディレクトリ構成:**
```text
teiho-admin/
└── tools/
    └── db/
        └── teiho_dumpdata.sql  <-- ここに配置
```


## 2. Dockerコンテナ起動
`tools` ディレクトリに移動し、Dockerコンテナを起動する。

```bash
cd tools
docker compose -f ./docker/compose.yaml up -d
````

## 3. データインポート

MySQLコンテナに対し、dumpデータ（`teiho_dump.sql`）をリストアする。
※コマンドは `tools` ディレクトリ直下で実行することを想定。

```bash
docker exec -i teiho-mysql mysql -uroot -proot teiho < db/teiho_dumpdata.sql
```
> [!NOTE]
> リストア実行年月を基準に当月・翌月データが作成される。変更したい場合は補足を参照

## 補足. 年月繰越ストアド
年月が変わった等の理由で、計画分担画面で使用する当月／翌月年月を変更したい場合はMySQLクライアント（A5:SQL等）または
ターミナルからログインし、ストアドプロシジャーをCALLしてテーブルデータの年月を更新する。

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


