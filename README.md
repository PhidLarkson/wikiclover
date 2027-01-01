# WikiClover

A phone-first app for finding, taking and sharing free photos on [Wikimedia Commons](https://commons.wikimedia.org).

**[Open the app](https://wikiclover.vercel.app)**. You can browse without an account, and install it to your home screen.

![The photo feed, campaigns and settings in WikiClover](docs/screens.png)

- **Swipe through photos** that are featured, new or taken near you.
- **Take and upload** your own, with your Wikimedia account.
- **Join campaigns** such as Wiki Loves Africa and Wiki Loves Monuments.
- **Make it readable** with OpenDyslexic, large text, high contrast and reduced motion.

## Run it

```bash
git clone https://github.com/PhidLarkson/wikiclover.git
cd wikiclover
npm install
npm run dev
```

It opens at `http://localhost:5173`. Browsing works straight away.

To sign in and upload, register an [OAuth 2.0 client](https://meta.wikimedia.org/wiki/Special:OAuthConsumerRegistration/propose/oauth2) with the callback `http://localhost:5173/auth/callback`, leaving "confidential" unticked. Then:

```bash
cp .env.example .env    # add your client ID
```

## Built with

React, TypeScript, Vite, Leaflet and the Wikimedia Commons API. It has no server of its own: your sign-in stays in your browser.

Issues and pull requests are welcome.

## License

[MIT](LICENSE). Photos belong to their authors, under the licence shown on each one.

WikiClover is an independent project and is not affiliated with the Wikimedia Foundation.
