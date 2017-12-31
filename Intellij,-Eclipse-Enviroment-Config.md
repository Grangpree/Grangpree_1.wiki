## .gradle
> artifact에 대한 정보, 그리고 gradle에 대한 버전을 관리해준다.

## .idea
> 해당 프로젝트의 설정이 저장된다. 또한 수동이 아닌 자동으로 생성 되는 파일.<br>
> 참조 : https://stackoverflow.com/questions/17049416/what-is-the-idea-folder

## build
> 기본적인 어플리케이션에 실행 파일들이 생성되어 있다.<br>
> Java 파일이면 *.jar, Web Application 파일은 .war이 build에 들어가 있다.

## gradle
> 현재 나는 gradle을 로컬에 설치한게 아니라, IDE에 내장되어 있는 gradle-wrapper를 이용하여 빌드하였으므로, gradle-wrapper config가 정이되어 있다.

## src
> 흔히 말하는 Application Source Code 뿐만 아니라, Test Code가 포함되어 있다.

## build.gradle
> build, dependency에 대한 모든 내용들이 정의되어 있다.

## gradlew, gradlew.bat
> 기존에 로컬에 gradle이 설치되어 있지 않았을 때에를 대비하여, 기본적으로 IDE에는 gradle-wrapper(gradlew)가 내장되어 있다.<br>
> 즉, local에 gradle이 설치되어 있지 않아도, gradle을 사용할 수 있게 하는 script 파일이다.<br>
```
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-3.5-rc-2-all.zip
```
## settings.gradle
> 프로젝트의 구조가 정의되어 있다. 또한 해당 파일은 멀티 프로젝트를 구성할 때 사용된다.<br>
```
// multi project config
include 'ex1'
include 'ex2'

// root project name
rootProject.name = 'SimpleWebApplication'
```
## 프로젝트 목적에 맞는 `.gitignore` 관리 포인트
- usage : [https://github.com/github/gitignore](https://github.com/github/gitignore)<br>

## ref
- gradle : [https://docs.gradle.org/current/release-notes.html](https://docs.gradle.org/current/release-notes.html)