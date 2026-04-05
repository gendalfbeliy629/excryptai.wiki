Как работать с branches, issues, PR, review, merge.

## Коммит в github
Перед пушем в github можно выполнить локальный check и build

### Check
```bash
proxychains pnpm dev:api
pnpm dev:web
```
local:
```bash
api: curl http://192.168.0.90:4000/api/markets
web: curl http://192.168.0.90:3000
```
internet:
```bash
api: https://web-starter-be.up.railway.app
web: https://web-starter-fe.up.railway.app
```

### build
```bash
pnpm install
pnpm build
pnpm build:api
pnpm build:web
```

Если ошибок нет, push в github
```bash
git add .
git commit -m "Fix Render port binding"
git push origin feature/web-starter
```
