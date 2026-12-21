# AGENTS.md — pagevm/pay-pagevm-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-pagevm-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/pagevm.com/pay-pagevm-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
