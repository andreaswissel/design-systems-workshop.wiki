_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-0`_

Next, we are adding Storybook to our Angular project. Storybook automatically detects the view framework and will update the project accordingly.

# Lab

- [x] If you did run the `ng serve` command in the last lab, stop the development service again by pressing <kbd>⌘/Ctrl</kbd>+<kbd>C</kbd> (you might have to confirm canceling the command).
- [x] Make sure you are in the project folder. Then run:

```sh
npx @storybook/cli@7.6.4 init
```

- [ ] Confirm the use of Compodoc

# Self-check

Next, run the following command:

```sh
npm run storybook
```

Your browser should open automatically and show the Storybook dev environment with some default stories:

[[lab-1-solution.png]]

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-1`_
