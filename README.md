繽紛聖誕樹 DIY 免費教學網頁｜芬妮手作

由免膠聖誕花環公開頁（`~/Documents/fenny-wreath-tutorial`）複製改版（2026-12-03）。給留言索取教學的人看，連結只從自動私訊出去（ManyChat 的 IG／FB、Threads），`utm_source` 由 my-skills `fenny_shared/tutorial_links.py` 自動加。
購買連結：繽紛聖誕樹 DIY 材料包 https://flowers.fenny-studio.com/product/christmas-tree-diy/ （主視覺、材料區、第 3 步後、第 5 步後）。

GA4 沿用芬妮那組：`colortree_view`、`colortree_click_bNN`、`colortree_seen_bNN`；37 個按鈕以 `tracking.json` 為準，新增或移動按鈕要同步更新，勿重新編號。
上線前執行 `node --test tests/tracking.test.js`（`git config core.hooksPath .githooks` 後 push 前會自動跑）。QA 用 `?fenny_qa=1&qa_run=<8位以內英數>`，事件進 `colortree_qa_` 前綴、不送正式 page_view。
`tracking.json` 的 `collection_started` 上線當天要改成實際日期。

內容（Sally 2026-12-03）：簡單版 6 步——剪出圓錐、折樹葉、貼樹葉、做樹幹、固定在底座、繞燈串加裝飾（她審稿後拿掉做星星；材料表不列雙面膠，步驟文字也不提，影片字卡照舊）。文字只講看得到的動作，不寫尺寸與秘訣；影片燒入字卡上的尺寸她說沒關係；燈串材料包有附。
影片：直接用聖誕樹教學簡報（`~/Documents/fenny-christmas-tree-workshop/steps/`）Sally 剪好的前 6 支，已是 720×1280 H.264 無聲，未重剪；海報是各段結尾（第 2 步取開頭）抽一格。第 1 步只有 2.3 秒，設 `loop`。
第 3 步例外（Sally 12-03 指定）：改用 CapCut 草稿「聖誕樹_１分鐘1-sally改」00:23.97–29.13（彩虹樹一層一層長出來，8 刀原檔），`render_proxy.py --final` 單獨渲出後縮 720×1280、補芬妮手作浮水印（左下，跟其他步驟同大小），檔名 `step3-layers.mp4`，5 秒、設 `loop`。剪輯守門報的 2 處色彩跳動是她原剪輯的換鏡，不是我改的。
主視覺：官網商品封面（og:image）縮成 800px。

重建：`python3 _work/make_page.py`（從花環公開頁轉出 index.html；`_work/` 不進版控）→ 重跑追蹤測試。
預覽：my-skills `.claude/launch.json` 的 `christmas-tree-tutorial-preview`（port 8795）。

上線：Sally 審過說可以才建 `fennystudio/fenny-christmas-tree-tutorial`（public）並開 Pages；推送前把本機歷史壓成單一提交。
