* ### 문제
  Swagger를 통한 문서 자동화는 소스 코드를 100% 반영하지 못하여 일부 코드에 어노테이션으로 스펙을 명시해 주어야 합니다.  
이로 인한 기존 소스 코드의 가독성 저하와 API가 추가 혹은 변동될 때마다 Swagger 어노테이션을 수정해야 하는 불편함이 발생합니다.

* ### 목표
  Controller와 DTO를 분석해 Swagger 어노테이션을 동적으로 추가하는 기능을 구현합니다.  
가독성 향상과 복잡도 저하를 위해 기존의 소스 코드에 Swagger 어노테이션이 추가되는 일이 없어야 하며, 해당 기능을 위해 추가적인 설정을 최소화하는 것을 목표로 합니다.

* ### 사전 계획
  해당 기능의 실현 가능성을 판단하기 위해

  1. 동적으로 코드 조작이 가능한지
  2. 코드를 조작하는 시점에 Swagger 스펙을 추가 할 수 있는 정도의 객체에 대한 정보를 얻을 수 있는지

  상기 두 가지 요소를 확인할 필요가 있습니다. 코드 조작에 관한 이해가 낮은 상황에서 시도해 볼 수 있는 선택지를 파악하기 위해 먼저 유사하게 동작하고 있는 래퍼런스가 있는지 확인해 보았습니다.
아래 시도들에서는 Lombok으로 대표되는 `Annotation Processor`와 현 프로젝트의 Kafka 실패 전략 구현에서 이미 한차례 경험해 본 `ByteBuddy` 그리고 웹 서칭을 통해 알게 된 `Spoon`을 시도합니다.

* ### 시도 1 - ByteBuddy (실패)
  <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/61a9f549-463d-491c-bde2-0100cc1eafb7.png"  width="100%"/>

  먼저 가장 익숙한 ByteBuddy를 이용해 해당 기능 구현을 시도하였습니다. 빈이 등록되는 시점에 객체를 가로채 조작하고 조작된 객체를 빈으로 등록하는 시도를 하였고, CGLIB과 관련된 에러, JVM 로딩과 관련된 에러 등에 직면했습니다. CGLIB의 코드 조작 방식에 대한 이해가 부족하여 발생하고 있는 상황에 대한 정확한 파악을 하지 못하였고, 더 이상 진행이 불가하다는 판단으로 다음 시도로 넘어가게 되었습니다.

* ### 시도 2 - Annotation Processor + <com.sun.tools> Package (실패)
  런타임에서 조작이 힘들기 때문에 컴파일 시점에서 조작하는 Annotation Processor를 시도하였습니다. Lombok과 유사한 동작 방식으로 구현하는 것을 목표로 하였고, 두 가지의 구현 방식이 있다는 것을 확인했습니다.
  1. 기존 코드를 수정하여 컴파일하는 것

     <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/0e9c44af-398e-48ab-afea-b237377978a4.png"  width="100%"/>

  2. 기존 코드를 바탕으로 새로운 코드를 만들어 컴파일하는 것

     <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/d2bda450-46b1-46a5-8877-33bb9697d47d.png"  width="100%"/>

  첫 번째 방식이 더 효율적이라는 판단에 관련 정보를 찾아보았고, 자바 컴파일러에 포함된 com.sun.tools를 이용해 조작이 가능하다는 내용을 확인하였지만, 아쉽게도 해당 패키지는 자바 8 버전 이후부터 제거되어서 적용이 불가했습니다. 제한이 많은 기술을 사용하는 것을 선호하지 않기에 현 구현 방식은 고려 대상에서 제외되었습니다.

* ### 시도 3 - Annotation Processor + Javapoet (실패)
  Javapoet을 이용해 시도 2의 두 번째 구현 방식을 시도하였습니다. 그리고 드디어 코드 조작에 성공하였습니다. 하지만 현 방식에는 두 가지 형태의 구현이 가능하고, 각 구현은 단점이 존재합니다.
  1. 기존 객체에 @Controller 포함

     BeanDefinition에서 기존 객체를 별도로 제거해야 합니다.

  2. 기존 객체에 @Controller 미포함

     컨트롤러 테스트를 할 수 없습니다.

  두 방법 모두 깔끔한 해결책이 되지 못한다는 판단으로 다음 시도로 넘어가게 되었습니다.

* ### 시도 4 - Spoon (실패)

  <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/c885caef-3c89-4813-a817-12d70336bae7.png"  width="100%"/>

  위의 방식들과는 다르게 소스 코드 자체를 조작할 수 있는 Spoon 라이브러리를 활용해 코드 조작을 시도하였습니다. 개발자가 작업하는 소스 코드 자체를 변형시키는 것은 현 구현 의도에 벗어난 것이기에 Querydsl 동작 방식을 차용하여 별도의 directory에 조작된 코드를 보관하는 방식으로 구상하였습니다. 하지만 현 방식도 여러 문제가 존재합니다.
  1. 빌드 전에 먼저 실행시켜야 한다는 불편함
  2. 개발자에게 코드가 노출된다는 점
  3. 시도 3의 문제를 여전히 가지고 있다는 점

  첫 번째와 두 번째 문제는 크리티컬한 문제가 아니라고 판단 되지만, 현 방식 또한 시도 3에서 겪었던 문제들을 동일하게 가지고 있습니다. 컨트롤러 테스트는 원본 객체가 아닌 조작된 객체를 테스트하는 형식으로 해결이 가능하지만 여전히 만족스러운 구현 방식이라고 볼 수 없습니다.

* ### 시도 5 - 다시 ByteBuddy (실패)

  <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/7bcfbce9-e370-4f57-94b8-6921105fde31.png"  width="100%"/>

  여러 시도 덕분에 코드 조작에 대한 이해가 조금은 더 깊어졌습니다. 다시 초심으로 돌아와 발생한 에러들을 곱씹어 보았습니다. CGLIB이 AOP를 위한 작업을 하는 과정에서 바이트코드를 읽으려고 시도했고, 바이트코드가 존재하지 않기에 에러가 발생했다는 것을 알 수 있었습니다. 문제 해결을 위해 ByteBuddy로 조작한 코드를 바로 메모리에 로드하지 않고 클래스 파일로 저장했습니다. 그리고 빈 등록을 위한 객체 생성을 위해 바로 동일한 Builder로 로드를 하면 이미 로드가 되었다는 에러가 발생했습니다. 이미 로드가 되었다면, 굳이 Builder로 로드하지 않고 Class.forName()으로 클래스를 불러오면 되기에 해당 방식을 시도해 보았고, 결국 성공했습니다. 이전 시도들에서 겪은 문제들을 신경 쓰지 않고 코드 조작을 할 수 있게 되었습니다. 최종 모습은 다음과 같습니다.
  ```
  Controller$Swagger$xxxxxxxx$$CGLIB$$xxxxxxxx → Controller$Swagger$xxxxxxxx → Controller → Service
  ```
  이제 DTO를 조작할 일만 남았습니다. 하지만 여기서 다시 문제가 발생합니다. DTO를 조작하여 새로운 객체로 만들면 원본 Controller의 DTO와는 전혀 다른 객체가 됩니다.  
  ```java
  class Controller$Swagger$xxxxxxxx {
  
      private final Controller controller;
  
      public Response create(Dto$Swagger$xxxxxxxx newDto) {
          return controller.create(newDto); // <- type mismatch!
      }
  }
  ```
  해당 문제는 상속을 통해 해결이 가능한데, Swagger라는 작은 기능 하나를 위해 코드 적으로 큰 변화를 주어야 한다는 것은 득보다는 실이 큰 작업이라고 판단했습니다.

* ### 시도 6 - ByteBuddy + Java Agent (성공)

  <img src="https://github.com/ehdgus094/fitdiary-server/assets/71970317/19db925b-34e4-49b3-98d9-a30408855e7a.png"  width="100%"/>

  런타임으로 조작 시점을 바꾸면서 신경 써야 할 부분이 크게 줄었습니다. 하지만 사실, 대상 객체 자체에 대한 수정이 가능하다면 시점은 더 이상 중요하지 않게 됩니다. 앞서 컴파일 시점에서의 코드 수정은 고려 대상에서 제외되었기 때문에, Java Agent를 이용한 런타임 시점 코드 수정을 시도하였습니다. 별도의 jar 파일을 만들고 VM option을 추가해야 하는 번거로움이 존재하지만, 초기에 의도한 대로 동작했습니다. 게다가 해당 기능은 서비스에 직접적인 영향을 끼치는 기능이 아니기에 VM option에 추가되지 않더라도 서비스는 동일하게 동작하니 최적의 구현방식이라 판단했습니다.

* ### 코드 조작
  서비스 어플리케이션에서 객체를 호출할 때 Java Agent를 이용해 중간에 해당 요청을 가로채고 호출된 객체가 Controller 또는 Dto라면 적절한 Swagger 어노테이션을 추가한 후 서비스 어플리케이션으로 보내는 방식으로 코드 조작을 구현하였습니다. 객체의 method, parameter, field, exception, response type 등을 분석하여 적절한 Swagger 어노테이션을 추가한 뒤 서비스 어플리케이션으로 보내면, Springdoc 라이브러리가 Swagger 문서를 등록하는 시점에 수정된 Controller와 Dto를 반영해 문서를 등록합니다.