## GenieLogger

## 시작하시기 전에

- Android TV 계열 단말(지니TV 셋톱박스A, 지니TV 셋톱박스3, ...)에서는 누구나 개발자 모드를 통해 단말 내 로그를 볼 수 있어 로그 관리가 필수입니다.
- Timber 라이브러리 오픈소스를 기반으로 기가지니 단말 상황에 맞춘 공통 로그 관리 라이브러리입니다.

## 소개

- Android 내 기본적으로 제공하는 ```Log``` 클래스를 보완하여 사용법이 간편하고 릴리즈 할 때 로그가 노출될 걱정을 하지 않아도 됩니다.
- ```Log.d```와 같이 일반적인 ```Log``` 클래스를 사용할 때와는 달리 초기화를 해줘야 합니다.
- 기가지니 서비스 설정 화면에서 단말 내 GenieLogger 로그 출력을 ON/OFF 할 수 있습니다.
- Release apk, Debug apk 두 가지 앱으로 로그를 관리하지 않고 단일 APK에서 로그 설정 값을 통해 로그 출력을 할 수 있도록 합니다. 

## 로그 관리 기능

 - Release 버전 경우 기가지니 서비스 설정 DB에 저장되어 있는 로그 설정 상태 값으로 로그 출력 판단합니다.
 - 만약 기가지니 서비스 설정이 미설치이거나 AndroidTV 단말이 아닌 경우 APK 버전에 따라 출력 합니다.
 
  | | Debug Apk | Release Apk |
  | ---- | ------ | ------------------------- |
  | 로그 설정 값 ON인 경우 | 로그 출력 O | 로그 출력 O |
  | 로그 설정 값 OFF인 경우 | 로그 출력 O | 로그 출력 X |
  | 기가지니 서비스 설정 미설치, AndroidTV X 경우 | 로그 출력 O | 로그 출력 X |

## 로그 ON/OFF 상태 값 설정 방법

- GenieLogger 의 로그 설정 상태 값을 설정하는 메뉴
- 설정 메뉴 띄우는 법은 담당자에게 메일로 문의 바람 (담당자: 김형진 [hyung_jin.kim@kt.com](mailto:hyung_jin.kim@kt.com))

## 라이브러리 사용법
 - 네 단계를 통해 사용이 가능합니다:
   1. GenieLogger 라이브러리 사용하기 위해 Dependency를 안드로이드 프로젝트 내 Import 합니다.
   2. Project 수준의 settings.gradle 에 maven repository url을 추가합니다.
   3. 프로젝트 내 Application Class의 onCreate에서 GenieTree 를 초기화 합니다.
   4. 프로젝트 내 로그 출력이 사용 되는 곳에 GenieLog 로그 함수를 호출합니다.

## 1. 라이브러리 Download

- 안드로이드 프로젝트 내 build.gradle(Module:app) 파일에 GenieLogger 종속성을 추가합니다. (버전은 가장 최신의 버전을 사용하시면 됩니다.)
<img width="332" alt="image" src="https://user-images.githubusercontent.com/32185875/236739488-ced494f8-f68c-41f8-8555-02420f972d35.png">

```kotlin
// Sample Code
dependencies {
    implementation 'androidx.core:core-ktx:1.7.0'
    implementation 'androidx.appcompat:appcompat:1.5.1'
    implementation 'com.google.android.material:material:1.7.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.4'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.0'

    // Import GenieLogger Dependency
    implementation 'com.kt.gigagenie:genielogger:1.0.3@aar'
    
    // 가장 최근의 릴리스 버전 Import 방법
    // implementation 'com.kt.gigagenie:genielogger:latest.release@aar'
}
```

## 2. Maven repository url 추가

- Project 수준의 settings.gradle 에 maven repository url을 추가합니다.
<img width="327" alt="image" src="https://user-images.githubusercontent.com/32185875/236739630-9b2a800a-bf6f-459b-a92e-2246d7f0a76f.png">

```kotlin
// Sample Code
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        jcenter()

        // GenieLogger URL 추가
        maven {
            url "https://gaterepo.gigagenie.ai:52037/repository/genielog-releases/"
        }
    }
}
```

## 3. 초기화

- 안드로이드 프로젝트에 있는 Application Class 내 onCraete()에서 다음과 같이 initializeLogging 함수를 호출합니다

```kotlin
// Sample Code
class TestApplication : Application() {

    override fun onCreate() {
        super.onCreate()
        
        // GenieTree 초기화 ( Context와 현재 apk version 파라미터로 전달)
        GenieTree.initializeLogging(this.applicationContext, BuildConfig.DEBUG)
    }

}
```

- 해당 초기화를 통해 릴리즈 버전이면 로그 설정 값(ON/OFF)을 보고 로그 출력을 합니다. (Debug 버전이면 항시 로그 출력)

## 4. 사용 함수

-   GenieLog 내 Static 함수를 통해 다양한 수준의 로그를 출력 가능 (Timber 라이브러리 사용과 동일)
-   `GenieLog.i` - for information
-   `GenieLog.d` - for debug information
-   `GenieLog.v` - for verbose
-   `GenieLog.w` - for warning
-   `GenieLog.tag` - for changing tag (기본 태그: 로그 함수 호출하는 Class 이름)

ex)
```kotlin
// 기존 Log Class 이용 방식
Log.i("test", "onStart Called")

// GenieLogger를 이용한 방식
GenieLog.i("onStart Called")
GeneiLog.tag("test").i("onStart Called")
```

## 추가 기능

- GenieLogger 에서 추가로 제공하는 기능

 ### 1. GenieTree.getIsBlockLog()
  - 현재 로그 출력 상태를 리턴하는 기능

```kotlin
GenieTree.getIsBlockLog() // 출력 ON -> True, 출력 OFF -> False
```

 ### 2. GenieLog.setLoggable(isLoggable: Boolean)
  - Release Version일 때 일시적으로 로그를 ON/OFF 할 수 있도록 하는 기능
  - Debug Version 일 때는 상관없이 로그 출력 ON
  - 함수 호출 후 로그 설정값을 변경하면 로그 출력 상태 값이 변동 될 수 있음

```kotlin
GenieLog.setLoggable(true) // 로그 출력 ON
```

 ### 3. GenieLog.printCallerStatck(vararg args: Any?)
  - CallStack 내 메소드 호출을 로그로 출력하는 기능
  - 매개변수로 문자열을 넣을 시 CallStack에서 매개변수로 준 문자열이 포함된 클래스만 추출해서 출력
    
    
```kotlin
GenieLog.printCallerStack("genielogger")
```

- 로그 출력 화면      

<img width="996" alt="printCallerStack" src="https://github.com/GenieLogger/GenieLoggerUserGuide/assets/32185875/e6988e7d-217d-4e2f-a0ea-a25a3af9695f">

 ### 4. GenieLog.printCallerStackUML(vararg args: Any?)
  - CallStack 내 메소드 호출을 시퀀스 다이어그램으로 만들 수 있는 UML 코드를 로그로 출력하는 기능
  - 매개변수로 문자열을 넣을 시 CallStack에서 매개변수로 준 문자열이 포함된 클래스만 추출해서 출력
  - 기본적으로 [UML] 태그로 출력 됩니다
     
```kotlin
GenieLog.printCallerStackUML("genielogger")
```

- 로그 출력 화면

<img width="955" alt="printCallerStackUML" src="https://github.com/GenieLogger/GenieLoggerUserGuide/assets/32185875/5facd2f2-12f3-44ca-8603-ca3413f9b1d8">

- 로그로 출력된 해당 UML 코드를 아래 그림과 같이 다른 UML editor(ex. PlantText)에 넣을 시 
    시퀀스 다이어그램을 생성할 수 있습니다

<img width="952" alt="printCallerStackUMLEditor" src="https://github.com/GenieLogger/GenieLoggerUserGuide/assets/32185875/d474f8eb-51f9-4458-a863-7ca6f88037f4">

![printCallerStackUMLDiagram](https://github.com/GenieLogger/GenieLoggerUserGuide/assets/32185875/d391e5cf-a47f-42fe-af00-50243abfc125)
