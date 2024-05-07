
<br/><br/>
# 😖 API 😖

<br/>
      

🔗  [백엔드 스웨거 문서](https://rolling-api.vercel.app/docs/)        


🔗  [API 명세](https://codeit.notion.site/API-d9eecacf2dbd4f268baf33cd11190a78)

<br/>
<br/>
<br/>

## apis/api.js
<br/>

axiosInstance 를 통해 매번 반복되는 값을 넣어주었습니다! (baseURL, header)
그리고 request와 fetcher를 정의해주었습니다

```
import axios from "axios"

const TEAM_ID = "6-3"
const BASE_URL = `https://rolling-api.vercel.app/${TEAM_ID}`

export const axiosInstance = axios.create({
  baseURL: BASE_URL,
  header: { "Content-Type": "application/json" },
})

export const request = (config) => {
  const client = axiosInstance
  return client(config)
}

const fetcher = async (config) =>
  await request({ ...config })
    .then((response) => response)
    .catch((error) => {
      throw error
    })

export default fetcher

```






## hooks/useRequest.js
<br/>

useRequest 훅에서는 
request라는 함수에 config를 넣어 api 호출을 실행해주고,
요청이 성공할시 data 속성이 담긴 객체 반환해주고, 실패할시 error 속성이 담긴 객체를 반환해줍니다

config에는 url, method, params(limit, offset, searchQuery ... ), data 등이 들어갈 수 있습니다!!


```
import { useCallback } from "react"
import fetcher from "../apis/axiosInstance"

const useRequest = () => {
  const request = useCallback(async (config) => {
    try {
      const responseData = await fetcher(config)
      return { data: responseData.data }
    } catch (error) {
      return { error: error }
    }
  }, [])

  return request
}

export default useRequest

```

<br/>
<br/>
<br/>

***

<br/>
<br/>
<br/>

## 사용예시
<br/>

```
 const request = useRequest()

 const getReactions = async () => {
    const { data, error } = await request({
      url: `recipients/${id}/reactions/`,
      method: "get",
      params: { limit: REACTIONS_LIMIT, offset: offset },
    })

    if (data) setReactions(data)
    else if (error) console.log("오류로 리액션을 불러오는데에 실패하였습니다.")
  }
```

처럼 데이터를 받아오는데 사용할 수도 있고


```
  const request = useRequest()

  const createReaction = async (emoji) => {
    const { error } = await request({
      url: `recipients/${id}/reactions/`,
      method: "post",
      data: { emoji: emoji, type: "increase" },
    })

    if (error) {
      console.log("오류로 이모지 등록에 실패하였습니다.")
    } else {
      await getTopReactions()
      await getReactions()
    }
  }
```

처럼 데이터를 생성하는데 사용할 수도 있습니다.



<br/>
<br/>
<br/>
<br/>
<br/>
<br/>


생성이나 수정시에는 스웨거나 API명세 참고하셔서 읽어보시고 필요한 config들 추가하셔서 쓰시면 됩니다🫡

<br/>
<br/>

