# 목적
Fetch api를 커스텀하고 서버사이드에서의 사용과 클라이언트의 사용이 분리됨에 따라 적절한 가이드를 제공하고자 함.

# 설명
## Fecth API를 클래스로 래핑하여 사용
NextJS에서 axios 등의 서드파티 라이브러리를 사용하면 캐싱 정책 등을 따로 적용해야 하는 수고가 있다.

때문에 NextJS 공식 문서에서도 이를 권장하지 않고, 기존 fetch를 확장한 형태를 사용하기 때문에 fetch를 사용하는 것이 좋다.

```ts
import { Environment } from '@/config/environment'

class FetchAPI {
  private baseURL: string
  private headers: { [key: string]: string }

  private static instance: FetchAPI

  private constructor() {
    this.baseURL = Environment.apiAddress() ?? ''
    this.headers = {
      'Content-Type': 'application/json',
    }
  }

  public static getInstance(): FetchAPI {
    if (!FetchAPI.instance) {
      FetchAPI.instance = new FetchAPI()
    }
    return FetchAPI.instance
  }

  public setBaseURL(url: string): void {
    this.baseURL = url
  }

  public setDefaultHeader(key: string, value: string): void {
    this.headers[key] = value
  }

  public async get(
    endpoint: string,
    nextInit: { [key: string]: string | object },
    customHeaders: { [key: string]: string } = {},
  ): Promise<any> {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'GET',
      headers: { ...this.headers, ...customHeaders },
      ...nextInit,
    })
    return response
  }

  public async post(
    endpoint: string,
    body: any,
    nextInit: { [key: string]: string | object },
    customHeaders: { [key: string]: string } = {},
  ): Promise<any> {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'POST',
      headers: { ...this.headers, ...customHeaders },
      body: JSON.stringify(body),
      ...nextInit,
    })
    return response
  }

  public async put(
    endpoint: string,
    body: any,
    nextInit: { [key: string]: string | object },
    customHeaders: { [key: string]: string } = {},
  ): Promise<any> {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'PUT',
      headers: { ...this.headers, ...customHeaders },
      body: JSON.stringify(body),
      ...nextInit,
    })
    return response
  }

  public async delete(
    endpoint: string,
    nextInit: { [key: string]: string | object },
    customHeaders: { [key: string]: string } = {},
  ): Promise<any> {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      method: 'DELETE',
      headers: { ...this.headers, ...customHeaders },
      ...nextInit,
    })
    return response
  }
}

export default FetchAPI
```

## context 제공
해당 클래스를 전역에서 관리하기 위해 Context를 전역에 wrapper로 감싸 제공한다.
```ts
// FetchContext.tsx
'use client'

import React, { ReactNode, createContext, useContext, useMemo } from 'react'
import FetchAPI from '@/lib/fetchAPI'

const FetchContext = createContext<{ api: FetchAPI }>({ api: {} as FetchAPI })

export const FetchProvider = ({ children }: { children: ReactNode }) => {
  const api = FetchAPI.getInstance()

  const contextValue = useMemo(() => ({ api }), [api])

  return (
    <FetchContext.Provider value={contextValue}>
      {children}
    </FetchContext.Provider>
  )
}

export const useApiClient = () => {
  const context = useContext(FetchContext)
  if (!context) {
    throw new Error('useApiClient must be used within a FetchProvider')
  }
  return context
}
```

```ts
// layout.tsx
export default function RootLayout({
  children,
  authModal,
}: {
  children: React.ReactNode
  authModal: React.ReactNode
}) {
  return (
    <html lang="ko">
      <Head>
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      </Head>
      <body>
        <FetchProvider>
          <TanstackQueryContext>
            <MSWWrapper>
              <ThemeProviderContext>
                <Suspense>
                  <div className="centered-content">
                    <Header isLogin={false} />
                    {children}
                    {authModal}
                  </div>
                </Suspense>
              </ThemeProviderContext>
            </MSWWrapper>
          </TanstackQueryContext>
        </FetchProvider>
      </body>
    </html>
  )
}
```

## 함수 정의
각 요청에 대한 함수를 사전에 정의한다. 필요시 직접 fetch를 사용해도 무관. (논의 필요)

각 내용을 `src/services/` 이하에 만들어 사용한다.
```ts
// 예시 test.ts
import ApiEndPoint from '@/config/apiEndPoint'
import FetchAPI from '@/lib/fetchAPI'

const getTest = async () => {
  const api = FetchAPI.getInstance()
  const response = await api.get(
    ApiEndPoint.test(),
    {next: {revalidate:10}},
    { Authorization: 'Bearer ' },
  )
  return response
}

export { getTest }
```

## 컴포넌트에서 사용 예
- 클라이언트 사이드
```ts
'use client'

import React, { useEffect } from 'react'
import { getTest } from '@/services/test/test'

export default function TestBlock() {
  useEffect(() => {
    async function fetchData() {
      const data = await getTest()
      console.log(await data.json())
    }
    fetchData()
  }, [])

  return <div>{'index '}</div>
}
```

- 서버 사이드
서버 사이드에서는 context를 불러올 수 없기 때문에 class를 직접 불러와 static 메서드를 활용한다.
```ts
import React from 'react'
import { getTest } from '@/services/test/test'

async function getTestValue() {
  const res = await getTest()
  const data = await res.json()
  return data
}

export default async function TestBlock() {
  const data = await getTestValue()
  console.log(data.message)

  return <div>{'index '}</div>
}
```
