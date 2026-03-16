# Rails Skills for Cursor

Bộ skills giúp AI tạo API endpoint, Form Object, Service Object và viết RSpec theo conventions phổ biến trong ứng dụng Rails.

## Cài đặt

### Option 1: Dùng trực tiếp trong project (Cursor)

Copy thư mục `.cursor/skills` vào project của bạn:

```bash
git clone https://github.com/YOUR_ORG/rails-skills.git
cp -r rails-skills/.cursor/skills .cursor/
```

### Option 2: Skill Installer (Codex)

```bash
scripts/install-skill-from-github.py --repo YOUR_ORG/rails-skills \
  --path .cursor/skills/create-api-endpoint \
  --path .cursor/skills/create-form-object \
  --path .cursor/skills/create-service-object \
  --path .cursor/skills/write-rspec-tests
```

## Skills

| Skill | Mô tả |
|-------|-------|
| **create-api-endpoint** | Tạo API v1 endpoint với controller, serializer, policy, routes |
| **create-form-object** | Tạo Form Object cho form phức tạp, multi-model, validation |
| **create-service-object** | Tạo Service Object cho business logic, orchestration |
| **write-rspec-tests** | Viết RSpec cho models, forms, services, policies, request specs |

## Yêu cầu

Skills này được thiết kế cho dự án Rails sử dụng:
- Pundit (authorization)
- ActiveModelSerializers
- FactoryBot, RSpec
- Form Objects (BaseForm pattern)
- Service Objects với `Service` concern
