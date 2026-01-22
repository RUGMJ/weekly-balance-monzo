# Monzo Balance Setter

A personal script which moves money from my checking account into savings at the end of the week and then puts £30 back in.

## Usage

1. Setup an oauth client on monzo [here](https://developers.monzo.com/)
2. Set the relavent env files in `.env` (see `.example.env`)
3. Aquire an initial refresh token by running `./retrieve-initial-refresh-token`
4. Run `./monzo-weekly-balance` weekly (I have it on a cronjob)

## Dependencies

Check dependencies with `./check-deps`

- httpie (i should prob convert to curl commands but icba)
- jq
- awk
- openssl
- coreutils
