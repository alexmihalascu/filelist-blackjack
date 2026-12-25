# Filelist BlackJack Automation

A Puppeteer script that logs into Filelist.io and plays a set number of blackjack games. You need Node.js and a Filelist.io VIP account, because blackjack is only available to VIP users.

## Setup

```bash
git clone https://github.com/alexmihalascu/filelist-blackjack.git
cd filelist-blackjack
npm install puppeteer
```

Put your credentials and the number of games in `config.json`:

```json
{
    "username": "yourUsername",
    "password": "yourPassword",
    "numberOfGames": 5
}
```

**Git tracks `config.json`, so don't commit it after adding your password.**

## Run it

```bash
node blackjack.js
```

## License

[MIT](LICENSE)
