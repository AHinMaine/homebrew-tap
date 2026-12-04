# AHinMaine Tap

***

**UPDATE**

I made this tap before I noticed that someone a few hours ago had Rex merged into [homebrew-cask](https://github.com/Homebrew/homebrew-cask), so don't bother using this tap.

[https://formulae.brew.sh/cask/rex-app](https://formulae.brew.sh/cask/rex-app)

***


## How do I install packages?

`brew install ahinmaine/tap/<package>`

You can also run `brew tap ahinmaine/tap` and then install by name.
If a formula and a cask share a name, use `brew install --cask` to select the cask.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "ahinmaine/tap"
brew "<formula>"
cask "<cask>"
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
