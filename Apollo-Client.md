Apollo Client
===

- [Apollo Client란?](#Apollo-Client란?)
- [Apollo Boost로 쉽게 시작하기](#Apollo-Boost로-쉽게-시작하기)
- [graphql query 작성하기](#graphql-query-작성하기)
- [데이터 화면에 띄우기](#데이터-화면에-띄우기)
- [Apollo Cache](#Apollo-Cache)

Apollo Client란?
---
apollo client는 javascript app의 상태관리를 위한 라이브러리이다. 기존 redux보다 훨씬 간편하고 서버에서 데이터를 가져오기 쉽고 간편하다. redux에서는 가져올때마다 해당 서버의 url이 필요지만 서버가 graphql로 만들어졌다면 한번의 url작성으로 graphql에 쉽게 query를 작성할 수 있다.

Apollo Boost로 쉽게 시작하기
---
apollo client는 cache, http등 기본적으로 설정해야하는 것들이 존재한다. 하지만 apollo boost를 이용해 쉽게 사용할 수 있다.

```bash
yarn add apollo-boost
```
apolloClient.js 파일을 만들어서 기본 설정을 해준다.

```javascript
import ApolloClient from 'apollo-boost';

export const client = new ApolloClient({
  uri: 'http://seoul-smart-api.herokuapp.com',
});
```

App.js 파일에서 상태관리를 위한 provider로 감싸준다. provider를 쉽게 만들기 위해 apollo/react-hook을 사용한다.

```bash
yarn add @apollo/react-hooks
```

```javascript
...
import { ApolloProvider } from '@apollo/react-hooks';
import client from './apolloClient.js';

export default function App(props) {
    ...
    return (
        <ApolloProvider client={client} >
            <View />
        </ApolloProvider>
    );
}
```
이러면 App이 포함하는 컴포넌트들에서 apollo를 통해 가져온 데이터들을 사용할 수 있다. 그렇다면 어떻게 데이터를 가져와야할까?

graphql query 작성하기
---
```bash
yarn add graphql-tag
```
graphql에 query를 작성할 수 있게 해주는 모듈이다. query들을 한 곳에 모아두기 위해서 query 폴더를 생성한다. 폴더안에 index.js 파일을 만들어준다. 예시로 장소목록을 불러오는 쿼리를 작성해보겠다.

```javascript
import gql from 'graphql-tag';

const GET_PLACES = gql`
query getPlaces($page:Int) {
  getPlaces(page: $page) {
    id
    name
  }
}
`;

export {
    GET_PLACES
};
```

위와같이 `gql`뒤에 ~아래에 있는 \` 안에 query문을 작성해준다. 만약 쿼리문에 input값이 들어가는 경우 위에 해당 query문을 다시 함수로 만들어주고 input받을 값의 스키마를 정해준다. 이때 변수로 사용될 이름 앞에 $를 붙여준다.

mutation도 이어서 작성해보자.

```javascript
import gql from 'graphql-tag';

...
const SIGN_UP = gql`
mutation createUser($token: String!, $name: String!) {
    createUser(token: $token, name: $name) {
        id
        name
        achievement
        activityLog
    }
}
`
export {
    GET_PLACES,
    SIGN_UP
}
```

데이터 화면에 띄우기
---
작성한 query문을 실제로 component에서 사용하기 위해서 react hook을 이용한다. ~~꼭 그래야하는 건 아니지만 우리는 hook을 이용한다~~ 이제 서버에서 가져온 데이터가 사용될 컴포넌트에서 작업을 시작한다. 장소 목록을 보여줘야하는 컴포넌트이고 목록에서 띄울 아이템 컴포넌트가 있다고 가정하자.

```jsx
...
import { useQuery } from '@apollo/react-hooks';
import PlaceItem from './PlaceItem';
import { GET_PLACES } from './../query';

export default function PlaceList(){
    const { loading, error, data } = useQuery(
        GET_PLACES,
        { variables: { page: 1 } }
    );
    
    if(loading) return <View>Loading...</View>;
    if(error) return <View>Error...</View>;
    
    const placeList = data.getPlaces.map(({id, name}) => <PlaceItem key={id} name={name} />)
    return (
        <View>
            {placeList}
        </View>
    );
}
```

useQuery를 이용해 loading, error, data를 가져온다. data에 해당 resolver이름으로 저장된 정보가 반환되는데 장소는 배열이기 때문에 map함수를 이용해 각각을 리스트에 표시했다.

mutation도 hook을 이용해서 사용할 수 있다. `useMutation`은 `useQuery`와 다르게 mutation query를 보낼 수 있는 함수를 반환한다.

```jsx
...
import { useState } from 'react';
import { useMutation } from '@apollo/react-hooks';
import { SIGN_UP } from './../query';

export default function SignUp(){
    const [signUp, { loading, error, data }] = useMutation(SIGN_UP);
    const [token, setToken] = useState();
    const [name, setName] = useState();
    
    return (
        <View>
            <TextInput value={token} onChangeText={(text) => setToken(text)}></TextInput>
            <TextInput value={name} onChangeText={(text) => setName(text)}></TextInput>
            <TouchableOpacity onClick={() => singUp({ variables: { token, name } })} >
                <Text>버튼</Text>
            </TouchableOpacity>
        </View>
    );
}
```
react hook을 이용해 state를 생성하고 input창에서 입력받은 데이터를 state에 넣고 useMutaion으로 만든 signUp 함수에 넣으면 해당 결과가 loading, error, data에 들어오게 된다.

Apollo Cache
---
apollo의 가장 큰 장점은 redux를 대체해 client의 상태를 관리할 수 있다는 점이다. apollo는 cache 메모리를 이용해 한번 서버에서 받아온 데이터도 저장해두고 다시 요청을 할 때는 cache를 한번 확인한 후에 서버와 통신하기 때문에 요청을 줄일 수 있다. 로컬에서도 cache 메모리를 이용할 수 있는데 이 방법을 알아보겠다.

`apolloClient.js`와 같은 곳에 `clientState.js` 파일을 만들어준다. 이 파일에서는 default, schema, resolver를 작성해 줄 것이다.

apolloClient.js
```javacript
import ApolloClient from "apollo-boost";
import clientState from "./clientState";

const client = new ApolloClient({
  uri: "http://seoul-smart-api.herokuapp.com",
  clientState
});

export default client;
```

graphql 서버를 만들때처럼 동일하게 만들어주면 된다. 앱 내에서 편집하던 활동들의 상태를 관리해보도록 하겠다.


clientState.js
```javascript
import { EDIT_FRAGMENT } from "./fragments";

const defaults = {
    edits: [{
        __typename: 'Edit',
        editing: false,
        id: 'new',
        name: '활동이름',
        total: 3,
        date: '2019-09-22',
        startTime: '02:00',
        endTime: '03:00',
        placeId: '장소id',
        room: '지대',
        content: '내용',
        type: 'mentoring'
    }]
};
const typeDefs = [`
      schema {
          query: Query,
          mutation: Mutation,
      }
      type Query {
          edits: [Edit]!
          edits(id: String!): Edit!
      }
      type Mutation {
          modifyEdit(id: String!): Edit!
      }
      type Edit {
          editing: Boolean!
          id: String
          name: String
          total: Int
          date: String
          startTime: String
          endTime: String
          placeId: String
          room: String
          content: String
          type: String
      }
`];
const resolvers = {
  Query: {
    edits: (_, variables, { cache }) => {
      const id = cache.config.dataIdFromObject({ __typename: "Edit" });
      return cache.readFragment({ frament: EDIT_FRAGMENT, id });
    }
  },
  Mutation: {
      modifyEdit: (_), variables, { cache }) => {
          const editQuery = cache.readQuery({query: GET_EDITS});
          const {name, total, date} = variables;
          const modifiedEdit = {
              __typename: 'Edit',
              name, total, date,
              ...
          }
          cache.writeData({
              data: {
                  edits: [modifedEdit, ...edits]
              }
          });
          return modifedEdit;
      }
      
  }
};

export default {
  defaults,
  typeDefs,
  resolvers
};
```
resolver부분만 차이가 많이 나는데 기존 서버는 mongodb에서 데이터를 가져왔다면 여긴 cache에서 가져와야한다. 가져오는 방식은 cache.dataIdFromObject를 이용하는 것이다. 안에 query문을 넣어야 하는데 자주 사용되기 때문에 fragment로 만들어서 저장을 해둔다.

fragment.js
```javascript
import gql from "graphql-tag";

export default EDIT_FRAGMENT = gql`
  fragment EditPars on Edit {
      editing
      id
      name
      total
      date
      startTime
      endTime
      placeId
      room
      content
      type
  }
`;
```
이렇게 clientState가 완성되었다. 이제 원하는 컴포넌트에서 데이터를 가져올 수 있다. 해당 컴포넌트 폴더에 `queries.js`파일을 만들어준다.
queries.js
```javascript
import gql from "graphql-tag";

export const GET_EDIT = gql`
  {
    edit @client {
      editing
      title
      content
    }
  }
`;
```
쿼리문 옆에 @client를 붙여주는 것을 제외하고 기존과 같다.