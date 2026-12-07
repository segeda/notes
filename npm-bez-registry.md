---
last_modified_at: 2026-12-07
---
## npm balíček bez registry: stačí git a SHA

Interní nebo experimentální balíček nemusí ležet na [npmjs.com](https://www.npmjs.com/) ani v žádné jiné registry.
_npm_ ho umí nainstalovat přímo z _git_ repozitáře. Ukázka na dvou malých projektech:

- **segeda-package**: knihovna `@segeda/package` (repozitář [github.com/segeda/segeda-package](https://github.com/segeda/segeda-package))
- **segeda-app**: aplikace, která ji používá (repozitář [github.com/segeda/segeda-app](https://github.com/segeda/segeda-app))

### Jak se na balíček odkázat

V aplikaci stačí:
```bash
npm ci
```
nebo
```bash
npm install github:segeda/segeda-package#v1.0.1
```

_npm_ stáhne repozitář, přečte si z jeho `package.json` název `@segeda/package` a zapíše závislost:

```json
"dependencies": {
  "@segeda/package": "github:segeda/segeda-package#v1.0.1"
}
```

V kódu se pak balíček importuje stejně jako z registry:

```js
import { greet } from '@segeda/package';
```

Scope `@segeda` přitom nikde registrovaný není a ani být nemusí.

### Na co se dá odkázat

| Zápis                                                                   | Význam                       |
|-------------------------------------------------------------------------|------------------------------|
| `github:segeda/segeda-package#3b57d178a11f7ceea09afdcf802cbcdea997a2bd` | konkrétní commit (neměnný)   |
| `github:segeda/segeda-package#v1.0.1`                                   | tag                          |
| `github:segeda/segeda-package#semver:^1.0.0`                            | nejvyšší tag v rozsahu       |
| `github:segeda/segeda-package`                                          | výchozí větev (nedoporučeno) |
| `git+ssh://git@gitlab.example.com/group/repo.git#<sha>`                 | jakýkoli jiný git hosting    |

### Lockfile drží přesný commit

I když v `package.json` uvedeš tag, `package-lock.json` uloží plný SHA:

```json
"node_modules/@segeda/package": {
  "version": "1.0.1",
  "resolved": "git+ssh://git@github.com/segeda/segeda-package.git#3b57d178a11f7ceea09afdcf802cbcdea997a2bd"
}
```

`npm ci` pak nainstaluje vždy přesně tenhle commit, i kdyby někdo tag přesunul.
Novou verzi knihovny tak do aplikace dostaneš změnou odkazu na nový tag nebo SHA.
