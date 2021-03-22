## Upgrade MiniSmtpServer

If you are a MiniSmtpServer user, it should request only some few work on your codes.

<br>

#### Class

##### MiniSmtpServer

```ruby
  MiniSmtpServer.new
```

##### MidiSmtpServer

```ruby
  MidiSmtpServer::Smtpd.new
```

#### Class initialize

##### MiniSmtpServer

```ruby
  def initialize(port = 2525, host = "127.0.0.1", max_connections = 4, *args)
```

##### MidiSmtpServer

```ruby
  def initialize(ports = DEFAULT_SMTPD_PORT, hosts = DEFAULT_SMTPD_HOST, max_processings = 4, opts = {})
  # opts may include
  opts = { do_dns_reverse_lookup: true }
  opts = { logger: myLoggerObject }
```

#### On_event methods

##### MiniSmtpServer

```ruby
  def new_message_event(message_hash)
  # message_hash[:from]
  # message_hash[:to]
  # message_hash[:data]
```

##### MidiSmtpServer

```ruby
  def on_message_data_event(ctx)
  ctx[:envelope][:from]
  ctx[:envelope][:to]
  ctx[:message][:data]
```

#### Removed elements

##### MiniSmtpServer

```ruby
  # class vars from gserver
  audit
  debug
```

##### MidiSmtpServer

```ruby
  # not available anymore, is now controlled by Logger
```

<br>
