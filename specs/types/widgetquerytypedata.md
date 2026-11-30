# WidgetQueryTypeData

> Part of the [Telegram Bot API](/bots/api.md). Canonical location: [WidgetQueryTypeData](/bots/api#widgetquerytypedata).

The query contains data for the bot.

|Field|Type|Description|
|-----------|
|type|String|Type of the query, always "data"|
|wallet_card|[TonWalletCard](/bots/api/types/tonwalletcard.md)|*Optional*. TON wallet card of the user who sent the query, if it was sent to the bot along with the query|
