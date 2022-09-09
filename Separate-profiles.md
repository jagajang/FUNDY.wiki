# Period
09.04 ~ ongoing

# Background

There is no environment separation before. This job is required to avoid the interference between real and test environment.

# Design

## Env.

| Env. | Purpose |
|------|---------|
| Local | To test code in local |
| Alpha | To test unstable code in server |
| Beta | To test stable code in server |
| Real | Release env. |

# Implement
To minimize dependency, profile is set in gradle. If profile isn't set, "local" is set as profile. According to the profile, gradle will search resource directory for the profile. Please note that if resources are duplicated, profile's resource has priority. If you set profile which is unavailable, it will throw an exception.


# How to apply

## Intellij
- 우측 상단 Run/Debug Configuratuion 항목 - Edit Configuration 클릭<br/>
<img src="https://user-images.githubusercontent.com/23334262/188528004-9eba9ba9-c0e7-486d-a439-1bcb47ee8d08.png" widht="650" height="270"/><br/>

- active profile 항목에 원하는 profile 환경 추가 (사진에서는 dev 환경에서 수행)<br/>
<img src="https://user-images.githubusercontent.com/23334262/188528929-51402058-2b73-4c1b-9888-b4ab248263ea.PNG" width="600" height="200"/><br/>

- 실행 결과<br/>
<img src="https://user-images.githubusercontent.com/23334262/188528936-3b9fa482-f61d-486a-964f-3ad557ca8080.PNG" width="650" height="150"/><br/>


## CLI(gradlew)
- 프로젝트 루트 디렉토리에서 명령어 수행<br/>
<img src="https://user-images.githubusercontent.com/58156471/188637698-7fcd9d5d-3d5c-4e61-8f04-04617225c0ae.png" width="650" />
<br/>

# How to add or remove env.
TBA by 이윤수님

# Reference
- [Blog 1](http://blog.engintruder.com/313)
- [Blog 2](https://velog.io/@harry-jang/SpringBoot-Gradle%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-profile%EB%B3%84-%ED%94%84%EB%A1%9C%ED%8D%BC%ED%8B%B0-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)