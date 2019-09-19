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
## (예시)
### 1. 화면 만들기
- 화면은 처음 로그인 페이지, 로그인 후 보이는 메인페이지-장소페이지-활동페이지, 장소페이지에서 detail뷰 페이지로 이루어져있습니다.
- 화면은 screens 폴더에 만들면 됩니다. 
- LoginScreen.js, MainScreen.js , PlaceScreen.js, PlaceDetailScreen.js, APScreen.js 파일을 만들어 주세요.

***LoginScreen.js***
```js
import React  from 'react';
import { StyleSheet, Text, View, TouchableOpacity } from 'react-native'

export default function LoginScreen(props) {
    return (
        <View style={styles.container}>
            <Text>It's LoginScreen!</Text>
            <TouchableOpacity title="Login" onPress={() => _doLogin(props)}>
                <Text>Login</Text>
            </TouchableOpacity>
        </View>
    );
}


//페이지 이동 -> navigation.navigate(이동할 페이지)
function _doLogin(props){
    props.navigation.navigate('MainTabNavigator');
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
import React from 'react';
import { StyleSheet, Text, View, TouchableOpacity } from 'react-native';
import { createStackNavigator } from 'react-navigation-stack';



export default function PlaceScreen(props) {
    return (
        <View style={styles.container}>
            <Text>It's Place!</Text>
            <TouchableOpacity title="MovePlaceDetail" onPress={() => _goPlaceDetail(props)}>
                <Text>
                    Move to DetailView
                </Text>
            </TouchableOpacity>
        </View>
    );
}
//장소페이지에서 장소디테일페이지로 이동
function _goPlaceDetail(props){
    props.navigation.navigate('PlaceDetail');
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

***APScreen***
```js
...Main과 동일
export default function ActivityProgramScreen() {
    return (
        <View style={styles.container}>
            <Text>It's Activity and Program!</Text>
        </View>
    );
}
...Main과 동일
```

### 2. 화면을 스텍에 등록하여 메인과 하단 tab 만들기
- **react-navigation"은 네비게이션을 구현하는데 **스택(stack) 네비게이터**으로 구현합니다.
- 사용할 screen들을 stacknavigator에 등록하고 다양한 함수들을 이용해 하단 tab, 상단 tab, drawer 등을 구성할 수 있습니다.
- navigation 폴더에 tab navigation 을 만들기 위해 MainTabNavigator.js 파일을 만들어 주세요.
- 이렇게 사용할 스크린을 stack에 등록하는 역할을 하는 함수가 **createStackNavigator** 입니다.
- 스택네비게이터에 등록된 스택(그러니까 등록된 스크린)들을 모아 **createBottomTabNavigator**을 통해 하단 tab을 만들 수 있습니다.

***MainTabNavigator***
```js
import React from 'react';
import { Platform } from 'react-native';
import { createStackNavigator, createBottomTabNavigator } from 'react-navigation';

//스택네비게이션에 등록할 screen들을 불러오기
import MainScreen from '../screens/MainScreen';
import PlaceScreen from '../screens/PlaceScreen';
import PlaceDetailScreen from '../screens/PlaceDetailScreen'
import APScreen from '../screens/APScreen';



const config = Platform.select({
  web: { headerMode: 'screen' },
  default: {},
});

//MainStack이라는 이름으로 StackNavigator를 만듭니다.
//이 때, MainScreen화면을 Main이라는 이름으로 등록합니다.
const MainStack = createStackNavigator(
  {
    Main: MainScreen,
  },
  config
);

MainStack.navigationOptions = {
  tabBarLabel: 'Main',
};

MainStack.path = '';

//PlaceStack에는 2가지의 화면을 등록했습니다.
//왜냐하면 장소페이지에서 버튼을 누르면 장소상세보기로 넘어가야하기 때문입니다.
const PlaceStack = createStackNavigator(
  {
    Place: PlaceScreen,
    PlaceDetail : PlaceDetailScreen,
  },
  config
);

PlaceStack.navigationOptions = {
  tabBarLabel: 'Place',
};

PlaceStack.path = '';

//장소상세보기로 넘어갔을 때 하단 탭이 안보이도록 하는 기능 구현
PlaceStack.navigationOptions = ({ navigation }) => {
  let tabBarVisible = true;
  if (navigation.state.index > 0) {
    tabBarVisible = false;
  }

  return {
    tabBarVisible,
  };
};

const APStack = createStackNavigator(
  {
    AP: APScreen,
  },
  config
);

APStack.navigationOptions = {
  tabBarLabel: 'AP',
};

APStack.path = '';

//각각의 화면들리 등록된 스택으로 tanNavigator라는 하단tab을 만듭니다.
const tabNavigator = createBottomTabNavigator({
  MainStack,
  PlaceStack,
  APStack,
});

tabNavigator.path = '';

//하단 tab을 만들었지만 하단 tab만이 전체 화면이 아닙니다.
//따라서, MainNav라는 이름의 전체화면 동작하고 tabNavigator를 갖는 스택네비게이터를 만들어야합니다.
//tabNavigator를 export하면 하단tab만 생기는 꼴이겠죠..!
const MainNav = createStackNavigator({
  tabNavigator: {
    screen: tabNavigator,
    navigationOptions: ({navigation}) => ({
      header: null,
    })
  }
})


export default MainNav;
```

### 3. createAppContainer로 실제 컴포넌트로 반환

- 스택네비게이터에 등록을 했으면 그것을 컴포넌트로 반환해야 사용할 수 있습니다. 그럴 때 사용하는 것이 **createAppContainer** 입니다.
- 이를 위해 navigation 폴더에 AppNavigator.js 파일을 만들어 주세요.
- 저희는 로그인 화면이 먼저 보이고 로그인화면에서 로그인 버튼을 누르면 전체화면이 보이도록 구현하기 위해 **createSwitchNavigator**함수를 사용합니다.
- createSwitchNavigator는 스택의 가장 밑에 있는 화면을 말그대로 switch! 해주는 함수입니다. 스택의 가장 밑에 있는 화면이라는 것은 맨 처음 보여지는 화면이겠죠..!
- intialRouteName을 통해 처음 보여지는 화면을 정할 수 있습니다.
- 즉, 맨 처음 로그인 화면이 보일 때는 스택의 가장 밑이 loginscreen이지만
- 
***LoginScreen***
```js
<TouchableOpacity title="Login" onPress={() => _doLogin(props)}>
    <Text>Login</Text>
</TouchableOpacity>
...
function _doLogin(props){
    props.navigation.navigate('MainTabNavigator');
}
```
- 로그인이 끝나고 전체화면으로 이동하면 스택의 가장 밑에 있는 화면이 MainTabNavigator가 됩니다.
- 
***AppNavigator***
```js
import React from 'react';
import LoginScreen from '../screens/LoginScreen';
import { createAppContainer, createSwitchNavigator } from 'react-navigation';

import MainTabNavigator from './MainTabNavigator';

export default createAppContainer(
  createSwitchNavigator({
    LoginScreen,
    MainTabNavigator,
  },
  {
    initialRouteName: 'LoginScreen',
  }
  )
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
---
## 정리
1. react-navigation은 화면(screen)들을 스택네비게이터(stacknavigator)로 관리합니다. 즉, 새로운 화면에 들어갈 수록 스택에 쌓인다..라고 생각하면 될 것 같아요!
2. 따라서 사용할 화면들을 ***createStackNavigator***로 스택네비게이터에 등록해야합니다. **페이지 이동(navigation.navigate)시 화면이 스택에 등록된 화면이어야 이동이 가능합니다!!**
3. 등록된 화면들을 ***createBottomTabNavigator***와 같은 함수들로 하단탭, 헤더, 드로워 등등을 만들 수 있습니다.
4. 만든 후에는 컴포넌트로 **반환**해야 사용할 수 있습니다. **createAppContainer**를 사용해야합니다.
5. **페이지 간 이동**
> 스택네비게이터에 등록된 모든 screen들은 **navigation prop**을 갖습니다. navigation에 있는 메소드 **navigate**를 통해 이동할 수 있습니다. 그 외에도 **push**, **goBack**, **popToTop** 등이 있습니다. 메소드의 첫번째 파라미터로 이동할 페이지를, 두번째 파라미터로는 어떤 값을 객체 형태로 전달할 수 있습니다.
6. **상세페이지 들어갈 때 하단tab 없애기**
> 다양한 경우가 있습니다..아래 링크를 참고해주세요!
  [Navigation options resolution](https://reactnavigation.org/docs/en/navigation-options-resolution.html)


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