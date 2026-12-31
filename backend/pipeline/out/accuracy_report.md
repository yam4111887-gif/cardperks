# 資料準確度稽核報告
時間：2026-12-31T05:51:50.976953+00:00
抽樣：6 筆（母體 17 筆附官方來源之上架優惠）

結果：✅ 一致 2 筆 · ⚠️ 待人工 3 筆 · ❌ 疑似失效 1 筆

## 明細
- ⚠️ **LINE Pay 信用卡 @ Uber Eats**｜5.0%｜至 2026-12-31｜找到 rate:5.0%；未見 end:2026-12-31（格式改變？）
  - 來源：https://www.ctbcbank.com/content/dam/minisite/long/creditcard/LINEPay/store.html
- ✅ **玉山 Unicard @ 福容大飯店**｜20.0%｜至 2026-12-31｜rate:20.0%、end:2026-12-31
  - 來源：https://www.esunbank.com/zh-tw/personal/credit-card/discount/shopInfo?sno=8095
- ⚠️ **悍將勇士聯名卡 @ FunNow**｜0.0%（滿千折百）｜至 2026-12-31｜找到 end:2026-12-31；未見 note:滿千折百（格式改變？）
  - 來源：https://cardpromote.taipeifubon.com.tw/promotion/Type?category=A
- ❌ **LINE Pay 信用卡 @ LOPIA**｜10.0%｜至 2026-12-31｜關鍵事實皆未出現於頁面（疑似已失效）
  - 來源：https://www.ctbcbank.com/content/dam/minisite/long/creditcard/LINEPay/store.html
- ⚠️ **玉山銀行信用卡（全卡別） @ 百貨週年慶（指定百貨）**｜0.0%（專屬回饋）｜至 2026-12-31｜找到 end:2026-12-31；未見 note:專屬回饋（格式改變？）
  - 來源：https://www.esunbank.com.tw/bank/personal/credit-card/discount/shops
- ✅ **滙豐銀行信用卡（全卡別） @ Coupang 酷澎**｜0.0%（現折100）｜至 2026-12-31｜note:現折100、end:2026-12-31
  - 來源：https://shop.hsbc.com.tw/smartbuy/dept/activity/E002?store_id=P426000&mid=1&bstore_id=P426000

## 處理原則
- ❌ 疑似失效 → 人工開來源頁確認，若活動已結束/改版：下架（review/DB 改 status）或更新資料
- ⚠️ 待人工 → 多為日期格式差異或頁面改版，人工確認後更新查核時間
- 建議排程：每天 daily.py 後跑一次，每週至少全量抽查一輪