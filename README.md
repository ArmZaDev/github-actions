# GitHub Actions CI/CD

Repository นี้เก็บตัวอย่าง GitHub Actions Workflow สำหรับการทำ CI/CD 
เช่น Build, Test และ Deploy แอปพลิเคชันอัตโนมัติ

## Features
- 🛠️ Build: Compile หรือ build project อัตโนมัติ
- ✅ Test: รัน unit test / integration test
- 🚀 Deploy: ส่งแอปขึ้น server หรือ cloud
- ⚡ Workflow สามารถใช้ซ้ำและแก้ไขได้ง่าย

## Getting Started

1. Clone repository:
   ```bash
   git clone https://github.com/<username>/github-actions.git


#### e. Example Workflow
คุณสามารถใส่ตัวอย่าง workflow ที่เราเขียนไว้แบบสั้น ๆ

```markdown
```yaml
name: Simple CI/CD Demo
on:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "🛠️ Building the project..."

