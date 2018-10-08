We want to make it drop dead easy to work with web components, end to end. To best do that, you need to understand our basic directory model and mental model.

## Directory structure
```
- Company # wrapper to organize everything for you
-- factories # folder to help manage multiple factories
--- MyFactory # the thing in charge of elements
---- elements # folder that has all your elements of the factory
-- builds # production builds directory
-- storybooks # published storybooks directory
--- MyFactory # a storybook for this factory
-- templates # templates folder for whats used within the cli
--- builds # different targets for deploying / creating a boilerplate build
--- libraries # web component libraries of base class elements
```

## Hierarchy
- Company
  - Factories
    - Elements

- You run a company (`wcf start`) which is a wrapper to organize and manage your factories. Companies have builds, factories, storybooks and templates of how to build.
- A factory (`wcf factory`) can produce a new factory which can produce elements and themes. Factories also come with storybook.js integration to automatically build a catalog of your factory.
- An element is a single web component of any library you like. When adding an element (`yarn run new`, from inside the factory) all tooling and documentation will be setup automatically.
- The element will always be worked on in its src directory and requires a single point of entry, though additional elements and libraries (/libs) can be utilized, they just won't get the auto compiling functionality present in the primary element definition.
- The factory can publish to npm (`yarn run build` + git changes saved + `lerna publish`) which will make it publicly available for anyone to use in their projects
- The company can generate builds (`wcf build`), which are compiled for production usage
- The build is then expected to be copied / moved from the company into whatever project you are working on and now you've got assets that will work on the web without compiling. The factory has created the process for you to continue to churn out built products that you can use in production web environments.

## Word on Company and global usage
You can only have one company on your computer. Meaning there's one directory ultimately in charge of packaging your factories, elements and builds. When you invoke `wcf start` it will write a small `.wcfconfig/user` file that contains the answers to the prompts. This information is then referenced to build everything down stream of it. This gets you a uniform author, copyright info, and license across everything you produce. The company source directory is also stored here.

To move or alter these settings invoke `wcf start` again either from the company directory or a new one if moving it.