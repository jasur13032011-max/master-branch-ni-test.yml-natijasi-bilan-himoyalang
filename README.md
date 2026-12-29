# master-branch-ni-test.yml-natijasi-bilan-himoyalang
`master` branch'ni `test.yml` dagi **`Backend (pytest)`** va **`Frontend (Jest)`** job'lari bilan himoyalash uchun avval repozitoriyada shu aniq `name:` lar bilan `test.yml` ishga tushgan bo‘lishi kerak, keyin GitHub branch protection qoidasini yoqasiz. (Men sizning shaxsiy repozitoriyangizga kirib sozlama o‘zgartira olmayman va skrinshot yuklay olmayman — quyidagi tartib bilan o‘zingiz sozlab, PR ochib, skrinshotlarni olishingiz mumkin.)

1. **Job nomlari aniq Backend (pytest) va Frontend (Jest) bo‘lgan test.yml yarating:** .github/workflows/test.yml.
Required status check ro‘yxatida ko‘rinishi uchun job darajasidagi `name:` qiymatlari aynan `Backend (pytest)` va `Frontend (Jest)` bo‘lishi shart:

```yaml
name: CI Tests

on:
  pull_request:
    branches: ["master"]
  push:
    branches: ["master"]

jobs:
  Backend (pytest):
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install and run pytest
        run: |
          pip install pytest
          pytest

  Frontend (Jest):
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - name: Install and run Jest
        run: |
          npm ci
          npm test -- --watchAll=false

```

Faylni push qilib, kamida bir marta ishga tushiring; aks holda branch protection qidiruvida bu check nomlari tayyor ro‘yxatda chiqmasligi mumkin.
*Verification:* Repozitoriyning **Actions** tabida `Backend (pytest)` va `Frontend (Jest)` nomli ikki job ko‘rinadi.


2. **:** GitHub -.
Settings -> Rules / Branches" title="`master` branch uchun Branch protection rule sozlang">
Repozitoriy **Settings** bo‘limida **Rules -> Rulesets** (yoki **Branches -> Branch protection rules**) ga kirib, target branch sifatida **`master`** ni belgilang va quyidagilarni yoqing:

* **Require a pull request before merging** -> **Required approvals: `1`** (kamida 1 reviewer).
* **Require status checks to pass before merging** -> **Require branches to be up to date before merging** ni belgilang, va status check'lar orasidan aniq **`Backend (pytest)`** hamda **`Frontend (Jest)`** ni tanlang.
*Verification:* Qoida saqlangach, `master` branch himoyalangan (`Protected`) holatda ko‘rinadi.


3. **Yangi branch ochib, testni qasddan sindiruvchi o‘zgarish bilan master ga PR bering:** PR (Qasddan sinadigan test).
Masalan, bitta testga `assert False` yoki `expect(true).toBe(false)` qo‘shib, yangi branch'ga push qiling va `master` ga Pull Request oching.
*Verification:* PR sahifasida `Backend (pytest)` yoki `Frontend (Jest)` **Failed (qizil)** holatda ko‘rinadi, **Merge pull request** tugmasi esa **disabled (bloklangan)** holda turadi. Shu holatni **1-skrinshot** qilib oling.


4. **Testni to‘g‘rilab push qiling va 1 ta approval olib, Merge tugmasi yoqilganini ko‘rsating:** PR (Testni tuzatish).
Xato testni asl holatiga qaytaring, o‘zgarishni shu PR branch'iga push qiling, hamkasb yoki boshqa hisob/reviewer orqali **Approve** bering (va kerak bo‘lsa `Update branch` bilan `master` ga up-to-date qiling).
*Verification:* Ikkala status check (`Backend (pytest)` va `Frontend (Jest)`) **yashil**, kamida `1` ta approval bor va **Merge pull request** tugmasi **faol (yoqilgan)** holatga o‘tadi. Shu holatni **2-skrinshot** qilib oling.

Branch protection sozlashda **`Backend (pytest)`** va **`Frontend (Jest)`** status check'lari ro‘yxatda ko‘rinmasa, sababi ko‘pincha bu check'lar hali shu repozitoriyada muvaffaqiyatli yoki kamida bir marta ishga tushib yakunlanmagani, `test.yml` fayli default branchda (`master`) yo‘qligi, yoki workflow'dagi trigger (`pull_request` / `push`) PR ochilganda ishga tushmaganligidadir.

1. **test.yml fayli master branchda borligini va trigger mosligini tekshiring:** Repozitoriya (master branch).
GitHub branch protection qidiruvida check nomlari ko‘rinishi uchun `.github/workflows/test.yml` fayli `master` branch'da turishi va PR yoki push hodisasida ishga tushishi kerak.

```yaml
on:
  pull_request:
    branches: ["master"]
  push:
    branches: ["master"]

```

Agar `test.yml` faqat boshqa branch'da bo‘lsa yoki `on:` qismida `paths:` cheklovi tufayli ishga tushmagan bo‘lsa, uni `master` ga birlashtiring yoki `workflow_dispatch` qo‘shib qo‘lda ishga tushiring.
*Verification:* `.github/workflows/test.yml` fayli `master` branch'da mavjud va **Actions** tabida kamida bitta run qayd etilgan.


2. **:** GitHub -.
Actions tab" title="`Backend (pytest)` va `Frontend (Jest)` job'lari kamida bir marta ishga tushishini ta’minlang">
Repozitoriyning **Actions** bo‘limiga kirib, `CI Tests` (yoki `test.yml`) workflow'ini ishga tushiring va har ikkala job (`Backend (pytest)` va `Frontend (Jest)`) yakunlanishini kuting.
*Verification:* **Actions** run ichida ikkala job nomi ham aniq `Backend (pytest)` va `Frontend (Jest)` ko‘rinadi (agar job'lar `Skipped` bo‘lsa yoki umuman ishga tushmagan bo‘lsa, ro‘yxatda chiqmasligi mumkin).


3. **:** GitHub -.
Settings -> Rules / Branches" title="Qidiruv maydoniga aniq nomlarni yozib tanlang">
Status check qidiruv satriga `Backend (pytest)` va `Frontend (Jest)` nomlarini qo‘lda yozib kiring. Agar oldingi run'lar boshqa workflow yoki eski nom bilan qolgan bo‘lsa, faqat joriy `test.yml` ga tegishli check'larni belgilang.
*Verification:* Tanlangan status check'lar ro‘yxatida `Backend (pytest)` va `Frontend (Jest)` alohida-alohida ko‘rinadi va qoida saqlanadi.

`.github/workflows/test.yml` fayli mavjud bo‘lsa-da, **Actions** tabida workflow umuman ko‘rinmasa yoki ishga tushmasa, sababi ko‘pincha fayl noto‘g‘ri papkada/branchda turgani, YAML sintaksisida xato borligi, trigger (`on:`) hodisasi mos kelmagani yoki repozitoriy/workflow ruxsatlari o‘chirilganligidadir.

1. **Fayl yo‘li, nomi va branch'ni tekshiring:** Repozitoriya fayllari.
Fayl aynan `.github/workflows/test.yml` (yoki `.yaml`) yo‘lida joylashgan bo‘lishi kerak. Boshqa branch'ga push qilingan bo‘lsa, o‘sha branch'da tekshiring:

```bash
git ls-files .github/workflows/
git status

```

*Verification:* `.github/workflows/test.yml` fayli repozitoriy ildizidagi `.github/workflows/` papkasida turadi va o‘zgarishlar commit/push qilingan.


2. **:** GitHub -.
Actions tab" title="Repozitoriy Actions sozlamalari va workflow holatini tekshiring">
Repozitoriy **Settings -> Actions -> General** bo‘limiga kiring:

* **Actions permissions** qismida workflow'lar o‘chirilmaganligini (`Allow all actions...` yoki ruxsat etilgan rejim) tekshiring.
* **Actions** tabida chap menyudan `CI Tests` (yoki `test.yml` ichidagi `name:`) ni tanlang; agar u `Disabled` bo‘lsa, `Enable workflow` tugmasini bosing.
*Verification:* **Actions** tabida workflow faol (`Enabled`) holatda ko‘rinadi va o‘chirilmagan.


3. **YAML sintaksisi va on: trigger shartlarini tekshiring:** .github/workflows/test.yml.
Noto‘g‘ri indentatsiya (tab o‘rniga probel ishlatish/noto‘g‘ri bo‘shliq) yoki `on:` shartining mos kelmasligi (masalan, faqat `pull_request` yozilgan bo‘lsa-yu, to‘g‘ridan-to‘g‘ri `push` qilingan bo‘lsa) ishga tushmasligiga olib keladi:

```yaml
name: CI Tests

on:
  pull_request:
    branches: ["master"]
  push:
    branches: ["master"]
  workflow_dispatch:

```

`workflow_dispatch:` qo‘shsangiz, **Actions** tabida **Run workflow** tugmasi orqali qo‘lda sinab ko‘rishingiz mumkin.
*Verification:* **Actions -> CI Tests -> Run workflow** orqali ishga tushirilganda YAML parse xatosiz yangi run boshlanadi.
`.github/workflows/test.yml` faylidagi workflow **Actions** tabida umuman ko‘rinmasa, sababi ko‘pincha fayl default branchda (`master`) hali yo‘qligi, noto‘g‘ri papkada/nomda saqlangani, YAML sintaksisida parse xatosi borligi yoki workflow'ning o‘chirilgan/disabled holatda qolganligidir.

1. **Fayl default branchda (master) va to‘g‘ri yo‘lda borligini tekshiring:** Repozitoriya (master branch).
GitHub **Actions** tabidagi workflow ro‘yxati odatda repozitoriyning **default branch**'idagi (`master`) `.github/workflows/` papkasidan o‘qiladi:

```bash
git checkout master
git pull
ls -la .github/workflows/

```

Agar `test.yml` faqat boshqa branch'da (masalan, feature branch yoki PR ichida) bo‘lsa, u `master` ga merge qilinmaguncha asosiy ro‘yxatda ko‘rinmasligi mumkin.
*Verification:* `master` branch'da `.github/workflows/test.yml` fayli mavjud va ko‘rinadi.


2. **YAML sintaksis xatolarini va name: / on: bloklarini tekshiring:** .github/workflows/test.yml.
Agar faylda YAML sintaksis xatosi bo‘lsa (masalan, noto‘g‘ri bo‘shliq/indentatsiya, `:` belgisidan keyin bo‘shliq yo‘qligi yoki `on:` qismi tushib qolgani), GitHub faylni yaroqsiz deb hisoblaydi va ro‘yxatda ko‘rsatmaydi:

```yaml
name: CI Tests

on:
  pull_request:
    branches: ["master"]
  push:
    branches: ["master"]
  workflow_dispatch:

jobs:
  Backend (pytest):
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "backend test"

  Frontend (Jest):
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "frontend test"

```

*Verification:* Faylda tab o‘rniga probellar ishlatilgan, `name:` va `on:` bloklari to‘g‘ri yozilgan va `master` branch'ga push qilingan.


3. **:** GitHub -.
Actions tab & Settings" title="Workflow o‘chirilmaganini va Actions ruxsatlarini tekshiring">

* **Actions** tabiga kirib, **All workflows** yoki chap ro‘yxatda eski nom bilan (masalan, `CI Tests` yoki `test.yml`) turgan-turmaganini qarang. Agar workflow `Disabled` holatga o‘tgan bo‘lsa, uni yoqing (`Enable workflow`).
* **Settings -> Actions -> General** bo‘limida **Actions permissions** yoqilganligini tekshiring.
*Verification:* **Actions** tabida workflow ko‘rinadi va `Run workflow` (agar `workflow_dispatch:` qo‘shilgan bo‘lsa) yoki push/PR orqali yangi run boshlanadi.
Agar `.github/workflows/test.yml` faqat boshqa branch'da (masalan, `ci-setup` yoki feature branch'da) bo‘lsa-yu, `master` branch'da hali yo‘q bo‘lsa, uni `master` ga qo‘shish (PR yoki merge orqali) eng to‘g‘ri va toza yechimdir — chunki `master` branch protection qoidasi aynan `master` dagi `test.yml` check'lariga tayanadi.

1. **test.yml turgan branch'ni tekshiring va master ga merge qiling (yoki PR oching):** Lokal repozitoriya.
```bash
git status
git branch -a

```

Agar `test.yml` ni `master` ga to‘g‘ridan-to‘g‘ri yoki PR orqali o‘tkazmoqchi bo‘lsangiz:

```bash
git checkout master
git pull origin master
git merge <boshqa-branch-nomi>
git push origin master

```

*Verification:* `master` branch'da `.github/workflows/test.yml` fayli ko‘rinadi (`git ls-files .github/workflows/test.yml` natija qaytaradi).


2. **:** GitHub -.
Actions tab" title="`master` ga tushgach, workflow kamida bir marta ishlashini kuting">
`master` ga merge/push qilinganda (`on: push: branches: ["master"]` yoqilgan bo‘lsa) yoki **Actions** tabidan **Run workflow** bosilganda `Backend (pytest)` va `Frontend (Jest)` job'lari ishga tushadi.
*Verification:* **Actions** tabida `master` branch bo‘yicha run boshlanadi va `Backend (pytest)` hamda `Frontend (Jest)` nomli job'lar ko‘rinadi.


3. **:** GitHub -.
Settings -> Rules / Branches" title="Branch protection sozlamasida status check'larni tanlang">
`master` branch protection qoidasiga kirib, **Require status checks to pass before merging** bo‘limidan **`Backend (pytest)`** va **`Frontend (Jest)`** ni belgilang, **Require branches to be up to date** va kamida **1 reviewer** talabini yoqib, saqlang.
*Verification:* Qoida saqlanadi va `master` ga ochilgan yangi PR'larda shu ikki status check talab qilinadi.

Agar `.github/workflows/test.yml` faqat boshqa branch'da (masalan, `ci-setup` yoki feature branch'da) bo‘lsa-yu, `master` branch'da hali yo‘q bo‘lsa, uni `master` ga qo‘shish (PR yoki merge orqali) eng to‘g‘ri va toza yechimdir — chunki `master` branch protection qoidasi aynan `master` dagi `test.yml` check'lariga tayanadi.

1. **test.yml turgan branch'ni tekshiring va master ga merge qiling (yoki PR oching):** Lokal repozitoriya.
```bash
git status
git branch -a

```

Agar `test.yml` ni `master` ga to‘g‘ridan-to‘g‘ri yoki PR orqali o‘tkazmoqchi bo‘lsangiz:

```bash
git checkout master
git pull origin master
git merge <boshqa-branch-nomi>
git push origin master

```

*Verification:* `master` branch'da `.github/workflows/test.yml` fayli ko‘rinadi (`git ls-files .github/workflows/test.yml` natija qaytaradi).


2. **:** GitHub -.
Actions tab" title="`master` ga tushgach, workflow kamida bir marta ishlashini kuting">
`master` ga merge/push qilinganda (`on: push: branches: ["master"]` yoqilgan bo‘lsa) yoki **Actions** tabidan **Run workflow** bosilganda `Backend (pytest)` va `Frontend (Jest)` job'lari ishga tushadi.
*Verification:* **Actions** tabida `master` branch bo‘yicha run boshlanadi va `Backend (pytest)` hamda `Frontend (Jest)` nomli job'lar ko‘rinadi.


3. **:** GitHub -.
Settings -> Rules / Branches" title="Branch protection sozlamasida status check'larni tanlang">
`master` branch protection qoidasiga kirib, **Require status checks to pass before merging** bo‘limidan **`Backend (pytest)`** va **`Frontend (Jest)`** ni belgilang, **Require branches to be up to date** va kamida **1 reviewer** talabini yoqib, saqlang.
*Verification:* Qoida saqlanadi va `master` ga ochilgan yangi PR'larda shu ikki status check talab qilinadi.

`test.yml` faylini `master` branch'ga merge qilayotganda konflikt chiqsa, ikkala branch'da ham `.github/workflows/test.yml` o‘zgarganini bildiradi. Konfliktni lokalda yoki GitHub PR sahifasida hal qilib, kerakli `Backend (pytest)` va `Frontend (Jest)` job nomlarini saqlab qolish kerak.

### 1. Lokal terminalda konfliktni hal qilish

1. **Konflikt qaysi faylda ekanini ko‘ring:**
```bash
git status

```


`both modified: .github/workflows/test.yml` ko‘rinadi.
2. **Fayl ichidagi konflikt belgilarini (`<<<<<<<`, `=======`, `>>>>>>>`) tahrirlang:**
`.github/workflows/test.yml` faylini ochib, qaysi versiyani qoldirishni tanlang (yoki ikkalasini birlashtiring):
* Agar feature branch'dagi yangi `test.yml` to‘liq to‘g‘ri bo‘lsa, to‘g‘ridan-to‘g‘ri o‘sha branch versiyasini olish mumkin:
```bash
git checkout --theirs .github/workflows/test.yml

```


*(Eslatma: agar `master` da turib `git merge <feature-branch>` qilgan bo‘lsangiz, `--theirs` `<feature-branch>` versiyasini oladi; agar `<feature-branch>` da turib `git merge master` qilgan bo‘lsangiz, `--ours` `<feature-branch>` versiyasini oladi.)*
* Fayl ichida `<<<<<<<`, `=======`, `>>>>>>>` belgilari qolmaganini, job nomlari aniq **`Backend (pytest)`** va **`Frontend (Jest)`** ekanini tekshiring:
```bash
grep -nE "<<<<<<<|=======|>>>>>>>|Backend \(pytest\)|Frontend \(Jest\)" .github/workflows/test.yml

```




3. **Konfliktni yakunlang va push qiling:**
```bash
git add .github/workflows/test.yml
git commit -m "Resolve merge conflict in test.yml"
git push origin master

```



---

### 2. GitHub Pull Request sahifasida hal qilish

Agar konfliktni GitHub PR ichida ko‘rayotgan bo‘lsangiz:

1. PR pastidagi **Resolve conflicts** tugmasini bosing.
2. Muharrirda `<<<<<<<`, `=======`, `>>>>>>>` markerlarini o‘chirib, kerakli YAML blokini qoldiring (job `name:` maydonlari **`Backend (pytest)`** va **`Frontend (Jest)`** bo‘lsin).
3. Yuqori o‘ng burchakdagi **Mark as resolved** -> **Commit merge** tugmasini bosing.
