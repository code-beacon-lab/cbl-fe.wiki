# 0001 stylis-rtl.ts 관련 문제
- reporter  @dahyeong-yun
- error message
```
Failed to parse source map from '/Users/poly/Repositories/cbl-bis-fe/node_modules/stylis-plugin-rtl/src/stylis-rtl.ts' file: Error: ENOENT: no such file or directory, open '/Users/poly/Repositories/cbl-bis-fe/node_modules/stylis-plugin-rtl/src/stylis-rtl.ts'
```
- search
  - https://github.com/styled-components/stylis-plugin-rtl/issues/33
  - https://stackoverflow.com/questions/63195843/webpack-module-warning-failed-to-parse-source-map-from-data-url
- solution
  - GENERATE_SOURCEMAP=false 라인을 추가
    ```json
    # package.json
    "start": "react-scripts start GENERATE_SOURCEMAP=false",
    ```
  - .env 파일을 루트 경로에 생성


# 0002 [eslint] Failed to load config "react-app" to extend from.
- reporter  @dahyeong-yun
- description
  - 0001번을 해결하고 나니 생긴 문제
- error message
```shell
ERROR in [eslint] Failed to load config "react-app" to extend from.
Referenced from: /Users/poly/Repositories/cbl-bis-fe/package.json
```
- search
  - https://velog.io/@dltmdwls15/React-Error-Failed-to-load-config-react-app-to-extend-from-qjm9ap2x
- solution
```shell
yarn add eslint-config-react-app@6
```

# 0003

- description
  - 0003번을 해결하고 나니 생긴 문제
- error message
```
Compiled with problems:X

ERROR

[eslint] Failed to load parser 'babel-eslint' declared in 'package.json » eslint-config-react-app » /Users/poly/Repositories/cbl-bis-fe/node_modules/eslint-config-react-app/base.js': Cannot find module 'babel-eslint'
Require stack:
- /Users/poly/Repositories/cbl-bis-fe/node_modules/eslint-config-react-app/base.js
```
- solution
```shell
yarn add babel-eslint
```