# c9_admin_panel

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Note on Node.js versions
This project uses webpack 4 (via Vue CLI 4), which fails on Node.js 17 or newer with
`error:0308010C:digital envelope routines::unsupported` (`ERR_OSSL_EVP_UNSUPPORTED`).
The `serve`, `build` and `dev-build` npm scripts therefore set
`NODE_OPTIONS=--openssl-legacy-provider` themselves. If you call `vue-cli-service`
directly, set it yourself:
```
NODE_OPTIONS=--openssl-legacy-provider npx vue-cli-service build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
