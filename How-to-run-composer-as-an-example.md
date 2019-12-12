## check out this repo

`git clone https://github.com/loadflux/loadflux.git`

## install npm

`npm run install`

## run in your local

### set environment variables

the simple way is to put a `.env` under the repo root, you can get it from LastPass shared folder, the file name is `composer-loadflux.env`. rename it and put it under the repo root.

### run

Change how many users you are going to run in `examples/main.ts` Line 7. It is suggested to set it to 20, and open multiple command lines to run the below command:

```DEBUG=loadflux:* ts-node examples/main.ts```

