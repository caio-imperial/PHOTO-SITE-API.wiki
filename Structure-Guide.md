# Structure Guide

```bash
src/
├── modules/
│   └── user/
│       ├── user.module.ts
│       ├── application/
│       │   ├── dto/
│       │   │   ├── userCreate.dto.ts
│       │   │   ├── userUpdate.dto.ts
│       │   │   └── userDelete.dto.ts
│       │   ├── userCreate.useCase.ts
│       │   └── user.service.ts
│       ├── domain/
│       │   ├── user.schema.ts
│       │   └── user.repository.ts
│       └── infrastructure/
│           ├── user.constroller.ts
│           ├── presentations/
│           │   └── userPublic.presentation.ts
│           └── mongoDb/
│               └── user.repository.ts
├── app.module.ts
├── main.ts
└── ...
```