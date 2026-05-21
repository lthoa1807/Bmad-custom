# Quy trinh tao custom module BMAD

Tai lieu nay ghi lai cach tao mot module moi theo luong da dung cho `ba-assistant`.

## 1. Chon thong tin module

Xac dinh truoc:

- `code`: ma ngan, duy nhat, dung khi cai bang `--modules`, vi du `ba-assistant`
- `name`: ten hien thi trong installer, vi du `BA Assistant`
- `description`: mo ta ngan ve gia tri module
- `version`: phien ban module, vi du `0.1.0`
- cac bien cau hinh can hoi khi install, vi du thu muc artifact, domain, delivery model

Dat module local trong:

```text
custom-modules/<module-slug>/
```

Vi du:

```text
custom-modules/ba-assistant/
```

## 2. Tao cau truc thu muc

Toi thieu nen co:

```text
custom-modules/<module-slug>/
├── module.yaml
├── module-help.csv
├── README.md
├── bmad-agent-<name>/
│   └── SKILL.md
├── bmad-<workflow-1>/
│   ├── SKILL.md
│   ├── workflow.md
│   └── steps/
│       └── step-01-*.md
└── bmad-<workflow-2>/
    ├── SKILL.md
    ├── workflow.md
    └── steps/
        └── step-01-*.md
```

Agent va workflow deu la skill rieng, moi skill nam trong mot thu muc rieng va co `SKILL.md`.

## 3. Viet `module.yaml`

`module.yaml` khai bao metadata, cau hoi install, thu muc can tao, agent va ghi chu sau cai dat.

Mau rut gon:

```yaml
code: mymodule
name: "My Custom Module"
description: "Short module description"
version: "0.1.0"
default_selected: false

my_artifacts:
  prompt: "Where should module artifacts be stored?"
  default: "docs/my-module"
  result: "{project-root}/{value}"

directories:
  - "{my_artifacts}"

agents:
  - code: bmad-agent-my-module
    name: Alex
    title: My Module Consultant
    icon: "MOD"
    team: my-team
    description: "Short agent description."

post-install-notes: |
  My Custom Module installed.
  Start with bmad-help, then run the first workflow.
```

Neu can cau hoi dang single-select, dung mau nhu module ERP:

```yaml
delivery_model:
  prompt: "What delivery model best describes the work?"
  scope: user
  default: "implementation"
  result: "{value}"
  single-select:
    - value: "implementation"
      label: "New implementation"
    - value: "optimization"
      label: "Process optimization"
```

## 4. Viet agent skill

Moi `SKILL.md` can co frontmatter hop le:

```markdown
---
name: bmad-agent-my-module
---

# My Module Consultant

## Role

You are Alex, a consultant for this module domain.

## Menu

- `WF` - Run `skill:bmad-my-workflow` for the main workflow.

## Execution

If the user selects a menu code, invoke the matching skill. If context is missing, ask the minimum questions needed to proceed.
```

Dat ten `name` trung voi ten thu muc skill de validator va installer xu ly on dinh.

## 5. Viet workflow skills

Moi workflow nen co:

- `SKILL.md`: diem vao cho agent, mo ta khi nao dung workflow
- `workflow.md`: cac buoc tong quan va ket qua dau ra
- `steps/*.md`: tung buoc chi tiet de agent thuc thi

Ten workflow nen co tien to `bmad-`, vi du:

```text
bmad-ba-discovery
bmad-ba-fit-gap
bmad-ba-requirements
```

## 6. Viet `module-help.csv`

File nay giup `bmad-help` hien menu va workflow. Header dung nhu sau:

```csv
module,skill,display-name,menu-code,description,action,args,phase,preceded-by,followed-by,required,output-location,outputs
```

Mau:

```csv
module,skill,display-name,menu-code,description,action,args,phase,preceded-by,followed-by,required,output-location,outputs
My Custom Module,_meta,,,,,,,,,false,https://docs.bmad-method.org/llms.txt,
My Custom Module,bmad-agent-my-module,My Consultant,MC,Consult on the module domain.,write,,anytime,,,false,my_artifacts,analysis notes
My Custom Module,bmad-my-workflow,My Workflow,WF,Run the main module workflow.,,,1-discovery,,,true,my_artifacts,my workflow output
```

`output-location` nen tro den bien da khai bao trong `module.yaml`, vi du `my_artifacts`.

## 7. Viet README cho module

README cua module nen co:

- module nay dung de lam gi
- danh sach agent/workflow
- lenh install local
- flow de xuat sau khi install

Vi du lenh install khi module nam trong `custom-modules/`:

```bash
npm run install:bmad -- --modules mymodule --tools claude-code --yes
```

Duong custom-source van dung duoc khi can tro truc tiep vao thu muc module:

```bash
npm run install:bmad -- --custom-source ./custom-modules/<module-slug> --tools claude-code --yes
```

Tren Windows, duong dan tuong doi nhu `./custom-modules/<module-slug>` thuong on dinh hon duong dan tuyet doi khi smoke test local.

## 8. Kiem tra module

Validate tung skill trong module:

```bash
node tools/validate-skills.js --json custom-modules/<module-slug>/bmad-agent-my-module
node tools/validate-skills.js --json custom-modules/<module-slug>/bmad-my-workflow
```

Neu module co nhieu skill, chay lan luot cho tung thu muc skill.

Kiem tra markdown:

```bash
npm run lint:md
```

Smoke test custom-source:

```bash
node tools/installer/bmad-cli.js install --directory <temp-dir> --custom-source ./custom-modules/<module-slug> --tools claude-code --yes
```

Smoke test qua picker/local module discovery:

```bash
node tools/installer/bmad-cli.js install --directory <temp-dir> --modules mymodule --tools claude-code --yes
```

## 9. Cach module hien trong installer picker

Voi thay doi installer hien tai, cac module nam duoi `custom-modules/` duoc doc tu `module.yaml` va hien trong danh sach module chinh voi nhan custom:

```text
My Custom Module (custom module)
```

Khi cai bang `--modules <code>`, installer se resolve source tu:

```text
custom-modules/<module-slug>/
```

Vi vay de tao module moi co the chon trong picker, chi can dat dung cau truc trong `custom-modules/` va khai bao `code` duy nhat trong `module.yaml`.

## 10. Checklist nhanh

- Tao `custom-modules/<module-slug>/`
- Them `module.yaml` voi `code`, `name`, `description`, `version`, `directories`, `agents`
- Them agent skill `bmad-agent-*/SKILL.md`
- Them workflow skill `bmad-*/SKILL.md`, `workflow.md`, `steps/*.md`
- Them `module-help.csv`
- Them README module
- Validate tung skill bang `node tools/validate-skills.js --json ...`
- Chay `npm run lint:md`
- Smoke test bang `--custom-source ./custom-modules/<module-slug>`
- Smoke test bang `--modules <code>` de dam bao module hien/resolve nhu local custom module
