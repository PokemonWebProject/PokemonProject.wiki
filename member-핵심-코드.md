## MemberController.java
### MemberController.java 전체 코드

```java
package org.choongang.member.controllers;

import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import lombok.RequiredArgsConstructor;
import org.choongang.global.config.annotations.Controller;
import org.choongang.global.config.annotations.GetMapping;
import org.choongang.global.config.annotations.PostMapping;
import org.choongang.global.config.annotations.RequestMapping;
import org.choongang.member.services.JoinService;
import org.choongang.member.services.LoginService;

import java.util.List;

@Controller
@RequestMapping("/member")
@RequiredArgsConstructor
public class MemberController {

    private final JoinService joinService;
    private final LoginService loginService;

    // 수정사항 적용 후
    @GetMapping
    public String index() {

        return "member/join";
    }


    // 회원 가입 양식
    @GetMapping("/join")
    public String join(HttpServletRequest request) {

        request.setAttribute("addCss", List.of("member"));
        return "member/join";
    }

    // 회원 가입 처리
    @PostMapping("/join")
    public String joinPs(RequestJoin form, HttpServletRequest request) {

        joinService.process(form);

        String url = request.getContextPath() + "/member/login";
        String script = String.format("parent.location.replace('%s');", url);

        request.setAttribute("script", script);

        return "commons/execute_script";
    }

    // 로그인 양식
    @GetMapping("/login")
    public String login(HttpServletRequest request) {

        request.setAttribute("addCss", List.of("member"));
        return "member/login";
    }

    // 로그인 처리
    @PostMapping("/login")
    public String loginPs(RequestLogin form, HttpServletRequest request, HttpServletResponse response) {

        loginService.process(form);

        Cookie cookie = new Cookie("savedEmail", form.getEmail());
        if (form.isSaveEmail()) {
            cookie.setMaxAge(60 * 60 * 24 * 7);
        } else {
            cookie.setMaxAge(0);
        }

        response.addCookie(cookie);

        String redirectUrl = form.getRedirectUrl();
        redirectUrl = redirectUrl == null || redirectUrl.isBlank() ? "/" : redirectUrl;

        String script = String.format("parent.location.replace('%s');", request.getContextPath() + redirectUrl);

        request.setAttribute("script", script);

        return "commons/execute_script";
    }

    @RequestMapping("/logout")
    public String logout(HttpSession session) {
        session.invalidate(); // 세션 비우기 : 로그 아웃

        return "redirect:/member/login"; // 페이지 이동 response.sendRedirect(...)
    }
}
```

##  MemberController.java 핵심 코드 설명
MemberController 클래스는 회원 관련 요청을 처리하는 컨트롤러다. 이 클래스는 회원 가입, 로그인, 로그아웃 등의 기능을 제공한다.
### 필드 선언
```java
 private final JoinService joinService;
 private final LoginService loginService;
```
회원 가입, 로그인  관련 서비스를 처리하는 JoinService, LoginService를 주입

### index 메서드
```java
 @GetMapping
    public String index() {
        return "member/join";
    }
```
- @GetMapping: HTTP GET 요청을 처리하는 메서드임을 알려준다.
- public String index(): /member 경로로 접근할 때 회원 가입 페이지로 리다이렉트한다.
- return "member/join";: member/join 뷰 페이지를 반환한다.

### join 메서드 (회원 가입 양식)
```java
    @GetMapping("/join")
    public String join(HttpServletRequest request) {
        request.setAttribute("addCss", List.of("member"));
        return "member/join";
    }
```
- @GetMapping("/join"): /member/join 경로로 접근할 때 회원 가입 양식을 반환
- public String join(HttpServletRequest request): HttpServletRequest 객체를 받아 CSS 파일 설정
- request.setAttribute("addCss", List.of("member"));: "member" CSS 파일을 추가
- return "member/join";: member/join 뷰 페이지를 반환합

### joinPs 메서드 (회원 가입 처리)
```java
 @PostMapping("/join")
    public String joinPs(RequestJoin form, HttpServletRequest request) {
        joinService.process(form);

        String url = request.getContextPath() + "/member/login";
        String script = String.format("parent.location.replace('%s');", url);

        request.setAttribute("script", script);

        return "commons/execute_script";
    }
```
- @PostMapping("/join"): HTTP POST 요청을 처리하는 메서드로, 회원 가입 처리
- public String joinPs(RequestJoin form, HttpServletRequest request): 회원 가입 폼 데이터를 받아 처리
- joinService.process(form);: 회원 가입 처리를 위해 JoinService를 호출
- String url = request.getContextPath() + "/member/login";: 회원 가입 후 로그인 페이지로 리다이렉트할 URL을 설정
- String script = String.format("parent.location.replace('%s');", url);: 리다이렉트 스크립트를 생성
- request.setAttribute("script", script);: 스크립트를 요청 속성에 설정
- return "commons/execute_script";: execute_script 뷰 페이지를 반환

### login 메서드 (로그인 양식)
```java
    @GetMapping("/login")
    public String login(HttpServletRequest request) {
        request.setAttribute("addCss", List.of("member"));
        return "member/login";
    }
```
- @GetMapping("/login"): /member/login 경로로 접근할 때 로그인 양식을 반환
- public String login(HttpServletRequest request): HttpServletRequest 객체를 받아 CSS 파일을 설정
- request.setAttribute("addCss", List.of("member"));: "member" CSS 파일을 추가
- return "member/login";: member/login 뷰 페이지를 반환

### loginPs 메서드 (로그인 처리)
```java
   @PostMapping("/login")
    public String loginPs(RequestLogin form, HttpServletRequest request) {
        loginService.process(form);

        String redirectUrl = form.getRedirectUrl();
        redirectUrl = redirectUrl == null || redirectUrl.isBlank() ? "/" : redirectUrl;

        String script = String.format("parent.location.replace('%s');", request.getContextPath() + redirectUrl);

        request.setAttribute("script", script);

        return "commons/execute_script";
    }
```
- @PostMapping("/login"): HTTP POST 요청을 처리하는 메서드로, 로그인 처리
- public String loginPs(RequestLogin form, HttpServletRequest request): 로그인 폼 데이터를 받아 처리
- loginService.process(form);: 로그인 처리를 위해 LoginService를 호출
- String redirectUrl = form.getRedirectUrl();: 리다이렉트 URL을 설정
- redirectUrl = redirectUrl == null || redirectUrl.isBlank() ? "/" : redirectUrl;: 리다이렉트 URL이 없으면 기본 경로로 설정
- String script = String.format("parent.location.replace('%s');", request.getContextPath() + - redirectUrl);: 리다이렉트 스크립트를 생성
- request.setAttribute("script", script);: 스크립트를 요청 속성에 설정
- return "commons/execute_script";: execute_script 뷰 페이지를 반환

### logout 메서드
```java
    @RequestMapping("/logout")
    public String logout(HttpSession session) {
        session.invalidate();
        return "redirect:/member/login";
    }
```
- @RequestMapping("/logout"): /member/logout 경로로 접근할 때 로그아웃 처리
- public String logout(HttpSession session): HttpSession 객체를 받아 세션을 무효화
- session.invalidate();: 세션을 무효화하여 로그아웃을 처리
- return "redirect:/member/login";: 로그인 페이지로 리다이렉트

### 전체
MemberController 클래스는 회원 관련 요청을 처리하는 컨트롤러로, 회원 가입, 로그인, 로그아웃 등의 기능을 제공한다. 이 클래스는 각 요청에 대해 적절한 서비스 메서드를 호출하고, 뷰 페이지를 반환한다. 이를 통해 회원과 관련된 다양한 요청을 효과적으로 처리할 수 있다.

