Setting up the storybook is just a tech debt, but it is important because:
- I do it only once
- It will boost the UI development time in the future, saving my time to test the UI component
- It forces my mind to follow my rule of thumb regarding how to write a reactjs UI component.

# Installation

What I actually did is follow the official docs and run exact commands, and of course it will never work as expected.

Storybook official docs: https://storybook.js.org/docs/react/get-started/install

There are two problem here: I am using monorepo and pnpm.
So is what I actually did, thanks to [this comment](https://github.com/storybookjs/storybook/issues/12995#issuecomment-813630999)

```
cd packages/ui             # this is my current UI workspace
pnpx sb init -s            # Init only
pnpm i -D @storybook/cli   # Still inside the UI workspace
pnpm storybook
```

And thanks to [this comment](https://github.com/vercel/turbo/discussions/374#discussioncomment-1865933), I modified the `scripts` part in `packages/ui/package.json` file

```
"scripts": {
  "storybook": "start-storybook --ci -p 6006",
  "build-storybook": "build-storybook --quiet -o dist"
}
```

The next problem when running `pnpm storybook` is the NodeJS issue here: https://stackoverflow.com/questions/69692842/error-message-error0308010cdigital-envelope-routinesunsupported

So I get back to the terminal and `export NODE_OPTIONS=--openssl-legacy-provider`

Now run `pnpm storybook` working. Thanks to the community! 🙏 



