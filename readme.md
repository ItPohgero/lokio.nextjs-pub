# lokio.nextjs

> Code generation templates for Next.js projects using [lokio.dev](https://lokio.dev)

A collection of opinionated scaffolding templates that help you generate consistent, production-ready boilerplate for Next.js applications — including screens, hooks, context providers, and API call layers.

---

## Templates

### `Screen`

Generates a complete screen module with three files:

| File | Output Path |
|------|-------------|
| `main.tsx` | `src/screens/<name>/<feature>/main.tsx` |
| `hooks/useMain.tsx` | `src/screens/<name>/<feature>/hooks/useMain.tsx` |
| `context.tsx` | `src/screens/<name>/<feature>/context.tsx` |

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Screen name (e.g., `user`, `product`) |
| `feature` | string | Feature variant (e.g., `main`, `detail`) |

**Example:**

```bash
lokio generate Screen --name user --feature detail
```

**Output structure:**

```
src/screens/user/detail/
├── main.tsx          # Screen component with context provider
├── context.tsx       # Context definition and useContextState hook
└── hooks/
    └── useMain.tsx   # Custom hook for screen logic
```

---

### `call`

Generates an API call layer using [TanStack Query](https://tanstack.com/query) and [Zod](https://zod.dev) for type-safe request/response schemas.

| File | Output Path |
|------|-------------|
| `call-<func>.ts` | `src/services/call/<feature>/<name>/call-<func>.ts` |
| `schema-<func>.ts` | `src/services/call/<feature>/<name>/schema/schema-<func>.ts` |

**Parameters:**

| Name | Type | Options | Description |
|------|------|---------|-------------|
| `feature` | options | `auth`, `sharingsession`, `wallet`, `organization`, `users`, `enterprise` | Target feature domain |
| `name` | string | — | Domain name (e.g., `login`, `profile`) |
| `func` | string | — | Function name (e.g., `create`, `update`, `options`) |
| `method` | options | `query`, `mutation` | React Query method to use |

**Example:**

```bash
lokio generate call --feature auth --name login --func create --method mutation
```

**Output structure:**

```
src/services/call/auth/login/
├── call-create.ts          # useMutation / useQuery hook
└── schema/
    └── schema-create.ts    # Zod request & response schemas
```

---

## Generated Code

### Screen (`main.tsx`)

```tsx
'use client';

import { ContextDataType } from "./context";
import { useMain } from "./hooks/useMain";

export const UserDetailScreen = () => {
  const ctx = useMain();
  return (
    <ContextDataType.Provider value={ctx}>
      <h1>User Screen</h1>
      {/* Add your UI here */}
    </ContextDataType.Provider>
  );
};
```

### API Call (`call-create.ts`) — mutation

```ts
import { useMutation } from "@tanstack/react-query";
import type { AxiosError } from "axios";
import { api } from "@/lib/axios/interceptor";
import type { RequestSchemaType, ResponseSchemaType } from "./schema/schema-create";

export const CallAuthLoginCreateMutationKey = "auth-create";

const CallAuthLoginCreate = () => {
  return useMutation<ResponseSchemaType, AxiosError, RequestSchemaType>({
    mutationKey: [CallAuthLoginCreateMutationKey],
    mutationFn: async (props) => {
      const response = await api.post(`/login/create?_req=${CallAuthLoginCreateMutationKey}`, props);
      return response.data?.results as ResponseSchemaType;
    },
    retry: 1,
  });
};

export default CallAuthLoginCreate;
```

### Zod Schema (`schema-create.ts`)

```ts
import { z } from "zod";

export const RequestSchema = z.object({});
export type RequestSchemaType = z.infer<typeof RequestSchema>;

export const ResponseSchema = z.object({});
export type ResponseSchemaType = z.infer<typeof ResponseSchema>;
```

---

## Tech Stack

The generated code is designed to work with the following stack:

- **Framework:** [Next.js](https://nextjs.org) (App Router, `'use client'`)
- **Data Fetching:** [TanStack Query](https://tanstack.com/query) (`useQuery` / `useMutation`)
- **HTTP Client:** [Axios](https://axios-http.com) via `@/lib/axios/interceptor`
- **Validation:** [Zod](https://zod.dev)
- **State:** React Context API

---

## Prerequisites

- [lokio CLI](https://lokio.dev) installed
- A Next.js project configured with the dependencies above

---

## Usage

1. Clone or copy the `lokio/` folder into your Next.js project root.
2. Run lokio from your project root:

```bash
lokio generate <TemplateName> [options]
```

3. Follow the interactive prompts or pass parameters directly via flags.

---

## License

MIT
