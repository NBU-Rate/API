<div align="center">

<a href="https://nbu-rate.info/"><img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate/main/docs/ui/brand.webp" width="96" height="96" alt="NBU Rate"></a>

# NBU Rate API

**API & Data Sources**

**API та джерела даних**

[Website](https://nbu-rate.info/) · [Data repository](https://github.com/He-Trogati-Mne/nbu-rate-data) · [Privacy policy](https://nbu-rate.info/privacy/) · [Service status](https://nbu-rate.info/uptime/)

</div>

A reference catalog of the public APIs, official websites, data archives and other sources used by the NBU Rate website, browser extension, data collection pipeline and Telegram bot. This repository documents integrations; it is not a hosted API server.

Довідник публічних API, офіційних сайтів, архівів та інших джерел, які використовуються вебсайтом, браузерним розширенням, системою збору даних і Telegram-ботом NBU Rate. Цей репозиторій документує інтеграції, а не є окремим API-сервером.

> Sources configured in the project may be temporarily unavailable; inclusion does not mean every provider is currently updating. Bank website endpoints may change without notice.
>
> Наявність джерела в переліку не гарантує його поточну доступність чи оновлення. Адреси вебінтерфейсів банків можуть змінюватися.

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/rates.svg" width="24" height="24" alt=""> Currency rates & banking APIs / Курси валют та банківські API

| Provider / Постачальник | Data / Дані | Source / Джерело |
| --- | --- | --- |
| National Bank of Ukraine / Національний банк України | Official exchange rates and banking metals<br>Офіційні курси валют та банківських металів | [Current rates JSON](https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json) |
| NBU / НБУ | Exchange rate by date<br>Курс на дату | [Example (2026-12-18)](https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?date=20261218&json) |
| NBU / НБУ | Historical currency-rate range<br>Історичні курси за період | [Exchange history API example](https://bank.gov.ua/NBU_Exchange/exchange_site?start=20261201&end=20261218&valcode=usd&sort=exchangedate&order=asc&json) |
| NBU / НБУ | Bank and branch directory<br>Довідник банків і відділень | [BankInfo JSON](https://bank.gov.ua/NBU_BankInfo/get_data_branch?json) |
| PrivatBank / ПриватБанк | Public cash buy/sell rates<br>Публічні готівкові курси купівлі та продажу | [Public API](https://api.privatbank.ua/p24api/pubinfo?exchange&json&coursid=11) |
| monobank | Public currency rates<br>Публічні курси валют | [Currency API](https://api.monobank.ua/bank/currency) |
| A-Bank / А-Банк | Bank website rates endpoint<br>Вебінтерфейс курсів банку | [Rates](https://a-bank.com.ua/backend/api/v1/rates) |
| TAScombank / Таскомбанк | Bank website currencies endpoint<br>Вебінтерфейс курсів банку | [Currencies v2](https://tascombank.ua/api/currencies/v2) |
| ProCredit Bank / ПроКредит Банк | Mobile currency rates<br>Мобільні курси валют | [Currency rates](https://procreditbank.com.ua/api/v1/currency/last?rate=mobile) |
| Asvio Bank / Асвіо Банк | Bank exchange-rate endpoint<br>Вебінтерфейс валютних курсів | [Exchange rate](https://asviobank.ua/api/exchange-rate) |
| Sky Bank / Скай Банк | Office and card rates<br>Курси відділень та карток | [Offices](https://api.sky.bank/currency/get-offices-currency-rates) · [Cards](https://api.sky.bank/currency/get-card-currency-rates) |
| LiqPay | Additional currency feed; collection attempted by extras stage<br>Додаткове джерело валютних даних; запит на етапі extras | [Currency endpoint](https://www.liqpay.ua/api/en/checkout/currency) |

**References / Документація:** [NBU Open Data](https://bank.gov.ua/ua/open-data) · [Core collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch-core.mjs) · [Bank and additional feeds collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch.js) · [Bank registry](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/bank-registry.mjs)

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/banks.svg" width="24" height="24" alt=""> Official bank websites / Офіційні сайти банків

50 configured bank sources, including banks currently without a fresh data file. Bank rates are collected from official bank websites and their public-facing interfaces, rather than comparison portals.

50 налаштованих банківських джерел, зокрема банки без актуального файлу даних. Банківські курси збираються з офіційних сайтів банків та їхніх публічних вебінтерфейсів, а не з порталів порівняння.

| Bank | Банк | Official source / Офіційне джерело | Data ID |
| --- | --- | --- | --- |
| PrivatBank | ПриватБанк | [privatbank.ua](https://privatbank.ua/) · [API](https://api.privatbank.ua/p24api/pubinfo?exchange&json&coursid=11) | `privat` |
| MonoBank | МоноБанк | [monobank.ua](https://monobank.ua/) · [API](https://api.monobank.ua/bank/currency) | `mono` |
| Oschadbank | Ощадбанк | [www.oschadbank.ua](https://www.oschadbank.ua/currency-rate) | `oschad` |
| PUMB | ПУМБ | [about.pumb.ua](https://about.pumb.ua/info/currency_converter) | `pumb` |
| Raiffeisen | Райффайзен | [raiffeisen.ua](https://raiffeisen.ua/currency) | `raif` |
| UkrSibbank | УкрСиббанк | [ukrsibbank.com](https://ukrsibbank.com/currency-cash/) | `ukrsib` |
| Sense Bank | Sense Bank | [sensebank.ua](https://sensebank.ua/currency-exchange) | `sense` |
| OTP Bank | ОТП Банк | [www.otpbank.com.ua](https://www.otpbank.com.ua/privateclients/pay-cards/currency-converter-cards.php) | `otp` |
| UkrEximBank | Укрексімбанк | [www.eximb.com](https://www.eximb.com/ua/business/pryvatnym-klientam/pryvatnym-klientam-inshi-poslugy/obmin-valyut/kursy-valyut/) | `ukrexim` |
| UkrGasBank | Укргазбанк | [ugb.ua](https://ugb.ua/) | `ukrgas` |
| A-Bank | А-Банк | [a-bank.com.ua](https://a-bank.com.ua/) · [API](https://a-bank.com.ua/backend/api/v1/rates) | `a-bank` |
| KredoBank | Кредобанк | [kredobank.com.ua](https://kredobank.com.ua/info/kursy-valyut/commercial) | `kredo` |
| TAScombank | Таскомбанк | [tascombank.ua](https://tascombank.ua/) · [API](https://tascombank.ua/api/currencies/v2) | `tas` |
| Credit Agricole | Креді Агріколь | [credit-agricole.ua](https://credit-agricole.ua/kurs-valyut) | `credit-agricole` |
| First Investment Bank | Перший інвестиційний банк | [www.pinbank.ua](https://www.pinbank.ua/) | `pinbank` |
| ProCredit Bank | ПроКредит Банк | [www.procreditbank.com.ua](https://www.procreditbank.com.ua/) · [API](https://procreditbank.com.ua/api/v1/currency/last?rate=mobile) | `procredit` |
| Pravex Bank | Правекс Банк | [www.pravex.com.ua](https://www.pravex.com.ua/kursy-valyut) | `pravex` |
| Idea Bank | Ідея Банк | [ideabank.ua](https://ideabank.ua/uk/kurs-valyut) | `idea` |
| Piraeus Bank | Піреус Банк | [www.piraeusbank.ua](https://www.piraeusbank.ua/) | `piraeus` |
| Universal Bank | Універсал Банк | [www.universalbank.com.ua](https://www.universalbank.com.ua/) | `universal` |
| Bank Pivdenny | Банк Південний | [bank.com.ua](https://bank.com.ua/currency-metals-rates) | `pivdenny` |
| Credit Dnipro Bank | Банк Кредит Дніпро | [creditdnepr.com.ua](https://creditdnepr.com.ua/) | `credit-dnipro` |
| MTB Bank | МТБ Банк | [mtb.ua](https://mtb.ua/currency) | `mtb` |
| Bank Vostok | Банк Восток | [my.vstbank.ua](https://my.vstbank.ua/Home/Contacts) | `vostok` |
| Accordbank | Акордбанк | [accordbank.com.ua](https://accordbank.com.ua/) | `accord` |
| Bank Lviv | Банк Львів | [banklviv.ua](https://banklviv.ua/exchages) | `lviv` |
| Globus Bank | Глобус Банк | [globusbank.com.ua](https://globusbank.com.ua/) | `globus` |
| Bank Alliance | Банк Альянс | [www.alb.ua](https://www.alb.ua/) | `alliance` |
| Industrialbank | Індустріалбанк | [industrialbank.ua](https://industrialbank.ua/ua/) | `industrial` |
| Radabank | Радабанк | [www.radabank.com.ua](https://www.radabank.com.ua/) | `radabank` |
| International Investment Bank | Міжнародний Інвестиційний Банк | [www.ii-bank.com.ua](https://www.ii-bank.com.ua/uk/corporate-clients) | `mib` |
| Asvio Bank | Асвіо Банк | [asviobank.ua](https://asviobank.ua/) · [API](https://asviobank.ua/api/exchange-rate) | `asvio` |
| Kominbank | Комінбанк | [cib.com.ua](https://cib.com.ua/uk/converter-valut) | `komin` |
| Krystalbank | Кристалбанк | [crystalbank.com.ua](https://crystalbank.com.ua/) | `krystal` |
| Agroprosperis Bank | Агропросперіс Банк | [ap-bank.com](https://ap-bank.com/page/kurs-valjut-na-sogodni) | `agroprosperis` |
| Clearing House Bank | Банк Кліринговий Дім | [www.clhs.com.ua](https://www.clhs.com.ua/) | `clearing` |
| Poltava-Bank | Полтава-Банк | [poltavabank.com](https://poltavabank.com/) | `poltava` |
| Polikombank | Полікомбанк | [www.policombank.com](https://www.policombank.com/kurs-valjut) | `polikom` |
| Unex Bank | Юнекс Банк | [unexbank.ua](https://unexbank.ua/) | `unex` |
| Altbank | Альтбанк | [altbank.ua](https://altbank.ua/) | `altbank` |
| Sky Bank | Скай Банк | [sky.bank](https://sky.bank/) · [API](https://api.sky.bank/currency/get-offices-currency-rates) | `sky` |
| Ukrainian Capital Bank | Банк Український капітал | [www.ukrcapital.com.ua](https://www.ukrcapital.com.ua/) | `ukrcapital` |
| Bank 3/4 | Банк 3/4 | [bank34.ua](https://bank34.ua/) | `bank34` |
| Bank Avangard | Банк Авангард | [avgd.ua](https://avgd.ua/) | `avangard` |
| Bizbank | Бізбанк | [www.bisbank.com.ua](https://www.bisbank.com.ua/kurs-valyut/kyyiv/) | `bizbank` |
| MetaBank | МетаБанк | [www.mbank.com.ua](https://www.mbank.com.ua/) | `metabank` |
| Oksi Bank | Оксі Банк | [oxibank.ua](https://oxibank.ua/) | `oksi` |
| Bank Grant | Банк Грант | [www.grant.ua](https://www.grant.ua/) | `grant` |
| Family Bank | Банк Фамільний | [www.fbank.com.ua](https://www.fbank.com.ua/) | `family` |
| Trust-Capital Bank | Банк Траст-капітал | [tc-bank.com](https://tc-bank.com/ua/kursy-valyut.html) | `trust-capital` |

Full source URL lists, including fallback pages: [primary collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch.js) · [reserve bank sources](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/reserve/bank-sources.json) · [published bank files](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-files.json).

Повні списки прямих і резервних адрес наведені за посиланнями вище; статус окремих банків можна перевірити на [сторінці моніторингу](https://nbu-rate.info/uptime/).

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/crypto.svg" width="24" height="24" alt=""> Cryptocurrency market data / Криптовалютні дані

| Provider / Постачальник | Data / Дані | Public interface / Публічний інтерфейс |
| --- | --- | --- |
| Coinbase Exchange | USD spot pairs; products, statistics and daily candles<br>Спотові пари USD; інструменти, статистика, денні свічки | [Products](https://api.exchange.coinbase.com/products) · [BTC-USD stats](https://api.exchange.coinbase.com/products/BTC-USD/stats) · [Candles](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400) |
| Kraken | USD spot pairs and historical OHLC data<br>Спотові пари USD та історичні OHLC | [AssetPairs](https://api.kraken.com/0/public/AssetPairs) · [Ticker](https://api.kraken.com/0/public/Ticker?pair=XBTUSD) · [OHLC](https://api.kraken.com/0/public/OHLC?pair=XBTUSD&interval=1440) |
| Binance (public data host) | USDT spot quotes, exchange info and daily klines<br>Спотові котирування USDT, торгові інструменти та денні свічки | [Exchange info](https://data-api.binance.vision/api/v3/exchangeInfo) · [24h ticker](https://data-api.binance.vision/api/v3/ticker/24hr) · [Klines](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=1d) · [Historical archives](https://data.binance.vision/) |
| Bybit | USDT spot instruments, tickers and daily klines<br>Спотові інструменти USDT, котирування та денні свічки | [Instruments](https://api.bybit.com/v5/market/instruments-info?category=spot) · [Tickers](https://api.bybit.com/v5/market/tickers?category=spot) · [Kline](https://api.bybit.com/v5/market/kline?category=spot&symbol=BTCUSDT&interval=D) |
| Kraken archives | Historical OHLCVT archive; optional import<br>Історичний архів OHLCVT; додатковий імпорт | [Archive importer](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/kraken_range_zip.py) |
| WhiteBIT | Additional public ticker feed<br>Додатковий публічний потік котирувань | [Public ticker](https://whitebit.com/api/v4/public/ticker) |
| Kuna | Legacy feed attempted by the collector; availability not guaranteed<br>Застарілий потік, до якого збирач виконує запити; доступність не гарантовано | [v3 tickers](https://api.kuna.io/v3/tickers) · [v2 tickers](https://api.kuna.io/v2/tickers) |
| CoinGecko | Fallback market-price source listed in project privacy policy; exact active API route not confirmed<br>Резервне джерело цін, зазначене в політиці конфіденційності; точний активний маршрут API не підтверджено | [CoinGecko](https://www.coingecko.com/) |

USD and USDT are separate quote currencies. / USD та USDT — різні валюти котирування.

[Exchange integrations](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/crypto-exchanges.mjs) · [Quotes collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch-crypto-quotes.mjs) · [History collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch-crypto-history.mjs) · [Archive import](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/import-crypto-archives.py)

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/stocks.svg" width="24" height="24" alt=""> Stock market / Фондовий ринок

| Provider / Постачальник | Data / Дані | Source / Джерело |
| --- | --- | --- |
| Yahoo Finance | Stock prices, currency, changes and daily data via unofficial chart interface; delayed data possible<br>Ціни акцій, валюта торгів, зміни та денні дані через неофіційний вебінтерфейс; можлива затримка | [Finance portal](https://finance.yahoo.com/) · [Chart example](https://query1.finance.yahoo.com/v8/finance/chart/AAPL?range=1mo&interval=1d) |

[Stock collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch-stocks.mjs) · [Configured stock catalog](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/stock-catalog.mjs)

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/cities.svg" width="24" height="24" alt=""> Cities, branches and exchange offices / Міста, відділення та обмінники

| Source / Джерело | Data / Дані | Link / Посилання |
| --- | --- | --- |
| NBU / НБУ BankInfo | Official bank branch addresses and statuses<br>Офіційні адреси та статуси банківських відділень | [NBU registry](https://bank.gov.ua/NBU_BankInfo/get_data_branch?json) |
| KATOTTG / КАТОТТГ | Official administrative and territorial settlement classifier (XLSX)<br>Офіційний кодифікатор адміністративно-територіальних одиниць (XLSX) | [Ministry XLSX](https://mindev.gov.ua/storage/app/sites/1/uploaded-files/kodifikator-07-07.xlsx) |
| data.gov.ua | Open-data registry/reference link for Cities<br>Посилання на відкритий набір даних у розділі міст | [Dataset](https://data.gov.ua/dataset/962846a2-4c2e-4483-84da-f024e3be6435) |
| Official bank websites / Сайти банків | Branch-specific rates where published: Piraeus, Poltava, Accord, MTB, Polikom, Rada, Kredo, Unex, Clearing House and Bizbank<br>Курси окремих відділень, якщо оприлюднені: Піреус, Полтава, Акорд, МТБ, Поліком, Рада, Кредо, Юнекс, Кліринговий Дім та Бізбанк | [City collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/fetch-cities.py) |
| Minfin (exchange office catalog only) / Мінфін (лише каталог обмінників) | Public exchange-office listings, optional manual workflow; not a source for official bank rates<br>Публічні оголошення обмінників, додатковий етап ручного запуску; не джерело офіційних курсів банків | [Catalog](https://minfin.com.ua/ua/currency/auction/exchanger/usd/buy/all/) · [Collector](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/scripts/exchanger-catalog.mjs) · [Last status](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/exchanger-catalog-status.json) |
| Google Maps | External address search link; not a rates API<br>Зовнішнє посилання пошуку адреси; не API валютних курсів | [Maps search](https://www.google.com/maps/search/) · [Link generator](https://github.com/He-Trogati-Mne/NBU-Rate/blob/main/docs/cities/maps-links.js) |

A directory entry does not confirm that a cash desk is open or holds foreign currency. / Запис у довіднику не підтверджує, що каса працює або має валюту в наявності.

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/calculator.svg" width="24" height="24" alt=""> Financial calculators: reference sources / Фінансові калькулятори: довідкові джерела

| Source / Джерело | Use / Призначення | Link / Посилання |
| --- | --- | --- |
| State Tax Service, Cherkasy / ДПС Черкаської області | Sole proprietor tax reference<br>Довідка з оподаткування ФОП | [Official guidance](https://ck.tax.gov.ua/media-ark/news-ark/978697.html) |
| Verkhovna Rada / Верховна Рада України | Draft law reference; a draft is not a law in force<br>Довідка щодо законопроєкту; законопроєкт не є чинним законом | [Bill record](https://itd.rada.gov.ua/billinfo/Bills/Card/70773) |
| State Tax Service, Kyiv region / ДПС Київської області | Unified social contribution reference<br>Довідка щодо ЄСВ | [Official guidance](https://kyivobl.tax.gov.ua/media-ark/news-ark/971515.html) |
| Kryvyi Rih City Council / Криворізька міська рада | Payroll tax reference<br>Довідка щодо оподаткування зарплати | [Reference](https://kr.gov.ua/novini/podatki-iz-zarobitnoyi-plati-u-2026-roczi) |
| Legislation of Ukraine / Законодавство України | Procedure No. 100, average earnings and holiday pay<br>Порядок № 100, середня зарплата та відпускні | [Official text](https://zakon.rada.gov.ua/laws/show/100-95-%D0%BF#Text) |
| Pension Fund of Ukraine / Пенсійний фонд України | Sick pay, insurance periods and earnings calculations<br>Лікарняні, страховий стаж та розрахунок середньої зарплати | [Average earnings](https://www.pfu.gov.ua/km/374318-pro-rozrahunok-serednoyi-zarobitnoyi-platy-dlya-obchyslennya-vyplat-po-tymchasovij-nepratsezdatnosti/) · [100% benefits](https://www.pfu.gov.ua/2179112-u-yakyh-vypadkah-likarnyanyj-vyplachuyetsya-u-rozmiri-100-serednoyi-zarplaty/) · [2026 reference](https://www.pfu.gov.ua/ck/331106-rozmiry-likarnyanyh-zminylysya-z-2026-roku/) |

These are reference materials, not live financial APIs. / Це довідкові матеріали, а не API фінансових даних.

[Calculator source code](https://github.com/He-Trogati-Mne/NBU-Rate/blob/main/docs/calculators/calculators.js) · [Source declarations in privacy policy](https://nbu-rate.info/privacy/)

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/database.svg" width="24" height="24" alt=""> NBU Rate published JSON / Опубліковані JSON NBU Rate

Public data snapshots are delivered from the separate [nbu-rate-data repository](https://github.com/He-Trogati-Mne/nbu-rate-data), not from this documentation repository. / Публічні знімки даних завантажуються з окремого репозиторію nbu-rate-data, а не з цього репозиторію документації.

**GitHub Raw**

```text
https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/
```

**jsDelivr CDN (fallback / резервний канал)**

```text
https://cdn.jsdelivr.net/gh/He-Trogati-Mne/nbu-rate-data@main/data/
```

| Dataset / Набір даних | JSON files / Файли JSON |
| --- | --- |
| Official rates / Офіційні курси | [nbu.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/nbu.json) · [nbu-history.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/nbu-history.json) |
| Core bank rates / Основні банківські курси | [privat.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/privat.json) · [mono.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/mono.json) · [bank-files.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-files.json) |
| Additional feeds / Додаткові потоки | [liqpay.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/liqpay.json) · [whitebit.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/whitebit.json) · [kuna.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/kuna.json) |
| Market data / Ринкові дані | [crypto.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto.json) · [stocks.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/stocks.json) |
| Cities / Міста | [cities.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/cities.json) · [city-branches.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/city-branches.json) · [city-exchangers.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/city-exchangers.json) · [settlements/index.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/settlements/index.json) · [banks-registry.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/banks-registry.json) |
| Monitoring / Моніторинг | [core-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/core-status.json) · [bank-fetch-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-fetch-status.json) · [bank-health.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-health.json) · [bank-reserve-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-reserve-status.json) · [bank-fallback-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-fallback-status.json) · [selected-bank-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/selected-bank-status.json) · [bank-registry-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-registry-status.json) · [cities-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/cities-status.json) · [exchanger-catalog-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/exchanger-catalog-status.json) · [stocks-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/stocks-status.json) · [crypto-history-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto-history-status.json) · [crypto-quotes-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto-quotes-status.json) · [crypto-history-coverage.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto-history-coverage.json) · [crypto-archive-import-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto-archive-import-status.json) · [crypto-binance-monthly-state.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/crypto-binance-monthly-state.json) · [nbu-currency-history-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/nbu-currency-history-status.json) · [kuna-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/kuna-status.json) · [service-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/service-status.json) · [update-status.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/update-status.json) |
| History directories / Каталоги історії | [crypto-history](https://github.com/He-Trogati-Mne/nbu-rate-data/tree/main/data/crypto-history) · [stocks-history](https://github.com/He-Trogati-Mne/nbu-rate-data/tree/main/data/stocks-history) · [settlements](https://github.com/He-Trogati-Mne/nbu-rate-data/tree/main/data/settlements) |

Individual bank files: `data/<bank-id>.json`; use the IDs in the published [bank-files.json](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/bank-files.json). A listed bank can lack a fresh snapshot. / Окремі файли банків: `data/<bank-id>.json`; актуальний перелік доступних файлів наведено за посиланням. Банк може не мати свіжого знімка.

[Browse all data files](https://github.com/He-Trogati-Mne/nbu-rate-data/tree/main/data)

## <img src="https://raw.githubusercontent.com/He-Trogati-Mne/NBU-Rate-icons/main/svg/automation.svg" width="24" height="24" alt=""> Infrastructure & integrations / Інфраструктура та інтеграції

| Service / Сервіс | Use / Призначення | Source / Джерело |
| --- | --- | --- |
| GitHub REST API | Repository data index and extension release notes<br>Список файлів репозиторію та примітки до релізів розширення | [Data contents](https://api.github.com/repos/He-Trogati-Mne/nbu-rate-data/contents/data?ref=main) · [Extension releases](https://api.github.com/repos/He-Trogati-Mne/NBU-Rate/releases) |
| GitHub Actions | Scheduled collection and publishing<br>Плановий збір та публікація даних | [Workflow](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/.github/workflows/update.yml) · [Runs](https://github.com/He-Trogati-Mne/nbu-rate-data/actions) |
| GitHub Raw / jsDelivr | Static JSON delivery and fallback package metadata<br>Доставка статичних JSON та резервні метадані пакета | [Raw data](https://raw.githubusercontent.com/He-Trogati-Mne/nbu-rate-data/main/data/) · [CDN](https://cdn.jsdelivr.net/gh/He-Trogati-Mne/nbu-rate-data@main/data/) · [jsDelivr index](https://data.jsdelivr.com/v1/packages/gh/He-Trogati-Mne/nbu-rate-data@main?structure=flat) |
| NBU Rate public service status / Публічний статус NBU Rate | Public site uptime, source checks and online presence where available<br>Доступність сайту, перевірки джерел та онлайн-присутність за наявності | [Status JSON](https://nbu-rate.info/api/nbu-status) · [Status page](https://nbu-rate.info/uptime/) |
| Cloudflare | Hosting infrastructure, security, monitoring and selected public-request proxy; not the financial source<br>Інфраструктура, захист, моніторинг та проксі окремих публічних запитів; не джерело фінансових даних | [Project privacy policy](https://nbu-rate.info/privacy/) |
| Render | Reserve bank collectors; not an original financial data source<br>Резервні збирачі банківських курсів; не первинне джерело фінансових даних | [Collector configuration](https://github.com/He-Trogati-Mne/nbu-rate-data/blob/main/render.yaml) |
| Telegram Bot API | Bot commands and currency-rate notifications; not a financial data provider<br>Команди бота та сповіщення про курси; не постачальник фінансових даних | [Bot API documentation](https://core.telegram.org/bots/api) · [NBU Rate Bot](https://t.me/NBURateInfoBot) |

Private endpoints, credentials, access tokens and worker configuration secrets are not included.

Приватні адреси API, облікові дані, токени доступу та секретні параметри серверів не публікуються.

---

<div align="center">

**Developed &amp; maintained by [He_Trogati_Mne](https://github.com/He-Trogati-Mne)**

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Flag_of_Ukraine.svg/60px-Flag_of_Ukraine.svg.png" width="60" height="40" alt="Flag of Ukraine">

**Made in Ukraine · Створено в Україні**

</div>
