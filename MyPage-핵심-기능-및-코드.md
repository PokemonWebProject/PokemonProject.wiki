# MyPage 페이지 구성
- 나의 프로필
  - 띠부씰 뽑기 혹은 나의 띠부씰에서 설정한 프로필 이미지 조회
- 나의 띠부씰
  - DB(MY_POKEMON 테이블)에 저장된 포켓몬 목록(띠부씰 뽑기 결과) 조회
  - 프로필 이미지로 변경, 선택삭제, 전체삭제 기능
- 회원정보 수정
  - DB(MEMBER 테이블)에 저장된 회원정보(이메일, 비밀번호, 비밀번호 확인, 이름, 회원 구분) 조회
  - 회원명 및 비밀번호 수정 기능

# MyPage 핵심 기능
1. 회원정보 조회 및 수정
2. 나의 띠부씰 조회 및 프로필 이미지 변경

# 컨트롤러
## MyPageController.java
```java
package org.choongang.mypage.controllers;

import jakarta.servlet.http.HttpServletRequest;
import lombok.RequiredArgsConstructor;
import org.choongang.global.config.annotations.Controller;
import org.choongang.global.config.annotations.GetMapping;
import org.choongang.global.config.annotations.PostMapping;
import org.choongang.global.config.annotations.RequestMapping;
import org.choongang.member.MemberUtil;
import org.choongang.member.entities.Member;
import org.choongang.mypage.services.MyPokemonService;
import org.choongang.mypage.services.MemberInfoService;
import org.choongang.pokemon.entities.PokemonDetail;

import java.util.List;

@Controller
@RequestMapping("/mypage")
@RequiredArgsConstructor
public class MypageController {

    private final MemberInfoService memberInfoService;
    private final MyPokemonService pokemonService;
    private final HttpServletRequest request;
    private final MemberUtil memberUtil;

    /**
     * 마이페이지 메인
     *
     * @return
     */
    @GetMapping
    public String index() {
        commonProcess();

        return "mypage/index";
    }

    /**
     * 회원 정보 조회 및 수정
     *
     * @return
     */
    @GetMapping("/info")
    public String info() {
        commonProcess();

        return "mypage/info";
    }

    /**
     * 회원 정보 조회 및 수정
     * @return
     */
    @PostMapping("/info")
    public String infoPs(RequestMemberInfo form) {

        Member member = memberUtil.getMember();
        form.setMyPokemonSeq(member.getMyPokemonSeq());  // 회원정보 수정 시 마이포켓몬 데이터 고정
        memberInfoService.update(form);  // 회원정보 수정 처리

        String url = request.getContextPath() + "/mypage";
        String script = String.format("parent.location.replace('%s');", url); // 회원정보 수정 후 페이지 새로고침

        request.setAttribute("script", script);

        return "commons/execute_script";
    }

    /**
     * 나의 띠부씰 조회 및 프로필 이미지 변경
     *
     * @return
     */
    @GetMapping("/seal")
    public String seal() {
        commonProcess();

        List<PokemonDetail> items = pokemonService.getList();

        request.setAttribute("addScript", List.of("mypage/info"));
        request.setAttribute("items", items);

        return "mypage/seal";
    }

    private void commonProcess() {

        request.setAttribute("addCss", List.of("mypage/style"));
    }
} 
```

# 미로그인 시 마이페이지 접근 통제
## MyPageControllerAdive.java
```java
package org.choongang.mypage.advices;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.choongang.global.Interceptor;
import org.choongang.global.config.annotations.ControllerAdvice;
import org.choongang.global.config.containers.BeanContainer;
import org.choongang.member.MemberUtil;

import java.io.IOException;

@RequiredArgsConstructor
@ControllerAdvice("org.choongang.mypage")
public class MyPageControllerAdvice implements Interceptor {

    private final MemberUtil memberUtil;

    @Override
    public boolean preHandle() {

        // 미로그인시 마이페이지 접근 통제(미로그인 -> 로그인 페이지 -> 로그인 완료 -> /mypage 자동 이동)
        if (!memberUtil.isLogin()) {
            HttpServletResponse response = BeanContainer.getInstance().getBean(HttpServletResponse.class);
            HttpServletRequest request = BeanContainer.getInstance().getBean(HttpServletRequest.class);

            String url = request.getContextPath() + "/member/login?redirectUrl=/mypage";

            try {
                response.sendRedirect(url);
            } catch (IOException e) {}
            return false;
        }

        return true;
    }
}

```

# 1. 회원정보 수정
## MemberInfoService.java
```java
package org.choongang.mypage.services;

import jakarta.servlet.http.HttpSession;
import lombok.RequiredArgsConstructor;
import org.choongang.global.config.annotations.Service;
import org.choongang.global.config.containers.BeanContainer;
import org.choongang.member.MemberUtil;
import org.choongang.mypage.controllers.RequestMemberInfo;
import org.choongang.member.entities.Member;
import org.choongang.member.mappers.MemberMapper;
import org.choongang.mypage.validators.MemberInfoValidator;
import org.mindrot.jbcrypt.BCrypt;

@Service
@RequiredArgsConstructor
public class MemberInfoService {
    private final MemberMapper mapper;
    private final MemberInfoValidator validator;
    private final MemberUtil memberUtil;

    public void update(RequestMemberInfo form) {
        validator.check(form);

        String userName = form.getUserName();
        String password = form.getPassword();
        long myPokemonSeq = form.getMyPokemonSeq();

        Member member = memberUtil.getMember(); // 로그인한 회원 정보

        // 회원명 및 비밀번호 변경
        member.setUserName(userName);
        if (password != null && !password.isBlank()) {
            String hash = BCrypt.hashpw(password, BCrypt.gensalt(12));  // 비밀번호 해시화
            member.setPassword(hash);
        }

        member.setMyPokemonSeq(myPokemonSeq);

        // 회원 정보 수정 처리
        mapper.modify(member);

        // 세션 데이터 업데이트
        HttpSession session = BeanContainer.getInstance().getBean(HttpSession.class);
        Member _member = mapper.get(member.getEmail());
        session.setAttribute("member", _member);
    }
}
```

## MemberInfoValidator.java
```java
package org.choongang.mypage.validators;

import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.choongang.global.config.annotations.Component;
import org.choongang.global.exceptions.AlertException;
import org.choongang.global.exceptions.UnAuthorizedException;
import org.choongang.global.validators.RequiredValidator;
import org.choongang.global.validators.Validator;
import org.choongang.member.MemberUtil;
import org.choongang.mypage.controllers.RequestMemberInfo;

@Component
@RequiredArgsConstructor
public class MemberInfoValidator implements Validator<RequestMemberInfo>, RequiredValidator {

    private final MemberUtil memberUtil;

    @Override
    public void check(RequestMemberInfo form) {

        // 로그인 상태인지 여부 체크
        checkTrue(memberUtil.isLogin(), new UnAuthorizedException());

        /* 필수 항목 검증 S */
        String userName = form.getUserName();
        String password = form.getPassword();
        String confirmPassword = form.getConfirmPassword();

        int status = HttpServletResponse.SC_BAD_REQUEST;

        checkRequired(userName, new AlertException("회원명을 입력하세요.", status));

        if (password != null && !password.isBlank()) {
            checkRequired(confirmPassword, new AlertException("비밀번호를 확인하세요.", status));

            /* 비밀번호 자리수 체크 */
            checkTrue(password.length() >= 8, new AlertException("비밀번호는 8자리 이상 입력하세요.", status));

            /* 비밀번호 및 비밀번호 확인 일치 여부 */
            checkTrue(password.equals(confirmPassword), new AlertException("비밀번호가 일치하지 않습니다.", status));
        }
        /* 필수 항목 검증 E */
    }
}
```

# 2. 나의 띠부씰 조회 및 프로필 이미지 변경
## MyPokemonService.java
```java
package org.choongang.mypage.services;

import lombok.RequiredArgsConstructor;
import org.choongang.global.config.annotations.Service;
import org.choongang.member.MemberUtil;
import org.choongang.member.entities.Member;
import org.choongang.pokemon.entities.PokemonDetail;
import org.choongang.pokemon.mappers.PokemonMapper;

import java.util.Collections;
import java.util.List;

@Service
@RequiredArgsConstructor
public class MyPokemonService {
    private final PokemonMapper mapper;
    private final MemberUtil memberUtil;

    /**
     * 띠부씰 뽑기 결과 DB(MY_POKEMON 테이블)에 저장, 개별삭제, 전체삭제, 조회
     *
     * @param seq
     */
    public void add(long seq) {
        if (!memberUtil.isLogin()) {
            return;
        }
        Member member = memberUtil.getMember();
        try {
            mapper.registerMyPokemon(member.getUserNo(), seq);
        } catch (Exception e) {} // 이미 등록된 USER_NO + SEQ 라면 예외 발생
    }

    public void delete(long seq) {
        if (!memberUtil.isLogin()) {
            return;
        }
        Member member = memberUtil.getMember();
        mapper.deleteMyPokemon(member.getUserNo(), seq);
    }

    public void deleteAll() {
        if (!memberUtil.isLogin()) {
            return;
        }

        Member member = memberUtil.getMember();
        mapper.deleteAllMyPokemon(member.getUserNo());
    }

    public List<PokemonDetail> getList() {
        if (memberUtil.isLogin()) {
            List<PokemonDetail> items = mapper.getMyPokemons(memberUtil.getMember().getUserNo());

            return items;
        }

        return Collections.EMPTY_LIST;
    }
}
```

## PokemonController.java
```java
...

    @PostMapping("/popup")
    public String popupPs(@RequestParam("mode") String mode, @RequestParam("seq") long seq) {
        if (!memberUtil.isLogin()) {
            throw new UnAuthorizedException();
        }

        mode = Objects.requireNonNullElse(mode, "update");
        if (mode.equals("delete")) {  // 나의 띠부씰 선택 삭제
            pokemonService.delete(seq);
        } else if (mode.equals("delete-all")) {  // 나의 띠부씰 전체 삭제
            pokemonService.deleteAll();
        } else {  // 프로필 이미지 변경
            Member member = memberUtil.getMember();
            RequestMemberInfo form = new RequestMemberInfo();
            form.setMyPokemonSeq(seq);
            form.setUserName(member.getUserName());
            memberInfoService.update(form);
        }

        String script = "parent.parent.location.reload();";
        request.setAttribute("script", script);

        return "commons/execute_script";
    }

...
```