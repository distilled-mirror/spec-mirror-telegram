# ChatShareThemeEmoji

> Part of the [Telegram Bot API](/bots/api.md). Canonical location: [ChatShareThemeEmoji](/bots/api#chatsharethemeemoji).

The theme with emoji placed on a background.

|Field|Type|Description|
|-----------|
|type|String|Type of the theme, always "emoji"|
|emojis|Array of [EmojiType](/bots/api/types/emojitype.md)|The emoji; 0-6 regular or custom emoji|
|background_backdrop_id|Integer|*Optional*. Identifier of the backdrop used as the background; omitted if the default background is used. Use [getChatShareThemeBackdrops](/bots/api/methods/getchatsharethemebackdrops.md) to get details about the backdrop.|
