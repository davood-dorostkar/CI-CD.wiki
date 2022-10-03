1. Sign up in circleCI with github. It will automatically import your repositories.

2. In your repo, make a folder `.circleci` inside which a file `config.yml`. 

3. Configure the steps to run your tests. You can also download a prepared config file from circleci.

> If working on `Jest` tests in front-end, use `Node orb-free-workflow`.

4. Add steps to prepare the container and tests. For `jest` you may need:
```
      - run:
          name: install packages
          command: npm ci
      - run:
          name: install dependencies
          command: npm i --save-dev jest-cli jest babel-jest @babel/preset-env jest-environment-jsdom canvas
```
5. Change the version of your container you need. for example check your `Node` version. Check existing containers in circleci [docker hub](https://hub.docker.com/u/cimg). then change it:
```
    docker:
      - image: cimg/node:14.15.4
```
