### Moonlight clients
ℹ️ Clients must be on the same local network as your Plex Media Server. RetroArcher cannot control clients over the internet.
- Each new moonlight client needs to be paired to the server.
- Start a stream from the moonlight client and it will ask you to enter the pairing code on the server.
- For GeForce Experience and Open-Stream you need to enter the pin on the server itself.
- For Sunshine you enter the pin at a URL like so. `http://<serveripaddress>:47989/pin/<pin>`
  - You could theoretically set this address up with something like Nginx proxy manager and a custom domain name so you can enter your pin from any network.
  - Probably as an improvement to RetroArcher a simple website will be added and running on the server that allows you to enter the pin in a tradition web gui.