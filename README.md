# Which day

See which day everyone is free. Friends open the link, type a name and mark their days. No accounts.

- `index.html` is the whole site. Any static host works.
- Answers are encrypted in the browser and stored on public Nostr relays. The code after `#` in an event link is the only key, so anyone with the link can read and edit that event, and a lost link can't be recovered.
- Records ask relays to delete them 90 days after the event's last date.
