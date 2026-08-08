Run submodule update:

```bash
git submodule update --remote <path/to/submodule>
```

Then commit new linked commit in submodule:

```bash
git add <path/to/submodule>
git commit -m "chore: update submodule reference"
```