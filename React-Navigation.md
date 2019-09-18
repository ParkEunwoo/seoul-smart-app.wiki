# 리액트 네비게이션
## 설치
1. `expo init` 으로 만든 폴더로 들어간다.
2. 터미널에서
`expo install react-native-gesture-handler react-native-reanimated`
   명령어를 통해 react-navigation을 설치합니다.

3. react-navigation은 tab navigation을 기본적으로 스크린 하단에 만들도록 되어있습니다. 저희는 와이어프레임처럼 탭을 상단에 만들기 위해 추가로  더 설치할 것이 있습니다.
4. 터미널 창에서 `yarn add react-navigation-tabs` 명령어로 설치해주세요.
5. 다음으로 터미널창에서 `yarn add react-navigation-reanimated` 명령어로 설치해주세요.

```js
//Navigation>MainTabNavigator.js
import React from 'react';
import { Platform } from 'react-native';
import { createStackNavigator } from 'react-navigation';
import { createMaterialTopTabNavigator } from 'react-navigation-tabs'; //이 부분을 추가!!
...//중간 생략

const tabNavigator = createMaterialTopTabNavigator ({ //이 부분을 변경!!
  HomeStack,
  LinksStack,
  SettingsStack,
});
```
## 스택 네이게이터 만들기
### 1. createStackNavigator 함수
 - 리액트 컴포넌트를 반환
 
### 2. createAppContainer 함수
 - createAppContainer로 만들어진 리액트 컴포넌트를 파라미터로 받아서 이 컴포넌트를 반환


**<예시>**
```js
import React from 'react';
import { View, Text } from 'react-native';
import { createAppContainer } from 'react-navigation';
import { createStackNavigator } from 'react-navigation-stack';

class HomeScreen extends React.Component {
  render() {
    return (
      <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
        <Text>Home Screen</Text>
      </View>
    );
  }
}

class DetailsScreen extends React.Component {
  render() {
    return (
      <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
        <Text>Details Screen</Text>
      </View>
    );
  }
}

const AppNavigator = createStackNavigator(
  {
    Home: HomeScreen, /*Homescreen 컴포넌트를 네비게이터에 등록*/
    Details: DetailsScreen, /*DetailsScreen 컴포넌트를 네비게이터에 등록*/
  },
  {
    initialRouteName: 'Home',
  }
);
/*
Home과 Details이라는 2개의 route가 생성되었다.
Home route(key)는 HomeScreen 컴포넌트(value)에 해당하고, Details route(key) 는 DetailsScreen(value)에 해당*/

const AppContainer = createAppContainer(AppNavigator); 
/*네비게이터를 사용하기 위해서는 createAppContainer로 반환해야 한다*/

export default class App extends React.Component {
  render() {
    return <AppContainer />; /*AppContainer 컴포넌트를 반환한다*/
  }
}
```
---
## 페이지(Screen) 간 이동
 - **navigate** 함수 : 이 screen으로 이동하라
 
**<예시>**
```js
import React from 'react';
import { Button, View, Text } from 'react-native';
import { createStackNavigator, createAppContainer } from 'react-navigation';

   class HomeScreen extends React.Component {
      render() {
        return (
          <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
            <Text>Home Screen</Text>
            <Button
              title="Go to Details"
              onPress={() => this.props.navigation.navigate('Details')} 
            />
          </View>
        );
      }
    }
```
     
   1. this.props.navigation : stack 내비게이터의 모든 screen 컴포넌트로 전달됨
   2. navigate('Details') : 'Detail' route로 이동

 
 
 - ***push*** 함수

 **<예시>**
```js
 <Button
     title="Go to Details... again"
      onPress={() => this.props.navigation.push('Details')}
 />
```
   1. navigate 함수는 부른 route가 새로운 것(stack에 없을 때)일 때만 stack에 route를 추가함 
   2. push 함수는 상관없이 계속 route를 추가할 수 있음
   
   예를 들어서, 현재 화면에서 파라미터로 값을 받아서 세부적인 다른 화면을 추가하고 싶을 경우, (위의 예시에는 추가할 값이 없습니다) navigate를 사용하면 stack에 이미 있는 화면이므로 추가되지 않습니다. 그럴 때는 push!
   
 - **goBack** 함수
  1. 뒤로가기 버튼은 헤더 바에 자동적으로 보여지지만 직접 핸들링하고 싶다면
  `this.props.navigation.push('Route 이름')` 라고 설정하면 됨
     
  2. 처음 화면(메인 화면)으로 돌아가려면 navigate 함수를 사용하거나 `     `            `this.props.navigation.popToTop()` 을 사용 -> stack에서 처음 화면으로 돌아가게 해줌
  
---
## routes로 매개변수 전달
  1. 전달: 함수를 navigate 함수의 2번째 파라미터로 전달할 것을 객체 형태로 넣어줌
  `this.props.navigation.navigate('route 이름', { 전달내용 })`
  2. 읽기: `this.props.navigation.getParam('파라미터 이름','default value')`

 **<예시>**
``` js
class HomeScreen extends React.Component {
  render() {
    return (
      <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
        <Text>Home Screen</Text>
        <Button
          title="Go to Details"
          onPress={() => {
            /* Details route로 넘겨줄 때 파라미터로 값을 넣어준다 */
            this.props.navigation.navigate('Details', {
              itemId: 86,
              otherParam: 'anything you want here',
            });
          }}
        />
      </View>
    );
  }
}

class DetailsScreen extends React.Component {
  render() {
    /* 파라미터 내용을 가져온다 */
    const { navigation } = this.props;
    const itemId = navigation.getParam('itemId', 'NO-ID');
    const otherParam = navigation.getParam('otherParam', 'some default value');

    return (
      <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
        <Text>Details Screen</Text>
        <Text>itemId: {JSON.stringify(itemId)}</Text>
        <Text>otherParam: {JSON.stringify(otherParam)}</Text>
        <Button
          title="Go to Details... again"
          onPress={() =>
            this.props.navigation.push('Details', {
              itemId: Math.floor(Math.random() * 100),
            })
          }
        />
        <Button
          title="Go to Home"
          onPress={() => this.props.navigation.navigate('Home')}
        />
        <Button
          title="Go back"
          onPress={() => this.props.navigation.goBack()}
        />
      </View>
    );
  }
}
```
  

아직 많이 못써서.. 계속 추가하겠습니다ㅜㅜ