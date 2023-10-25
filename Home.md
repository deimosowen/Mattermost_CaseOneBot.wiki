# Tags

Tags allow for the automatic insertion of specific information into messages processed by our bot. Here's a list of available tags with their descriptions:

- **{id}**: Message ID.
- **{current_duty}**: Inserts the mention of the on-duty person for the current channel. If no duty is assigned, the tag returns an empty value.
- **{post_link}**: Hyperlink to the current message.
- **{create_at}**: Message creation time in Unix timestamp format.
- **{update_at}**: Time of the last message update.
- **{user_id}**: ID of the user who sent the message.
- **{channel_id}**: ID of the channel in which the message was sent.
- **{message}**: Message text.
- **{type}**: Message type (if present).
- **{hashtags}**: Hashtags present in the message.
- **{sender_name}**: Sender's name of the message.
- **{channel_display_name}**: Displayed name of the channel.
- **{channel_name}**: Technical name of the channel.
- **{channel_type}**: Channel type (`P` for private channels, `O` for open channels, etc.).