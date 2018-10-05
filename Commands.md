There are many commands in WCFactory, after all it's a nesting of many scripting languages to simplify life after the fact. Here's the basics of interfacing with WCFactory from 0 to production build of a single element. Using the commands below you'll be able to:
- Create and manage new elements
- Publish a component design library to a static web site
- Publish your elements to NPMJS.com
- Create a static build of all of your elements compiled to work in all browsers

```bash
# create a directory to place the company in
mkdir myCompany
cd myCompany
# establish the company
wcf start

# create your first factory
wcf factory
# enter the factory
cd factories/myFactory

# start storybook (in a new terminal, leave this running)
yarn run storybook

# make a new element
cd myCompany/factories/myFactory
wcf element
# move into the element to work on it
cd elements/cool-stuff
# activate watch on /src directory, open browser window to doc sit
yarn start
# work on your element and make changes

# build for packaging
cd ../..
# execute a build to ensure it's prepped for all umd, amd and es6
yarn run build
# add everything into version control
git add -A
git commit -m "updated cool-stuff element"
git push origin master

# publish everything to npmjs
lerna publish

# publish your storybook
yarn run build-storybook
# check out your static storybook files
cd ../../storybooks/myFactory

# create a build for static publishing
cd ../../
wcf build
# access the build
cd builds/test-build
```