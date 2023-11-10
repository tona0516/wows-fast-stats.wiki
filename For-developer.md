# Requirements
- go >= 1.20
- npm >= 8.19.2



# Run locally
```
$ git clone git@github.com:tona0516/wows-fast-stats.git && cd wows-fast-stats/
$ npm ci
$ npm run devtool setup
$ npm tun devtool dev
```

# Run test
```
$ npm run devtool test
```

# Build executable
```
$ npm run devtool build
$ ls build/bin
wows-fast-stats-0.11.1.exe* # created windows binary with latest version.
```