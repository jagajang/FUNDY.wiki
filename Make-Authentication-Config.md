## Develop Info
### Participants

|participants|
|-|
|이윤수(Leader)|
|김두호|
|고성빈|

### Period

22.09.01 ~ 22.09.08 <br/>

### Background

왜 해당 feature를 개발해야 하는지 <br/>
그리고 왜 feature 개발을 위해 이 기술 스택을 사용했는지 <br/>

## Development

### Spring Security 적용하기

build.gradle Dependencies에 추가한 거

### Authentication Config

SecurityConfig 코드 & 설명 <br/>
(노션 참고해 작성)
package com.fundy.core.security;

```java:SecurityConfig.java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@EnableWebSecurity //Spring Security 활성화
public class SecurityConfig{
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception{ //Http Request에 대한 Filter 구현
        http.authorizeRequests() 
                .anyRequest().permitAll() //-> 다른 모든 url은 인증된 사용자에 대해서만 허용
                .and()
                .formLogin()
                    .loginPage("/login") // /login에 대한 url 요청을 다 가져감
                    .permitAll();
        return http.build();
    }
}
```
```java http.authorizeRequests()```
리소스 접근에 대한 보안 설정을 정의합니다

```java .anyRequest().permitAll()```
따로 정의하지 않은, 모든 리소스 접근을 허용합니다

```java .formLogin()```
로그인 페이지와 관련된 설정을 정의합니다

```java .loginPage("/login")```
기본 로그인 페이지 url을 /login으로 정의합니다



### login Page & Form Post Check

## Further Development

- UserDetailsService 적용해 입력 정보를 DB와 비교 <br/>
- xml config 파일 작성 & 적용 <br/>

## Issues
- [Make Authentication Config & login Page & Service Dummy](https://github.com/jagajang/FUNDY/issues/13)

## Reference

feature 개발을 진행하기 위해 참고한 외부 사이트들
- [블로그1](http://google.com)
- [블로그2](http://google.com)