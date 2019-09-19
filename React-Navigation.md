# 리액트 네비게이션
## 설치
1. `expo init` 으로 만든 폴더로 들어간다.

### blank type으로 만든 경우 : 하나하나 다 설치해야합니다...
- `yarn add react-navigation`
- `yarn add react-native-gesture-handler`
- `yarn add react-navigation-tabs` -> 상단에 탭을 만들기 위해서
- `yarn add react-native-reanimated`
- `yarn add react-navigation-stack`

### tab(?) type인 경우
1. `expo install react-native-gesture-handler react-native-reanimated`
   명령어를 통해 react-navigation을 설치합니다.

2. react-navigation은 tab navigation을 기본적으로 스크린 하단에 만들도록 되어있습니다. 저희는 와이어프레임처럼 탭을 상단에 만들기 위해 추가로  더 설치할 것이 있습니다.
3. 터미널 창에서 `yarn add react-navigation-tabs` 명령어로 설치해주세요.
4. 다음으로 터미널창에서 `yarn add react-navigation-reanimated` 명령어로 설치해주세요.

---

## 폴더 살펴보기
1. App.js 파일
2. components : screen을 구성하는 컴포넌트들이 있는 폴더
3. screens : 앱에서 보여지는 화면들이 있는 폴더 (메인, 장소, 활동..)
4. navigation : 화면들을 네비게이션으로 등록하는 부분

---
## (예시) Tab Bar 만들기
### 1. 화면 만들기
- 저희는 기본 화면으로 3가지 화면이 있기 때문에 tab bar에도 3가지가 있어야 합니다.(메인,장소,활동)
- 화면은 screens 폴더에 만들면 됩니다. 
- MainScreen.js , PlaceScreen.js, ActivityProgramScreen.js 파일을 만들어 주세요.

***MainScreen.js***

```js
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';

export default function MainScreen() {
    return (
        <View style={styles.container}>
            <Text>It's Main!</Text>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#fff',
        alignItems: 'center',
        justifyContent: 'center',
    },
}) 
```
***PlaceScreen.js***
```js
...//Main과 동일
export default function PlaceScreen() {
    return (
        <View style={styles.container}>
            <Text>It's Place!</Text>
        </View>
    );
}
... //Main과 동일
```

***ActivityProgram***
```js
//같은 방식으로
export default function ActivityProgramScreen() {
    return (
        <View style={styles.container}>
            <Text>It's Activity and Program!</Text>
        </View>
    );
}
```

### 2. 화면을 네비게이터에 등록하기
- navigation 폴더에 tab navigation 을 만들기 위해 MainTabNavigator.js 파일을 만들어 주세요.
- react-navigation은 사용할 화면을 네비게이터에 등록해야합니다. 
- **createStackNavigator** 함수를 사용합니다.
- 3가지 화면을 각각 네비게이터에 등록하고 그것들을 모아 tab navigator를 만들어줍니다.

***MainTabNavigator***
```js
import React from 'react';
import { createStackNavigator } from 'react-navigation-stack';
import { createMaterialTopTabNavigator } from 'react-navigation-tabs';

import MainScreen from '../screens/MainScreen';
import PlaceScreen from '../screens/PlaceScreen';
import ActivityProgramScreen from '../screens/ActivityProgramScreen'


const MainStack = createStackNavigator(
    {
        MainScreen
    }
);

MainStack.navigationOptions = {
    tabBarLabel: 'Main' 
};
MainStack.path = '';


const PlaceStack = createStackNavigator(
    {
        PlaceScreen
    }
);

PlaceStack.navigationOptions = {
    tabBarLabel: 'Place' 
};
PlaceStack.path = '';

const ActProStack = createStackNavigator(
    {
        ActivityProgramScreen
    }
);
ActProStack.navigationOptions = {
    tabBarLabel: 'ActPro' 
};
ActProStack.path = '';


//각 화면 스택을 tab 네비게이터에 등록
const tabNavigator = createMaterialTopTabNavigator ({
    MainStack,
    PlaceStack,
    ActProStack,
});

export default tabNavigator;
```
### 3. tab 만들기
- 등록을 했으면 그것을 컴포넌트로 반환해야 사용할 수 있습니다. 
그럴 때 사용하는 것이 **createAppContainer** 입니다.
- 이를 위해 navigation 폴더에 AppNavigator.js 파일을 만들어 주세요.

***AppNavigator***
```js
import React from 'react';
import { createAppContainer, createSwitchNavigator } from 'react-navigation';
import MainTabNavigator from './MainTabNavigator';


export default createAppContainer(
  createSwitchNavigator({

    Main: MainTabNavigator,
  })
);
```

### 4. 실제 화면에 적용
- 실제 화면에 나오는 것들은 App.js에 넣어줘야 합니다.

***App.js***
```js
import React from 'react';
import { StyleSheet, View } from 'react-native';
import AppNavigator from './navigation/AppNavigator';


export default function App() {
  return (
      <AppNavigator/>
  );
}


const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});

```
> 아예 새로운 screen으로 이동 등은 계속 추가하겠습니다ㅜㅜ


---
> **여기부터는 공식문서를 보고 정리한거라 참고해주세요!**

## 스택 네비게이터 만들기
### 1. createStackNavigator 함수
 - 리액트 컴포넌트를 반환
 
### 2. createAppContainer 함수
 - createStackNavigator로 만들어진 리액트 컴포넌트를 파라미터로 받아서 이 컴포넌트를 반환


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