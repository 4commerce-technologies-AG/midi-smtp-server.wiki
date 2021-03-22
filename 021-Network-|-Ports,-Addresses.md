## Multiple ports and addresses

Since version 2.3.0 you may define multiple ports and hosts or ip addresses at once when initializing the class. The ports and hosts arguments may be comma seperated strings with multiple ports and addresses like:

``` ruby
  # use port 2525 on all addresses
  server = MySmtpd.new(ports: '2525', hosts: '127.0.0.1, ::1, 192.168.0.1')
  # use ports 2525 and 3535 on all addresses
  server = MySmtpd.new(ports: '2525:3535', hosts: '127.0.0.1, ::1, 192.168.0.1')
  # use port 2525 on first address 127.0.0.1 and port 3535 on second address (and above)
  server = MySmtpd.new(ports: '2525, 3535', hosts: '127.0.0.1, ::1, 192.168.0.1')
  # use port 2525 on first address, port 3535 on second address, port 2525 on third
  server = MySmtpd.new(ports: '2525, 3535, 2525', hosts: '127.0.0.1, ::1, 192.168.0.1')
  # use port 2525 on first address, ports 2525 and 3535 on second address, port 2525 on third
  server = MySmtpd.new(ports: '2525, 2525:3535, 2525', hosts: '127.0.0.1, ::1, 192.168.0.1')
```

You may write any combination of ports and addresses that should be served. That allows complex servers with optionally different services identified by different ports and addresses. There are also `ports` and `hosts` reader for this values available.

<br>
