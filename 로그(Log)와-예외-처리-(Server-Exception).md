# 📌Server Exception

### ✔️예외 처리
- Exception Advice 클래스 파일 작성, LogAdvice 클래스 파일 작성, validation체크를 위해, ValidAdvcie 클래스 파일 작성
- ErrorLog 어노테이션이 달린 메서드 실행전, LogAdvice로 하여금, Log출력, PostMapping, getMapping 달린 메서드 실행 후 문제 발생시, Log출력 

### 💻 code

<details close>
<summary>MyExceptionAdvice.java</summary>

<br>

```java
package com.macro.hjstore.core.advice;

import com.macro.hjstore.core.annotation.MyErrorLog;
import com.macro.hjstore.core.exception.*;
import com.macro.hjstore.dto.ResponseDTO;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;

public class MyExceptionAdvice {

    @MyErrorLog
    @ExceptionHandler(Exception400.class)
    public ResponseEntity<?>badRequest(Exception400 e){
        return new ResponseEntity<>(e.body(),e.status());
    }

    @MyErrorLog
    @ExceptionHandler(Exception401.class)
    public ResponseEntity<?>authorized(Exception401 e){
        return new ResponseEntity<>(e.body(),e.status());
    }

    @MyErrorLog
    @ExceptionHandler(Exception403.class)
    public ResponseEntity<?>forbidden(Exception403 e){
        return new ResponseEntity<>(e.body(),e.status());
    }

    @MyErrorLog
    @ExceptionHandler(Exception404.class)
    public ResponseEntity<?>notFound(Exception404 e){
        return new ResponseEntity<>(e.body(),e.status());
    }

    @MyErrorLog
    @ExceptionHandler(Exception500.class)
    public ResponseEntity<?>serverError(Exception500 e){
        return new ResponseEntity<>(e.body(),e.status());
    }

    @MyErrorLog
    @ExceptionHandler(Exception.class)
    public ResponseEntity<?>serverError(Exception e){
        ResponseDTO<?> body = new ResponseDTO<>(HttpStatus.INTERNAL_SERVER_ERROR,"unknownServerError",e.getMessage());
        return new ResponseEntity<>(body, HttpStatus.INTERNAL_SERVER_ERROR);
    }

}


```

</details>


<details close>
<summary>MyLogAdvice.java</summary>

<br>

```java
package com.macro.hjstore.core.advice;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;
import org.aspectj.lang.reflect.MethodSignature;
import org.springframework.stereotype.Component;

import java.lang.reflect.Method;

@Slf4j
@RequiredArgsConstructor
@Aspect
@Component
public class MyLogAdvice {

    @Pointcut("@annotation(com.macro.hjstore.core.annotation.MyLog)")
    public void myLog(){}

    @Pointcut("@annotation(com.macro.hjstore.core.annotation.MyErrorLog)")
    public void myErrorLog(){}

    @AfterReturning("myLog()")
    public void logAdvice(JoinPoint jp) throws Exception{
        MethodSignature signature = (MethodSignature) jp.getSignature();
        Method method = signature.getMethod();
        log.debug("디버그 : "+method.getName()+" 성공");
    }

    @Before("myErrorLog()")
    public void errorLogAdvice(JoinPoint jp)throws Exception {
        Object[] args = jp.getArgs();

        for(Object arg: args){
            if(arg instanceof Exception){
                Exception e = (Exception) arg;
                log.error("에러 : "+e.getMessage());
            }
        }
    }
}


```

</details>


<details close>
<summary>MyValidAdvice.java</summary>

<br>

```java
package com.macro.hjstore.core.advice;

import com.macro.hjstore.core.exception.Exception400;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;
import org.springframework.validation.Errors;

@Aspect
@Component
public class MyValidAdvice {

    @Pointcut("@annotation(org.springframework.web.bind.annotation.PostMapping)")
    public void postMapping() {
    }

    @Pointcut("@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public void getMapping() {
    }

    @Before("postMapping() || getMapping()")
    public void validationAdvice(JoinPoint jp){
        Object[] args = jp.getArgs();
        for(Object arg: args){
            if(arg instanceof Errors){
                Errors errors = (Errors) arg;
                if(errors.hasErrors()){
                    throw new Exception400(
                            errors.getFieldErrors().get(0).getField(),
                            errors.getFieldErrors().get(0).getDefaultMessage()
                    );
                }
            }
        }
    }
}


```

</details>



***



<details close>
<summary>MyErrorLog.java</summary>

<br>

```java
package com.macro.hjstore.core.annotation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyErrorLog {
}


```

</details>


<details close>
<summary>MyLog.java</summary>

<br>

```java
package com.macro.hjstore.core.annotation;


import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyLog {
}


```

</details>


