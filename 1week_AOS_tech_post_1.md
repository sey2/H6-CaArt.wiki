# Android의 Data Binding: DataBindingUtil vs Binding.inflate

아래 이미지는 1주차 프로젝트를 진행 하면서 코드 리뷰를 받은 내용인데요 ~

<img width="1644" alt="image" src="https://github.com/softeerbootcamp-2nd/H6-CaArt/assets/62997391/b8aa150c-053a-4479-ae01-2fd080c91b15">

유빈님 말씀을 듣고 스스로 반성을 많이 했던 것 같습니다.

물론 주로 자바를 이용한 안드로이드 개발을 해 왔고 코틀린으로 개발을 시작한지 얼마 안되었어도,

가장 기초가 되는 데이터 바인딩 방식에 대해 스스로 고민해본 적이 없다는 점에서 많이 놀랐던 것 같습니다.

그런 의미에서 가장 기초가 되고 중요한 데이터 바인딩 객체 초기화 2가지에 대해 알아보려고 합니다 🤔

### DataBinding이란?

안드로이드에서의 데이터 바인딩은 애플리케이션의 로직과 사용자 인터페이스를 연결하는 데 중요한 역할을 합니다.

데이터 바인딩을 이용하면 뷰에 데이터를 직접 바인딩하여 코드를 간소화하고, 가독성을 향상시킬 수 있다는 장점이 있습니다.

대표적으로 사용되는 데이터 바인딩 방식은 `DataBindingUtil`와 `Binding.inflate`입니다.

이 두 방식은 비슷해 보이지만 몇 가지 중요한 차이점이 있습니다.

## DataBindingUtil

`DataBindingUtil`는 데이터 바인딩 라이브러리의 일부로 제공되며, 뷰 바인딩 객체를 생성하고 관리하는 기능을 제공합니다.

아래 코드는 `DataBindingUtil`를 이용한 예시입니다 :)

```kotlin
val binding: ActivityMainBinding = DataBindingUtil.setContentView(this, R.layout.activity_main)
```

위 코드는 `setContentView` 메서드를 이용해 레이아웃 XML 파일을 바인딩 객체로 변환하고, 이 바인딩 객체를 통해 뷰에 접근합니다.

## Binding.inflate

반면에, `Binding.inflate`는 뷰 바인딩 객체를 직접 생성하고 초기화하는 방식입니다.

이 방식을 사용하면 레이아웃 파일을 inflate하는 동시에 바인딩 객체를 생성하고, 이 객체를 통해 뷰에 접근할 수 있습니다.

아래 코드는 `Binding.inflate`를 이용한 예시입니다 :)

```kotlin
val binding = ActivityMainBinding.inflate(layoutInflater)
setContentView(binding.root)
```

### 그러면 차이점이 뭘까요 ?

- inflate 방식은 Non-Null 타입의 프로퍼티로 뷰에 접근하므로 Null Safety를 보장 하지만,DataBindingUtil은 뷰 바인딩 객체가 Nullable로 선언된다고 하네요~
- DataBindingUtil은 뷰 ID에 대한 타입 안정성이 보장되지 않아서 잘못된 뷰 ID 참조로 인한 런타임 오류의 위험 있다네요 덜덜쓰
- DataBindingUtil은 추가적인 데이터 바인딩 기능이 있어서 inflate 방식에 비해 약간의 오버헤드도 있다네요

## 한줄 요약

- 코드의 Null Safety, Type Safety, 그리고 성능 측면에서 `Binding.inflate` 방식이 `DataBindingUtil` 방식보다 뛰어나다고 할 수 있습니다.

하지만 애플리케이션에서 어떤 방식을 사용할지는 프로젝트의 요구 사항과 개인적인 취향에 따라 달라질 수 있다고 생각합니다 😙

이 두 가지 방법에 대해 이해하고, 가장 적합한 방식을 선택하는 것이 중요하겠죠 ~ ✨