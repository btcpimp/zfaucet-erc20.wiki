# Welcome to the zfaucet-erc20 wiki!

## Follow these instructions to get the faucet running on your own domain.

### Dependencies
1. DNS provider
1. NPM  
1. Firebase server (requires Gmail account)

### Steps to Connect Custom DNS to Github
1. Buy a custom domain (yosite.com)
1. Create project in Github (fork it), in Settings add your Custom Domain (yofaucet.yosite.com)
1. In your DNS provider, set 2 CNAME records 
> (host) yofaucet --> (target) yosite.com <br />
_NOTE: this step creates yofaucet.yosite.com_ <br />
(host) yofaucet.yosite.com --> (target) YOURPROFILE.github.io <br />
4. Wait up to 24 hours for site to propagate <br />

## While you wait, decide to port from Github to Firebase

1. add firebase to your project, serve & test, deploy
1. remove yarn/truffle
1. refresh github repo

## TODO 
1. Finish writing up wiki
