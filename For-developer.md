# Requirements
- go >= 1.20
- npm >= 8.19.2
- [Mage](https://magefile.org/) (for task runnner)

# Run locally
```
$ git clone git@github.com:tona0516/wows-fast-stats.git && cd wows-fast-stats/
$ mage setup
$ mage
```

# Run test
```
$ mage test
```

# Build executable
```
$ mage build
$ ls build/bin
wows-fast-stats-0.3.0.exe*
```