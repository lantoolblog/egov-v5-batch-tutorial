# 전자정부프레임워크 v5.0 배치 예제를 전자정부 프레임워크 IDE(eclipse)가 아닌 다른 IDE에서 돌릴 때? 왜 에러가 날까?

> 이상하게 Eclipse기반인 전자정부프레임워크IDE에서만 배치예제 프로젝트가 빈 주입오류 없이 문제 없이 실행되는 현상이 있어서, 다시 한번 조사...🤔



### 예제 프로젝트

* [lab601-batch](lab601-batch)



## 문제

```
org.springframework.beans.factory.UnsatisfiedDependencyException: 
  Error creating bean with name 'delimitedToDelimitedJob' 
  defined in egovframework.example.bat.job.DelimitedToDelimitedJobConfig: 
    Unsatisfied dependency expressed through method 'delimitedToDelimitedJob' 
    parameter 0: No qualifying bean of type 'org.springframework.batch.core.Step' 
    available: expected single matching bean but found 4: 
      delimitedToDelimitedStep,
      fixedLengthToFixedLengthStep,
      fixedLengthToJdbcStep,
      fixedLengthToMybatisStep
	...
```



```java
  @Bean  
  public Job delimitedToDelimitedJob(Step delimitedToDelimitedStep) {
    return new JobBuilder("delimitedToDelimitedJob", jobRepository)
        .start(delimitedToDelimitedStep)
        .build();
  }

	@Bean
  public Step delimitedToDelimitedStep( ... ) {
    ...
  }    
```

실제 코드를 보면 에러의 내용대로 문제가 될 수도 있을 것 같은 느낌도 들긴함...



그러나 빈 메서드 이름과 파라미터 인자 이름을 맞춰두었으면 ... 왠지 알아서 잘 되어야했을 것 같긴한데...

왜 전자정부프레임워크 IDE(Eclipse)에서만 잘되었을까? 😂😂😂



Antigravity에 [vscode-java](https://github.com/redhat-developer/vscode-java) 확장의 Java Project Settings에서 메서드 파라미터 정보 저장 체크가 되어있어서 별문제 없는 줄 알았는데..

![image-20260601143839882](doc-resources/image-20260601143839882.png)



앗 그런데... vscode-java에서 Maven 빌드는 따로 논다는 것을 잊고 있었다. 😂😂



## 해결

`pom.xml`에서 다음 표시한대로 컴파일러 설정을 추가해주면 빈 주입 오류가 해결된다.

![image-20260601144028416](doc-resources/image-20260601144028416.png)



그러면 타입 기반으로 먼저 검색된 Step 타입이 다음과 같이 4개였어도...

* delimitedToDelimitedStep
* fixedLengthToFixedLengthStep
* fixedLengthToJdbcStep
* fixedLengthToMybatisStep



생성자 파라미터 변수명과 똑같은 빈을 넣어줄 수 있게 되어 delimitedToDelimitedStep 빈이 제대로 주입되서 오류가 해결된다.



명시적으로 `@Qualifier("bean name")` 을 적어 주면 낫지 않을까란 생각도 들지만...

Spring Batch를 사용하는 프로젝트는 ...

지금 문제가 된 부분외에도 `@Qualifier`명시해줘야할 부분이 꽤 많아서..😂😂

그냥 맘편히 `<parameters>true</parameters>` 옵션 추가해주는게 좋겠다...😅😅😅



## 실행 성공

![실행 성공](doc-resources/job-success.jpg)