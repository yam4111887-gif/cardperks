# 每日差異報告
產出時間：2026-12-09T10:45:30.332228+00:00

- 本次爬取連結：17 條（噪音過濾 5／已涵蓋 1）
- 已上架優惠：32 筆

## 🆕 新活動（1，待審核）
- [永豐銀行] 小蜜豐點數活動 → https://bank.sinopac.com/sinopacBT/personal/article/bee-together/list.html

## ♻️ 已涵蓋（1，同銀行×商家已有上架，略過）
- [滙豐銀行] 每週三  王品集團 餐飲最優 13 %回饋

## ⚠️ 疑似結束（11，待人工確認下架）
- [esun] 玉山 Unicard @ 全台 TWQR／台灣Pay 商店（來源已消失）
- [esun] 玉山 Unicard @ 馬可先生麵包坊（來源已消失）
- [esun] 玉山 Unicard @ 福容大飯店（來源已消失）
- [cathay] CUBE 卡 @ Coupang 酷澎（來源已消失）
- [cathay] CUBE 卡 @ 開學季指定文具通路（墊腳石/九乘九/金石堂等）（來源已消失）
- [國泰世華] 國泰世華信用卡（全卡別） @ Coupang 酷澎（來源已消失）
- [國泰世華] CUBE 卡 @ 桃園捷運（來源已消失）
- [聯邦銀行] MaiCoin 聯名卡 @ 全部通路（來源已消失）
- [國泰世華] CUBE 卡 @ PChome 24h 購物（來源已消失）
- [國泰世華] 國泰世華信用卡（全卡別） @ 香港快運航空（來源已消失）
- [國泰世華] CUBE 卡 @ Goyard 寶麗廣塲（來源已消失）

## 下一步
1. 只看 🆕 區：值得上架的寫入 pending → `review.py approve` → push
2. `python pipeline/daily.py --diff-only` 可隨時秒級重新產生本報告