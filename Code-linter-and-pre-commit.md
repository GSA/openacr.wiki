We use prettier and eslint to keep the code clean and matching common standards for typescript and javascript. Caveat: since we are creating a new JSON scheme the typescript code does use 'any' for various function arguments.

We use [pre-commit](https://pre-commit.com/) to run some checks and cleanup when you make a commit. Pre-commit is also run automatically on pull requests. To set it up locally install it and then run the following command in the repo folder:

```bash
pre-commit install
```
