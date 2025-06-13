- ```cpp
  TCVOID SetToken(TCSTR &BotToken), SetOffset(const std::size_t &offset);
  ```
  > Sets the bot token.
- ```cpp
  const bool SendMessage(const std::string &ChatID, const message &_message) const;
  ```
  > Sends the message to the chat.
- ```cpp
  update RequestUpdate(void);
  ```
  > Requests an update from the Telegram server.
- ```cpp
  update GetUpdate(void);
  ```
  > Returns an already received update.
- ```cpp
  const std::string &GetJSON(void) const;
  ```
  > Returns an already received update from the Telegram server in a string format.