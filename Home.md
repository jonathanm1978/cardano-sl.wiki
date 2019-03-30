Welcome to the cardano-sl wiki!

extra code (16.04 LTS Ubuntu)

> Downgrade to a once semi-usable version of NodeJS (v8^) and delete node v10^ artifacts:
> 
> ```shell
> rm -rf ~/.node-gyp
> rm ~/.npmrc
> rm -rf ~/npm
> rm -rf node_modules # <- in project folder
> 
> sudo apt-get remove nodejs
> curl -sL https://deb.nodesource.com/setup_8.x | sudo bash -
> sudo apt-get install -y nodejs