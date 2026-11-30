# SharedWidgetQuery

> Part of the [Telegram Bot API](/bots/api.md). Canonical location: [SharedWidgetQuery](/bots/api#sharedwidgetquery).

This object represents an incoming query from a forwarded message with a shared widget created by the bot. Use [answerWidgetQuery](/bots/api/methods/answerwidgetquery.md) to answer the query. Each user can send at most 5 queries per 5 seconds to the bot from all its widgets.

|Field|Type|Description|
|-----------|
|id|String|Unique identifier for this query|
|from|[User](/bots/api/types/user.md)|Sender|
|type|[WidgetQueryType](/bots/api/types/widgetquerytype.md)|Type of the query|
|data|String|Data of the query, 1-64 bytes|
|widget_id|String|Unique identifier of the shared widget, which sent the query|
