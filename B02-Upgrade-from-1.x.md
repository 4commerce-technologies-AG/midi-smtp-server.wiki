## Upgrade from 1.x

If you are already using MidiSmtpServer it might be only some straight forward work to get your code ready for MidiSmtpServer version 2.x.

<br>

#### Class

##### 1.x

```ruby
  MidiSmtpServer.new
```

##### 2.x

```ruby
  MidiSmtpServer::Smtpd.new
```

#### Class initialize

##### 1.x

```ruby
  def initialize(port = 2525, host = "127.0.0.1", max_connections = 4, do_smtp_server_reverse_lookup = true, *args)
```

##### 2.x

```ruby
  def initialize(ports = DEFAULT_SMTPD_PORT, hosts = DEFAULT_SMTPD_HOST, max_processings = 4, opts = {})
  # opts may include
  opts = { do_dns_reverse_lookup: true }
  opts = { logger: myLoggerObject }
```

#### On_event arguments order

##### 1.x

```ruby
  def on_helo_event(helo_data, ctx)
  def on_mail_from_event(mail_from_data, ctx)
  def on_rcpt_to_event(rcpt_to_data, ctx)
```

##### 2.x

```ruby
  def on_helo_event(ctx, helo_data)
  def on_mail_from_event(ctx, mail_from_data)
  def on_rcpt_to_event(ctx, rcpt_to_data)
```

#### Exceptions

##### 1.x

```ruby
  MidiSmtpServerException
  MidiSmtpServer???Exception
```

##### 2.x

```ruby
  MidiSmtpServer::SmtpdException
  MidiSmtpServer::Smtpd???Exception
```

#### Removed elements

##### 1.x

```ruby
  # class vars from gserver
  audit
  debug
```

##### 2.x

```ruby
  # not available anymore, is now controlled by Logger
```

<br>
