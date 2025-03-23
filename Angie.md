# Angie

Angie is a free fork of nginx, a powerful and scalable web server. The code is
open in public repos under a BSD-type free license.

## Resources

- [Home](https://en.angie.software/)
- [Official documentation](https://en.angie.software/angie/docs/)

## Instalation

### Use flags

- `naio` - Enables file AIO support
- `http` - Enables HTTP core support
- `http-cache` - Enables HTTP cache support
- `SSL` - Enables HTTPS module for http. Enables SSL/TLS support for
  POP3/IMAP/SMTP for mail
- `ktls` - Enables Kernel TLS offload (kTLS)
- `threads` - Enables the use of thread pools
- `pcre` - Enables support for pcre
- `pcre-jit` - Enables JIT for pcre
- `pcre2` - Enables support for pcre2

### Emerge

```bash
emerge --ask www-servers/angie
```

Note: When installing for the first time, you have the option to use default
resources.

```bash
emerge --config www-servers/angie
```

## Usage

### Service control

#### OpenRC

Start angie server:
```bash
rc-service angie start
```

Stop angie server:
```bash
rc-service angie stop
```

Check the status of the server:
```bash
rc-service angie status
```

Add angie to the default runlevel so the srvice starts automatically on system reboot:
```bash
rc-update add angie default
```

Restart angie server:
```bash
rc-service angie restart
```

#### Systemd

Start angie server:
```bash
systemctl start angie
```

Stop angie server:
```bash
systemctl stop angie
```

Check the status of the server:
```bash
systemctl status angie
```

Enable service to start automatically on system reboot:
```bash
systemctl enable angie
```

Restart angie server:
```bash
systemctl restart angie
```

